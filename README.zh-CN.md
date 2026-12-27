[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md)

# Device Mask

**Device Mask** 是一款 LSPosed 模块，让所选应用看到不同的设备身份——型号、制造商、国家/地区、运营商、时区、EID 和 SIM 信息——而真实设备保持原样不受影响。凭借 **1177 款设备**以及应用与模块之间强劲、稳定的连接，每次打开已勾选的应用时，伪装数值都会可靠地生效。这只是显示层面的伪装：检测/测试应用会显示你所选的数值，真实的 eSIM、硬件、SIM 和系统数值永远不会被更改。

- 包名：`io.github.snzlabs.devicemask`
- 当前版本：**1.0.45**（versionCode 86）
- Hook 版本：**0.4.9**（LSPosed 模块标记）
- 系统要求：已 Root 的 Android（KernelSU 或 Magisk）+ LSPosed，Android 10 及以上
- 下载：[最新版本](https://github.com/SnzLabs/device-mask/releases/latest)（[全部版本](https://github.com/SnzLabs/device-mask/releases)）
- 源码：https://github.com/SnzLabs/device-mask

## v1.0.45 更新内容

- 全新界面：主页、资料、检测、配置和设置五个标签页
- 设备目录扩展到 1,177 款机型，带编号选择器和收藏功能（星标机型置顶）
- 新增通用电池、通用存储、通用内存伪装，以及设备名称伪装
- 保存的配置支持自定义名称、导出/导入，并提供现成模板
- 新增 Refer 邀请系统：在应用内邀请朋友，双方都能获得高级版天数
- 新增主题，包括玻璃质感样式，浅色和深色下文字都清晰可读
- 主页状态更清楚：模块状态、伪装机型/国家、目标应用和 Hook 报告，并提供“Restart target & check hook”按钮
- 目标应用：Clear 改名为 Deselect，取消全部选择时处理更安全
- 通知现在可以带图片
- 主页新增“Fully Spoofed”快捷操作：一键选择全部伪装字段
- 整体稳定性和可靠性改进

## 你可以用它做什么

- **伪装你的设备**——让任何所选应用看到另一台手机：型号、制造商、品牌、指纹和设备代号，来自 1177 款真实型号。
- **伪装你的位置和国家/地区**——GPS 坐标、国家/地区和时区会跟随你所选的国家/地区（220 个国家/地区、301 个时区）。
- **伪装你的网络**——按 SIM 卡分别伪装运营商、运营商名称、MCC/MNC、SIM 序列号（ICCID）、IMSI 和电话号码。
- **伪装你的 EID**——向应用显示的 eSIM 标识符可以改为所选设备对应的 EID。
- **启用 eSIM 支持**——检查设备是否支持 eSIM 的应用会看到设备支持 eSIM；应用可以查询 EID 和 eUICC 信息，且不会出错。
- **其余信息也能伪装**——IMEI、MAC 地址、WebView User-Agent、Android ID、GSF ID、MediaDRM ID、应用安装来源、传感器和 CPU 信息等，每一项都有独立的开关。

以上全部只是显示层面的伪装：所选应用看到伪装后的数值，而你的真实设备、SIM 和 eSIM 保持原样。

## 功能特性

- **1177 款设备型号**，涵盖所有主流品牌（三星、Pixel、OnePlus、小米、Vivo、OPPO、华为、iPhone、ROG 等），每款都附带真实的指纹、设备代号、CPU 和 GPU。
- **220 个国家/地区**，附带运营商、拨号代码、时区和 GPS 坐标；**301 个时区**。选择一个国家/地区，时区、GPS、运营商和语言区域都会随之匹配。拥有多个时区的国家/地区也可以逐个选择。
- **逐功能开关**——可以单独开启或关闭型号/Build、标识符、运营商、时区、GPS、语言区域、电话号码、eSIM 等。
- **一键全部随机（Random all）**——点一下即可在你所选的国家/地区内随机生成设备身份和 SIM/移动网络字段，并使用该国家/地区正确的电话号码格式（你所选的国家/地区永远不会改变）。每个界面都有悬浮快捷按钮，让你随时一键操作。
- **在所有设备上都能工作**——兼容所有主流的已 Root 设备、旧版和新版 LSPosed，以及 Vector 框架。
- **更安全的隐私保护**——防止应用读取真实的硬件序列号、Android ID、IMEI、MAC 地址和 MediaDRM ID，并通过所有渠道返回一致的伪装数值。
- **作用域内的全部应用**——伪装会在 LSPosed 作用域中勾选的每一个应用中生效。
- **Diagnose（诊断）**——查看按渠道划分的运营商数值（名称、MCC/MNC、电话号码、ICCID、IMSI），以及真实测得的模块状态；隐私数值会打码显示。v1.0.43 已修复框架绑定（Framework binder），Diagnose 会显示 “Framework binder: bound ✓”，且伪装与实时设置刷新已修复，更改会在目标应用中生效。“How to apply（如何应用）”已移至 Premium 徽章旁的 ? 按钮中，标题栏布局已修复，随机按钮更大。
- **Premium（高级版）**——免费版包含 10 款型号和 10 个国家/地区；Premium 解锁全部功能，包括时区和 EID 部分。

## 截图

| 主界面 | 隐私与设备 ID | 时区与 GPS | SIM 1 |
|---|---|---|---|
| ![主界面](screenshots/01-main.jpg) | ![隐私与设备 ID](screenshots/02-privacy.jpg) | ![时区与 GPS](screenshots/04-timezone-gps.jpg) | ![SIM 1](screenshots/05-sim1.jpg) |

更多截图见 [screenshots](screenshots) 文件夹。

## 安装与使用（如何应用）

1. 从[最新版本页面](https://github.com/SnzLabs/device-mask/releases/latest)下载并安装 APK。
2. 在 LSPosed 中启用该模块，并勾选目标应用（作用域）。
3. 打开 Device Mask，选择型号和国家/地区，保存。
4. 强制停止目标应用后重新打开。仅首次安装后需要重启设备。

**无需向 Device Mask 本身授予 Root 权限**——只需在 LSPosed 中启用它并勾选目标应用。

> 注意：如果你从使用旧签名密钥的非常旧的版本升级，请先卸载一次，再安装本版本（1.0.45）。

## 从源码构建

```bash
./gradlew :app:assembleRelease
```

Premium / 激活后端（Cloudflare Worker）不在本仓库中，因此源码构建版本不包含 Premium 激活功能。

## 许可证

MIT——见 [LICENSE](LICENSE)。

## 免责声明

本项目仅供教育、测试和隐私用途。请负责任地使用，并遵守你所在国家/地区的法律以及你所使用服务的条款。
