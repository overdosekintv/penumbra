<div align="center">
  <img src="Cyanide/Assets.xcassets/AppIcon.appiconset/icon-ios-1024x1024.png" width="128" alt="Penumbra app icon">
  <h1>Penumbra</h1>
  <p>English | <a href="README.zh-CN.md">简体中文</a></p>
</div>

Penumbra is a **semi-jailbreak** for iOS 27.0 – 27.2.1, derived from
[Cyandie](https://github.com/kolbicz/Cyanide). It combines
[Terminus](https://github.com/Revealer-team/Terminus) (ANE-based kernel
read/write) with Cyanide's userland tweak injection.

The layout and entry points are Cyandie's: the same five tabs (Home, Packages,
Sources, Log, Settings) and the same tool set. Penumbra changes the name, the
app icon (light and dark), and the user-visible wording. The interface ships
in English, 简体中文 and Русский: Settings → Language, or follow the system.

- **Manual activation**: open the Home tab and tap **Run Exploit**. It matches
  the exact device/build profile, resolves KASLR, brings up the ANE kernel
  primitive and verifies kernel R/W.
- **After activation**: kernel read/write, userland injection (SpringBoard /
  app tweaks) and the bundled tool set become available.
- **Semi-jailbreak**: no SPTM/PPL bypass, no bootstrap, no persistence. A
  reboot ends the session; tap again to re-activate.

## Naming

Everything visible in the app says Penumbra. Internal identifiers keep their
original names so existing data and links keep working: the `cyanide://` and
`penumbra://` URL schemes, the `Cyanide*` UserDefaults keys, and the class and
file names (`Cyanide.app`, `CyanideControls.appex`, `Cyanide.xcodeproj`). The
display name is Penumbra.

## Supported devices

Support is tied to an exact device and OS build. This build ships **18
profiles**, all with kernel read/write capability, and all eighteen are
validated on-device for it:

| Device | Build | iOS |
| --- | --- | --- |
| iPhone 11 (`iPhone12,1`) | `24B156` / `24B119` | 27.2.1 / 27.2 |
| iPhone 11 Pro (`iPhone12,3`) | `24B156` | 27.2.1 |
| iPhone SE 2 (`iPhone12,8`) | `24A446` / `24B156` | 27.0.1 / 27.2.1 |
| iPad mini A17 Pro (`iPad16,1`) | `24B156` | 27.2.1 |
| iPhone 14 Pro Max (`iPhone15,3`) | `24B156` / `24B5089g` | 27.2.1 / 27.2 beta 2 |
| iPhone 15 Pro (`iPhone16,1`) | `24B156` | 27.2.1 |
| iPhone 15 Pro Max (`iPhone16,2`) | `24A446` / `24B156` | 27.0.1 / 27.2.1 |
| iPhone 16e (`iPhone17,5`) | `24A446` | 27.0.1 |
| iPhone 17 Pro (`iPhone18,1`) | `24A446` | 27.0.1 |
| iPhone 17 Pro Max (`iPhone18,2`) | `24B156` | 27.2.1 |
| iPhone 17 (`iPhone18,3`) | `24B156` | 27.2.1 (derived) |
| iPhone 18 Pro (`iPhone19,2`) | `24A446` | 27.0.1 |
| iPhone Duo (`iPhone19,4`) | `24A94425` / `24A94232` / `24B91034` | 27.1 / 27.1 / 27.2.1 |

Unknown device/build pairs fail closed before the ANE initialisation.
iOS 27.3 and later are not supported (the ANE parser bug is fixed there).

On 27.2.1 the upstream Terminus profiles carry no process-lookup addresses, so
the app cannot find its own `proc` and the sandbox escape that Daemon Manager,
File Browser and the other `/private/var` tools depend on does not run
(`proc_self unresolved` in the log). The iPhone16,2 / `24B156` profile here
adds `allproc`, `pid_hash_descriptor` and `kernproc` from the signed offsets
DB (`remotecall.evidence.proc_lookup` in the profile). On an iPhone 15 Pro Max
the `pid_hash` lookup resolves and the chain reaches the extension set.

That device also showed the sealed ANE read route to be slow on `24B156`: the
read carrier is refused while zero-carrier programs are still unloading, so a
qword costs three refusals (about 6.4 s) and a `kwrite64`, which is a 32-byte
read-modify-write, takes minutes. The sandbox escape now keeps the
acknowledged bulk session open through its stores, and the bridge moves kernel
reads and writes to that session for the rest of the process once two sealed
reads have taken that long. Builds with fast sealed reads keep the sealed
route.

## Build

GitHub Actions workflow **Build Penumbra IPA** runs on the `xcode-27` runner
(Xcode 27.1) and uploads an unsigned IPA as the `Penumbra-IPA` artifact. Local
build:

```sh
SDK=iphoneos ARCHS=arm64e ./build.sh
```

Output: `build/Penumbra-<version>.ipa` (arm64e, unsigned — sign it yourself),
with `build/Penumbra.ipa` symlinked to the latest build. The version is fixed
at `0.0.1` (`MARKETING_VERSION` in `Cyanide.xcodeproj`).

Bundle identifier: `com.sociart.penumbra` (extension:
`com.sociart.penumbra.controls`).

## Layout

- `Cyanide/` — the app and tool set
  - `Cyanide/Base.lproj/Main.storyboard` — the five-tab root (`MainTabBarController`)
  - `Cyanide/installer/` — Home tab, package and source management
  - `Cyanide/Assets.xcassets/AppIcon.appiconset` — app icon, light and dark
- `CyanideControls/` — Control Center controls and Shortcuts intents
- `Cyanide/terminus/` — embedded Terminus: sources, templates, device profiles
- `Cyanide/kexploit/` — kernel exploit glue and the Terminus bridge

## Credits and licence

Penumbra is built on **[Cyandie](https://github.com/kolbicz/Cyanide)**
(the iOS 27 semi-jailbreak project that embeds Terminus and Cyanide), which in
turn builds on:

- [Terminus](https://github.com/Revealer-team/Terminus) — GPL-3.0 (with the
  Dopamine exception)
- Cyanide — AGPL-3.0

Penumbra follows the same licences.
