# LTE 套接字开发指南

`components/modem/lte_netif` 将 LTE 无线链路封装为标准的 ESP-IDF 网络接口（`esp_netif`）。初始化流程与 Wi-Fi 几乎完全一致：启动接口、等待 `"got IP"` 事件触发，随后直接调用常规 BSD 套接字接口：`getaddrinfo`、`socket`、`sendto`、`recvfrom`、`connect`、`send`、`recv`。目前仅支持 10 MHz 带宽小区，且仅限受控实验室环境使用（详见主说明文档 [README](../README.md)）。

## 快速开始

```c
static void on_ip(void *arg, esp_event_base_t base, int32_t id, void *data)
{
    /* 链路已获取 IP 地址：在此唤醒使用套接字的业务任务 */
}

void app_main(void)
{
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    struct lte_netif_config config = LTE_NETIF_CONFIG_DEFAULT();
    esp_netif_t *lte = lte_netif_create(&config);
    ESP_ERROR_CHECK(esp_event_handler_instance_register(IP_EVENT, IP_EVENT_PPP_GOT_IP, on_ip, NULL, NULL));
    ESP_ERROR_CHECK(lte_netif_set_sim(&sim));      /* 从自有存储加载 IMSI + K + OPc */
    ESP_ERROR_CHECK(lte_netif_start(lte));         /* 发起鉴权入网，并在链路中断后自动重连 */
    /* ... 等待 on_ip 触发后，即可像使用 Wi-Fi 一样调用 getaddrinfo / socket / sendto / connect */
}
```

每个工程只需完成以下三项一次性配置：

1. **工程级编译选项：** 射频协议栈要求 CPU 运行在 240 MHz、FreeRTOS Tick 频率为 1000 Hz、启用双核、将 lwIP 固定在 Core 0 等多项配置，所有必需项已汇总在单一文件中。请在你工程顶层的 `CMakeLists.txt` 中、`project.cmake` 之前加入：
   `set(SDKCONFIG_DEFAULTS "<repo>/components/modem/lte_netif/sdkconfig.lte" "sdkconfig.defaults")`。
   构建阶段会自动校验最关键的五项配置，若不满足将立即中止编译并明确提示对应配置项名称。应用程序分区（app partition）大小必须不少于 1.5 MB。
2. **开启发射许可：** 仅在获得授权且通过同轴线缆直连的实验室环境中，进入 `menuconfig` → `"Component config"` → `"LTE network interface"` 勾选 `"The radio may transmit"`。未开启该选项时，`lte_netif_start` 会直接返回 `ESP_ERR_NOT_ALLOWED`，且不会发出任何射频信号。
3. **组件依赖声明：** 在 `main/CMakeLists.txt` 中添加 `REQUIRES lte_netif esp_netif esp_event lwip`，并在顶层工程的 `EXTRA_COMPONENT_DIRS` 中引入本仓库的 `components/common` 与 `components/modem` 目录。

完整可参考示例位于 `apps/lte_sockets`。

## Wi-Fi 与 LTE 接口对照

| 操作步骤 | Wi-Fi | LTE |
|---|---|---|
| 创建网卡接口 | `esp_netif_create_default_wifi_sta()` | `lte_netif_create(&config)` |
| 默认初始化参数 | `WIFI_INIT_CONFIG_DEFAULT()` | `LTE_NETIF_CONFIG_DEFAULT()` |
| 配置身份凭证 | `esp_wifi_set_config()` | `lte_netif_set_sim()` |
| 启动连接 | `esp_wifi_start()` + `esp_wifi_connect()` | `lte_netif_start()`（自动连接，掉线自动重连） |
| 网络就绪事件 | `IP_EVENT_STA_GOT_IP` | `IP_EVENT_PPP_GOT_IP` |
| 链路断开处理 | `WIFI_EVENT_STA_DISCONNECTED`（需应用层手动重连） | `IP_EVENT_PPP_LOST_IP` + `LTE_EVENT_DISCONNECTED`（底层自动重连） |
| 停止网络 | `esp_wifi_stop()` | `lte_netif_stop()`，随后触发 `LTE_EVENT_STOPPED` |
| 套接字与 DNS | 标准 BSD 套接字、`getaddrinfo` | 完全相同 |

## API 函数说明

所有声明均位于 `components/modem/lte_netif/include/lte_netif.h`；可在任意任务中调用，但 `lte_netif_start` 与 `lte_netif_set_sim*` **不可**在事件回调函数（event handler）内部直接调用。

| 函数调用 | 功能描述 | 返回错误码 |
|---|---|---|
| `lte_netif_create(&config)` | 创建 LTE 网络接口实例（仅调用一次），此时不操作射频硬件。 | `NULL`：内存不足或配置为空 |
| `lte_netif_set_sim(&sim)` | 将 SIM 凭证（`struct lte_ue_sim`：IMSI 数字串、K、OPc）加载至 RAM；传入 `NULL` 可清除。 | `ESP_ERR_INVALID_ARG`：IMSI 格式非法；`ESP_ERR_INVALID_STATE`：接口正在运行中 |
| `lte_netif_set_sim_profile(hex, len)` | 从 SoftSIM 十六进制文本配置中加载 SIM 凭证至 RAM。 | 同上 |
| `lte_netif_has_sim()` | 若已加载 SIM 凭证则返回 `true`。 | 无 |
| `lte_netif_start(lte)` | 启动射频前端（耗时数十毫秒），并在独立后台任务中发起注册入网及断线保活。 | `ESP_ERR_INVALID_STATE`：已启动或未加载 SIM；`ESP_ERR_NOT_ALLOWED`：未开启发射许可；`ESP_ERR_NO_MEM`：内存不足；`ESP_FAIL`：射频初始化失败；`ESP_ERR_INVALID_ARG`：非有效 LTE 接口句柄 |
| `lte_netif_stop(lte)` | 断开当前链路并停止后台任务；随后会触发 `LTE_EVENT_STOPPED`（通常在 2 秒内完成）。 | 无 |
| `lte_netif_stats(&out)` | 读取数据包收发统计与入网计数信息。 | 无 |

## 事件机制

| 事件名称 | 触发时机 | 事件附带数据 |
|---|---|---|
| `LTE_EVENT_STARTED` | 射频启动完毕，即将开始首次入网尝试 | 无 |
| `LTE_EVENT_CONNECTING` | 单次入网尝试开始 | 当前尝试次数、连续失败次数 |
| `LTE_EVENT_CONNECTED` | 链路已建立并分配到 IP 地址 | IP 地址、DNS 服务器地址 |
| `IP_EVENT_PPP_GOT_IP` | 与上一事件同一时刻触发（ESP-IDF 标准事件） | `ip_event_got_ip_t` |
| `IP_EVENT_PPP_LOST_IP` | 无线链路断开 | `ip_event_got_ip_t` |
| `LTE_EVENT_DISCONNECTED` | 单次入网失败或已建立的链路中断 | 断开原因码（可通过 `lte_ue_err_text(reason)` 转为可读文本）、此前是否已获 IP、后续是否继续自动重连 |
| `LTE_EVENT_STOPPED` | 彻底停止：调用 `lte_netif_stop` 后，或遇到重试无法恢复的致命错误时 | 无 |

**断线自动重连：** 入网失败或链路断开后，网络库会立即重新发起入网；每连续失败 10 次会暂停等待 10 秒（阈值与等待时长均可在 `menuconfig` 中调整）。仅在以下三种不可恢复情况下才会彻底停止重试：未加载 SIM、目标小区不受支持，或核心网连续三次拒绝该 SIM 卡接入。

**静默死链主动释放：** 如果应用层已向链路提交了 3 个及以上数据包，但连续 15 秒未收到任何下行响应，网络库会判定死链并主动断开重连（原因码为 `"the network stopped answering"`）。若重连后的新链路再次静默超时，超时阈值会自动翻倍（最高翻倍至 16 倍）。该超时时间可通过配置结构体中的 `dead_link_s` 字段设定（设为 `0` 表示禁用死链检测；若你的业务只发不收，或通信对端可能长时间保持静默，请将其设为 `0`）。

**链路中断对上层套接字的影响：** 无可用链路期间发送的数据包会被直接丢弃；UDP 套接字句柄依然有效，等待下一次 `"got IP"` 事件后继续发送即可。TCP 连接在 IP 地址失效时会被 lwIP 自动关闭，需在下一次 `"got IP"` 事件触发后重新建立 `connect`。

## 使用限制

| 维度 | 具体限制说明 |
|---|---|
| 目标小区 | 仅支持编译配置频点上的 10 MHz 带宽小区（详见[配置你的测试小区](getting-started.md#your-cell)），其他带宽配置将被拒绝（提示 `"this tower type is not supported"`）。 |
| 数据包大小 | 接口 MTU 为 80 字节：建议将单包 UDP 载荷控制在 52 字节以内；lwIP 会自动将 TCP 数据流切分为 40 字节的报文段（MSS）。 |
| 传输速率 | 发送单个上行小包约耗时 0.4 至 2 秒。 |
| 链路持续时间 | 持续至基站释放连接或发生不可恢复丢包为止，随后自动重新注册入网（重连后分配的 IP 地址通常不变，但应用层不应依赖固定不变的 IP）。 |
| 可靠性 | 无线链路可能发生丢包：使用 UDP 时请在应用层自行实现超时重传；TCP 在单次链路存续期间会由协议栈自动重传。 |
| IP 协议版本 | 仅支持 IPv4。 |
| CPU 占用 | 入网与连接存续期间，射频任务独占 CPU Core 1；请将你的业务任务放在 Core 0 上运行。 |
| 内存水位 | 运行示例程序期间，片上内部堆内存（internal heap）历史最低剩余量约为 37 KB。 |
| 暂不支持特性 | 自动搜网选频、漫游、省电模式（PSM/eDRX）、IPv6、短信（SMS）。浏览常规网页及运行完整 TLS 握手由于速率过慢暂不具备实用性。 |
