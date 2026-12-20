[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md)

# Device Mask

**Device Mask** 是一款 LSPosed 模块，可按应用伪装设备身份（品牌、型号、制造商、Build 指纹、硬件标识符、运营商、语言区域、时区等），并在应用与模块之间保持强劲、稳定的连接——让目标应用看到你选择的设备档案，而你的真实设备保持原样不受影响。内置 **1068 款真实设备型号**，以及 **118 个国家/地区**和 **220 个国家/地区的运营商**预设。

- 包名：`io.github.snzlabs.devicemask`
- 当前版本：**1.0.43**（versionCode 84）
- Hook 版本：**0.4.9**（LSPosed 模块标记）
- 系统要求：已 Root 的 Android（KernelSU 或 Magisk）+ LSPosed，Android 10 及以上
- 下载：[最新版本（Releases）](https://github.com/SnzLabs/device-mask/releases/latest)
- 源码：https://github.com/SnzLabs/device-mask

## 你可以用它做什么

- **让任何应用看起来像运行在另一台手机上**——选择内置的 1068 款真实设备型号之一，或输入自定义品牌/型号。
- **保持每台“虚拟设备”完全一致**——型号、品牌、指纹、硬件和标识符全部互相匹配，不会被轻易识破。
- **切换国家/地区**——运营商、MCC/MNC、语言区域、时区、国家/地区代码、电话国家代码和地理位置（118 个国家/地区和 220 个运营商预设）。
- **每台设备独立的身份**——每款型号都有专属的 Android ID、GSF ID、MediaDRM ID 和 eID/eUICC（Premium 功能）。
- **逐项控制**——可以只伪装型号、只伪装标识符、只伪装运营商等，任你组合。
- **一键随机**——点一下即可生成全新的随机设备、国家/地区和身份。

所有伪装都只在你选择的那些应用内部生效；你的真实设备不会被修改，其他应用也不会看到任何变化。

## 功能特性

- **1068 款真实设备型号**——按品牌（三星、Google、小米、OnePlus、OPPO、vivo、realme、荣耀、华为、摩托罗拉、索尼、Nothing 等）整理，附带完整档案（品牌、制造商、主板、硬件、Build 指纹、SDK、分辨率、DPI）。
- **220 个国家/地区和 301 家运营商预设**——按国家/地区整理，附带正确的 MCC/MNC、ISO 代码、拨号代码、语言区域、时区和地理位置。
- **应用范围内全部生效**——模块会在你在 LSPosed 作用域中勾选的每一个应用中运行，无需在应用内再维护第二份名单。
- **逐功能开关**——可单独开启或关闭型号/Build、标识符、运营商、语言区域、时区、地理位置、电话号码等。
- **一键全部随机**——点按悬浮按钮，即可一次性生成新的随机设备、国家/地区和身份。
- **兼容旧版 LSPosed 框架**——在旧版框架上同样可以工作。
- **更安全的隐私保护**——防止目标应用读取你的真实硬件序列号、Android ID、IMEI、MAC 地址、MediaDRM ID、eID 和设备相关文件。
- **Diagnose（诊断）**——查看真实测得的模块状态、作用域和隐私数值（已打码），让你确认伪装确实生效；v1.0.43 中框架绑定（Framework binder）已修复，Diagnose 会显示 “Framework binder: bound ✓”。
- **Premium（高级版）**——免费版每天可随机 10 次；Premium 可无限随机、解锁 eID/eUICC，并可去除广告。

## 截图

| 主界面 | 隐私 / eID | 诊断 |
|---|---|---|
| ![主界面](screenshots/01-main.png) | ![隐私](screenshots/02-privacy.png) | ![诊断](screenshots/03-diagnose.png) |

更多截图见 [screenshots](screenshots) 文件夹。

## 安装与使用（如何应用）

1. 从[最新版本页面](https://github.com/SnzLabs/device-mask/releases/latest)下载并安装 APK（[全部版本](https://github.com/SnzLabs/device-mask/releases)）。
2. 在 LSPosed 中启用 **Device Mask**，并勾选你想伪装的应用（作用域）。
3. 重启设备，或强制停止目标应用。
4. 打开 Device Mask，选择型号和国家/地区（或点按随机按钮），保存后重新启动目标应用；更改会实时在目标应用中生效（v1.0.43 已修复实时设置刷新）。

**无需向 Device Mask 本身授予 Root 权限**——只有 LSPosed 需要 Root（通过 KernelSU 或 Magisk）。

## 注意事项

- Premium / 激活后端（Cloudflare Worker）不在本仓库中，因此源码构建版本不包含 Premium 激活功能。
- 如果你从使用旧签名密钥的非常旧的版本升级，请先卸载一次，再安装本版本（1.0.43）。
- 伪装仅对所选应用可见；它不会修改你的系统，也不会修改真实硬件标识符。

## 许可证

MIT——见 [LICENSE](LICENSE)。
