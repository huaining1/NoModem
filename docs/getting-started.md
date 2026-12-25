# 快速上手指南

本项目有两种体验方式：**仅使用开发板**（运行小区扫描器：纯接收、无需 SIM 卡、随处可用），以及**配合实验室环境**（鉴权入网、套接字通信、20 MHz 实验模式与单板测试基站：涉及无线发射，仅限实验室使用）。

## 仅使用开发板：小区扫描器

`apps/cell_scan` 用于列出开发板接收到的 LTE 小区并测量板载晶振频偏。它完全不包含任何发射代码（编译脚本会检查生成的固件镜像，一旦链接了任何发射代码会立即报错中止），因此可以放心外接天线使用。接收 LTE 公共广播信号在绝大多数国家/地区均合法，具体请确认当地无线电法规。

你只需要任意一块配备 4 MB 及以上 Flash 的 ESP32-S3 开发板（常规 WROOM 开发板最省心）并连接其原生 USB 接口（丝印通常标有 `"USB"`）。板载 PCB 天线可接收较强的小区信号；带有外接天线的 `"-1U"` 模组开发板能搜到更多基站。

**通过浏览器一键烧录：** 使用 Chrome 或 Edge 打开[在线烧录页面](https://jonathanmuller.github.io/NoModem/)，插上开发板并点击 Install（不要勾选 `"erase"` 擦除全片，以免丢失已保存的晶振校准值）。或者使用 ESP-IDF v6.1.1 自行编译烧录：

```sh
. ~/esp/esp-idf-v6.1.1/export.sh
cd apps/cell_scan
idf.py set-target esp32s3
idf.py build flash monitor
```

如果开发板上的 USB 接口仅连接了 USB 转串口芯片（如 CH343、CP2102）而没有引出 S3 的原生 USB，请改用 `idf.py -D CONSOLE_UART=1 set-target esp32s3`：此时交互终端将运行在该转换芯片对应的 UART0（波特率 115200）上。

`lte>` 提示符下支持的**交互命令**：

| 命令 | 功能说明 |
|---|---|
| `scan` | 以 100 kHz 步进扫描射频可覆盖的所有 FDD 下行频段（1840-1880、1930-2020、2110-2200、2350-2360、2620-2690 MHz）；所有 `scan` 命令均可按任意键提前停止，并打印目前已发现的小区列表 |
| `scan <band>` | 扫描指定频段，例如 `scan 1` |
| `scan <from> <to>` | 扫描指定频率范围（单位 MHz），例如 `scan 2110 2170` |
| `nr` / `nr <band>` / `nr <MHz>` | 扫描 5G NR 小区（支持 n1、1840 MHz 以上的 n3、n7、n25、n30、n34、n38-n41、n66、n70）：输出 SSB 频率、PCI、信号强度与 MIB。先运行一次 LTE `scan` 保存晶振校准值后扫描速度更快。暂不解码 SIB1，因此不显示运营商名称 |
| `lock <MHz> [PCI]` | 指定频点最强小区（或指定 PCI）的实时信号强度计，约每秒输出一行；按任意键停止 |
| `xtal` / `xtal set <ppb>` / `xtal clear` | 查看当前晶振校准值 / 手动写入保存（例如结合下方 `ppb` 与 `lock` 测得的值） / 清除已保存的晶振校准值 |
| `selftest` | 向检测器注入内置合成测试小区信号：正常应以 `0 wrong` 和 `0 phantoms` 结束 |
| `diag <MHz>` | 对单个频点栅格执行搜索并打印每一步详细调试信息（不保存晶振校准值） |
| `ppb <value>` | 临时设置晶振补偿值（单位 ppb，板载时钟偏快时为正数），复位后失效且不写入 Flash：适用于无法从周边小区解出 MIB 的开发板。例如在 2137.5 MHz 处 `lock` 显示稳定频偏 `+46.9 kHz`，对应输入 `ppb -21941` |
| `gain <index>` | 固定接收增益，参数为射频增益表索引而非 dB 值（启动默认为 `40`；设为 `-1` 则交由硬件 AGC 自动控制） |
| `heap` | 查看剩余片上 RAM、历史最低剩余水位以及扫描任务的剩余栈空间 |

**结果表格字段说明：** 包含中心频率、频段（Band）、物理小区标识（PCI）、双工模式（FDD 或 TDD）、系统带宽与天线端口数（解析自小区 MIB）、相对信号强度（dB，相对于本板输入）以及信噪比（SNR）。对于 2 端口或 4 端口的 10、15 及 20 MHz FDD 小区，`details` 列会进一步展示 SIB1 广播信息：运营商列表（PLMN，即 MCC/MNC）、跟踪区码（TAC）以及 28 位小区标识（Cell ID）。其中解码 15 和 20 MHz 小区详情需要带 PSRAM 的开发板（无 PSRAM 时会提示 `details: 15/20 MHz cells need a board with PSRAM`）；其他带宽显示 `details: 10, 15 and 20 MHz cells only for now`；单天线端口小区显示 `details: 2- and 4-port cells only for now`。TDD 小区目前仅标记暂不支持；罕见的扩展循环前缀（Extended CP）小区可能会被漏扫。每个识别出的小区还会同步输出一行 `JSON` 格式数据。
当存在极强信号小区（例如通过同轴线缆直连开发板时），由于 16 MS/s 采样会产生混叠折叠，在距离真实频率 16、32 或 48 MHz 处也会出现镜像响应；扫描器会自动以 40 MS/s 采样率对每个候选小区进行二次复核（混叠镜像会移位到其他位置），从而剔除镜像，仅保留真实小区。

> **隐私提示：** 扫描结果会暴露你的所在位置。小区标识（Cell ID）、TAC 与运营商代码组合起来即可定位你周边的基站位置。公开贴出扫描结果前请务必打码隐去（提交 Issue 的模板中也有相应提醒）。

**晶振校准机制：** 每次扫描都会利用成功解码的最强小区测量板载晶振频偏；当首次测量或频偏变化超过 1 ppm 时，会将校准值写入开发板 Flash（NVS 分区）。后续烧录联网固件时会自动读取该校准值（详见下文“晶振频偏校准”）。重新烧录其他固件不会丢失该数据，只有整片擦除 Flash 才会将其清除。未知晶振偏差时扫描器默认在 ±50 kHz 范围内搜索，已知晶振校准值后则会收窄至 ±15 kHz。

## 配合实验室环境

> **仅限实验室使用。** 下文所有操作均要求在屏蔽实验室内进行：开发板必须通过同轴线缆（串联适当衰减器）连接至你获准使用的测试 LTE 基站，并持有相应频段的发射许可。严禁外接天线发射。

### 所需器材

| 器材 | 说明 |
|---|---|
| ESP32-S3 开发板 | 任意配备 4 MB 及以上 Flash 且带 USB 接口的 ESP32-S3 开发板。带有外接天线座（如配备 IPEX/U.FL 座的 `"-1U"` 模组开发板）最便于连接射频线缆。 |
| Monogoto SoftSIM | 软件定义 SIM 卡：可从 Monogoto 或 Onomondo 获取配置文件（见下文“配置 SoftSIM”），无需实体 SIM 卡槽。 |
| LTE 测试基站 | 与本项目参数兼容的实验室 eNodeB（例如 srsRAN，详见下文“测试小区规格要求”），且其核心网已录入你的 SIM 卡签约信息。 |
| 射频线缆与衰减器 | 连接在 S3 天线座与测试基站之间，衰减量需根据 S3 最大发射功率合理匹配。 |
| 电脑（PC） | Linux 或 macOS 系统，安装 ESP-IDF **v6.1.1** 与 Python 3（无需安装其他额外依赖）。 |

### 测试小区规格要求

10 MHz 固件每次编译仅支持接入单一指定频点（20 MHz 控制台支持自动搜寻小区）。仓库默认配置的是一个位于频段中心的虚拟**示例小区**：可以直接编译启动，但不会搜到真实基站。请先填入你的测试基站频率（见下文“配置你的测试小区”）。

| 参数项 | 10 MHz 模式（示例 `apps/lte_sockets`） | 20 MHz 模式（`apps/mhz20`，实验性） |
|---|---|---|
| 频段（Band） | Band 1（示例：下行 2140 / 上行 1950 MHz，EARFCN 300） | S3 射频可调谐的任意 FDD 频段（实验室测试为 Band 7）；下行频点可通过自动扫描或终端命令指定，上行频点根据 SIB1 频段号自动推算 |
| 物理小区标识（PCI） | 任意：由芯片通过参考信号自动识别，并在片上实时生成查找表 | 任意：由芯片通过 PSS/SSS 同步信号自动识别，并在片上实时生成查找表 |
| 系统带宽 | 50 PRB（10 MHz） | 100 PRB（20 MHz） |
| 天线端口与 PHICH | 2 天线端口、常规 CP、常规 PHICH 时长、Ng = 1 | 2 天线端口、常规 CP、常规 PHICH 时长、任意 Ng（从 MIB 读取） |
| 网络代码（PLMN） | 从小区广播自动读取 | 从小区广播自动读取 |
| 随机接入（PRACH） | 从小区广播自动读取：根据基站根序列与循环移位参数在片上生成前导码（支持任意配置）并缓存至 `prach` Flash 分区；支持 PRACH 配置索引 0–15（Format 0） | 同左；当 SIB1 中的 `valueTag` 发生变化时会自动重新读取 SIB2 |

在 10 MHz 小区上，随机接入前导码会自动适配基站配置：小区参数变更后的首次入网会在片上生成前导码（约耗时 1 秒，仅执行一次，终端打印 `"preamble made for the tower's settings"`），后续入网直接复用。

<a id="the-private-folder"></a>

### `private/` 私有配置目录

与你个人实验室相关的所有参数均集中存放在仓库根目录的 `private/` 文件夹下。仓库出厂自带**示例占位值**（虚拟示例小区及全零 SoftSIM），方便你对照填写格式。请将其替换为你自己的真实配置，并**切勿提交或公开发布真实文件**（可使用 `git update-index --skip-worktree private/...` 防止误提交）。

```
private/
├── lab_cell/                你的实验室小区配置（见下一节）
│   └── sdkconfig.cell       小区参数：上下行频率、晶振补偿值
├── sim/profile.txt          你的 SoftSIM 配置文件，单行十六进制字符串（见下文“配置 SoftSIM”）
├── board_mac                可选：开发板 MAC 地址，供实验室脚本自动定位串口
└── privacy_terms.txt        可选：敏感词列表，供 scripts/lab/privacy_scan.sh 检查公开文件防泄漏
```

操作步骤：

1. 查看 `private/` 下的各个示例文件，了解对应格式。
2. 对着你的测试基站运行一次扫描器（`scan` 或 `lock <MHz>`）：获取用于填写 `sdkconfig.cell` 的下行频率，同时自动保存开发板晶振校准值。
3. 编辑 `sdkconfig.cell`（见下文“配置你的测试小区”）。
4. 将 SoftSIM 配置写入 `private/sim/profile.txt`（见下文“配置 SoftSIM”）。
5. 设置环境变量 `LTE_SOCKETS_LAB=1` 进行编译（见下文“编译并烧录示例程序”）。

<a id="your-cell"></a>

### 配置你的测试小区

10 MHz 小区的上下行频率属于编译期配置项（位于 `menuconfig` → `"LTE cell and board"`；`apps/mhz20` 无需此项配置）。请将你的配置保存在不公开的 `private/lab_cell/sdkconfig.cell` 中（整数 MHz，每行一个配置项，值后面不要加行尾注释）：

```
CONFIG_LTE_CELL_DL_MHZ=2140
CONFIG_LTE_CELL_UL_MHZ=1950
```

以下可选项仅在有特殊需求时添加：

| 配置项 | 作用 |
|---|---|
| `CONFIG_LTE_CELL_PCI` | 强制仅接入指定 PCI 的小区；不设置时开发板会自动接入该频点上搜到的可用小区 |
| `CONFIG_LTE_BOARD_XTAL_PPB` | 手动指定晶振补偿值，覆盖扫描器保存在 Flash 中的校准值 |

随后在全新构建目录中携带环境变量 `LTE_SOCKETS_LAB=1` 执行编译：构建系统会自动叠加 `sdkconfig.lab`（开启射频发射权限）与 `private/lab_cell/sdkconfig.cell`，缺少任一文件均会报错中止（`apps/mhz20` 使用 `MHZ20_LAB=1`，仅叠加 `sdkconfig.lab`）。你也可以直接使用 `scripts/lab/build.sh` 完成实验室版本构建。

<a id="the-sim"></a>

### 配置 SoftSIM

从 Monogoto 订购 SoftSIM 后会获得一份 CSV 文件（包含 `ICCID`、`IMSI`、`MSISDN`、`profile` 四列）。其中 `profile` 列即为十六进制编码的 SIM 镜像：复制其中一张卡的 `profile` 字段，存为单行纯文本文件 `private/sim/profile.txt`。该文件包含 SIM 卡身份与根密钥，请妥善保密。（如果使用 Onomondo 官方 SoftSIM，可通过 [Onomondo SoftSIM CLI](https://github.com/onomondo/onomondo-softsim-cli) 执行 `softsim next --format=hex` 导出相同格式的十六进制字符串。）

测试基站所连的核心网必须已录入该 SIM 卡的签约参数（IMSI、K、OPc）。固件在附着时不指定特定 APN，直接使用核心网为该卡分配的默认 APN。

在你自己编写的应用程序中，也可以直接通过代码注入 SIM 参数：调用 `lte_netif_set_sim()`（传入 IMSI、K、OPc）或 `lte_netif_set_sim_profile()`（传入十六进制字符串）。两种方式均仅将数据保存在 RAM 中。

### 编译并烧录示例程序

```sh
# 需预先安装 ESP-IDF v6.1.1（执行过一次 ./install.sh esp32s3，详见乐鑫官方文档）
. ~/esp/esp-idf-v6.1.1/export.sh
cd apps/lte_sockets
export LTE_SOCKETS_LAB=1                     # 加载实验室小区配置（private/lab_cell）并开启发射权限
idf.py set-target esp32s3
idf.py menuconfig                            # 可检查下方两项关键配置
idf.py build flash
```

若未设置 `LTE_SOCKETS_LAB`，编译出的固件将指向虚拟示例小区且禁止发射。`menuconfig` → `"Component config"` 下有两个关键开关：

- **"The radio may transmit"**（`LTE_NETIF_ALLOW_TX`，位于 `"LTE network interface"` 下）：默认关闭，此时网络库拒绝启动且不会发出任何射频信号。设置 `LTE_SOCKETS_LAB=1` 会将其打开——请务必仅在上文所述的受控实验室环境中使用。
- **"Board: crystal correction"**（`LTE_BOARD_XTAL_PPB`，位于 `"LTE cell and board"` 下）：默认值 `0` 表示自动读取扫描器保存在本板 Flash 中的校准值，详见下文“晶振频偏校准”。

对于 20 MHz 测试控制台：进入 `apps/mhz20` 目录并改用 `MHZ20_LAB=1` 执行相同步骤；其发射开关位于 `menuconfig` → `"mhz20"` → `"The radio may transmit"`。

### 运行测试

在仓库根目录下执行：

```sh
python3 scripts/load_sim.py --port /dev/ttyACM0 private/sim/profile.txt
```

该脚本会将 SoftSIM 配置注入开发板 RAM，并随即接管串口输出日志（按 `Ctrl-C` 退出）。每次开发板复位或重新烧录后都需要重新运行该脚本，因为断电复位会清空 RAM 中的 SIM 数据。请勿使用 `idf.py monitor` 查看日志：常规打开串口的方式会触发 ESP32-S3 复位，导致刚加载的 SoftSIM 被清空。

启动后，示例程序会自动鉴权注册、打印分配到的 IP 地址，向核心网 DNS 服务器依次执行一次域名解析、一次 UDP 收发和一次 TCP 收发，随后主动断开并重启 LTE 网络库，在新建立的链路上再次发送 UDP 数据包后结束。完整跑通时会在末尾输出：

```
lte_sockets: done: lookup OK, udp OK, tcp OK, after link loss OK
```

通常启动后 5 到 10 秒即可获取 IP 地址。期间偶发单次入网失败属于正常现象，网络库会自动重试。

**20 MHz 模式：** 在 `apps/mhz20` 中，通过脚本加载完 SoftSIM 后，在同一终端窗口输入 `a20 attach 8 4 10000 i-am-cabled`（每个小区最多尝试 8 次；末尾参数用于确认开发板已通过同轴线缆连接）。程序会优先尝试上一次成功的频点，否则自动执行全频段扫描（耗时约半分钟；若载波中心不在整 MHz 栅格上则约需 5 分钟），并按信号由强到弱依次尝试发现的 20 MHz 小区，自动解析广播参数并打印每次尝试到达的阶段。若需直接指定下行中心频率（单位 MHz），可将其加在最后一个确认参数之前：`a20 attach 8 4 10000 2650 i-am-cabled`。

### 晶振频偏校准

射频本振时钟源自开发板上的 40 MHz 晶振，每块板子都存在数 ppm 的固有偏差。

**自动模式（默认）：** 将 `LTE_BOARD_XTAL_PPB`（以及 20 MHz 控制台的 `MHZ20_XTAL_PPB`）保持为 `0`。先在有现网 LTE 信号的位置或实验室内运行一次小区扫描器，即可将校准值存入本板 Flash。此后 `lte_sockets`、基于 `lte_netif` 开发的自有应用以及 `mhz20` 都会自动加载该校准值（若 Flash 中无记录则默认按 `0` 启动）。

**手动校准：** 任何非零配置值都会优先覆盖 Flash 中保存的校准值。如果入网始终卡在 `"no tower found"` 或 `"the tower gave no uplink turn"`，可按以下步骤手动推算：

1. 运行示例程序，观察串口日志中是否出现 `lte: sync CFO=<n> Hz`（即相对于基站测得的载波频偏）。
2. 按公式计算：`新校准值 = 旧校准值 - n × 1000 / f`（其中 `f` 为小区下行中心频率，单位 MHz）。例如在 2140 MHz 下，旧值为 `-10000` 时测得 `CFO = +2000 Hz`，则新值为 `-10000 - 935 = -10935`。
3. 重新编译烧录并验证。残余频偏在几 kHz 以内即可正常工作（实验室开发板升温过程中通常会呈现 +1 至 +3 kHz 的漂移）。

注意：只有当频偏小于约 5 kHz（约 2.4 ppm）时才会打印 `sync CFO` 日志。如果始终不出现该行日志，说明初始晶振偏差过大：可以按 2000 为步进依次盲试（`2000`、`-2000`、`4000`、`-4000`……直至约 `±20000`），直到出现 `sync CFO` 日志后再按上述公式微调。

20 MHz 控制台支持在初始校准值（Flash 保存值或 `MHZ20_XTAL_PPB`）正负约 2 ppm 范围内自动跟踪收敛。

### 常见问题排查

| 日志现象 | 常见原因与解决办法 |
|---|---|
| 启动时报 `ESP_ERR_NOT_ALLOWED` | 未开启 `"The radio may transmit"` 发射允许开关 |
| 一直停留在 `waiting for the SIM` | 需使用 `scripts/load_sim.py` 加载 SoftSIM（每次复位后均需执行） |
| 只有 `"no tower found"` | 测试基站未开启、编译配置的频点有误（检查“配置你的测试小区”）、线缆连接问题，或晶振校准值偏差过大 |
| 频繁出现 `"the tower gave no uplink turn"` | 晶振校准不够准确，或上行链路衰减器阻值过大 / 过小 |
| `"access not confirmed by the tower"` | 射频链路质量问题：未收到基站对首条随机接入消息的响应（检查晶振校准值与衰减量） |
| `"the SIM keys were not accepted"` / `"the network refused the subscriber"` | 测试基站核心网未注册该 SIM 卡的签约密钥 |
| `"attached, but no data connection"` | 核心网未给该 SIM 卡配置默认 APN |

<a id="the-test-cell"></a>

## 单板测试基站

`apps/cell_tower` 可将一块 ESP32-S3 变成微型 LTE 测试基站。该功能目前处于实验阶段，具体支持与未支持的特性清单请参阅主说明文档的[单板微型测试基站章节](../README.md#a-test-cell-on-one-board-lab)。

> **仅限屏蔽实验室或持证频段使用。** 必须同时使用 `CELL_TOWER_LAB=1` 编译**且**通过串口发送启动指令后，开发板才会开始发射。请务必先接好同轴线缆与衰减器。接入该测试基站的手机无法拨打电话，**同样无法拨打紧急救援电话**：请仅使用专用测试手机，并确保信号不会覆盖到任何其他人的设备。

你需要准备：

| 器材 | 说明 |
|---|---|
| ESP32-S3 开发板 | 硬件要求与终端侧相同。使用前请先在有真实基站信号处运行一次扫描器校准晶振：测试基站会读取 Flash 中存储的晶振校准值，若频率偏差过大，商用手机会直接忽略该小区。 |
| 射频同轴线缆与衰减器 | 在屏蔽实验室内连接开发板天线座与待测手机或模组。 |
| 支持 LTE Band 1 的测试终端 | 已使用一台 Android 手机实测验证。 |
| 已知密钥的测试 SIM 卡 | 可编程白卡（已知 IMSI、K 和 OPc）。网络号段必须为测试网或专网代码（MCC 为 `001` 或 `999`），使用其他任何号段基站均会拒绝启动。 |

编译并烧录（无需配置 `private/` 目录；测试基站参数固定为：下行 2140 MHz、上行 1950 MHz、带宽 10 MHz）：

```sh
cd apps/cell_tower
export CELL_TOWER_LAB=1      # 允许射频发射：仅限实验室环境
idf.py set-target esp32s3
idf.py build flash
```

当前标准构建版本针对普通商用手机设计；本项目自研的 S3 终端（`apps/lte_sockets`）暂无法直接接入标准版基站，需配合实验室特殊定制版基站固件方可互通（详见[开发路线图](roadmap.md)）。

若未设置 `CELL_TOWER_LAB=1`，开发板将拒绝启动基站功能。请在全新构建目录中、首次执行 `set-target` 之前设置该环境变量。测试基站运行满 30 分钟后会自动停止发射；如需继续测试，复位开发板并重新发送启动指令即可。

**启动基站：** 用串口终端打开开发板端口，发送一行以空格分隔的测试卡签约参数（如需注册第二张卡，可在同一行继续追加）：

```
r <IMSI> <K, 32位十六进制> <OPc, 32位十六进制>
```

开发板不会在串口回显这些密钥，且仅将其保存在 RAM 中，因此每次复位后都需重新发送。请注意你的串口终端软件可能会记录本地日志——这些是你的 SIM 密钥。测试基站会自动提取第一张卡的 MCC/MNC 作为广播网络号，在收到该命令前保持静默不发射。发送 `x` 紧跟数值（例如 `x-5000`）可手动以 ppb 为单位写入保存晶振校准值。

在测试手机上，为该测试网络新建一个 APN（名称任意）：部分手机在未配置 APN 时不会发起注册。随后关闭飞行模式并耐心等待（搜网耗时可能超过 1 分钟）。成功鉴权附着时会输出如下日志：

```
auth: subscriber matched, STATUS then Authentication Request (1), frame ...
auth: RES verified (1), frame ...
attach: complete, the UE has its address (1), frame ...
```

无需硬件射频的主机侧协议单元测试可直接在 Linux PC 上运行：`components/tower/core/host/build.sh run`（核心网鉴权入网测试）与 `components/tower/enb/host/run.sh`（无线基站侧测试）。
