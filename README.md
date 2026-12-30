# X100T-Custom · v1.0.5 Color Calibration Edition（专业色彩校准版）

面向 **富士 X100T（固件 1.11）** 的 SD 卡启动扩展固件正式版（GPL-2.0-or-later，**不刷写相机内部固件**）：
- **实机 24 色卡逐项标定**：基于 X100T 实机 4000K 自动白平衡 PROVIA 24 色 X-Rite ColorChecker 标定，对全 13 款自定义胶片模拟（`RA` / `NC` / `NN` / `800T` / `GR+` / `GR-` / `5207` / `ETERNA` / `BLEACH` / `ACROS` / `PORTRA 400` / `EKTAR 100` / `GOLD 200`）进行专业矩阵与色度重校准，**严格保持白点零漂移（`row_sum == 0`）与 0 ms 纯硬件 ISP 零延迟**；
- **800T 电影级双阶红橙光晕溢出**：重做 `光晕（Halation）` 算法为 **16px 高亮核心 + 32px 宽域深红溢出**双阶渲染，降低触发阈值至 172 并强化 CineStill 800T 标志性炽红橙色偏，夜景灯牌与路灯红晕立竿见影；
- **拍摄菜单 6 纯 6 大类极简重构**：首页只保留 6 个纯粹大类（`配方管理` / `胶片与构图` / `胶片特效` / `估焦与对焦` / `快捷键与循环` / `界面与显示`），高频项全部前置首屏，`界面与显示` 严丝合缝 6 行零滚动；
- **三屏实时电量百分比 HUD**：紧贴原厂电池图标右侧显示白字黑描边电量百分比（LCD / EVF / OVF 三屏自适应，NP-95 曲线 + 5 次中值防抖），支持在「界面与显示」一键开关；
- **完整保留 v1.0.4 全部特性**：91 KB FastBoot 极速启动、Q 菜单半透明、7 枚实体快捷键、50mm/70mm 硬件增距、半档扩展高光/阴影、32 组机内配方存档（100% 兼容 `XBFXA/B.BIN`）及离线配套工具 **「X100T 配方工作室」**。

---

## 全 13 款色卡校准总览与 800T 红晕升级效果

![全 13 款色卡校准总览](docs/versions/v105/X100T-All-Filters-Calibrated-Grid.jpg)

![800T 双阶红橙光晕夜景对比](docs/versions/v105/X100T-800T-Halation-Compare.jpg)

---

## 快速安装（FastBoot · 3 步搞定）

1. **复制文件到 SD 卡根目录**
   - **首次安装**：下载解压 `dist/X100T-v105-ColorCalibrated-FastBoot.zip`（91 KB），将 `ffboot.bin`、`ffsys.bin`、`FM_EXR2.BIN` 与 `FUJIMOD/` 复制到 SD 卡根目录（与 `DCIM` 同级）。
   - **已有 v1.0.4 FastBoot 用户增量升级**：下载解压 `dist/X100T-v105-ColorCalibrated-Update.zip`（59 KB），直接覆盖 SD 卡根目录的 `FUJIMOD/` 即可，**保留全部 32 组 `XBFXA/B.BIN` 配方存档**。
2. **冷启动进入扩展模式**
   - 同时按住 **机顶 `Fn1` 键** + **垂直按下机背右上角横向指令拨盘**（⚠️ 不是 `MENU/OK`），同时将电源拨到 **ON**，约 1 秒后松开。不按组合键直接开机即为原厂固件。
3. **验证启动成功**
   - 取景画面右下角原厂电池图标旁出现实时电量百分比，且 `拍摄菜单 6` 显示全新 **纯 6 大类菜单** 即安装成功。

完整图文手册见 **[docs/使用说明.md](docs/使用说明.md)**，配套离线配方向导见 **[tools/X100T-配方工作室.html](tools/X100T-配方工作室.html)**。

---

## 校验值（SHA-256）

| 文件 | 大小 | SHA-256 |
| --- | ---: | --- |
| `dist/X100T-v105-ColorCalibrated-FastBoot.zip` | 93,285 B | `e0a70ef0823ddbec4c694e4ba864236202c85d46e0786083443b56bca627b51b` |
| `dist/X100T-v105-ColorCalibrated-Update.zip` | 60,391 B | `3000007e0d85142ce1a9bae869ad410da26dbbc710967783d4be9f898813c53e` |
| `ffboot.bin` | 1,488 B | `a74569eb3ca2a8b58ba4ac023c8b39707c25619cc10a4ef30c70acf59114ea3e` |
| `ffsys.bin` | 1,024 B | `385b6ae154b9b805802f52ee9c2ee7291bcdcb752a57ed40e7cda1d5f73c3765` |
| `FM_EXR2.BIN` | 56,476 B | `8a73a2988c83d6940d37d3174412a00df1e3493650c42fed271427ca2a0fc500` |
| `FUJIMOD/SYSTEM/STORE/694E6DCC.CA5` | 73,912 B | `694e6dccca5f45efcaae3d37faa317c353934bfd453c1e9f017bf795f55ecbc1` |

## 许可

GPL-2.0-or-later，见 `LICENSE`。完整源码归档见 `source/X100T-Source-v105-ColorCalibrated.zip`。
