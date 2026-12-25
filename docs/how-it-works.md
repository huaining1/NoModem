# 工作原理

## 核心思路

普通 LTE 手机内部配有一颗专用蜂窝基带芯片；而在本项目中，ESP32-S3 直接用软件承担了基带芯片的全部工作：

- **射频前端（Radio）：** 直接操作底层寄存器驱动 ESP32-S3 的 2.4 GHz Wi-Fi 射频模块（基于 [esp-sdr](https://github.com/ESPARGOS/esp-sdr) 项目），将其调谐至 LTE 工作频段，实时录制基站下行原始 I/Q 采样数据，并将软件计算生成的上行基带采样送入发射机播放。源码位于 `components/common/esp_sdr`。
- **物理层信号处理（PHY）：** 负责小区同步搜索、控制信道与数据信道解码以及上行基带波形生成。源码位于 `components/common/lte_phy`（公共模块）、`components/modem/phy10`（10 MHz 带宽）与 `components/modem/lte20`（20 MHz 带宽），部分算法移植自 srsRAN。
- **通信协议栈：** 包含 MAC、RLC、PDCP、RRC、NAS 以及 SIM 卡双向鉴权（Milenage 算法），源码位于 `components/modem/lte_ue`。
- **网络接口层：** `components/modem/lte_netif` 负责在 lwIP（ESP-IDF 内置 TCP/IP 协议栈）与 LTE 无线链路之间收发 IP 数据包，使上层应用能够直接使用标准套接字编程。

射频主循环固定在 CPU Core 1 的单一高优先级任务（`"lte"`）中运行；CPU Core 0 上的辅助任务分担部分信号处理计算。由于 LTE 时序要求极为苛刻（以 1 ms 子帧为步进，收到基站上行调度指令后必须准时在第 4 ms 发出响应），核心热点代码均经过手工深度优化并驻留在高速片上 SRAM 中执行。

## 一次完整的入网流程

| 步骤 | 执行过程 |
|---|---|
| 1. 搜索小区 | 录制数毫秒无线信号，搜索主/辅同步信号（PSS/SSS），测量帧定时与载波频偏。 |
| 2. 读取小区配置 | 解码基站广播消息（MIB、SIB1、SIB2）。 |
| 3. 发起随机接入 | 发送随机接入前导码（根据该小区配置在片上生成一次并持久化缓存于 Flash 中）。 |
| 4. 接收随机接入响应 | 基站返回临时身份标识（TC-RNTI）、定时提前量（TA）校准值以及首个上行调度时隙。 |
| 5. 请求建立连接 | 在指定时隙发送 `"RRC Connection Request"`，基站回复连接建立配置消息。 |
| 6. 核心网附着（Attach） | 执行 NAS 层附着：核心网校验 SIM 卡身份（基于 K/OPc 的双向鉴权），开启加密与完整性保护，并下发 IP 地址与 DNS 服务器地址。 |
| 7. 数据通信 | 数据包双向收发：S3 每 1 ms 检查一次基站是否下发了数据或分配了上行时隙，完成下行接收、HARQ 应答以及待发队列上行发送。 |
| 8. 链路结束与重连 | 当基站主动释放连接、数据包重传彻底失败或网络无响应时，当前链路结束，`lte_netif` 会自动重新发起注册入网。 |

任一步骤失败只会终止当次尝试，系统会立即发起下一次重连（连续失败满 10 次后会短暂休眠等待）。

## 为什么存在这些限制

- **10 MHz 模式每次编译绑定单一频点：** 物理小区标识（PCI）、查找表与广播参数均由芯片在运行时自动搜索、生成并读取，只有中心频率属于编译期配置项（20 MHz 控制台连频率也支持自动扫描）。
- **上行速率较慢：** 每次发送上行数据包通常都需要先向基站发起新一轮上行调度时隙请求。
- **晶振频偏校准：** ESP32-S3 没有高精度温补晶振（TCXO），需先使用单板校准值（由小区扫描器测量保存，或在 `menuconfig` 中手动配置）消除大头误差，再在每次入网同步阶段实时测量补偿残余频偏。

## 单板测试基站原理

`apps/cell_tower` 将角色完全反转：由 ESP32-S3 充当基站小区。固定不变的广播与同步波形（PSS/SSS、MIB、SIB1、SIB2）在启动时预先计算生成并连续无缝循环播放；动态变化的控制与业务信号则在运行过程中实时混入发送缓冲。由于单颗射频芯片无法同时收发（不支持全双工），测试基站在每个 10 ms 无线帧中会短暂停止发射，切入接收状态监听手机上行信号，并通过系统广播将其标记为 MBSFN 子帧，告知手机在这些子帧无需期待完整下行参考信号。

无线接入网背后对接了一个极简核心网：负责校验测试 SIM 卡（复用与终端侧完全相同的 Milenage 鉴权代码）、激活空口加密与完整性保护，并为手机分配 IP 地址。测试卡密钥全程仅保存在 RAM 中。

## 源码阅读指引

| 如果你想了解 | 建议阅读的代码路径 |
|---|---|
| 在自己的应用中调用 LTE 网络 | `components/modem/lte_netif/include/lte_netif.h`、`apps/lte_sockets/main/main.c` |
| 跟踪完整入网状态机 | `components/modem/lte_netif/lte_netif.c`（`radio_task` 重试主循环）、`components/modem/lte_ue/lte_ue_api.c`（单次入网流程）、`lte_ue_access.c`、`lte_ue_setup.c`、`lte_ue_session.c` |
| 10 MHz 物理层处理细节 | `components/modem/phy10/` |
| 20 MHz 实验通路实现 | `apps/mhz20/main/attach20.c`、`components/modem/lte20/` |
| 单板测试基站实现 | `components/tower/enb/`（无线 eNodeB 侧）、`components/tower/core/`（微型核心网鉴权附着）、`apps/cell_tower/main/app_main.c` |
| 底层射频寄存器驱动 | `components/common/esp_sdr/include/esp_sdr/` |
