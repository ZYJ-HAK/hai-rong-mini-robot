# 许可说明

本项目按范围采用双许可。仓库内同时存在两份许可全文：

| 文件 | 许可 | 用途 |
|---|---|---|
| `LICENSE` | MIT | 固件与通用代码 |
| `LICENSE-GPL-3.0.txt` | GNU General Public License v3.0 | 板级代码与硬件设计 |

GPL 全文取自 SPDX 官方数据集（`spdx/license-list-data`，`text/GPL-3.0-only.txt`），未作改动。

## 适用范围

| 范围 | 具体内容 | 许可 |
|---|---|---|
| 固件 · 上游与通用代码 | `main/` 下除板级目录外的全部代码，继承 [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) | **MIT** |
| 板级支持包 | `main/boards/hai-rong-mini-robot/` 下全部 `.cc` / `.h`、`config.h`、`config.json` | **GPL-3.0** |
| 硬件设计 | `hardware/HaiRong-Mini-Robot.epro2`（嘉立创 EDA Pro 工程）、`3D/` 下 STEP 与打印件 | **GPL-3.0** |
| 文档 | `README.md`、`docs/` 下文档 | **MIT** |
| 实拍图片 | `docs/images/` 下四张照片 | 版权归拍摄者，仅授权本项目展示，转载须经拍摄者同意 |

## 分发注意

1. **整机固件的许可收敛**：板级代码为 GPL-3.0，与 MIT 固件编译进同一个 `xiaozhi.bin` 后分发时，该二进制整体按 GPL-3.0 处理，须提供完整对应源码。换言之，"固件 MIT" 仅对上游部分保留声明，不能据此把整机固件当作 MIT 分发。
2. **自制整机**：仅使用硬件设计文件（PCB、BOM、3D）做出衍生板时，衍生设计同样按 GPL-3.0 分发。
3. **上游声明不变**：`main/` 下 xiaozhi-esp32 原始代码仍为 MIT，本项目未改动其版权与许可声明。
4. **硬件蓝本**：嘉立创开源工程 EDA-RobotPro 以 GPL-3.0 发布，本仓库板级与硬件部分与其保持一致，避免出现许可冲突。

## 变更记录

| 版本 | 日期 | 内容 |
|---|---|---|
| v1.0 | 2026-12-05 | 初版。按「固件 MIT / 板级与硬件 GPL-3.0」分层确立，取代此前 LICENSE 文件为 MIT、而复刻指南记 GPL-3.0 的口径冲突。 |
