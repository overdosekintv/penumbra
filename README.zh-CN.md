<div align="center">
  <img src="Cyanide/Assets.xcassets/AppIcon.appiconset/icon-ios-1024x1024.png" width="128" alt="Penumbra App 图标">
  <h1>Penumbra</h1>
  <p><a href="README.md">English</a> | 简体中文</p>
</div>

Penumbra 是一个面向 **iOS 27.0 – 27.2.1** 的**半越狱**工具，由 [Cyandie](https://github.com/kolbicz/Cyanide) 改造而来：把
[Terminus](https://github.com/Revealer-team/Terminus)（基于 ANE 的内核读写）和
Cyanide 的用户空间 tweak 注入结合起来。

布局和功能入口沿用 Cyandie：还是原来那五个 tab（Home、Packages、Sources、Log、Settings），工具集也一致。Penumbra 改的是名字、App 图标（浅色 / 深色）和用户可见文案。

- **手动激活**：在 Home tab 点 **Run Exploit**——匹配精确的机型/build profile → 解 KASLR → 拉起 ANE 内核原语 → 校验内核读写。
- **激活之后**：内核读写、用户空间注入（SpringBoard / App tweak）以及内置工具集可用。
- **半越狱**：不绕 SPTM/PPL、无 bootstrap、不持久化；重启即失效，需要重新点一次。

## 命名

App 里所有用户可见文案都是 Penumbra。内部标识保留原名，避免已有数据和链接失效：`cyanide://` 与 `penumbra://` URL scheme、`Cyanide*` 开头的 UserDefaults key，以及类和文件名（`Cyanide.app`、`CyanideControls.appex`、`Cyanide.xcodeproj`）。显示名是 Penumbra。

## 支持的机型

支持范围绑定到精确的机型和系统 build。本版本内置 **18 条 profile**，均带内核读写能力；其中 17 条经真机验证，iPhone 15 Pro Max 的 27.2.1 条目由与之逐字节相同的 iPhone16,1 kernelcache 推导而来，尚未在该机型上真机验证：

| 机型 | build | 系统 |
| --- | --- | --- |
| iPhone 11（`iPhone12,1`） | `24B156` / `24B119` | 27.2.1 / 27.2 |
| iPhone 11 Pro（`iPhone12,3`） | `24B156` | 27.2.1 |
| iPhone SE 2（`iPhone12,8`） | `24A446` / `24B156` | 27.0.1 / 27.2.1 |
| iPad mini A17 Pro（`iPad16,1`） | `24B156` | 27.2.1 |
| iPhone 14 Pro Max（`iPhone15,3`） | `24B156` / `24B5089g` | 27.2.1 / 27.2 beta 2 |
| iPhone 15 Pro（`iPhone16,1`） | `24B156` | 27.2.1 |
| iPhone 15 Pro Max（`iPhone16,2`） | `24A446` / `24B156` | 27.0.1 / 27.2.1（推导而来，尚未真机验证） |
| iPhone 16e（`iPhone17,5`） | `24A446` | 27.0.1 |
| iPhone 17 Pro（`iPhone18,1`） | `24A446` | 27.0.1 |
| iPhone 17 Pro Max（`iPhone18,2`） | `24B156` | 27.2.1 |
| iPhone 17（`iPhone18,3`） | `24B156` | 27.2.1 (derived) |
| iPhone 18 Pro（`iPhone19,2`） | `24A446` | 27.0.1 |
| iPhone Duo（`iPhone19,4`） | `24A94425` / `24A94232` / `24B91034` | 27.1 / 27.1 / 27.2.1 |

未知的机型/build 组合会在 ANE 初始化前直接失败（fail closed）。
iOS 27.3 及以上不支持（ANE 解析器漏洞已在那里修复）。

## 构建

GitHub Actions 工作流 **Build Penumbra IPA** 跑在 `xcode-27` runner（Xcode 27.1）上，产出未签名 IPA 并作为 `Penumbra-IPA` artifact 上传。本地构建：

```sh
SDK=iphoneos ARCHS=arm64e ./build.sh
```

产物：`build/Penumbra-<version>.ipa`（arm64e，未签名，需自行签名），`build/Penumbra.ipa` 是指向最新产物的软链。版本固定为 `0.0.1`（`Cyanide.xcodeproj` 里的 `MARKETING_VERSION`）。

Bundle ID：`com.sociart.penumbra`（扩展：`com.sociart.penumbra.controls`）。

## 目录

- `Cyanide/` — App 与工具集
  - `Cyanide/Base.lproj/Main.storyboard` — 五 tab 根视图（`MainTabBarController`）
  - `Cyanide/installer/` — Home tab、包与源管理
  - `Cyanide/Assets.xcassets/AppIcon.appiconset` — App 图标（浅色 / 深色）
- `CyanideControls/` — 控制中心控件与快捷指令 intent
- `Cyanide/terminus/` — 内嵌的 Terminus：源码、模板、device profiles
- `Cyanide/kexploit/` — 内核利用胶水层与 Terminus 桥接

## 致谢与许可

Penumbra 基于 **[Cyandie](https://github.com/kolbicz/Cyanide)**（内嵌 Terminus 与 Cyanide 的 iOS 27 半越狱项目）改造而来，其上游为：

- [Terminus](https://github.com/Revealer-team/Terminus) — GPL-3.0（含 Dopamine 例外）
- Cyanide — AGPL-3.0

Penumbra 沿用相同的许可。
