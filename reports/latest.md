# گزارش پایش نسخه‌ها

آخرین بررسی (UTC): 2027-01-01T17:39:22.454084+00:00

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
### PattNG v2.4.9-P88 (Stable)
- Tag: `2.4.9-P88`
- تاریخ انتشار: 2026-12-31T03:51:38Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.9-P88
- APKهای ARM64:
  - [PattNG_2.4.9-P88_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.9-P88/PattNG_2.4.9-P88_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.9-P88_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.9-P88/PattNG_fdroid_2.4.9-P88_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
Improved Decoy222

### PattNG v2.4.9-P87 (Stable)
- Tag: `2.4.9-P87`
- تاریخ انتشار: 2026-12-26T22:57:19Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.9-P87
- APKهای ARM64:
  - [PattNG_2.4.9-P87_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.9-P87/PattNG_2.4.9-P87_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.9-P87_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.9-P87/PattNG_fdroid_2.4.9-P87_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
.

### PattNG v2.4.9-P86 (Stable)
- Tag: `2.4.9-P86`
- تاریخ انتشار: 2026-12-25T22:49:44Z
- صفحه رسمی: https://github.com/patterniha/PattNG/releases/tag/2.4.9-P86
- APKهای ARM64:
  - [PattNG_2.4.9-P86_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.9-P86/PattNG_2.4.9-P86_arm64-v8a.apk)
  - [PattNG_fdroid_2.4.9-P86_arm64-v8a.apk](https://github.com/patterniha/PattNG/releases/download/2.4.9-P86/PattNG_fdroid_2.4.9-P86_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
.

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

## Karing — `KaringX/karing`
### v1.2.29.3212 (Stable)
- Tag: `v1.2.29.3212`
- تاریخ انتشار: 2026-12-24T10:20:18Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3212
- APKهای ARM64:
  - [karing_1.2.29.3212_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3212/karing_1.2.29.3212_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. Fixed an issue in 'Custom Auto Select' where deleted candidate terms would fail to disappear from the display (which caused errors in node filtering based on those terms) #2276

iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

### v1.2.29.3211 (Stable)
- Tag: `v1.2.29.3211`
- تاریخ انتشار: 2026-12-24T03:40:08Z
- صفحه رسمی: https://github.com/KaringX/karing/releases/tag/v1.2.29.3211
- APKهای ARM64:
  - [karing_1.2.29.3211_android_arm64-v8a.apk](https://github.com/KaringX/karing/releases/download/v1.2.29.3211/karing_1.2.29.3211_android_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
1. Linux: Fixed an issue where Karing would fail to launch on Debian Sid #2233
2. Linux: Merged fixes for emoji-related issues #1881 #2278
3. Fixed an incorrect background color for the autocomplete feature in "detour" when using dark mode #2283
4. Merged "Improve Persian translations" #2273


iOS/tvOS AppStore: (Search Keywords: karing vpn) https://apps.apple.com/us/app/karing/id6472431552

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
### 0.17.87-beta.1 (Pre-release)
- Tag: `0.17.87-beta.1`
- تاریخ انتشار: 2026-12-31T14:41:33Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.87-beta.1
- APKهای ARM64:
  - [Exclave-0.17.87-beta.1-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.87-beta.1/Exclave-0.17.87-beta.1-arm64-v8a.apk)
  - [Exclave-0.17.87-beta.1-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.87-beta.1/Exclave-0.17.87-beta.1-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
- Increase TCP idle timeout to try solving some TCP long-lived connection issues.
- Breaking change: User ID in manually-input VMess and VLESS profiles now only supports a standard UUID in hex-dash format or hex format. V2Ray's lenient and buggy UUID format and Xray's stupid "UUID v5 mapping" are no longer supported. Profile import is still supported for interoperability. Motivation: https://github.com/XTLS/Xray-core/commit/15d4c8414e515fec8ea223de5e550379624339a9.
- Let profile import be compatible with Xray's yet another stupid breaking change for VMess and VLESS User ID (https://github.com/XTLS/Xray-core/commit/15d4c8414e515fec8ea223de5e550379624339a9).


### 0.17.86 (Stable)
- Tag: `0.17.86`
- تاریخ انتشار: 2026-12-23T18:03:18Z
- صفحه رسمی: https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.86
- APKهای ARM64:
  - [Exclave-0.17.86-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.86/Exclave-0.17.86-arm64-v8a.apk)
  - [Exclave-0.17.86-legacy-arm64-v8a.apk](https://github.com/ExclaveNetwork/Exclave/releases/download/0.17.86/Exclave-0.17.86-legacy-arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
- Bug fixes.
- X25519 and P-256 key exchanges are deprioritized in SSH (https://github.com/golang/crypto/commit/e051483b303a6d3aec9e50d50ccae8d4e4588a39).
- Better work with subscriptions with self-signed certificate (co-authored-by [Jonnyan404](https://github.com/Jonnyan404)).
- When ALPN is not "h3" or "http/1.1", XHTTP now uses HTTP version based on the actual negotiation result of ALPN.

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

## ArasClient — `ArasTey/ArasClient`
### ArasClient 2.0.0 (Stable)
- Tag: `v2.0.0`
- تاریخ انتشار: 2026-12-30T19:05:04Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v2.0.0
- APKهای ARM64:
  - [ArasClient_2.0.0_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v2.0.0/ArasClient_2.0.0_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 2.0.0

These APKs were compiled and signed locally from the tagged commit, using the
same release key and verification checks as the release workflow. Take the file
that matches your phone; the universal build installs anywhere and is the largest.

## What changed

Since `v1.9.7`:

A major release: the Liquid Glass interface is rebuilt around a shared refracting wallpaper, the connect button becomes a single halo ring, Aether can register a WARP key before a profile is saved, and the networking, storage and process layers pick up every fix from the 1.9.8–1.9.10 work.

### New
- Liquid Glass 2.0: Glass mode paints one shared wallpaper behind every screen (custom background colours tint it) and every pane samples the pixels behind itself through an AGSL runtime shader on Android 13+: the rim refracts and magnifies the backdrop, RGB channels disperse at the refracting edge, frost is a pre-blurred copy, and a rim light and spring motion finish the material. Android 7–12 devices keep the blurred backdrop, tint and rim without the per-pixel shader. Glass and Normal now share the same rounded corners on cards, dialogs, menus, sheets and buttons
- Halo connect button: idle is a thin accent ring with a matching play glyph; connecting turns the ring into an amber track with a rotating arc and an amber play glyph (tapping again cancels); connected fills the ring with the running-green disc and a contrast-picked stop glyph. TV builds get a focus ring
- Aether key prompt: saving an Aether profile without a WARP key offers to register one with Cloudflare first, shows progress while the registration runs, and saves the profile once the key job ends; a failed renewal keeps the previous key. Entering Aether without a key also tries one silent background registration when VPN access is already granted, and the identity card keeps its manual control
- Pre-tunnel DNS bootstrap: proxy hostnames are resolved before the tunnel exists by racing strict DNS-over-HTTPS (POST over TLS to bare-IP providers, wire-validated answers) against the system resolver. Validated DoH answers win, system answers are accepted only after a grace period or when DoH fails, results are cached for their TTL, concurrency, retries, timeouts and reply sizes are bounded, and the cache is cleared on every session start, network change and core reload
- Profile editors are grouped under Server, Protocol, Stream security, Routing, Connection and Certificate section headers, and the custom config editor shows its live line count

### Improved
- Glass appearance and top bar: Glass Dark and Glass Light share one top bar geometry with the wordmark on the canvas, circular glass action buttons and a shared glass search field; the search toolbar and its query survive rotation and process death; server cards use unified matte/glass surfaces and standard corners in both modes; palette tokens were refreshed across themes
- Main screen and testing: Real Delay and Smart Connect run as independent lanes with their own jobs, trackers and request IDs; solo card pings run concurrently; Smart Connect only chooses a target and never reorders or removes profiles or writes shared delay results; finished probes patch every live tab; a failed probe clears its stale country flag; the subscription gauge's stop button cancels only its own Real Delay round; drag reorder persists the full cached list even while a search filter is active; the banner toggle follows what is actually visible
- Connection notification: throughput updates are re-posted through the foreground service so the system always sees the running service's notification, zero-speed proxy/direct lines stay while the screen is off, a failed stats query no longer stops later updates, and the notification uses immediate foreground-service behaviour
- Connection reliability: a core that stops itself now ends the whole session (VPN interface, notification and root routing rules) instead of leaving them behind; a failed core reload stops the service; a browser-dialer start/finish race is closed; daemon reachability trusts a definitive no-receiver answer and only falls back to the process table on timeout; standard delay and ping budgets cover the native probes so working profiles are no longer reported as `-`; service events queue in full instead of dropping bursts; Aether scanning accepts an old core's combined endpoint/acceptance line
- DNS and routing: the default remote DNS is the bare-IP `https://1.1.1.1/dns-query`; user DNS host entries accept IPv6 values, trim whitespace and drop incomplete entries; DNS server lists are trimmed and validated before use; IP literals are skipped during bootstrap; the compact `geoip-only-cn-private.dat` rewrite happens only when that file is installed and contains the requested code; per-app proxy in proxy mode stops with a reason when no installed app can be proxied instead of becoming a full-device VPN, and no longer lists ArasClient itself
- Root mode: SOCKS credentials with single quotes are escaped in the hev-socks5-tunnel YAML, and IPv6 DNS redirect rules target an IPv6 resolver instead of an IPv4 address that ip6tables rejects
- Formats and editors: Aether gateway fields are validated as IPv4/IPv6 with a port (and a two-hop tunnel requires both different endpoints); link query parsing keeps `=` inside values and bare flags; VLESS profiles always carry an explicit encryption value; Hysteria2 profiles always get the TLS block the core requires and Sing-box imports keep its server name and insecure flag; IKEv2 now requires Android 11 or newer
- Backup, export and assets: import files are read and copied with hard byte limits, oversized files are refused and partial targets removed, and the `.arasc` password buffer is cleared after use; export busy state clears when the file picker is dismissed; picked asset file names are reduced to one safe path component and invalid asset remarks are rejected; opening `.arasc` files works from providers that report a host
- Process and storage cleanup: deleting a profile clears its raw custom payload and export-protection record, and removing a subscription clears them for every member; starting a multi-hop chain rolls back helpers that already started when a later hop fails; stale Aether and Mieru reaping matches the full owner environment entry so a pid prefix never matches another process; process helpers fall back cleanly on Android 7
- Network handovers ignore loss and capability callbacks from a replaced network, keep the new upstream on make-before-break switches, and cancel a pending reload when the new network is lost

### Fixed
- ZIP extraction rejects path traversal entries, enforces entry count and total size limits, creates missing nested directories, and no longer removes an existing non-file target when archiving fails; WebDAV downloads and backup restore use the same bounded archive copy
- DNS-over-HTTPS replies are read with a hard 65,535-byte limit before buffering
- The QR scanner no longer binds the camera after its preview has been disposed
- WebDAV passwords and password settings dialogs are masked
- The quick-connect workflow flag is reset after a finished run, and the widget and quick-settings tile read session state consistently
- Version comparison in the update checker uses arbitrary-precision numbers so date-like version tags cannot overflow

### Under the hood
- Version 2.0.0 (2000)
- Updated `libpsiphon-tunnel-core.so` and `liblyrebird.so` to the Aether 2.5.4 release builds (same pinned commits `83aa73b9` and `fc105a03`, Go 1.26.12), refreshed the bundled Psiphon server list (published 2026-12-28, 428 servers) and pointed its source at the dual-stack S3 endpoint
- Added unit tests for bounded input, ZIP safety, daemon reachability, environment entry matching, asset file names, upstream network tracking, DNS bootstrap and wire validation, per-app proxy rules and view model, root-mode config and DNS rules, search scope, group selection and version comparison

## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without its assets
leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `2.0.0` |
| versionCode | `2000` (per-ABI builds use +1..+4) |
| commit | `08db6e954c232cb6e5bd8981bdfbe51933dd575b` |
| tag | `v2.0.0` |
| xray core | `ArasTey/xray-core@b3c9a4e487d0113ebb715c3faf176690f31db71b` |
| core bindings | `ArasTey/AndroidLibXrayLite@15ae2f7b742f1e5ba2cb04fa840905c60db97061` |
| core AAR SHA-256 | `ebd7bd4ce00ba0a4d23e94ec40c84920e4b2c076bd298112cec91a741f935e27` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build | local Gradle release build |

## Checksums

```
8dbbbd69e2e24592b932769da86026b474093bfe5f98078adf1d672df9728bf7  ArasClient_2.0.0_arm64-v8a.apk
0bdc2488e13aa435632d3b2a0379132160755fac85ee161d8e64c0f0a620f15c  ArasClient_2.0.0_armeabi-v7a.apk
fbc016c3d31870bb5cdc0af9215b8372c1eef9dadbd6310fe27b28e99e9aa106  ArasClient_2.0.0_x86_64.apk
b9d3b4aaaf164e24a58514090c2fdc54ad217ec6cece60ee81611c32a8c27933  ArasClient_2.0.0_x86.apk
621db40e4a5e3a4da6c930afe43e0998192e656c6db7e9d25db4b855d60c9da7  ArasClient_2.0.0_universal.apk
```


### ArasClient 1.9.6 (Stable)
- Tag: `v1.9.6`
- تاریخ انتشار: 2026-12-25T20:26:34Z
- صفحه رسمی: https://github.com/ArasTey/ArasClient/releases/tag/v1.9.6
- APKهای ARM64:
  - [ArasClient_1.9.6_arm64-v8a.apk](https://github.com/ArasTey/ArasClient/releases/download/v1.9.6/ArasClient_1.9.6_arm64-v8a.apk)

**یادداشت توسعه‌دهنده:**
# ArasClient 1.9.6

These APKs were compiled and signed by this workflow run, from the
pinned sources — not copied off a developer machine. Take the file
that matches your phone; the universal build installs anywhere and is
the largest.

## What changed

Since `v1.9.5`:


Ported PattNG 2.4.7-P84 and 2.4.7-P85, refreshed the bundled cores, and rebuilt the app's look around a liquid-glass theme with custom and wallpaper-derived colours.

### New
- Glass theme: the app now has two rendering modes, Normal (the familiar Material surfaces) and Glass (liquid-glass panes built from NullUI's material presets, with AGSL runtime shaders on Android 13+ and solid-body fallbacks on older devices). Glass styles the top and bottom bars, group rail, server cards, editors, settings rows, dialogs, menus, sheets, snackbars and connect button, and adds press-scale feedback and spring selection transitions
- Theme chooser rebuilt around a mode and an appearance: each mode offers Dark, Light, Dynamic Dark, Dynamic Light and Custom. Dynamic follows Material You on Android 12+ and, on Android 7–11, derives a readable scheme from the wallpaper's palette (kept current when the wallpaper changes); Custom lets you pick the primary and background colours with HSV sliders, hex input or Reset, and the rest of the palette is derived to keep text and controls readable. All appearances work in both Normal and Glass modes, and existing theme choices migrate automatically
- The Theme screen now previews every mode, appearance, custom colour and column layout live instead of showing fixed captures
- Settings > Ping: when Fast Ping is selected, “Fetch location after fast ping” (on by default) follows a successful fast delay measurement with the usual exit-country and IP lookup and keeps the fast delay
- Hysteria2 Gecko support: pick the Gecko obfuscation type and its optional minimum and maximum packet sizes in the profile editor; `hysteria2://` links carry them both ways
- Aether's TLS fingerprints now include shuffled-extension variants (`chrome-shuffle`, `chrome-120-shuffle`, `firefox-shuffle`, `semi-python-shuffle`, `go-shuffle`) in the fingerprint picker and shared links. Plain fingerprints keep BoringSSL's one extension order with the server name first, and the Chrome fingerprint no longer requests server padding

### Improved
- Aether's MASQUE default SNI is now `chatgpt.com` instead of `www.cloudflare.com`, in the editor hints and in the default note
- TV and unified screens pick up PattNG's TV batches: focus rings on shared controls, Logcat's Update action, scanner image picking and camera fallback without a camera, and focusable About/Translators/Backup rows
- Server cards in the two-column layout keep their protocol chip on one line: the chip text, padding and corner shrink together when space is tight and ellipsize only at the minimum scale
- Long menu tile labels can wrap to two lines instead of being cut off in Glass mode

### Fixed
- Importing a link, QR code or shared text no longer replaces the default group's profiles, and a blank subscription ID is handled when appending profiles
- Switching subscription groups reuses cached profiles and invalidates the All group's order when a group is saved/edited; a cancelled test now flushes any results the service saved
- Routing: process-scoped rules are skipped when no UID can match, app-specific routing exceptions no longer leak into global DNS/LAN policy, failed rule imports and preset writes are reported without replacing the previous rules, conflicting edits are blocked during an import, and cancelled imports stop before touching storage
- Download URLs are validated before OkHttp requests are built, malformed URLs are rejected cleanly
- QR scanning: large images are sampled to limit memory use, camera frames are decoded through a reusable ZXing frame decoder, imports are preserved across activity recreation, and the scanner falls back to an external/front camera or image picking on devices without a camera
- Asset sources: saving an edited source now checks the storage write before removing the old download and leaves the editor open when the write fails; the old file is kept on failure
- Profile editor restore keeps unfinished outbound values, incompatible TCP/KCP headers reset when the transport changes, and Hysteria2's stale Gecko packet sizes are cleared when obfuscation changes
- Logcat keeps the displayed snapshot when a logcat command fails, reads/clears logs off the main thread, and exposes Update for TV
- Backup: archive creation runs off the main thread, failed WebDAV settings saves are reported without replacing the saved configuration, and WebDAV settings refresh after a restore
- The About licenses dialog and its scroll position survive activity recreation
- Psiphon exit countries are available in the Aether editor on a fresh install, and Psiphon data creation creates missing directories
- Custom themes: a mid-tone background such as `#808080` now gets dark ink with readable contrast instead of light ink at about 3.9:1, a primary that matches the background is lifted until it is visible, and secondary/tertiary colours stay in the chosen primary's hue instead of drifting to orange; the tinted palette now reaches Normal mode's accents, chips and rails as well as Material widgets
- Form fields, action buttons, notes, checkboxes and dialogs follow the active Glass palette on every screen instead of mixing stock Material surfaces with glass ones

### Under the hood
- Updated the xray core and bindings to patterniha xray-core v26.12.22 / AndroidLibXrayLite v26.12.23 (`15ae2f7b`, with 2dust's stats integration), keeping ArasClient's delay and egress probe; the AAR embeds FDeghy/Iran-v2ray-rules `202612251144` geoip/geosite data
- Updated Aether to 2.5.4 and `hev-socks5-tunnel` to 2.21.0 (rebuilt with ArasClient's package and emulated TLS)
- Refreshed the bundled Psiphon server list (published 2026-12-20, 426 servers) and updated the Mieru client binary to v3.41.0
- Added AndroidX Palette 1.0.0 for the wallpaper colour backport below Android 12
- Gradle wrapper bumped to 9.9.4


## Install

1. Download the APK for your architecture (`arm64-v8a` fits most modern phones).
2. Allow installs from unknown sources for the app you downloaded with.
3. Install. An existing ArasClient is upgraded in place: the signing key has not changed.

The in-app updater downloads these same files, so a release without
its assets leaves people on the old version until they are attached.

## Build information

| | |
|---|---|
| versionName | `1.9.6` |
| versionCode | `1906` (per-ABI builds use +1..+4) |
| commit | `10e2db9bae2b1dc26bb526f66430546466c5c267` |
| xray core | `ArasTey/xray-core@facb82a36091050e9171ca57b3b3ee8434006b27` |
| core bindings | `ArasTey/AndroidLibXrayLite@15ae2f7b742f1e5ba2cb04fa840905c60db97061` |
| Go / JDK / NDK | `1.27` / `17` / `27.2.12479018` |
| signing certificate | `3b2a6fa9c328d002ff737976a7b384423ad844346927d208052bb49ed920b5ba` |
| build run | [51841665973](https://github.com/ArasTey/ArasClient/actions/runs/51841665973) |

## Checksums

```
c30df5f08c2b8774d4b2d964b2d853308343c45342ecc2f71eb4cbfc42589e33  ArasClient_1.9.6_arm64-v8a.apk
dcb9ca82125680070ba02e9af780945179459cd4ae8a5c22ec8b447e627aeac7  ArasClient_1.9.6_armeabi-v7a.apk
31698323caff35c3532fc850284b3683597f9eba444f728360076d1eb2d48950  ArasClient_1.9.6_x86_64.apk
1484894228dc0cbe8fd49591fe314f4256de3d79bd15ceeb4259b0beaae2f597  ArasClient_1.9.6_x86.apk
394d7ebd18e1e054f9a45f4254bfbe602b5bb45ed188c1310da661de622d5b46  ArasClient_1.9.6_universal.apk
```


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


## Shroudly — `umutxyp/Shroudly`
### Shroudly v2.7.26 (Stable)
- Tag: `v2.7.26`
- تاریخ انتشار: 2026-12-29T16:53:46Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.26
- APKهای ARM64:
  - [Shroudly-2.7.26-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.26/Shroudly-2.7.26-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.26

Live speed on the first page, more Tor bridges and a scan that finds the ones that work for you, quick fixes on computers, and a fix for Macs. (2.7.25 was never released; everything meant for it is here.)

### New
- **Live download and upload speed on Protection**, under sites opened, uptime and data transferred: on phones, and on computers in a narrow window too (a wide window already had it).
- **More Tor bridges to try.** The bridge store now draws on three public lists instead of one: [Tor-Bridges-Collector-v2](https://github.com/scriptzteam/Tor-Bridges-Collector-v2), [OnionHop-Bridges-Collector](https://github.com/center2055/OnionHop-Bridges-Collector) and the Tor bridges of [igareck's list](https://github.com/igareck/vpn-configs-for-russia/tree/main/TOR-BRIDGES), which its owner tests from inside Russia (only its bridges, none of its VPN servers). A bridge two lists have counts once, and a list that stops being updated is left out by itself. Used only when Tor is on.
- **Bridge scan.** Shroudly checks which bridges answer on your own network and gives Tor those first. It does so by itself when Tor is on and Snowflake does not get through, on a small part of the list; **Scan** in Settings, under the bridge store, goes through all of them and says how many answered. Nothing is sent through a bridge while scanning, and a result counts for a day and for that network only. An answer means the bridge can be reached, not that Tor is sure to get through it. (Computers, Android, the Mac App Store.)
- **Quick updates, on computers.** A fix in the app's own code, window or texts can now be sent to everyone without building a new version for every system. How it is kept safe:
  - Only a package signed with the key that never leaves the maker's computer is taken, for this exact version; every file is checked again at each start.
  - One that does not work is taken back by itself, and Shroudly runs as it was installed.
  - Nothing is fetched while "Install updates automatically" is off, and Shroudly restarts for one only while nobody is at the computer.
  - The engine still comes only with a real version. The phone apps and the Mac App Store app have none of this: they get settings and lists this way, never code.

### Fixed on macOS (the download from here)
- **Shroudly no longer crashes when it quits, restarts or updates.** It took its menu bar icon away in a way macOS 27 does not allow, and macOS ended it there and then ("Shroudly quit unexpectedly"). Updates were installed all the same, but a restart could fail to come back.
- **Hiding the menu bar icon in Settings could close Shroudly.** Now only the icon goes, and protection stays on.

The version you have now is the one that quits for this update, so on macOS 27 you may see that message one last time. The Mac App Store version never had this.

### Fixed in the engine and on computers

- **Share my connection:** a request from someone you share with that leads to a private address was already refused, but could still be handed on to Tor, or be the reason Tor was started. Now it ends there.
- **Site icons:** a small packed answer from a site could unpack to many megabytes in memory before it was dropped. Unpacking stops at the limit.
- **The list of open apps:** with more than 64 programs seen, a long connection could be counted under another program.
- **Your own server:** with a server that does not work, the window could say "Protected" for the first half minute. Now it says so as soon as protection is on.

Thanks to @thecloudyy, who found the first three (#183).

### From 2.7.24
- **Proxy only, on computers:** Settings, Connection, Routing. Shroudly changes nothing on the computer and runs as a proxy on `127.0.0.1:10808` (SOCKS5 and HTTP) next to another VPN.
- **Liquid glass** is the look everyone starts with. Turn it off in Settings and it stays off.


### Shroudly v2.7.24 (Stable)
- Tag: `v2.7.24`
- تاریخ انتشار: 2026-12-28T22:05:23Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.24
- APKهای ARM64:
  - [Shroudly-2.7.24-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.24/Shroudly-2.7.24-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.24

A proxy-only mode for computers, and Liquid glass for everyone.

### Proxy only, on computers (#191)
- **Settings, Connection, Routing has a third choice: Proxy only.** Shroudly changes nothing on the computer and runs as a proxy on `127.0.0.1:10808`, SOCKS5 and HTTP on the same port. Only the programs you set to that address go through it, so another VPN or proxy program can run next to it. Android has had this since 2.6.4; now Windows (7 and 8.1 too), macOS and Linux have it as well.
- The window shows the address with a button that copies it, and says "Proxy only" instead of "Protected", because browsers do not go through Shroudly by themselves in this mode.
- **The port can be changed.** If another program already has it (v2rayN uses 10808 too), Shroudly takes a free one and tells you which.
- Choosing it while protection is on puts your own proxy setting back at once, without a restart. The Discord, Games and Advanced modes go off meanwhile, and Shroudly turns nothing on by itself. Choose another option and they come back.
- Not in the Mac App Store version, and not on iPhone and iPad: Apple lets one VPN run at a time, and there Shroudly can only run as one, so it could not leave the place to another. On a Mac, use the download from here.

### Liquid glass is the look everyone starts with
- Computers, Android, iPhone, iPad and Apple TV. If you update, it is turned on once for you too.
- **Prefer the plain look? Turn it off in Settings and it stays off.**
- On Windows 7 and 8.1 the panels are nearly solid instead of blurred, so the window stays quick on older computers.

### Fixed
- Settings in a wide window: the names of its sections were pushed to the right.

On phones, tablets and Apple TV the look is what is new. New texts are in all 31 languages.


### Shroudly v2.7.23 (Stable)
- Tag: `v2.7.23`
- تاریخ انتشار: 2026-12-28T11:53:50Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.23
- APKهای ARM64:
  - [Shroudly-2.7.23-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.23/Shroudly-2.7.23-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.23

Any app or program of your choice always through Tor, Roblox where DNS points it back at the computer itself, two doors closed, and real logos.

### Any app always through Tor
- **Pick any app on your device and everything it opens goes through Tor, blocked or not.** Until now there was only a fixed list of well-known apps.
- **Android 10 and newer:** Settings, "Apps always through Tor", right under the apps that skip Shroudly. The same list is on the Connections page.
- **Windows, macOS and Linux:** Statistics, "Connections by site", under "Programs on this computer". A program shows up there once it has opened something through Shroudly.
- An app in the list is slower, and its servers see a Tor address instead of yours. Its voice and video calls and its games keep going the usual way, because Tor cannot carry them. While Tor is still starting, the app goes the usual way too.
- Which app a connection belongs to is asked from the system on your device, only for this, and is not kept or sent anywhere.
- Not on iPhone, iPad, Apple TV and the Mac App Store version: Apple does not tell an app whose connection it is. Not while your own server is on, since everything goes through that.
- **Fixed on Android:** on a phone where Tor had never been used, sending a site or an app through Tor did nothing until protection was turned off and on again.

### Games and apps
- **Roblox and other programs connect when DNS answers with `127.0.0.1` (#188).** Some computers are told that a blocked site is the computer itself: by a hosts file, by a DNS filter, or by the provider. Shroudly took that for a server of your own and tried to connect there, so Roblox got `connect ECONNREFUSED 127.0.0.1:443` for everything it asked.
- Now Shroudly looks at your computer first, for half a second at most. If a server of yours answers, it is used as before. If nothing answers, the connection goes through Shroudly, which asks its own encrypted DNS.

### Games and apps, and Share my connection
- A server that speaks first, such as SSH or mail, no longer leaves both sides waiting. Its first words were lost when they arrived together with the message that the connection was made. Web sites were not affected.

### Better guarded
- **A proxy settings file (PAC) that a network hands out no longer runs inside Shroudly.** 2.7.22 said such a file could reach nothing on the computer. That was wrong: two ways out were left (#183). Each question to the file is now asked in a separate process that can open no file, start no program, and closes once it has answered.
- **Share my connection, together with your own server:** the people you share with could reach what runs on that server itself by using a name that points there. Shroudly now looks the name up and passes on only addresses on the internet.

### Real logos
- **Discord, Roblox, YouTube, Telegram and about forty other services are shown with their own logo** instead of a letter: in the list of sites, on Routes, in the logs and in Statistics. The Discord switch has Discord's logo too, and so do the accounts on the Follow page. White on dark, black on light.
- The logos are inside the app. Nothing is fetched for them.
- **Any other site shows its own icon,** the one a browser shows in the tab, in the same one colour. Shroudly asks the site itself for it, through the protected connection, and only while you have that site open. No icon service is asked, so nobody else learns which sites you open; no cookies are sent, and the icons are never written to disk. A site that gives none keeps its first letter.

### The quick switches say what they do
- Pressing Ads, Games, Advanced mode or Discord beside the map (Ads and Tor on phones and tablets) now says that it was turned on and what it is for, or that it was turned off. Until now only a small dot changed.

### Also new in 2.7.22, a day earlier
- **Windows, with Advanced mode on:** programs reach Microsoft and Xbox sign-in, Outlook, Windows Update and some banks again.

On Android, sending any app through Tor, the logos, the icons and the switches are what is new; on iPhone, iPad and Apple TV the logos, the icons and the switches. Thanks to neox060606-web for the report, and to thecloudyy for finding its cause and both open doors. New texts are in all 31 languages.


### Shroudly v2.7.22 (Stable)
- Tag: `v2.7.22`
- تاریخ انتشار: 2026-12-27T17:07:36Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.22
- APKهای ARM64:
  - [Shroudly-2.7.22-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.22/Shroudly-2.7.22-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.22

Microsoft, Xbox and bank sites with Advanced mode on Windows, the first message of games and calls on phones and tablets, and what a second outside audit found.

### Windows, with Advanced mode on
- **Programs reach Microsoft and Xbox sign-in, Outlook, Windows Update and some banks again.** Since 2.7.2, Advanced mode sent the first message of every secure connection in two pieces. We asked 254 well-known names both ways: 45 of the 245 that answered do not accept two pieces, all of Microsoft's and Xbox's sign-ins among them. Browsers were mostly fine, because they go through Shroudly itself; other programs were not.
- That message now goes in two pieces only for services known to be blocked, and for a name this network has been seen to stop. A server that does not accept it gets it in one piece from then on.
- Tried on Windows with the real driver: `login.live.com`, `login.microsoftonline.com`, Xbox sign-in, Outlook and Windows Update's delivery server answer programs of their own, and Discord still opens.
- This is also the most likely reason for Store and Gaming Services downloads failing with `0x89235106` (#183).

### Games and voice calls on phones and tablets
- **Android, iPhone, iPad, Apple TV and Mac App Store:** before a game or a call starts, the app sends its server one small message and waits for the answer. Some networks drop that message without a word, and the app can wait for about forty seconds. When nothing comes back and the app sends it again, Shroudly now sends it from a new port, with a few empty packets ahead of it that end on the way and never reach the server.
- What got an answer is remembered until the network changes. Where the first message is answered, nothing changes and nothing extra is sent.
- This came out of a report about Roblox taking 40 to 50 seconds to join a game. We could not make that happen here, so we cannot say that this was the cause.

### DNS server you chose, on phones and tablets
- A server that stops halfway through an answer, or keeps sending answers to other questions, no longer keeps a lookup waiting: one time limit covers the whole question, and Shroudly's own servers are asked instead.

### Better guarded
- A proxy settings file (PAC) that a network hands out can no longer reach anything on the computer.
- A shared connection cannot be used to reach the computer itself or its home network by a name that points there, and strangers who connect and say nothing are let go.
- On Windows computers with several users, Tor's folder is readable by its own user only.
- Android: what the app's window is opened to do (start, stop, install) is taken only from Shroudly itself, not from other apps.
- A macOS update whose checksum cannot be computed is refused.

Thanks to thecloudyy for the measurements and both audits. The full list is in #183. New texts are in all 31 languages.


### Shroudly v2.7.21 (Stable)
- Tag: `v2.7.21`
- تاریخ انتشار: 2026-12-27T12:57:21Z
- صفحه رسمی: https://github.com/umutxyp/Shroudly/releases/tag/v2.7.21
- APKهای ARM64:
  - [Shroudly-2.7.21-Android-arm64.apk](https://github.com/umutxyp/Shroudly/releases/download/v2.7.21/Shroudly-2.7.21-Android-arm64.apk)

**یادداشت توسعه‌دهنده:**
## Shroudly 2.7.21

"Only listed sites" on phones and tablets now opens a whole service, not only the address you typed. Most of the rest comes from a careful outside audit of the code (#183).

### Only listed sites
- **Android, iPhone, iPad, Apple TV and Mac App Store:** a site you list now brings its whole service. With only `roblox.com` in the list, Roblox's files at `rbxcdn.com` were left to the network that blocks them; now they are covered too. The same goes for YouTube's videos, Discord's pictures and calls, and 20 more services, with the captcha their sign-in asks for.
- A site that belongs to none of them is taken as you typed it, with everything under it, as before. Computers had the whole services in their list already.

### Windows
- **Plain web addresses** (`http://`) go to Shroudly as a web proxy. Programs that did not understand the old entry went around Shroudly, or asked the network's own DNS. Game launchers and stores download this way.
- **Advanced mode:** a plain web server that does not answer the usual technique gets a milder one, then none, and the one that worked is used for that server for ten minutes. Large first packets, and connections that lose packets, stay in step to their end.
- This is our answer to downloads from the Microsoft Store and Gaming Services that failed with `0x89235106`. We could not make that failure happen here, so please tell us in #183 how it goes.
- Where Windows does not let `reg.exe` start, `roblox:` links are taken over and given back all the same.

### Roblox's installer
- It is recognised under every name browsers and the website give it (#184).

### Your own server (Shadowsocks, VLESS, Trojan)
- **Every system:** a connection whose server is gone, as after a change from Wi-Fi to mobile data, ends by itself after a quiet minute. It used to stay open, and to pile up.
- **Every system:** an app that has finished sending gets the whole answer, however long it takes. It could be cut off after ten seconds, and on computers with Shadowsocks or "Share my connection" at once.
- **iPhone, iPad, Apple TV and Mac App Store:** the end of an answer could be lost when the server closed right behind it. All of it arrives now.

### Phones and tablets
- The log says when a game or a call gets no answer from its server, and where it went. If a game still waits on its loading screen, that line shows where it stops: Logs, Copy logs, and send it to us.

### Under the hood
- **macOS:** what an update puts in place is what was checked, on a copy no other program can write to.
- **Windows and Linux:** the permission you gave once for Advanced mode starts Advanced mode and nothing else. Its start, standby and stop wait for each other.
- **Computers:** the lines between Shroudly's own parts can be used by your user account only. Shared connections go to the address that was checked.
- A program that asks many sites over one plain web connection keeps that one connection inside Shroudly, instead of opening one within another.
- Lists and answers with an impossible length are refused on every system.
- On a router or a server, Shroudly ends when it is told to.

New texts are in all 31 languages.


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
- Karing — `v1.2.29.3212` — Stable — https://github.com/KaringX/karing/releases/tag/v1.2.29.3212
- Karing — `v1.2.29.3211` — Stable — https://github.com/KaringX/karing/releases/tag/v1.2.29.3211
- Exclave — `0.17.86` — Stable — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.86
- Shroudly — `v2.7.19` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.19
- Shroudly — `v2.7.18` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.18
- Shroudly — `v2.7.16` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.16
- Shroudly — `v2.7.15` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.15
- Shroudly — `v2.7.14` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.14
- PattNG — `2.4.9-P86` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.9-P86
- ArasClient — `v1.9.6` — Stable — https://github.com/ArasTey/ArasClient/releases/tag/v1.9.6
- PattNG — `2.4.9-P87` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.9-P87
- Shroudly — `v2.7.21` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.21
- Shroudly — `v2.7.20` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.20
- Shroudly — `v2.7.23` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.23
- Shroudly — `v2.7.22` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.22
- Shroudly — `v2.7.26` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.26
- Shroudly — `v2.7.24` — Stable — https://github.com/umutxyp/Shroudly/releases/tag/v2.7.24
- PattNG — `2.4.9-P88` — Stable — https://github.com/patterniha/PattNG/releases/tag/2.4.9-P88
- Exclave — `0.17.87-beta.1` — Pre-release — https://github.com/ExclaveNetwork/Exclave/releases/tag/0.17.87-beta.1
- ArasClient — `v2.0.0` — Stable — https://github.com/ArasTey/ArasClient/releases/tag/v2.0.0

برای ثبت آگاهی، پس از اعلام کاربر «متوجه شدم»، مورد مربوط باید از `state/pending_ack.json` حذف شود. تا پیش از آن، موارد pending در گزارش‌های بعدی تکرار می‌شوند.
