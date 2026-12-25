# 第三方开源代码说明

本目录下的代码均原样复制自以下开源项目（每个子目录下的 `UPSTREAM.txt` 记录了精确的上游提交哈希与文件清单）：

| 子目录 | 上游项目 | 开源协议 | 在本项目中的用途 |
|---|---|---|---|
| `srsran/` | [srsRAN 4G](https://github.com/srsran/srsRAN_4G) | AGPL-3.0 | LTE 物理层头文件；`components/common/lte_phy` 中的部分实现同样衍生自 srsRAN 代码 |
| `esp-dsp/` | [esp-dsp](https://github.com/espressif/esp-dsp) | Apache-2.0 | 针对 ESP32-S3 优化的高速 FFT 运算内核 |
| `esp-sdr/` | [esp-sdr](https://github.com/ESPARGOS/esp-sdr) | GPL-3.0 | 射频频率调谐查找表 |
| `onomondo-uicc/` | [onomondo-uicc](https://github.com/onomondo/onomondo-uicc) | GPL-3.0（其中 Milenage/AES 模块同时采用 BSD-3-Clause） | SoftSIM 配置文件解析与 Milenage 双向鉴权算法 |

本项目自研代码采用 AGPL-3.0-or-later 协议授权，固件整体同样以 AGPL-3.0-or-later 协议发布（详见仓库根目录 `LICENSE`）。上表中的 GPL-3.0 与 Apache-2.0 文件各自保留其原始许可证：这两类许可证均可合法组合进 AGPL-3.0 程序中。在本目录之外，`components/common/esp_sdr` 保持 GPL-3.0-or-later 协议（基于 [ESPARGOS esp-sdr](https://github.com/ESPARGOS/esp-sdr)，并参考了本项目最初起步所用的移植版 [esp-sdr-zephyr](https://github.com/cyber-murmel/esp-sdr-zephyr)）；`components/common/lte_phy`、`components/modem/lte20` 与 `components/tower/enb` 中带有 srsRAN 版权头声明的源文件则衍生自 srsRAN 代码（AGPL-3.0）。

开发板示例照片 `docs/img/devkitc-1.jpg`（ESP32-S3-DevKitC-1）取自乐鑫官方 [esp-dev-kits](https://github.com/espressif/esp-dev-kits) 文档仓库（Apache-2.0 协议），经裁剪与缩放处理。
