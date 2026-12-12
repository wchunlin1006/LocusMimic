# LocusMimic（位置模拟）

[English below](#english)

LocusMimic·位置模拟 是一款面向 Android 11 及以上设备的定位调测工具。它支持地图选点、地点搜索、常用地点收藏、位置参数配置、位置与路径模拟，并可按所选运行模式向目标应用或系统定位链路提供测试位置。

本项目在 [noobexon1/XposedFakeLocation](https://github.com/noobexon1/XposedFakeLocation) 和 [auag0/HideMockLocation](https://github.com/auag0/HideMockLocation) 基础上继续改造，以满足个人需求

本项目仅用于合法测试、应用调试以及设备所有者明确授权的场景。

## 功能概览

- 支持按应用作用域、系统模式、Root 模式或 Mock Provider 模式执行定位测试。
- 支持多路点路径规划、自动或摇杆路径模拟、暂停、循环及路径收藏。
- 支持实时真实路径跟随、路径采集、自然速度变化、跑道不规则度及地图方向跟随。
- 支持 Hook 模式下的 4G/5G 基站模拟、环境扫描、地图匹配、数据库导入与模板管理。
- 支持按指定应用或 Activity 及每日时间范围配置自动启停。
- 支持地图选点、地点搜索、收藏地点和当前位置定位等功能。
- 支持对每个 Hook 应用独立设置坐标系、路径模拟方案与步频策略。
- 支持受管理地图服务及用户自有地图凭证。
- 支持可配置经纬度、精度、海拔、速度与随机偏移等位置参数。
- 支持四种定位模式：Hook模式、系统模式、Root模式 与 Mock Provider。

## 应用界面与功能概览

<p align="center">
  <img src="docs/images/haibao.png" alt="LocusMimic 应用界面与功能概览" width="58%" />
</p>

## 开发说明

本项目约 99% 的实现由 AI 辅助完成。维护者负责需求定义、代码审阅及实际测试。欢迎通过 Issues 提交 Bug 报告或功能建议；维护者将根据优先级和维护能力评估处理，不保证修复或实现（手动滑稽）。

## 定位模式与要求

| 模式 | 适用场景 | 要求 |
| --- | --- | --- |
| 应用模式 | 向选定的 LSPosed 作用域提供测试位置 | Root、LSPosed/Xposed，并启用模块及目标作用域 |
| 系统模式 | 测试系统定位链路 | Root、LSPosed/Xposed；仅在确有测试需要时启用 |
| Root 模式 | 通过 Root 服务执行定位测试 | Root 授权 |
| Mock Provider | 不使用 Root/LSPosed 的本地模拟备用方式 | Android 开发者选项中授予模拟位置信息应用权限；系统会标记模拟位置 |

四种模式同一时间只能启用一种，切换模式后建议重启设备。请只选择测试所需的最小作用域，避免勾选无关应用或系统组件。基站模拟当前仅支持 Hook 模式；其他能力受所选模式、授权和必要权限限制。

## 安装与使用

1. 从 [GitHub Releases](https://github.com/wchunlin1006/LocusMimic/releases/latest) 或 [LSPosed 模块仓库](https://github.com/Xposed-Modules-Repo/com.locusmimic.app/releases/latest) 下载与版本对应的 APK 并安装。
2. 使用应用 Hook 或系统 Hook 时，在 LSPosed 中启用 LocusMimic，并仅勾选需要测试的作用域。
3. 打开 LocusMimic，在地图上选点或通过搜索选择位置；按需调整位置参数。
4. 选择一种工作模式后点击“开始模拟”。
5. 结束测试后点击“停止模拟”；如目标应用未立即刷新，强制停止并重新打开该应用。

## 隐私与外部控制

地图显示、地点搜索、地址解析与路径规划会产生与所选地图服务相关的网络请求。请遵循相应地图服务的规则，并避免提交不必要的个人信息。

“允许外部广播控制”默认关闭。开启后，任何已安装应用或 `adb shell` 都可通过 Intent 开始/停止模拟或设置坐标；仅在你明确需要本地自动化时开启。接口与安全边界见 [docs/EXTERNAL_CONTROL.md](docs/EXTERNAL_CONTROL.md)。

## 发布与贡献

- [发布说明](docs/PUBLISHING.md)
- [发布流程](docs/RELEASE_PROCESS.md)
- [2.5.0 发布说明（正式版）](docs/RELEASE_NOTES_2.5.0.md)
- [2.4.0 发布说明（正式版）](docs/RELEASE_NOTES_2.4.0.md)
- [2.3.2 发布说明（正式版）](docs/RELEASE_NOTES_2.3.2.md)
- [2.3.1 发布说明（正式版）](docs/RELEASE_NOTES_2.3.1.md)
- [2.3.1-rc.1 发布说明（RC 预发布）](docs/RELEASE_NOTES_2.3.1-rc.1.md)
- [2.3.0 发布说明（正式版）](docs/RELEASE_NOTES_2.3.0.md)
- [2.3.0-rc.1 发布说明（RC 预发布）](docs/RELEASE_NOTES_2.3.0-rc.1.md)
- [2.2.1-rc.1 发布说明（RC 预发布）](docs/RELEASE_NOTES_2.2.1-rc.1.md)
- [2.2.0-rc.13 发布说明（RC 预发布）](docs/RELEASE_NOTES_2.2.0-rc.13.md)
- [2.2.0-rc.12 发布说明（RC 预发布）](docs/RELEASE_NOTES_2.2.0-rc.12.md)
- [2.1.1 发布说明](docs/RELEASE_NOTES_2.1.1.md)
- [2.1.0 发布说明](docs/RELEASE_NOTES_2.1.0.md)
- [2.0.6 发布说明](docs/RELEASE_NOTES_2.0.6.md)
- [2.0.5 发布说明](docs/RELEASE_NOTES_2.0.5.md)
- [2.0.4 发布说明](docs/RELEASE_NOTES_2.0.4.md)
- [2.0.3 发布说明](docs/RELEASE_NOTES_2.0.3.md)
- [2.0.2 发布说明](docs/RELEASE_NOTES_2.0.2.md)
- [变更记录](更新日志.md)
- [贡献说明](CONTRIBUTING.md)
- [上游改造说明](docs/FORK_CHANGES.md)
- [Telegram 频道](https://t.me/LocusMimic)

提交 Issue 时请提供设备/ROM、Android、Root 方案、LSPosed 版本、模块版本、作用域、复现步骤以及必要的 LSPosed 日志或 Logcat，并注意移除账号、地址与其他敏感信息。

## 合规说明

本项目仅用于合法、已授权的测试、开发调试、学习研究等场景。请勿将其用于绕过平台规则、虚假打卡签到、获取不当利益、干扰服务、侵犯他人权益或任何违法违规用途。使用前请确认你对目标设备、账号、应用和使用场景拥有合法授权，并自行承担使用后果。

## License 与上游归属

本项目遵循 [MIT License](LICENSE)。在 [noobexon1/XposedFakeLocation](https://github.com/noobexon1/XposedFakeLocation) 与 [auag0/HideMockLocation](https://github.com/auag0/HideMockLocation) 的基础上继续改造；请保留许可证和相应上游归属。

---

## English

LocusMimic is an Android 11+ location-testing tool. It provides map selection, place search, favourites, configurable location parameters, location and route simulation, and mode-dependent testing output for app scopes or system location paths. It is maintained as a personal fork of [XposedFakeLocation](https://github.com/noobexon1/XposedFakeLocation) and [HideMockLocation](https://github.com/auag0/HideMockLocation).

### Features

- Supports app-scope, system, Root, and Mock Provider modes according to the selected setup.
- Supports multi-waypoint route planning, automatic or joystick route simulation, pause, loop, and route favourites.
- Supports map selection, place search, favourite locations, and current-location positioning.
- Supports per-app coordinate systems, route-simulation profiles, and cadence strategies.
- Supports managed map services and user-provided map credentials.
- Supports configurable latitude, longitude, accuracy, altitude, speed, and random offset parameters.
- Provides four location modes: Application Hook, System Hook, Root, and Mock Provider.
- Supports real-route following and collection, natural speed changes, track irregularity, and heading-following maps.
- Supports 4G/5G cellular simulation in Hook mode, environment scanning, map matching, database imports, and reusable templates.
- Supports automatic start/stop rules for selected applications or activities and daily time windows, subject to authorization and required permissions.

### Development disclosure

Approximately 99% of this project was implemented with AI assistance. The maintainer is responsible for requirements, code review, and real-device testing. Bug reports and feature requests are welcome through Issues; they will be evaluated based on priority and maintenance capacity, and fixes or implementation are not guaranteed.

### Modes

- **Application Hook** — Root and LSPosed/Xposed are required. Simulated locations are supplied only to the selected app scopes.
- **System Hook** — Root and LSPosed/Xposed are required. Use only when testing system-framework or phone-service location paths.
- **Root** — Root authorization is required; availability depends on the device and selected capabilities.
- **Mock Provider** — No Root or LSPosed is needed, but Android developer options must authorize LocusMimic as the mock-location app. Android will mark the location as mocked.

Only one mode can be active at a time. Restarting the device after switching modes is recommended. Android 11 (API 30) or newer is required. The current APK supports `arm64-v8a`.

Download releases from [GitHub Releases](https://github.com/Xposed-Modules-Repo/com.locusmimic.app/releases/latest). Maintainers can refer to [docs/PUBLISHING.md](docs/PUBLISHING.md) for release and signing instructions.

Project updates and discussion: [Telegram channel](https://t.me/LocusMimic).

The optional external broadcast-control switch is off by default. When enabled, any installed app or `adb shell` can issue the documented local intents; see [docs/EXTERNAL_CONTROL.md](docs/EXTERNAL_CONTROL.md) before enabling it.

Use this software only for lawful, authorized testing, development, debugging, and research. Do not use it to evade platform rules, falsify attendance, obtain improper benefits, interfere with services, or infringe others' rights.
