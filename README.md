# X100T-Custom · X100T 1.11 SD 启动实验版 v0.9.8

面向 **富士 X100T（固件 1.11）** 的 SD 卡启动实验项目：从 SD 卡加载自制启动文件，在机身原有菜单里加入胶片色调、边框、日期水印与白柔/对焦辅助等选项。基于 FujiMod 启动工具思路的独立适配，GPL-2.0-or-later。

> **免责声明**
> - 仅在作者这台 X100T 1.11 与那张原 32 GB 卡上做过 ARM 与相机模拟器测试，**尚未在真实机身上试拍或计时**（见 `proof.json` 的 `physical_camera_test: false`）。
> - 不是富士官方软件，与富士无关。第三方启动文件可能导致死机、数据损坏或硬件损伤，风险自负。
> - 只适用于 X100T 1.11 与已能运行 v0.9.6 的那张原 32 GB 卡，**不要用于其他机型、固件或其他卡**。
> - 本仓库不含原厂启动文件备份或原厂固件；核心包内附的 X100T 说明书 PDF 仅为方便使用者对照按键与菜单，版权归富士胶片所有。

## English

X100T-Custom is a community SD-card boot experiment for the **Fujifilm X100T (firmware 1.11)**. Booted from a prepared SD card with the Fn1 + rear command dial gesture, it adds selectable **film simulation recipes** (18 looks, 32 recipe slots), **film borders** (white, black, sprocket), an orange or white **date stamp**, **white mist** diffusion at 1/8, 1/4 and 1/2, plus **focus-distance and depth-of-field assist** to the camera's own menus. JPEG output is tagged with the active recipe in EXIF UserComment. The camera's internal firmware is never flashed.

Search terms: Fujifilm X100T custom firmware, X100T film simulation recipes, FujiMod X100T, SD card boot, film border JPEG, date watermark, white mist filter, focus peaking alternative, GPL-2.0.

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `dist/X100T-v098-core.zip` | 运行所需的最小集合：`ffboot.bin`、`ffsys.bin`、`X100T说明书.pdf`、`SD卡部署说明.md` |
| `source/X100T-Source-v098.zip` | 完整源码与各阶段（v6–v19）构建记录、模拟器证据，GPL-2.0-or-later |
| `docs/SD卡部署说明.md` | 卡主用：卡上放什么、怎么更新、怎么回退与排障 |
| `docs/SD卡使用说明-简明版.md` | 给实际拿相机拍照的人看的一页上手说明 |
| `docs/使用说明.md` | v0.9.8 功能说明：菜单、边框/日期、EXIF 配方字段、启动数据 |
| `docs/白柔与对焦.md` | 白柔档位、估焦与景深辅助说明（对应 v0.9.7 引入的功能） |
| `docs/versions.md` | **版本演进**：v0.6 → v0.9.8 每个版本的功能说明与模拟器截图 |
| `docs/versions/` | 各版本截图原图（模拟器画面与 JPEG 成片示例） |
| `LICENSE` | GPL-2.0 |

## 版本演进与模拟器截图

每个版本的主题、改动要点与模拟器截图见 **[docs/versions.md](docs/versions.md)**。全部截图来自本地相机模拟器（合成色卡场景），不是实机拍摄。

| 版本 | 主题 | 一句话变化 | 截图 |
| --- | --- | --- | --- |
| v0.6 | SD 胶片模拟 | 18 款胶片，电脑网页调颗粒/光晕/漏光，启动文件瘦身 | [菜单](docs/versions/v06/v06-gr-menu.png) · [Q](docs/versions/v06/v06-q-gr.png) |
| v0.7 | 对焦辅助 | M 档显示预设距离、超焦距与景深范围 | [S/H 提示](docs/versions/v07/v07-focus-snap.png) · [超焦距](docs/versions/v07/v07-focus-hyper.png) |
| v0.8 | 电影画幅 | 图像尺寸新增 2.35:1、2.39:1、65:24、17:6 | [尺寸菜单](docs/versions/v08/v08-image-size.png) |
| v0.9 | 机内特效与配方 | 特效与 32 组配方进相机菜单，取景实时遮幅 | [菜单 6](docs/versions/v09/v09-menu6.png) · [遮幅取景](docs/versions/v09/v09-5207-live-235.png) |
| v0.9.1 | 快速启动 | 启动文件从 20.5 MB 压到 12.8 MB | [就绪取景](docs/versions/v091/v091-ready.png) |
| v0.9.2 | 画幅菜单修复 | 修掉 L 1:1 → L 2.35:1 可能卡死 | [2.35:1](docs/versions/v092/v092-menu-235.png) · [17:6](docs/versions/v092/v092-menu-176.png) |
| v0.9.3 | 实时遮幅修正 | 半按快门时遮幅不再消失 | [修正前](docs/versions/v093/v093-before-half-no-mask.png) · [修正后](docs/versions/v093/v093-half-masked.png) |
| v0.9.4 | 启动再压缩 | 启动文件再降到 10.6 MB | [取景](docs/versions/v094/v094-shot-live.png) |
| v0.9.5 | Q 菜单图标 | 7 个 Q 图标换短名（GR+ / GR− / 5207 …） | [GR+](docs/versions/v095/v095-q-gr-plus.png) · [GR−](docs/versions/v095/v095-q-gr-minus.png) |
| v0.9.6 | 彩色名称框与黑柔 | 800T / 5207 彩色标题栏，黑柔 4 档 | [800T](docs/versions/v096/v096-800t-title.png) · [黑柔](docs/versions/v096/v096-black-mist-menu.png) |
| v0.9.7 | 白柔与估焦辅助 | 白柔、估焦距离、景深显示、近距提示 | [对焦菜单](docs/versions/v097/v097-focus-menu.png) · [白柔](docs/versions/v097/v097-white-mist-menu.png) |
| v0.9.8 | 边框、日期与 EXIF 配方 | 胶片边框、日期水印、EXIF 记录参数，启动优化 | [菜单](docs/versions/v098/v098-menu.png) · [齿孔+橙日期](docs/versions/v098/v098-film-demo.jpg) · [白边+白日期](docs/versions/v098/v098-white-demo.jpg) |

v0.9.8 模拟器输出示例（4896 像素原图）：

| 2.35:1 · 齿孔边框 · 橙色日期 | 3:2 · 白边 · 白色日期 |
| --- | --- |
| ![齿孔边框与橙色日期](docs/versions/v098/v098-film-demo.jpg) | ![白边与白色日期](docs/versions/v098/v098-white-demo.jpg) |

## 快速开始（给拿到卡的人）

1. 相机完全关机，装卡。
2. 按住 **机顶 Fn1** 与 **机背拨盘中央**，把电源拨到 ON，约一秒后松开两键。
3. 按 MENU/OK → 左方向键到红色相机标签 → 第 6 页「胶片特效与对焦」选特效；DRIVE 选单张、FINE、L 3:2 或 L 电影画幅后拍摄。
4. 不按组合键直接开机就是原厂固件；写卡灯熄灭后再关机。
5. 例外：机身电源管理设为高性能模式后，关机半小时内再直接开机，不用按第 2 步的两键，扩展仍在。（具体最长保持时间没有系统测量）

详见 `docs/SD卡使用说明-简明版.md`。

## 校验值（SHA-256）

| 文件 | 大小 | SHA-256 |
| --- | ---: | --- |
| `ffsys.bin` | 1,024 B | `385b6ae154b9b805802f52ee9c2ee7291bcdcb752a57ed40e7cda1d5f73c3765` |
| `ffboot.bin` (v0.9.8) | 10,354,176 B | `95d0f63d04581930c4f7681d152cb3d77210324075bbcd31e905e59e1e1b804d` |

## 许可

GPL-2.0-or-later，见 `LICENSE`。源码包内各阶段 README 保留了构建前置条件与贡献者说明。
