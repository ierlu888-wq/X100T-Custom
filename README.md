# X100T-Custom · v1.0.5 Color Calibration Edition（专业色彩校准版 & 风格化强化版）

面向 **富士 X100T（固件 1.11）** 的 SD 卡启动扩展固件正式版（GPL-2.0-or-later，**不刷写相机内部固件**）：
- **实机 24 色卡逐项标定（提供两套调色风格可选）**：基于 X100T 实机 4000K 自动白平衡 PROVIA 拍摄的 24 色 X-Rite ColorChecker 逐项标定，全部 13 款自定义胶片模拟（`RA` / `NC` / `NN` / `800T` / `GR+` / `GR-` / `5207` / `ETERNA` / `BLEACH` / `ACROS` / `PORTRA 400` / `EKTAR 100` / `GOLD 200`）均严格保证 **白点零漂移（`row_sum == 0`）与 0 ms 纯硬件 ISP 零延迟**：
  - **标准色彩校准版（`ColorCalibrated`）**：克制耐看、色彩稳重，适合日常挂机全天候直出；
  - **风格化强化版（`Stylized`）**：在白点零漂移前提下**大幅强化各款胶片的标志性色相与饱和辨识度**（`NC` 翡翠青绿 + 暖三文鱼红、`NN` 浓郁琥珀暖金、`BLEACH` 极低饱和冷峻留银、`ETERNA` 电影低饱青灰、`PORTRA 400` 奶油蜜桃肤、`GOLD 200` 暖金复古、`EKTAR 100` 猩红宝石蓝），一眼即出大片氛围！
- **800T 电影级双阶红橙光晕溢出**：重做 `光晕（Halation）` 算法为 **16px 高亮核心 + 32px 宽域深红溢出**双阶渲染，触发阈值降至 `172/164`，强化 CineStill 800T 标志性炽红橙色偏；
- **拍摄菜单 6 纯 6 大类极简重构**：首页只保留 6 个纯粹大类（`配方管理` / `胶片与构图` / `胶片特效` / `估焦与对焦` / `快捷键与循环` / `界面与显示`），高频项全部前置首屏，`界面与显示` 严丝合缝 6 行零滚动；
- **三屏实时电量百分比 HUD**：紧贴原厂电池图标右侧显示白字黑描边电量百分比（LCD / EVF / OVF 自适应，5 次中值防抖），支持一键开关；
- **完整保留 v1.0.4 全部特性**：91 KB FastBoot 极速启动、Q 菜单半透明、7 枚实体快捷键、50mm/70mm 硬件增距、半档扩展高光/阴影、32 组机内配方存档（100% 兼容 `XBFXA/B.BIN`）及离线配套工具 **「X100T 配方工作室」**。

---

## 风格化强化版（Stylized Pro）全 13 款色卡总览

![风格化强化版全 13 款色卡总览](docs/versions/v105/X100T-All-Filters-Stylized-Grid.jpg)

## 标准色彩校准版（Standard）全 13 款色卡总览

![标准色彩校准版全 13 款色卡总览](docs/versions/v105/X100T-All-Filters-Calibrated-Grid.jpg)

## 800T 双阶红橙光晕夜景实拍对比

![800T 双阶红橙光晕夜景对比](docs/versions/v105/X100T-800T-Halation-Compare.jpg)

---

## 快速安装（FastBoot · 按喜好二选一）

1. **选择你喜欢的调色版本，解压到 SD 卡根目录**
   - **风格化强化版（推荐喜欢浓郁胶片味的用户）**：
     - 首次安装：`dist/X100T-v105-Stylized-FastBoot.zip`（91 KB）解压到 SD 卡根目录
     - 已有 FastBoot 增量更新：`dist/X100T-v105-Stylized-Update.zip`（59 KB）覆盖 `FUJIMOD/`
   - **标准色彩校准版（推荐日常挂机克制自然的用户）**：
     - 首次安装：`dist/X100T-v105-ColorCalibrated-FastBoot.zip`（91 KB）解压到 SD 卡根目录
     - 已有 FastBoot 增量更新：`dist/X100T-v105-ColorCalibrated-Update.zip`（59 KB）覆盖 `FUJIMOD/`
   - 两个版本 **100% 互通**，随时覆盖 `FUJIMOD/` 即可无缝切换，完整保留全部 `XBFXA/B.BIN` 配方存档。
2. **冷启动进入扩展模式**
   - 同时按住 **机顶 `Fn1` 键** + **垂直按下机背右上角横向指令拨盘**（⚠️ 不是 `MENU/OK`），同时将电源拨到 **ON**，约 1 秒后松开。不按组合键直接开机即为原厂固件。

完整图文手册见 **[docs/使用说明.md](docs/使用说明.md)**，配套离线配方向导见 **[tools/X100T-配方工作室.html](tools/X100T-配方工作室.html)**。

---

## 校验值（SHA-256）

| 文件 | 风格版本 | 大小 | SHA-256 |
| --- | --- | ---: | --- |
| `dist/X100T-v105-Stylized-FastBoot.zip` | 风格化强化版（完整） | 93,288 B | `2f37d0147355ac2a2f3114afb1c2d40a2f42f668f33a43490bc324cca41cb8d4` |
| `dist/X100T-v105-Stylized-Update.zip` | 风格化强化版（增量） | 60,394 B | `591e6bef39b161edd81bee428b0394e9b5c91cdaf0c3eac893233fa2faafe833` |
| `dist/X100T-v105-ColorCalibrated-FastBoot.zip` | 标准校准版（完整） | 93,285 B | `e0a70ef0823ddbec4c694e4ba864236202c85d46e0786083443b56bca627b51b` |
| `dist/X100T-v105-ColorCalibrated-Update.zip` | 标准校准版（增量） | 60,391 B | `3000007e0d85142ce1a9bae869ad410da26dbbc710967783d4be9f898813c53e` |

## 许可

GPL-2.0-or-later，见 `LICENSE`。源码归档见 `source/X100T-Source-v105-ColorCalibrated.zip` 与 `source/X100T-Source-v105-Stylized.zip`。
