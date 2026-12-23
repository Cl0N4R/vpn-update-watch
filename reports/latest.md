# گزارش پایش نسخه‌ها

آخرین بررسی (UTC): 2026-12-23T16:49:08.224363+00:00

> فقط داده‌های رسمی GitHub گزارش می‌شود؛ این ابزار درباره نصب یا ارتقا توصیه نمی‌کند.

## BPB VPN — `bia-pain-bache/BPB-VPN`
### BPB 1.4.1 (Stable)
- Tag: `v1.4.1`
- تاریخ انتشار: 2026-12-23T13:52:16Z
- صفحه رسمی: https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.4.1
- APKهای ARM64:
  - [bpb-1.4.1-android-arm64-v8a.apk](https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-android-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# 🎉 Windows release + SNI Spoofing

The BPB core has been refactored several times to provide a fully consistent experience across all platforms, and this release is the result. Only `x64` and `arm64` architectures are supported.  
Note that the Windows app waits for the TUN interface to come up before connecting, to prevent leaks. This takes a few seconds and is not a performance issue.  
The Windows app has three modes: `VPN mode`, `Proxy mode`, and `Set system proxy`. VPN mode requires administrator privileges: either run the app as administrator, or let it restart itself in admin mode when needed.  
Added SNI Spoof for VLESS on Windows x64, with 5 spoof methods and optional fragmentation. It requires administrator rights and currently works only in `Proxy` and `Set system proxy` modes. First two methods are recommended for Iran.

> [!IMPORTANT]
> You should close any Xray or v2ray clients (also from system tray) before connecting, to avoid port conflicts.

## 💡 Bug fixes and improvements

- Made Chain Proxy MUX optional: Xray-core has removed global MUX and now only VLESS and VMess support it on TCP, WS and HTTPUpgrade transport. #20
- Updated domain fronting config and Psiphon combination, fixed leaks and routing.
- Fixed domain fronting ping bug.
- Updated worker script to reduce races, errors etc. This worker update is optional but recommended.
- Some other bug fixes and improvements.
- Added MarkDown renderer for better release notes readability.
- Updated UI components, country flags.
- Refactored BPB core, added API and delegated running other cores and logs as a controller.
- Released Windows builds + 5 methods for SNI spoofing.
- Updated scanner behaviour while pausing, stopping etc.
- Updated logs page and removed caps.
- Fixed DNS tester bug.
- Improved Anti sanction rules performance.
- Separated WARP and MASQUE scanner CIDRs.
- Added optional battery optimization to Android app.
- Added 3rd-party licenses for WinTun, WinDivert, sing-box etc.
- Updated Psiphon tunnel core to v2.0.44.
- Updated Tor expert bundle to v4.9.18.
- Updated Xray core to v26.12.22.

**Full Changelog**: https://github.com/bia-pain-bache/BPB-VPN/compare/v1.3.2...v1.4.1

<table>
  <thead>
    <tr><th>OS</th><th>Download</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Android</td>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-android-universal.apk"><img alt="APK Universal" src="https://img.shields.io/badge/APK-Universal-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-android-arm64-v8a.apk"><img alt="APK ARM64" src="https://img.shields.io/badge/APK-arm64--v8a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-android-armeabi-v7a.apk"><img alt="APK ARMv7" src="https://img.shields.io/badge/APK-armeabi--v7a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-android-x86_64.apk"><img alt="APK x86_64" src="https://img.shields.io/badge/APK-x86__64-green?logo=android"></a></td>
    </tr>
    <tr>
      <td rowspan="2">Windows</td>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-windows-x64.zip"><img alt="x64" src="https://img.shields.io/badge/Portable%20ZIP-x64-blue?logo=windows"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.1/bpb-1.4.1-windows-arm64.zip"><img alt="arm64" src="https://img.shields.io/badge/Portable%20ZIP-arm64-blue?logo=windows"></a></td>
    </tr>
  </tbody>
</table>

![GitHub Downloads (all assets, specific tag)](https://img.shields.io/github/downloads/bia-pain-bache/BPB-VPN/v1.4.1/total)


### BPB 1.4.0 (Pre-release)
- Tag: `v1.4.0`
- تاریخ انتشار: 2026-12-20T18:36:49Z
- صفحه رسمی: https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.4.0
- APKهای ARM64:
  - [bpb-1.4.0-arm64-v8a.apk](https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# 🎉 Windows release

The BPB core has been refactored several times to provide a fully consistent experience across all platforms, and this release is the result. Only `x64` and `arm64` architectures are supported.  
Note that the Windows app waits for the TUN interface to come up before connecting, to prevent leaks. This takes a few seconds and is not a performance issue.  
The Windows app has three modes: `VPN mode`, `Proxy mode`, and `Set system proxy`. VPN mode requires administrator privileges: either run the app as administrator, or let it restart itself in admin mode when needed.

## 💡 Bug fixes and improvements

- Made Chain Proxy MUX optional: Xray-core has removed global MUX and now only VLESS and VMess support it on TCP, WS and HTTPUpgrade transport. #20
- Updated domain fronting config and Psiphon combination, fixed leaks and routing.
- Fixed domain fronting ping bug.
- Updated worker script to reduce races, errors etc. This worker update is optional but recommended.
- Some other bug fixes and improvements.
- Added MarkDown renderer for better release notes readability.
- Updated UI components, country flags.
- Refactored BPB core, added API and delegated running other cores and logs as a controller.
- Updated scanner behaviour while pausing, stopping etc.
- Updated logs page and removed caps.
- Fixed DNS tester bug.
- Improved Anti sanction rules performance.
- Separated WARP and MASQUE scanner CIDRs.
- Updated Psiphon tunnel core to v2.0.44.
- Updated Tor expert bundle to v4.9.18.

**Full Changelog**: https://github.com/bia-pain-bache/BPB-VPN/compare/v1.3.2...v1.4.0

<table>
  <thead>
    <tr><th>OS</th><th>Download</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Android</td>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-universal.apk"><img alt="APK Universal" src="https://img.shields.io/badge/APK-Universal-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-arm64-v8a.apk"><img alt="APK ARM64" src="https://img.shields.io/badge/APK-arm64--v8a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-armeabi-v7a.apk"><img alt="APK ARMv7" src="https://img.shields.io/badge/APK-armeabi--v7a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-x86_64.apk"><img alt="APK x86_64" src="https://img.shields.io/badge/APK-x86__64-green?logo=android"></a></td>
    </tr>
    <tr>
      <td rowspan="4">Windows</td>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-windows-x64.zip"><img alt="x64" src="https://img.shields.io/badge/Portable%20ZIP-x64-blue?logo=windows"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.4.0/bpb-1.4.0-windows-arm64.zip"><img alt="x64" src="https://img.shields.io/badge/Portable%20ZIP-arm64-blue?logo=windows"></a></td>
    </tr>
  </tbody>
</table>

![GitHub Downloads (all assets, specific tag)](https://img.shields.io/github/downloads/bia-pain-bache/BPB-VPN/v1.4.0/total)


### BPB 1.3.4 (Pre-release)
- Tag: `v1.3.4`
- تاریخ انتشار: 2026-12-02T21:09:52Z
- صفحه رسمی: https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.4
- APKهای ARM64:
  - [bpb-1.3.4-arm64-v8a.apk](https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.4/bpb-1.3.4-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# 💡 Bug fixes and improvements

- Made Chain Proxy MUX optional: Xray-core has removed global MUX and now only VLESS and VMess support it on TCP, WS and HTTPUpgrade transport. #20
- Updated domain fronting config and Psiphon combination, fixed leaks and routing.
- Fixed domain fronting ping bug.
- Updated worker script to reduce races, errors etc. This worker update is optional but recommended.
- Some other bug fixes and improvements.
- Added MarkDown renderer for better release notes readability.

**Full Changelog**: https://github.com/bia-pain-bache/BPB-VPN/compare/v1.3.2...v1.3.4

<table>
  <thead>
    <tr><th>OS</th><th>Download</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Android</td>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.4/bpb-1.3.4-universal.apk"><img alt="APK Universal" src="https://img.shields.io/badge/APK-Universal-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.4/bpb-1.3.4-arm64-v8a.apk"><img alt="APK ARM64" src="https://img.shields.io/badge/APK-arm64--v8a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.4/bpb-1.3.4-armeabi-v7a.apk"><img alt="APK ARMv7" src="https://img.shields.io/badge/APK-armeabi--v7a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.4/bpb-1.3.4-x86_64.apk"><img alt="APK x86_64" src="https://img.shields.io/badge/APK-x86__64-green?logo=android"></a></td>
    </tr>
  </tbody>
</table>

![GitHub Downloads (all assets, specific tag)](https://img.shields.io/github/downloads/bia-pain-bache/BPB-VPN/v1.3.4/total)


### BPB 1.3.3 (Pre-release)
- Tag: `v1.3.3`
- تاریخ انتشار: 2026-12-02T19:09:19Z
- صفحه رسمی: https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.3
- APKهای ARM64:
  - [bpb-1.3.3-arm64-v8a.apk](https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.3/bpb-1.3.3-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# 💡 Bug fixes and improvements

- Made Chain Proxy MUX optional: Xray-core has removed global MUX and now only VLESS and VMess support it on TCP, WS and HTTPUpgrade transport. #20
- Updated domain fronting configs and Psiphon combination.
- Updated worker script to reduce races, errors etc. This worker update is optional but recommended.
- Some other bug fixes and improvements.
- Added MarkDown renderer for better release notes readability.

**Full Changelog**: https://github.com/bia-pain-bache/BPB-VPN/compare/v1.3.2...v1.3.3

<table>
  <thead>
    <tr><th>OS</th><th>Download</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Android</td>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.3/bpb-1.3.3-universal.apk"><img alt="APK Universal" src="https://img.shields.io/badge/APK-Universal-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.3/bpb-1.3.3-arm64-v8a.apk"><img alt="APK ARM64" src="https://img.shields.io/badge/APK-arm64--v8a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.3/bpb-1.3.3-armeabi-v7a.apk"><img alt="APK ARMv7" src="https://img.shields.io/badge/APK-armeabi--v7a-green?logo=android"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.3/bpb-1.3.3-x86_64.apk"><img alt="APK x86_64" src="https://img.shields.io/badge/APK-x86__64-green?logo=android"></a></td>
    </tr>
  </tbody>
</table>

![GitHub Downloads (all assets, specific tag)](https://img.shields.io/github/downloads/bia-pain-bache/BPB-VPN/v1.3.3/total)


### BPB 1.3.2 (Stable)
- Tag: `v1.3.2`
- تاریخ انتشار: 2026-11-27T13:56:07Z
- صفحه رسمی: https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.2
- APKهای ARM64:
  - [bpb-1.3.2-arm64-v8a.apk](https://github.com/bia-pain-bache/BPB-VPN/releases/download/v1.3.2/bpb-1.3.2-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# 💡 Bug fixes and improvements

- Revised SSH connection failures.
- Improved SSH error handling.
- Improved SSH security by host key pinning and verification.
- Handling SSH host key changes.
- Added SSH key validatoin.
- Updated Tor to 4.9.17
- Updated Psiphon tunnel core to v2.0.43
- Updated UI.
- Refined My IP, Added ISP to connection metrics.
- Enabled My IP while not connected (local ISP).
- Changed LAN IP to **Share proxy** on homepage.
- Scanner now fetches assets from core instead of bundling IP CIDRs.
- The app not reports any failures and prevent user to connect VLESS if the worker scripts' update fails.
- Fixed **Domain Fronting + Psiphon** bug; much faster connection now.

**Full Changelog**: https://github.com/bia-pain-bache/BPB-VPN/compare/v1.3.0...v1.3.2

![GitHub Downloads (all assets, specific tag)](https://img.shields.io/github/downloads/bia-pain-bache/BPB-VPN/v1.3.2/total)


## PattNG — `patterniha/PattNG`
### PattNG v2.4.7-P85 (Stable)
- Tag: `2.4.7-P85`
- تاریخ انتشار: 2026-12-23T01:09:16Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.7-P85
- APKهای ARM64:
  - [PattNG_2.4.7-P85_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.7-P85/PattNG_2.4.7-P85_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.7-P85_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.7-P85/PattNG_fdroid_2.4.7-P85_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
.

### PattNG v2.4.7-P84 (Stable)
- Tag: `2.4.7-P84`
- تاریخ انتشار: 2026-12-21T11:50:11Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.7-P84
- APKهای ARM64:
  - [PattNG_2.4.7-P84_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.7-P84/PattNG_2.4.7-P84_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.7-P84_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.7-P84/PattNG_fdroid_2.4.7-P84_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
.

### PattNG v2.4.6-P83 (Stable)
- Tag: `2.4.6-P83`
- تاریخ انتشار: 2026-12-14T19:34:34Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.6-P83
- APKهای ARM64:
  - [PattNG_2.4.6-P83_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.6-P83/PattNG_2.4.6-P83_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.6-P83_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.6-P83/PattNG_fdroid_2.4.6-P83_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
.

### PattNG v2.4.6-P82 (Stable)
- Tag: `2.4.6-P82`
- تاریخ انتشار: 2026-12-14T10:52:13Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.6-P82
- APKهای ARM64:
  - [PattNG_2.4.6-P82_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.6-P82/PattNG_2.4.6-P82_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.6-P82_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.6-P82/PattNG_fdroid_2.4.6-P82_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
Add SNI-Spoofing (zero copy) by @parsa222

Use Aether core v2.5.0 by @CluvexStudio


### PattNG v2.4.5-P81 (Stable)
- Tag: `2.4.5-P81`
- تاریخ انتشار: 2026-12-09T10:10:13Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.5-P81
- APKهای ARM64:
  - [PattNG_2.4.5-P81_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.5-P81/PattNG_2.4.5-P81_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.5-P81_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.5-P81/PattNG_fdroid_2.4.5-P81_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
.

## Karing — `KaringX/karing`
### v1.2.29.3210 (Stable)
- Tag: `v1.2.29.3210`
- تاریخ انتشار: 2026-12-23T04:20:40Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3210
- APKهای ARM64:
  - [karing_1.2.29.3210_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3210/karing_1.2.29.3210_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. Update the core.
2. Update core dependencies #2266 #2272.
3. macOS/Linux: When connecting, force the `system` property to `false` for WireGuard, Masque, OpenConnect, and OpenVPN client protocols #2254.
4. Fix logic errors in `urltest` that could prevent nodes from switching #2126.
5. macOS: Minimum system version requirement is now 13.0.

Note: After updating, please initiate a connection manually from within the app. For Karing on tvOS, please perform a re-sync after upgrading (due to stricter field validation in the updated core, configurations generated by older versions may fail to connect).

iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

### v1.2.29.3209 (Pre-release)
- Tag: `v1.2.29.3209`
- تاریخ انتشار: 2026-12-22T11:34:28Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3209
- APKهای ARM64:
  - [karing_1.2.29.3209_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3209/karing_1.2.29.3209_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. Windows: Fixed an issue where the application window would fail to open after a restart when the "Hide window on startup" option was enabled #2263
2. macOS: Fixed an issue where connection failures occurred due to incorrect formatting of split-routing paths #2270
3. Fixed an issue where search result groups would not expand after performing a search in "My Profile" #2269

iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

### v1.2.29.3208 (Pre-release)
- Tag: `v1.2.29.3208`
- تاریخ انتشار: 2026-12-22T02:04:50Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3208
- APKهای ARM64:
  - [karing_1.2.29.3208_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3208/karing_1.2.29.3208_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. Fixed an issue where 'Routing Rules' (process-related) failed to save correctly #2267
2. iOS/Android: Added support for 'Auto Connect after Launch' (Note: This setting was enabled by default for existing installations; it is now disabled by default in the new version. Please toggle it off manually if you do not wish to use this feature.) #2264

iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

### v1.2.29.3207 (Pre-release)
- Tag: `v1.2.29.3207`
- تاریخ انتشار: 2026-12-21T05:51:36Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3207
- APKهای ARM64:
  - [karing_1.2.29.3207_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3207/karing_1.2.29.3207_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. Improve DNS routing rules #2257
2. Migrate all routing rules to the 'logic' type
3. Remove existing rules before importing new routing rules #2260
4. Add support for new parameters in `install-config` #2258 (karing://install-config?url=https%3A%2F%2Fexample.com%2Fsub&name=Example&xhwid=true&download-mode=preferDirect&update-interval=12&reload-after-profile-update=true&test-latency-after-profile-update=true&support-x25519mlkem768=true)

iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

### v1.2.29.3205 (Pre-release)
- Tag: `v1.2.29.3205`
- تاریخ انتشار: 2026-12-18T06:01:56Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3205
- APKهای ARM64:
  - [karing_1.2.29.3205_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3205/karing_1.2.29.3205_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. PC: Added logs for tray initialization failures to facilitate troubleshooting. #2239
2. Windows: Fixed an issue where WebDAV synchronization would fail with a 502 error when connecting to a Tailscale IP while the engine was running (#2023).
3. Linux: Resolved an issue involving excessive lag/wait times on the sudo password prompt screen (#1662).

iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

## MLM VPN — `mlmvpn/mlmvpn_android`
### v1.2.49 — گروه‌های لحظه‌ای مثل تلگرام، خبر پاسخ و سنجاق، و اینترنت و باتری کمتر در گره (Stable)
- Tag: `v1.2.49`
- تاریخ انتشار: 2026-11-11T22:51:33Z
- صفحه رسمی: https://github.com/mlmvpn/mlmvpn_android/releases/tag/v1.2.49
- APKهای ARM64:
  - [mlmvpn-1.2.49-arm64-v8a-release.apk](https://github.com/mlmvpn/mlmvpn_android/releases/download/v1.2.49/mlmvpn-1.2.49-arm64-v8a-release.apk)

**یادداشت توسعه‌دهنده:**
## گروه‌های لحظه‌ای مثل تلگرام، خبر پاسخ و سنجاق، و اینترنت و باتری کمتر در گره

### افزوده‌شده
- **گره: گروه‌ها و کانال‌ها لحظه‌ای، مثل تلگرام.** پست، واکنش، حذف، ویرایش و رأی در گروه‌ها و کانال‌ها، و تغییر دسترسی‌ها مثل باز کردن «ارسال پیام»، حالا همان لحظه از راه دو سرور ایران گره به اعضا می‌رسد، بی آنکه برای هر عضو جدا فرستاده شود. سرور ایران همیشه اول است؛ صندوق گوگل و راه‌های دیگر فقط وقتی به کار می‌آیند که سرور ایران در دسترس نباشد. عضوی که مدتی دور بود، پست‌های جامانده را از سرور ایران می‌خواند. عضوهایی که هنوز نسخهٔ قدیمی دارند مثل قبل پیام می‌گیرند، کندتر.
- **گره: خبر پاسخ و نام شما در گروه، مثل تلگرام.** وقتی کسی در گروه یا گروه رسمی روی پیام شما پاسخ می‌دهد یا نام شما را با @ می‌نویسد، اعلان می‌آید، حتی اگر گروه بی‌صدا باشد، و تا آن را نبینید کنار گروه در فهرست گفت‌وگوها @ دیده می‌شود. پیش‌تر هیچ چیز نمی‌گفت که کسی جواب شما را داده است.
- **گره: سنجاق با خبرش.** وقتی پیامی در گروه، کانال، گفت‌وگوی تکی یا کانال و گروه رسمی سنجاق می‌شود، سطر «… سنجاق کرد» در گفت‌وگو می‌آید و اعلانش هم می‌رسد، مثل تلگرام؛ در گروه بی‌صدا هم، مگر «پیام‌های سنجاق‌شده» را در تنظیمات اعلان خاموش کنید. در کانال، سنجاق به نام خود کانال است. پیش‌تر سنجاق بی‌صدا بالای گفت‌وگو می‌نشست و کسی باخبر نمی‌شد.
- **گره: اینترنت و باتری کمتر.** وقتی سرور ایران گره در دسترس است، گره بیرون از برنامه هر ۵ دقیقه یک بار به صندوق گوگل سر می‌زند (پیش‌تر هر ۳۰ تا ۹۰ ثانیه)، پیامی را که صندوق گیرنده گم کرده بود دیگر پشت سر هم و تا یک هفته دوباره نمی‌فرستد، اتصال مستقیم گوشی‌به‌گوشی را آرام‌تر جست‌وجو می‌کند، و کانال و گروه رسمی را هر ۳ ساعت یک بار همگام می‌کند نه هر ۱۰ دقیقه. چیزی دیرتر نمی‌رسد، چون پیام‌ها از راه سرور ایران همان لحظه می‌رسند.
- **کانفیگ‌های ایران: سرورلس نسخهٔ ۵۹.** کانفیگ‌های ایران حالا نسخهٔ ۵۹ سرورلس ‎@patterniha را هم دارند: «oob»، «fragA» و «fragB»، هر کدام با DNS گوگل، کلادفلر یا AdGuard هم، روی هستهٔ Xray خود سازنده نسخهٔ 26.11.12 برای گوشی‌های ۶۴ و ۳۲ بیتی. کانفیگ‌های قبلی سر جایشان هستند.

### رفع‌شده
- **گره: «اجازهٔ ارسال پیام» در گروه ذخیره نمی‌شد.** مالک گروه در دسترسی‌ها «ارسال پیام» را برای اعضا باز می‌کرد و ذخیره می‌زد، ولی گروه بسته می‌ماند و اعضا «نوشتن پیام در این گروه مجاز نیست» می‌دیدند. حالا همان بار اول ذخیره می‌شود و اعضا همان لحظه می‌توانند بفرستند. همین ایراد گاهی پیوستن تازه‌واردها را هم بی‌صدا رد می‌کرد؛ آن هم درست شد.
- **گره: پیام‌ها روی بعضی گوشی‌ها بار نمی‌شد.** روی گوشی‌ای که منتظر پیوستن به چند گروه بود، گره پیوسته سرگرم همان کار می‌ماند و پیام‌ها و گفت‌وگوها دیر یا اصلاً باز نمی‌شدند. حالا این کار سبک شده و گفت‌وگوها زود باز می‌شوند.
- **گره: جست‌وجوی @نام گروه.** جست‌وجوی نام گروهی که در آن عضوید، مثل ‎@mlmwindows، گاهی صفحهٔ «افزودن کانال تلگرام» را باز می‌کرد، و گروه‌هایی که عضوشان بودید با @نامشان پیدا نمی‌شدند. حالا خود گروه پیدا و باز می‌شود.
- **فنیکس: خطا برطرف شد.** خطایی که فنیکس را از وصل شدن بازمی‌داشت برطرف شد.
- **پایداری: ده‌ها کرش و یخ‌زدگی گزارش‌شده درست شد.** از گزارش‌های خودکار کرش نسخه‌های ۱.۲.۴۷ و ۱.۲.۴۸: باز شدن گره پس از خطای هسته، جست‌وجو و نمایش عکس در گره، صفحهٔ پروفایل، ایمیل کلادفلری که نویسهٔ نامرئی داشت، سرویس‌های اسکن روی اندروید ۱۳ و پایین‌تر، مامی روی اندروید ۷، لنترن، نشان شمار پیام روی گوشی‌های سونی و نقشه در گفت‌وگو دیگر برنامه را نمی‌بندند. کارهای سنگین شروع برنامه، کاشی‌های خانه، ویجت‌ها، قطع OpenVPN، «باز شد» در MAE و آزمون گروهی کانفیگ‌ها از رشتهٔ اصلی بیرون رفت تا صفحه روی گوشی‌های ضعیف یخ نزند، و سقف حافظهٔ برنامه مثل خود تلگرام بالاتر رفت.

### کدام فایل را دانلود کنم؟
- **arm64-v8a:** بیشتر گوشی‌ها (۶۴ بیتی). اگر نمی‌دانید، همین را بگیرید.
- **armeabi-v7a:** گوشی‌های قدیمی‌تر ۳۲ بیتی.
- **universal:** روی همهٔ گوشی‌ها نصب می‌شود، ولی حجمش بیشتر است.
- به‌روزرسانی از داخل خود برنامه فایل درستِ گوشی شما را خودش برمی‌دارد.





## Exclave — `ExclaveNetwork/Exclave`
### 0.17.85 (Stable)
- Tag: `0.17.85`
- تاریخ انتشار: 2026-12-15T07:30:28Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.85
- APKهای ARM64:
  - [Exclave-0.17.85-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.85/Exclave-0.17.85-arm64-v8a.apk)
  - [Exclave-0.17.85-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.85/Exclave-0.17.85-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
- Update mieru to v3.41.0 and add support for so-called "TCP fragment traffic pattern".

mieru chose to introduce a [breaking change](https://github.com/enfein/mieru/releases/tag/v3.41.0) in the current protocol version rather than in the next major protocol version. This unfortunately means that Exclave <= 0.17.28 will be rejected by mita server >= v3.41.0.

The author of mieru claimed that a [vulnerability](https://github.com/enfein/mieru/issues/339) affecting all mieru versions was found in mieru UDP proxy protocol, which leads to traffic identification. Unfortunately, no details have not been disclosed yet. The author of mieru urged users to stop using mieru UDP proxy protocol and use mieru TCP protocol instead. The author of mieru claimed that it requires a breaking change in the next major protocol version to fix this vulnerability, but there is no ETA. 

### 0.17.84 (Stable)
- Tag: `0.17.84`
- تاریخ انتشار: 2026-12-14T17:39:12Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.84
- APKهای ARM64:
  - [Exclave-0.17.84-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.84/Exclave-0.17.84-arm64-v8a.apk)
  - [Exclave-0.17.84-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.84/Exclave-0.17.84-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
Compared to 0.17.81:

- Fix Hysteria 2 Chrome Parrot causing connection failure if QUIC handshake encounters Hello Retry Request. See https://github.com/HyNetworks/quic-go/pull/11.

### 0.17.83 (Stable)
- Tag: `0.17.83`
- تاریخ انتشار: 2026-12-14T15:15:04Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.83
- APKهای ARM64:
  - [Exclave-0.17.83-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.83/Exclave-0.17.83-arm64-v8a.apk)
  - [Exclave-0.17.83-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.83/Exclave-0.17.83-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
Compared to 0.17.81:

- Fix Hysteria 2 Chrome Parrot causing connection failure if QUIC handshake encounters Hello Retry Request. See https://github.com/HyNetworks/quic-go/pull/11.

### 0.17.78 (Stable)
- Tag: `0.17.78`
- تاریخ انتشار: 2026-12-14T17:32:30Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.78
- APKهای ARM64:
  - [Exclave-0.17.78-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.78/Exclave-0.17.78-arm64-v8a.apk)
  - [Exclave-0.17.78-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.78/Exclave-0.17.78-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
Compared to 0.17.75:

- Fix Hysteria 2 Chrome Parrot causing connection failure if QUIC handshake encounters Hello Retry Request. See https://github.com/HyNetworks/quic-go/pull/11.

The only difference from 0.17.84 is that this version is compiled with `tlsdemote256ecc=0`.

A separate version with `tlsdemote256ecc=0` enabled will no longer be provided. Upgrade to 0.17.84 and set GODEBUG `tlsdemote256ecc=0` on your own instead.

### 0.17.77 (Stable)
- Tag: `0.17.77`
- تاریخ انتشار: 2026-12-14T15:06:02Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.77
- APKهای ARM64:
  - [Exclave-0.17.77-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.77/Exclave-0.17.77-arm64-v8a.apk)
  - [Exclave-0.17.77-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.77/Exclave-0.17.77-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
Compared to 0.17.75:

- Fix Hysteria 2 Chrome Parrot causing connection failure if QUIC handshake encounters Hello Retry Request. See https://github.com/HyNetworks/quic-go/pull/11.

The only difference from 0.17.83 is that this version is compiled with `tlsdemote256ecc=0`.

A separate version with `tlsdemote256ecc=0` enabled will no longer be provided. Upgrade to 0.17.83 and set GODEBUG `tlsdemote256ecc=0` on your own instead.

## ArasClient — `ArasTey/ArasClient`
### ArasClient 1.9.5 (Stable)
- Tag: `v1.9.5`
- تاریخ انتشار: 2026-12-16T07:17:51Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v1.9.5
- APKهای ARM64:
  - [ArasClient_1.9.5_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v1.9.5/ArasClient_1.9.5_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 1.9.5

These APKs were compiled and signed by this workflow run, from the
pinned sources — not copied off a developer machine. Take the file
that matches your phone; the universal build installs anywhere and is
the largest.

## What changed

Since `v1.9.4-beta`:


### New
- Psiphon's signed server list now ships inside the APK, so a fresh install has servers before it can download a list of its own. It can be refreshed from the Asset files screen like a geo file, and the build records when the bundled list was published so an upgrade replaces an older copy without touching a file the user picked
- The Psiphon carrier and the standalone Psiphon profile offer the exit countries their own server list actually contains, and let the fronting scan choose which of Psiphon's built-in CDN edge lists it tries. Clearing Psiphon data forgets the servers and lists it has learned
- The MASQUE SNI manager takes a handshake address (host:port), so names can be tested before the endpoint scan has put a gateway on the profile; the pair only steers the test and never changes what the profile connects to
- Profiles that dial through Xray, and the Aether exit node, offer PattNG's dial modes: the oob.0, oob.0,0 and ttl.10 presets, plus Decoy222, which sends a decoy TLS ClientHello (its SNI spoofing) before the real one. Share links carry the setting

### Improved
- The Aether editor's identity and advanced sections fold away, keeping the actions most profiles need within reach
- Aether 2.5.2 hands the HTTP/3 connection over on IPv6 gateways too, so a handshake helper works on both IP versions

### Fixed
- Importing a link, shared text or QR code no longer replaces the profiles of the default group: the imported profiles join them, and a subscription update still replaces its own


## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without
its assets leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `1.9.5` |
| versionCode | `1905` (per-ABI builds use +1..+4) |
| commit | `d316aef933993d03d2c0df6fb6df113773b4f564` |
| xray core | `ArasTey/xray-core@4edcd5c1456d315668f4961ad491ecaee22b131a` |
| core bindings | `ArasTey/AndroidLibXrayLite@3e76c36ed4682cd1347b1d07278fbddedd1d5ff1` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build run | [49740952707](https://github.com/ArasTey/ArasClient/actions/runs/49740952707) |

## Checksums

```
4b4e58369d6cae0fbb8dc9d1c4d763c976c9dc4e9cadd0195887f3a2dea637db  ArasClient_1.9.5_arm64-v8a.apk
bf39b2e4efa6933eca1fc8f75cf75c070ddf19dd4df845467f946feec425f74e  ArasClient_1.9.5_armeabi-v7a.apk
44dde2e02e7c6446d1b05d1aefe29c23e7b78c97473f31496b1b8e7c1f1cfdf1  ArasClient_1.9.5_x86_64.apk
1ef5571e10b2859a631530cf6c359172601ccf415de2900aa1cad5d3c137cae7  ArasClient_1.9.5_x86.apk
d736dd0621fe5cb96764dcd066af2b68ded12d11b5ddec5a9da8bc344fb86c00  ArasClient_1.9.5_universal.apk
```


### ArasClient 1.9.4-beta (Pre-release)
- Tag: `v1.9.4-beta`
- تاریخ انتشار: 2026-12-12T19:16:52Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v1.9.4-beta
- APKهای ARM64:
  - [ArasClient_1.9.4-beta_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v1.9.4-beta/ArasClient_1.9.4-beta_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 1.9.4-beta

These APKs were compiled and signed by this workflow run, from the
pinned sources — not copied off a developer machine. Take the file
that matches your phone; the universal build installs anywhere and is
the largest.

## What changed

Since `v1.9.3-beta`:


### New
- Aether 2.5 core: HTTP/3 flow opener (Auto, STUN, QUIC v2 or Off), a handshake that goes through a helper abroad (a region or a socks5/http proxy), gool's NAT64 exit paths, and a switch that skips the system-root checks of the sign-in, bridge, API and DoH calls while the MASQUE gateway stays pinned
- Plain gool now carries WireGuard inside MASQUE, so it gains the MASQUE TLS, ECH, fingerprint and SNI settings; the older classic gool stays WireGuard inside WireGuard and keeps none of them
- The MASQUE SNI manager gains a Name list mode: send a comma-separated list and let the core choose among it during its scan, while AUTO still keeps the first name that passes a real-traffic test

### Improved
- The Aether editor now shows the core settings it used to carry only through links: route block/direct lists, upstream proxy, keepalive and startup/validation/reconnect timers, resource profile, SO_MARK, gateway TLS pinning, and Zero Trust with one sign-in method at a time

### Fixed
- Aether 2.5 settings survive import, editing and export without being dropped or duplicated
- NAT64 prefixes are canonicalised (uppercase, with /96 added) and unknown countries are refused before connecting


## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without
its assets leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `1.9.4-beta` |
| versionCode | `1904` (per-ABI builds use +1..+4) |
| commit | `d782469f9dab78392794cf13f2efdc4fae2d4df7` |
| xray core | `ArasTey/xray-core@aras-core-26.12.1` |
| core bindings | `ArasTey/AndroidLibXrayLite@33f200abc13762b5c79a11597f2273fdef1d21e7` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build run | [49014036654](https://github.com/ArasTey/ArasClient/actions/runs/49014036654) |

## Checksums

```
bd3b55d7b01e671641efa75d37b29019acd1ff018e7622a08b502881a941d58d  ArasClient_1.9.4-beta_arm64-v8a.apk
74bfb53f24ef25c66b4c401e247cb4a5e0012ba3aaf38215b53e72f0f67a0829  ArasClient_1.9.4-beta_armeabi-v7a.apk
d816798390c0809d3476aca87e4e5aa7a0f393591b126add5421d500763d34fc  ArasClient_1.9.4-beta_x86_64.apk
bf2aa6d4f9caa7a2637d2ddd2ac2bb6b5ab7ef61a4ae3a680b858312ce238259  ArasClient_1.9.4-beta_x86.apk
9a00a8db59842893c82f73f932d1e627c8ab31865df37a4fc5d6dfb792aa9128  ArasClient_1.9.4-beta_universal.apk
```


### ArasClient 1.9.3-beta (Pre-release)
- Tag: `v1.9.3-beta`
- تاریخ انتشار: 2026-12-12T16:53:47Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v1.9.3-beta
- APKهای ARM64:
  - [ArasClient_1.9.3-beta_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v1.9.3-beta/ArasClient_1.9.3-beta_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 1.9.3-beta

These APKs were compiled and signed by this workflow run, from the
pinned sources — not copied off a developer machine. Take the file
that matches your phone; the universal build installs anywhere and is
the largest.

## What changed

Since `v1.9.2`:


### New
- Three DNS settings, matching PattNG: DNS Parallel Query queries the configured resolvers at once and uses the fastest answer, DNS Serve Stale keeps serving the last answer while an expired one is refreshed, and Validate Region checks that local DNS answers land in the region and falls back to remote DNS when they do not.

### Changed
- DNS Parallel Query no longer switches itself on when more than two resolvers are configured; it follows its own toggle and is off by default.


## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without
its assets leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `1.9.3-beta` |
| versionCode | `1903` (per-ABI builds use +1..+4) |
| commit | `501e61eb48f1d298295f225e8b1a9cbfcbd19735` |
| xray core | `ArasTey/xray-core@aras-core-26.12.1` |
| core bindings | `ArasTey/AndroidLibXrayLite@33f200abc13762b5c79a11597f2273fdef1d21e7` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build run | [48999384168](https://github.com/ArasTey/ArasClient/actions/runs/48999384168) |

## Checksums

```
87071404c9e2af195645a9bb63e05dcebf0e9c1c5c663d2eb15fee621825c3ec  ArasClient_1.9.3-beta_arm64-v8a.apk
ec130a5173d2ec7fdaaad4e1fb0b1f85729703947633a6e7a2b92c4d8e860ddf  ArasClient_1.9.3-beta_armeabi-v7a.apk
6904d210756a4c788316a06b830fae6127431c142da58c5883c821de7ed3c05f  ArasClient_1.9.3-beta_x86_64.apk
72f7d4bc6645d4cf06980b42a256dd3a5bc46f6aaf29b849d1d8cc31b5edf8ca  ArasClient_1.9.3-beta_x86.apk
8648643883ccb911dab81e998a2c8922f748f41263223aa0e74927ced9c0da2c  ArasClient_1.9.3-beta_universal.apk
```


### ArasClient 1.9.2 (Stable)
- Tag: `v1.9.2`
- تاریخ انتشار: 2026-12-12T16:31:20Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v1.9.2
- APKهای ARM64:
  - [ArasClient_1.9.2_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v1.9.2/ArasClient_1.9.2_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 1.9.2

These APKs were compiled and signed by this workflow run, from the
pinned sources — not copied off a developer machine. Take the file
that matches your phone; the universal build installs anywhere and is
the largest.

## What changed

Since `v1.9.1`:


### New
- Aether 2.4 settings now survive import, editing and export instead of being dropped: Zero Trust enrolment, organization gateway, core route block/direct lists, upstream proxy, keepalive and startup/validation/reconnect timers, data-check and profile-retry switches, QUIC v2, gateway TLS pinning, resource profile and SO_MARK

### Fixed
- The Asset screen still pointed its geosite/geoip downloads at the inactive Iran rules source, so a fresh fetch could pull stale tables. It now defaults to FDeghy/Iran-v2ray-rules, and installs carrying a saved source that no longer exists are moved to it automatically.


## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without
its assets leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `1.9.2` |
| versionCode | `1902` (per-ABI builds use +1..+4) |
| commit | `1917e93989a51d96f06a41d5da6e4121d4a1bf79` |
| xray core | `ArasTey/xray-core@aras-core-26.12.1` |
| core bindings | `ArasTey/AndroidLibXrayLite@33f200abc13762b5c79a11597f2273fdef1d21e7` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build run | [48997033335](https://github.com/ArasTey/ArasClient/actions/runs/48997033335) |

## Checksums

```
1acc1e78c913857b7cfaebf519497f325da8fd9a33773a14214f16a8fb62ba98  ArasClient_1.9.2_arm64-v8a.apk
c0d4133769e0ac66e1914fe9f3a252e8272ec6e8b9984468a19c2a0156790af7  ArasClient_1.9.2_armeabi-v7a.apk
cac72da5033f5b81b0fc8e84638ba4ef2a9eabba37fbbb2d36f4a3b5f3289073  ArasClient_1.9.2_x86_64.apk
d2f676d61908a5ea9c1665dc5d3fe3e7b7455ba9bff538babfc3ae4727fac17b  ArasClient_1.9.2_x86.apk
d14412ef4f9b85dce869a43744ff1b3d8f15bb5bc61b483fe6d5957d7b4b390e  ArasClient_1.9.2_universal.apk
```



### ArasClient 1.9.1 (Stable)
- Tag: `v1.9.1`
- تاریخ انتشار: 2026-12-08T15:55:36Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v1.9.1
- APKهای ARM64:
  - [ArasClient_1.9.1_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v1.9.1/ArasClient_1.9.1_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 1.9.1

These APKs were compiled and signed by this workflow run, from the
pinned sources — not copied off a developer machine. Take the file
that matches your phone; the universal build installs anywhere and is
the largest.

## What changed

Since `v1.9.0`:


### New
- Smart MASQUE SNI Manager for Aether: AUTO tries the SNI pool over a real tunnel and keeps the first name that passes, MANUAL and CUSTOM pin one name, and DEFAULT sends the core's own. The pool is editable device-wide, the choice is saved per profile, and a scan-and-test panel shows which names actually work
- Android TV support: the layout is scrolled back to a readable 960dp frame with overscan-safe margins, every control the D-pad can reach draws a focus ring, and each config carries a ⋮ button that opens share, edit and delete (the inline icons cannot be reached with a remote)

### Fixed
- 32-bit Android could not load the tunnel library: the daemon died with `dlopen failed: unknown reloc type 17`, the VPN key icon dropped, and the connect button spun forever. The library is rebuilt with emulated TLS, and a test plus a CI audit now reject a rebuild that brings the relocation back
- A core or tunnel that fails to start now reports the reason and clears the spinner instead of leaving a session that never connects; a core process that dies mid-connect is detected within seconds
- A failed or cancelled start no longer leaves the VPN interface or its key icon behind

### Under the hood
- Updated the xray core to patterniha v26.12.1: TLS record handling fix, HTTPUpgrade data-loss fix, uTLS fingerprint selection, and a batch of upstream security and stability fixes
- Geo data now comes from the maintained FDeghy/Iran-v2ray-rules fork (Chocolate4U is inactive)
- Fixed MASQUE server-side forwarding so client TCP/UDP flows reach the dispatcher


## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without
its assets leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `1.9.1` |
| versionCode | `1901` (per-ABI builds use +1..+4) |
| commit | `404e40f0ec87038eb27c53477c251c225af1d480` |
| xray core | `ArasTey/xray-core@aras-core-26.12.1` |
| core bindings | `ArasTey/AndroidLibXrayLite@33f200abc13762b5c79a11597f2273fdef1d21e7` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build run | [48096676613](https://github.com/ArasTey/ArasClient/actions/runs/48096676613) |

## Checksums

```
92929aa6cfcd33a198dede60601f553150c1b9c192a09d865d9516cdd05208d5  ArasClient_1.9.1_arm64-v8a.apk
52b8c351dc0c3def1492ab7d42fee27c3a16e6c40839c7064d39ff7dd6e48b44  ArasClient_1.9.1_armeabi-v7a.apk
d672acbe5fee46541d2adbb56881a81c0510639048875a3b07f8908bab01efb9  ArasClient_1.9.1_x86_64.apk
8280aae6a6de967b31788b605813ad0c80c2372210dab190edb958e4514cfc69  ArasClient_1.9.1_x86.apk
9ea1e468e1281ee954330e93d2dcd842a623a6e5de129024975b34d253e9df6a  ArasClient_1.9.1_universal.apk
```



## Shroudly — `umutxyp/Shroudly`
### Shroudly v2.7.13 (Stable)
- Tag: `v2.7.13`
- تاریخ انتشار: 2026-12-23T12:44:56Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.13
- APKهای ARM64:
  - [Shroudly-2.7.13-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.13/Shroudly-2.7.13-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.13

### Every platform
- **Statistics is back to the page you knew.** Live download and upload speeds with their last minute drawn, the four counters (connections, sites bypassed, data, time on), ads stopped, connections by site and the people online. The day/week/month page told you less than the speeds each way did.
- **The Protection screen sits in the middle,** larger when there is room, without the small title over the button: the round button, the state, the three numbers and the last site opened, the same on the computer, phone, tablet and TV.
- **The same layout everywhere:** Statistics in the same order and with the same icons on Windows, macOS, Linux, Android, Android TV, iPhone, iPad, Mac and Apple TV.

### Liquid glass
- **Real glass instead of light effects.** Cards, buttons, search, the round button and the tab bar are clear, blurred panels with a fine lit edge over a plain page, with no coloured glow behind them and no bands of light. The tab bar floats over the page; the settings tabs no longer sit in a box of another colour. Text keeps its own colours, so nothing becomes harder to read.
- **New on Android, iPhone, iPad, Mac and Apple TV:** Settings → Accent colour → Liquid glass. On iOS, macOS and tvOS 26 it is the system's own Liquid Glass; before them a frosted glass with a light rim.

### Tor bridges (Windows, macOS, Linux, Android, Mac App Store)
- **Hundreds of fresh bridges, renewed every 24 hours.** Shroudly used to carry only a handful of bridges, the first ones a censor blocks. Now it keeps hundreds: the Tor Project's own, those for your country, and those a public collector gathers from bridges.torproject.org and finds reachable. They come from our server or, when it cannot be reached, straight from those sources. Each Tor start takes a few of each kind at random before the built-in ones.
- **Settings shows how many there are of each kind and when they were renewed, with an Update button.**


### Shroudly v2.7.12 (Stable)
- Tag: `v2.7.12`
- تاریخ انتشار: 2026-12-22T22:17:42Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.12
- APKهای ARM64:
  - [Shroudly-2.7.12-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.12/Shroudly-2.7.12-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.12

### Windows, macOS and Linux
- **Sites opened counts every blocked site again.** The number only went up when Shroudly learned a new way past a block, so a site it already knew from an earlier visit (most of them) was never counted and the screen could say 0 for hours. Now every blocked site that opens through a technique, Tor or your own server is counted once while protection runs, and the last one is shown with its technique.
- **Protection:** under the state, three boxes that move: sites opened, how long it has been on, and the data it carried.
- **Statistics:** the daily bars and the total now count all the traffic that went through Shroudly, so they grow on a network that blocks little. The names of sites that were not blocked are not kept; only one number a day is. The most opened sites list stays as it was: the blocked sites, with their technique.
- **The menu at the bottom shows icons only.** The name of each tab appears when you hover over it, and screen readers still say it.

### Android, iPhone, iPad and Mac App Store: every screen redesigned, the same as on the computer
- **Protection:** one round button with the power sign and On / Off starts and stops protection (on the Mac too: click it). Under it are the state in large type, the same three boxes (sites opened, time on, data) and the last site opened, with its technique. The network you are on (Wi-Fi, mobile data or wired) is shown on top.
- **Statistics:** today, 7 days or 30 days, with the traffic, how many sites were opened, how many opened on the first try, a bar for each day and the most opened sites with their technique. Everything is kept on your device for 30 days and never sent anywhere. The Connections list and the people online now stay below.
- **Logs:** a search box, All / Warnings / Opened, and every line as a short card, newest first.
- **Settings:** a large title and tabs underlined like the desktop's.


### Shroudly v2.7.11 (Stable)
- Tag: `v2.7.11`
- تاریخ انتشار: 2026-12-22T19:45:39Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.11
- APKهای ARM64:
  - [Shroudly-2.7.11-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.11/Shroudly-2.7.11-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.11

**Every desktop screen redesigned: Protection, Statistics, Settings, Logs and a new welcome screen.**

### Protection
- One round button starts and stops protection. Under it: the state in large type, how many sites were opened and for how long, the modes at work (Games and apps, Advanced mode, Discord app) and the last blocked site opened, with the technique and the time it took.
- On top: the network you are on (Wi-Fi, wired or mobile data) and its country.

### Statistics
- Today, 7 days or 30 days: the traffic Shroudly opened past a block, how many sites, how many opened on the first try, a bar for each day and the most opened sites with their technique. Kept on your computer for 30 days, never sent anywhere.
- The Connections list (block a site, send a site through Tor, ads stopped) stays below.

### Settings and Logs
- Settings: a large title, tabs underlined, and the settings in grouped cards. The first tab starts with what most people look for: starting with the computer, the theme, the language, updates and the version.
- Logs: newest first, each line with a title and its details, a search box and All / Warnings / Opened. "Send a report" is there when Shroudly itself went wrong.

### Welcome screen
- The first start shows what Shroudly does, the network it found and one button that starts protection, then the short tour.

### Smaller things
- The Inter typeface ships with the app, so text looks the same on Windows, macOS and Linux.
- The "opened after N tries" log lines from newer engines are translated again.

Android, iPhone, iPad and Mac App Store: the same design follows in the next version.


### Shroudly v2.7.10 (Stable)
- Tag: `v2.7.10`
- تاریخ انتشار: 2026-12-22T17:23:35Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.10
- APKهای ARM64:
  - [Shroudly-2.7.10-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.10/Shroudly-2.7.10-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.10

**A new look on every platform, with a light theme that follows your system. On Linux, a missing system library no longer closes Shroudly without a word.**

### A new look (Windows, macOS, Linux, Android, iPhone, iPad, Mac App Store, Apple TV)
- One design everywhere: calmer colours on a deep navy background, cards with softer corners, one accent colour. The desktop window gets the floating tab bar the phones already had.
- A light theme. Shroudly follows the system's light or dark look by default; Settings → Appearance → Theme picks System, Light or Dark. Every accent colour has a light version with readable text on it. Android TV stays dark, as TVs are watched in the dark.
- On the desktop, a click on the circle in the middle starts and stops protection, as a tap does on the phones. The button under it stays, for the keyboard and screen readers.

### Linux: missing system libraries
- When a library Shroudly needs is missing (WebKitGTK on Arch and CachyOS, for one), Shroudly now says which, offers to install it with the system's package manager (apt, dnf, zypper or pacman, asking for the password) and then starts. Before, it closed with only a line in a terminal.
- A system older than the download supports is told so, with the way to the download that runs on it.
- Without a tray library (libayatana-appindicator), Shroudly starts without a tray icon instead of closing.

### Roblox (Windows)
- When Roblox cannot load its settings because they name a test channel that no longer exists, Shroudly now puts the normal channel back by itself (#154, thanks to @thecloudyy).

### Smaller things
- Linux: the "Games and apps mode could not be turned on" line no longer shows when none of the Flatpak programs it covers is installed.
- Translations read more naturally in several languages (Turkish, Azerbaijani, Persian, German, Spanish, Portuguese, French, Russian, Urdu). Turkish, Azerbaijani and Persian now address you the same way on every screen.

Desktop (Windows, macOS, Linux), Android, and the App Store apps.

2.7.9's notes: [v2.7.9](https://github.com/umutxyp/Shroudly/releases/tag/v2.7.9).


### Shroudly v2.7.9 (Stable)
- Tag: `v2.7.9`
- تاریخ انتشار: 2026-12-21T18:48:58Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.9
- APKهای ARM64:
  - [Shroudly-2.7.9-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.9/Shroudly-2.7.9-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.9

**The Mac download from our site and GitHub is now signed and notarized by Apple. Sites that wait for Tor now reach it once it is ready again after a network change. With Advanced mode on, Roblox is left alone.**

### Mac: signed and notarized by Apple
- The macOS download from the site and GitHub is signed with Shroudly's Developer ID, with the hardened runtime, and notarized by Apple (the ticket is stapled). macOS opens it without the "cannot be checked" warning, and the in-app update keeps it that way.

### Tor after a network change (Windows, macOS, Linux, Android, Mac App Store)
- When Tor started again over a new network (or switched to another of its ways in), the connections that were waiting on it ended. Shroudly took that as "Tor does not reach this site" and sent those sites the usual, blocked way for 10 minutes. So when Tor was ready a moment later, nothing went to it. A report from China: TikTok did not load "even with Tor connected".
- Now only Tor saying that a site cannot be reached, or no answer in its time while it is carrying other sites, counts against a site. A Tor that went away, or one still starting, does not.

### Roblox and Advanced mode (Windows)
- With Advanced mode on, a Roblox program that ignores the proxy is carried by Advanced mode anyway. Shroudly no longer restarts it or says that it "went around Shroudly" every 45 seconds (#149).
- When a Roblox program has to be left running (it could not be stopped, or not checked right before), Shroudly now asks for Advanced mode, which carries it as it is. A "no" you gave before is still respected.

### Support
- Support is through PayPal only. The bank-transfer details were removed from the app, the README and the website.

Desktop (Windows, macOS, Linux) and Android; the Mac App Store app gets the Tor fix.

### Tests
- The Snowflake test says what the broker saw when no answer came.
- New tests: a Tor that goes away under a request is not counted as a miss; the Roblox watch leaves programs alone under Advanced mode and asks for it when it cannot stop one.

2.7.8's notes: [v2.7.8](https://github.com/umutxyp/Shroudly/releases/tag/v2.7.8).


## MahsaNG — `GFW-knocker/MahsaNG`
### v19-(1405-9-7) (Stable)
- Tag: `v19-(1405-9-7)`
- تاریخ انتشار: 2026-11-29T07:24:59Z
- صفحه رسمی: https://github.com/GFW-knocker/MahsaNG/releases/tag/v19-(1405-9-7)
- APKهای ARM64:
  - [MahsaNG_19_arm64-v8a.apk](https://github.com/GFW-knocker/MahsaNG/releases/download/v19-%281405-9-7%29/MahsaNG_19_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
- update Mahsa-Core to v26.11.25
- new creative protocols to break the Islamic regime's firewall (lots of technical improvement, we can't explain here)
- ability to share/import/export of json config via link (only outbound of json, other parts removed for security reason)
- ability to share/import/export of chained config via link
- ability to select multiple config and export/delete at once (long press on share button)
- ability to test configs with real UL/DL (long press on test button)
- ability to scan ip with given config with UP/DL test (ip scanner with config)
- ability to search for configs by pulling down config list
- ability to move config to other subscription
- ability to update internal warp/masque key (long press on update button)
- ability to save full json config to file (without storage permission, use OS file manager)
- better psiphon connectivity power

UI:
- app icon refined
- huge improvement on app design (chain utility, psiphon settings, all internal pages ...)
- ability to find "current config" by holding the "M" button.
- ability to sort subscription (hold and drag an item in sub menu)

minor fixes:
- fix a bug when two fast consecutive tap on "M" button make vpn not start.
- fix self signed hy2 not connect when link lacks the allow insecure
- fix ping status cleared when status bar touched
- change psiphon notification icon from v to p (change to m when connected)

### v18-(1405-7-10) (Stable)
- Tag: `v18-(1405-7-10)`
- تاریخ انتشار: 2026-10-02T06:52:13Z
- صفحه رسمی: https://github.com/GFW-knocker/MahsaNG/releases/tag/v18-(1405-7-10)
- APKهای ARM64:
  - [MahsaNG_18_arm64-v8a.apk](https://github.com/GFW-knocker/MahsaNG/releases/download/v18-%281405-7-10%29/MahsaNG_18_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
update core to v26.10.3-mahsa-r2
support masque:// protocol
IP scanner now support masque , wireguard and custom port
masque:// and wireguard:// config now support "auto" as a key 
utility to backup and restore personal config (no storage permission asked, use OS file chooser)
telegram proxy page with utility to copy or test single proxy
ability to "Undo Sort" by long pressing of Sort button
fragment (auto) improved
new udp noises added
new youtube (serverless) config added
cipher suite option for tls added (idea by patterniha)
finalmask option for all protocols including masque, hy2
chaining two config now support fragment , hy2 , masque
new way of fetching config from mahsaserver

UI:
significant UI improvement
all internal pages appearance refined
smooth sweep left/right to switch between subscription
add new status color in test layout

fixes:
showing ip in test layout fixed
toast no longer cover test layout
upload speed measurement in test layout fixed
showing widget text for psiphon:// config fixed
new country added to psiphon region (BR,IT,NZ)
support flat version of server address in json config
ech link params now read v2rayng standard
finalmask UI bug fixed
vmess link now carry finalmask



### v17-(1405-4-12) (Stable)
- Tag: `v17-(1405-4-12)`
- تاریخ انتشار: 2026-07-03T11:08:06Z
- صفحه رسمی: https://github.com/GFW-knocker/MahsaNG/releases/tag/v17-(1405-4-12)
- APKهای ARM64:
  - [MahsaNG_17_arm64-v8a.apk](https://github.com/GFW-knocker/MahsaNG/releases/download/v17-%281405-4-12%29/MahsaNG_17_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
this is a byte-for-byte identical of playstore version
we recommend to [update MahsaNG from playstore](https://play.google.com/store/apps/details?id=com.MahsaNet.MahsaNG)


for full v17 changelog visit this:
https://github.com/GFW-knocker/MahsaNG/releases/tag/v17-(1405-4-8)


minor changes from the previous v17 version:
- text on subscription menu is now aligned center
- bypass apps internal web request (config fetch, update, ...) from psiphon vpn
- fix Drag-Shadow crash on Android 10/11 (required by google)
- increment versionCode (required by google)

### v17-(1405-4-8) (Stable)
- Tag: `v17-(1405-4-8)`
- تاریخ انتشار: 2026-07-01T16:23:34Z
- صفحه رسمی: https://github.com/GFW-knocker/MahsaNG/releases/tag/v17-(1405-4-8)
- APKهای ARM64:
  - [MahsaNG_17_arm64-v8a.apk](https://github.com/GFW-knocker/MahsaNG/releases/download/v17-%281405-4-8%29/MahsaNG_17_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
CORE:
- new psiphon core optimized for Iran
- ability to create, import, export & share psiphon:// config
- powerful IP scanner designed for psiphon cdn_fronting

APP:
- ability to receive v2ray config via google notification
- a menu for chaining two v2ray config
- a menu for deleting configs with no-ping in current sub

UI:
- new elegant User Interface
- ability to receive notification, news, update, etc
- sweep left/right to move between Subs
- better handling of large Subs
- show number of current config during test
- better multi-lingual capability
- better icons & light/dark theme

BUG FIX:
- fix psiphon reconnecting & crash problem
- fix widget behavior for psiphon
- fix psiphon-after problem when protocol is cdn-fronting
- fix arm-v7a crash & hang
- fix http manual password not restored on UI
- fix importing sub link when user on custom sub


### v16-(1405-2-25) (Stable)
- Tag: `v16-(1405-2-25)`
- تاریخ انتشار: 2026-05-16T17:20:47Z
- صفحه رسمی: https://github.com/GFW-knocker/MahsaNG/releases/tag/v16-(1405-2-25)
- APKهای ARM64:
  - [MahsaNG_16_arm64-v8a.apk](https://github.com/GFW-knocker/MahsaNG/releases/download/v16-%281405-2-25%29/MahsaNG_16_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
add [MasterDNS](https://github.com/masterking32/MasterDnsVPN) v2026.05.10
add [GooseRelay](https://github.com/Kianmhz/GooseRelayVPN) v1.6.0
add [FlowDriver](https://github.com/NullLatency/FlowDriver) v0.0.5
add Psiphon CDN-Fronting (credit [shirkhorshid](https://github.com/shirokhorshid/shirokhorshid-android) & [patterniha](https://github.com/patterniha/MITM-DomainFronting))
add Psiphon LAN sharing
add "type manually HTTP"
"psiphon-alone" now run without v2ray config
DNS scanner now shuffle ip
fix crashes related to getting config & psiphon service
fix socks bug when import from link
menu UI improved



## موارد در انتظار تأیید کاربر

- BPB VPN — `v1.3.0` — Stable — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.0
- BPB VPN — `v1.2.2` — Pre-release — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.2.2
- PattNG — `2.4.0-P73` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.0-P73
- PattNG — `2.4.0-P72` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.0-P72
- PattNG — `2.3.15-P71` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.3.15-P71
- PattNG — `2.3.13-P70` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.3.13-P70
- PattNG — `2.3.13-P69` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.3.13-P69
- PattNG — `2.3.13-P68` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.3.13-P68
- PattNG — `2.3.12-P67` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.3.12-P67
- Karing — `v1.2.26.2934` — Stable — https://github.com/KaringX/karing/releases/tag/v1.2.26.2934
- MLM VPN — `v1.2.49` — Stable — https://github.com/mlmvpn/mlmvpn_android/releases/tag/v1.2.49
- MLM VPN — `v1.2.48` — Stable — https://github.com/mlmvpn/mlmvpn_android/releases/tag/v1.2.48
- MLM VPN — `v1.2.47` — Stable — https://github.com/mlmvpn/mlmvpn_android/releases/tag/v1.2.47
- Exclave — `0.17.69` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.69
- Exclave — `0.17.68` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.68
- Exclave — `0.17.67` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.67
- Exclave — `0.17.66` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.66
- Exclave — `0.17.64` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.64
- Exclave — `0.17.63-beta.3` — Pre-release — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.63-beta.3
- Exclave — `0.17.63-beta.1` — Pre-release — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.63-beta.1
- Exclave — `0.17.62` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.62
- Exclave — `0.17.60` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.60
- Exclave — `0.17.58` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.58
- Exclave — `0.17.57-beta.1` — Pre-release — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.57-beta.1
- Exclave — `0.17.57-beta.0` — Pre-release — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.57-beta.0
- ArasClient — `v1.9.0` — Stable — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.0
- Shroudly — `v2.6.88` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.88
- Shroudly — `v2.6.87` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.87
- Shroudly — `v2.6.86` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.86
- Shroudly — `v2.6.85` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.85
- Shroudly — `v2.6.84` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.84
- Shroudly — `v2.6.83` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.83
- Shroudly — `v2.6.82` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.82
- Shroudly — `v2.6.80` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.80
- Shroudly — `v2.6.79` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.79
- Shroudly — `tor-16.0.1` — Pre-release — https://github.com/umutxyp/Shroudly/releases/tag/tor-16.0.1
- Shroudly — `v2.6.78` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.78
- Shroudly — `v2.6.77` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.77
- Shroudly — `v2.6.76` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.76
- MahsaNG — `v18-(1405-7-10)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v18-(1405-7-10)
- MahsaNG — `v17-(1405-4-12)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v17-(1405-4-12)
- MahsaNG — `v17-(1405-4-8)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v17-(1405-4-8)
- MahsaNG — `v16-(1405-2-25)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v16-(1405-2-25)
- MahsaNG — `v15-(1405-1-22)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v15-(1405-1-22)
- MahsaNG — `v14-(1404-5-30)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v14-(1404-5-30)
- MahsaNG — `v13-(1404-2-25)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v13-(1404-2-25)
- MahsaNG — `v12-(1403-11-7)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v12-(1403-11-7)
- MahsaNG — `v11-(1403-10-25)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v11-(1403-10-25)
- MahsaNG — `v10-(1403-7-25)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v10-(1403-7-25)
- MahsaNG — `v9.5-(1403-6-10)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v9.5-(1403-6-10)
- MahsaNG — `v9.0-(1403-5-30)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v9.0-(1403-5-30)
- PattNG — `2.4.0-P74` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.0-P74
- Exclave — `0.17.70` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.70
- Shroudly — `v2.6.90` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.90
- Shroudly — `v2.6.89` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.89
- PattNG — `2.4.1-P76` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.1-P76
- PattNG — `2.4.1-P75` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.1-P75
- Karing — `v1.2.27.3000` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3000
- BPB VPN — `v1.3.2` — Stable — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.2
- BPB VPN — `v1.3.1` — Pre-release — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.1
- Karing — `v1.2.27.3001` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3001
- MahsaNG — `v19-(1405-9-7)` — Stable — https://github.com/GFW-knocker/MahsaNG/releases/tag/v19-(1405-9-7)
- Karing — `v1.2.27.3002` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3002
- PattNG — `2.4.3-P77` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.3-P77
- Karing — `v1.2.27.3004` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3004
- Karing — `v1.2.27.3003` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3003
- Exclave — `0.17.73` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.73
- Exclave — `0.17.71` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.71
- BPB VPN — `v1.3.4` — Pre-release — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.4
- BPB VPN — `v1.3.3` — Pre-release — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.3.3
- PattNG — `2.4.4-P78` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.4-P78
- Shroudly — `v2.6.91` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.91
- Shroudly — `v2.6.93` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.93
- PattNG — `2.4.5-P79` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.5-P79
- Karing — `v1.2.27.3005` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3005
- Shroudly — `v2.6.95` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.95
- Shroudly — `v2.6.94` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.94
- PattNG — `2.4.5-P80` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.5-P80
- Karing — `v1.2.27.3006` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3006
- Shroudly — `v2.6.98` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.98
- Shroudly — `v2.6.97` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.97
- Karing — `v1.2.27.3007` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3007
- Exclave — `0.17.80` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.80
- Exclave — `0.17.74` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.74
- ArasClient — `v1.9.1` — Stable — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.1
- PattNG — `2.4.5-P81` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.5-P81
- Karing — `v1.2.27.3008` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3008
- Exclave — `0.17.81` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.81
- Exclave — `0.17.75` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.75
- Karing — `v1.2.27.3010` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3010
- Karing — `v1.2.27.3009` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3009
- Shroudly — `v2.7.0` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.0
- Shroudly — `v2.6.99` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.6.99
- Karing — `v1.2.27.3012` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.27.3012
- Karing — `v1.2.27.3013` — Stable — https://github.com/KaringX/karing/releases/tag/v1.2.27.3013
- ArasClient — `v1.9.4-beta` — Pre-release — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.4-beta
- ArasClient — `v1.9.3-beta` — Pre-release — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.3-beta
- ArasClient — `v1.9.2` — Stable — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.2
- Shroudly — `v2.7.3` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.3
- Shroudly — `v2.7.2` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.2
- Shroudly — `v2.7.1` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.1
- Karing — `v1.2.28.3100` — Stable — https://github.com/KaringX/karing/releases/tag/v1.2.28.3100
- Shroudly — `v2.7.4` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.4
- PattNG — `2.4.6-P83` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.6-P83
- PattNG — `2.4.6-P82` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.6-P82
- Karing — `v1.2.29.3200` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3200
- Exclave — `0.17.84` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.84
- Exclave — `0.17.83` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.83
- Exclave — `0.17.78` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.78
- Exclave — `0.17.77` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.77
- Shroudly — `v2.7.5` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.5
- Exclave — `0.17.85` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.85
- Karing — `v1.2.29.3202` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3202
- Karing — `v1.2.29.3201` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3201
- ArasClient — `v1.9.5` — Stable — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.5
- Shroudly — `v2.7.6` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.6
- Karing — `v1.2.29.3203` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3203
- Karing — `v1.2.29.3205` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3205
- Karing — `v1.2.29.3204` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3204
- Shroudly — `v2.7.7` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.7
- Shroudly — `v2.7.8` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.8
- BPB VPN — `v1.4.0` — Pre-release — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.4.0
- PattNG — `2.4.7-P84` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.7-P84
- Karing — `v1.2.29.3207` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3207
- Shroudly — `v2.7.9` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.9
- Karing — `v1.2.29.3209` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3209
- Karing — `v1.2.29.3208` — Pre-release — https://github.com/KaringX/karing/releases/tag/v1.2.29.3208
- BPB VPN — `v1.4.1` — Stable — https://github.com/bia-pain-bache/BPB-VPN/releases/tag/v1.4.1
- PattNG — `2.4.7-P85` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.7-P85
- Karing — `v1.2.29.3210` — Stable — https://github.com/KaringX/karing/releases/tag/v1.2.29.3210
- Shroudly — `v2.7.13` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.13
- Shroudly — `v2.7.12` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.12
- Shroudly — `v2.7.11` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.11
- Shroudly — `v2.7.10` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.10

برای ثبت آگاهی، پس از اعلام کاربر «متوجه شدم»، مورد مربوط باید از `state/pending_ack.json` حذف شود. تا پیش از آن، موارد pending در گزارش‌های بعدی تکرار می‌شوند.
