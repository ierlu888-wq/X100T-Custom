# X100T-Custom · X100T 1.11 SD 启动扩展固件 v1.0.3（肤色测试版）

面向 **富士 X100T（固件 1.11）** 的 SD 卡启动扩展项目：从 SD 卡临时加载自制启动文件（**不刷写相机内部固件**），在机身原有菜单里加入 **24 款胶片模拟、完整 10 参数机内配方（R01–R32 含白平衡与 WB 偏移）、50mm/70mm 硬件数码增距、半档扩展高光/阴影色调（-2.0 ~ +4.0）、胶片边框、日期水印、黑/白柔与估焦景深辅助**。基于 FujiMod 启动工具思路的独立适配，GPL-2.0-or-later。

> **✅ 验证状态与免责声明**
> - **已完成实体 X100T（固件 1.11）真机实拍验证**：开机默认关特效秒拍、50mm/70mm 硬件增距秒出、完整 10 参数机内配方（含色温 K 与 WB 偏移）保存/读取还原、多特效优化提速均已实机通过（同时通过 Unicorn ARM 单元测试与 14 项 X100T 相机模拟器回归）。
> - 不是富士官方软件，与富士无关。第三方启动文件仍存在一定风险，风险自负；仅适用于 **X100T 固件 1.11**，不要用于其他机型或固件版本。
> - 本仓库不含原厂固件备份；核心包内附的 `X100T说明书.pdf` 仅为方便对照按键，版权归富士胶片所有。

---

## 快速上手（3 步搞定）

1. **只放 2 个文件到 SD 卡根目录**
   - 下载并解压 `dist/X100T-v103-core.zip`，把里面的 **`ffboot.bin`** 和 **`ffsys.bin`** 直接复制到 SD 卡**根目录**（与 `DCIM` 同级）即可。
   - **不需要**去找 `XAFXA.BIN`、`X8FXA.BIN`、`X7FXA.BIN`、`X6FXA.BIN` 等文件——那些是相机开机运行后**自动生成**的配置存档，压缩包里本来就没有。
2. **首次冷启动（看清按键）**
   - 如相机之前开过「高性能 / 快速启动」，建议先**拔一下电池再装回**，确保彻底冷启动。
   - 同时按住不松：**机顶 `Fn` 键（录影/Fn1）** + **把机背右上角的横向指令拨盘/滚轮垂直往下按**（⚠️ **不是按 `MENU/OK` 键！**）。
   - 两键按住的同时把电源拨到 **ON**，约 1 秒后松开两键即可。不按组合键直接开机就是原厂固件。
3. **验证与重要速度说明**
   - 按 `MENU/OK` → 左键切到**红色相机第 6 页** → **「胶片特效与对焦」**，能看到「数码增距 / 高光扩展 / 阴影扩展」即启动成功。
   - ⚠️ **拍照效率重点说明**：为保证流畅拍摄，扩展固件**每次冷启动默认关闭所有软件胶片特效**（颗粒、光晕、漏光、色彩效果、蓝效、清晰度、黑柔、白柔），开机即秒拍；**手动开启软件胶片特效会影响拍照效率**（受限于机身非缓存内存带宽，拍完需等约 **1–3 秒**处理写卡，写卡灯熄灭后再关机）。
   - **纯硬件 0 ms 零延迟功能**：24 款胶片模拟、**50mm/70mm 数码增距**、**半档高光/阴影扩展（-2.0 ~ +4.0）**、**完整机内配方（不带软件特效时）** 均为纯硬件生效，不影响连拍与抓拍效率。

详细一页版教程见 **[docs/快速上手说明.md](docs/快速上手说明.md)**。

---

## English

X100T-Custom is a community SD-card boot extension for the **Fujifilm X100T (firmware 1.11)** (verified on physical hardware and emulator). Booted from an SD card (`ffboot.bin` + `ffsys.bin` in root) by holding **top Fn1 + pressing the rear horizontal command dial straight down** while powering ON, it adds **24 film simulations**, **full 10-parameter in-camera recipes (R01–R32 with WB / Kelvin / WB Shift)**, **0 ms hardware 50mm / 70mm digital teleconverter with LCD bright frame**, **0 ms half-step extended Highlight/Shadow tone (-2.0 to +4.0)**, **film borders & date stamp**, **black/white mist**, and **focus/DOF assist**. All software film effects default to OFF on every cold boot for instant shooting (enabling software FX adds ~1–3s post-shot processing). Internal camera NAND is never flashed. GPL-2.0-or-later.

---

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `dist/X100T-v103-core.zip` | 运行所需的最小集合：`ffboot.bin`、`ffsys.bin`、`X100T说明书.pdf`、`快速上手说明.md` |
| `source/X100T-Source-v103.zip` | 完整源码与各阶段（v6–v24）构建记录、单元测试与模拟器证据，GPL-2.0-or-later |
| `docs/快速上手说明.md` | **新手一页上手说明**（只需放 2 个文件、按键图解、默认关特效与速度说明） |
| `docs/使用说明.md` | v1.0.2 完整功能说明：新增三大硬件功能、菜单快捷键、实测速度与验证状态 |
| `docs/白柔与对焦.md` | 白柔档位、估焦与景深辅助说明 |
| `docs/versions.md` | **版本演进**：v0.6 → v1.0.2 每个版本的功能说明与效果图 |
| `docs/versions/` | 各版本截图与成片示例 |
| `LICENSE` | GPL-2.0 |

---

## 版本演进

每个版本的详细说明见 **[docs/versions.md](docs/versions.md)**。

| 版本 | 主题 | 一句话变化 | 示例 |
| --- | --- | --- | --- |
| v0.6 – v0.9.7 | 胶片/画幅/对焦/黑白柔 | 18 款胶片、电影画幅、32 槽配方、Q 图标、黑白柔、估焦景深辅助 | [详见 versions.md](docs/versions.md) |
| v0.9.8 | 边框、日期与 EXIF 配方 | 胶片边框、日期水印、EXIF 记录参数 | [齿孔+橙日期](docs/versions/v098/v098-film-demo.jpg) · [白边+白日期](docs/versions/v098/v098-white-demo.jpg) |
| v0.9.9 | 速度修复与优化 | 修复 GR+/GR-/5207 默认慢特效 Bug；行缓冲 + 可分离滤波提速 | — |
| v1.0.0 | 三大 0 ms 硬件新功能 | 完整 10 参数机内配方（含色温 K 与 WB 偏移）、50/70mm 数码增距 + 亮框、半档高光/阴影扩展（-2.0 ~ +4.0） | [50mm 亮框](docs/versions/v102/Tele50-live.png) · [70mm 亮框](docs/versions/v102/Tele70-live.png) · [配方样张](docs/versions/v102/Recipe-demo.JPG) |
| v1.0.1 | 默认关特效 + SIMD 深度提速 | 冷启动默认关闭全部软件特效；ARMv7-R SIMD/DSP 加速 3.4×–5.5×；真机实测通过 | — |
| v1.0.2 | 24 款纯硬件胶片模拟 | 新增 ETERNA、漂白效果、ACROS、柯达 Portra 400 / Ektar 100 / Gold 200（0 ms 硬件 ISP + 专属彩色名称框） | [ETERNA](docs/versions/v102/Eterna-menu.png) · [Portra 400](docs/versions/v102/Portra400-menu.png) · [ACROS](docs/versions/v102/Acros-demo.JPG) |
| **v1.0.3** | **肤色测试版（0 ms 硬件白点归零）** | **全部 13 款扩展胶片硬件色彩矩阵强制白点零漂移，保护肤色不发绿/发青/发黄（0 ms 零耗时，欢迎实拍反馈）** | — |

---

## 校验值（SHA-256）

| 文件 | 大小 | SHA-256 |
| --- | ---: | --- |
| `ffsys.bin` | 1,024 B | `385b6ae154b9b805802f52ee9c2ee7291bcdcb752a57ed40e7cda1d5f73c3765` |
| `ffboot.bin` (v1.0.3 肤色测试版) | 10,373,632 B | `02894beae68c69e5c1938ca48ce8a3bf8655fe8214be7a1aa80261920c065643` |

## 许可

GPL-2.0-or-later，见 `LICENSE`。
