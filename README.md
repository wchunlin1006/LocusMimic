# LocusMimic · 位置模拟

**LocusMimic 是一款 Android 位置模拟工具。你可以为不同应用设置不同的位置，也可以录下一段真实行程，反复回放。**

[GitHub 下载](https://github.com/wchunlin1006/LocusMimic/releases/latest) · [LSPosed 下载](https://github.com/Xposed-Modules-Repo/com.locusmimic.app/releases/latest) · [更新日志](更新日志.md) · [Telegram](https://t.me/LocusMimic) · [English](#english)

## 功能亮点

- **同一部手机，不同应用不同位置**：为每个应用单独设置坐标和定位通道，支持 Android 系统、Google、华为、高德、百度和腾讯。
- **四种地图，随时选点**：在高德、百度、Google 地图和 OpenStreetMap 之间切换，按地名或坐标选点，分类收藏地点和路线。
- **路线规划与摇杆控制**：沿道路规划路线，为每个路点设置停留时间，到终点后折返或循环。也可以不设路线，直接用摇杆控制方向。
- **按场地生成跑道**：调整跑道大小、方向和圈数，分别设置配速与步频，还能模拟平滑起步、转弯减速。
- **回放行程或实时跟随**：按实地记录的速度重现沿途快慢和停留，也能让模拟位置沿你正在走的路线限速跟进。
- **卫星与基站模拟**：调节可见卫星数量和信号强度。4G/5G 基站可固定不变、随位置匹配，或随轨迹回放沿途记录。
- **蓝牙与 NFC 测试**：让指定应用扫描到模拟的蓝牙设备，或让手机实际发送低功耗蓝牙广播。还可用 NFC 标签链接测试应用跳转。
- **按场景自动启停**：在指定时段打开某个应用或页面时，自动启用预设位置或路线，离开时停止。

## 界面预览

<p align="center">
  <img src="docs/images/haibao.png" alt="LocusMimic 应用界面与功能概览" width="58%" />
</p>

## 合规说明

本项目仅用于合法、已授权的测试、开发调试、学习研究等场景。请勿将其用于绕过平台规则、虚假打卡签到、获取不当利益、干扰服务、侵犯他人权益或任何违法违规用途。使用前请确认你对目标设备、账号、应用和使用场景拥有合法授权，并自行承担使用后果。

---

## English

**LocusMimic is an Android location simulator. Give different apps different locations on the same phone, or record a real trip and replay it as often as you like.**

- **Per-app locations** · Set coordinates and location channels separately for each app. Choose from Android, Google, Huawei, AMap, Baidu and Tencent.
- **Four maps** · Switch between AMap, Baidu Maps, Google Maps and OpenStreetMap. Find places by name or coordinates and organise favourite places and routes.
- **Routes and joystick** · Follow roads, set the length of each stop, then loop or retrace the route. Use the joystick to explore freely.
- **Custom running tracks** · Fit a track to a field, choose the direction and lap count, and adjust pace and cadence independently. Simulate gradual starts and slower turns.
- **Replay or live following** · Reproduce recorded speed changes and stops, or have the simulated position follow your live trail at a capped speed.
- **Satellites and cell towers** · Vary satellite count and signal strength. Keep 4G/5G cells fixed, match them to the moving position or replay those recorded along a route.
- **Bluetooth and NFC** · Simulate scan results in selected apps, transmit real BLE advertisements or test how apps open links from NFC tags.
- **Automatic sessions** · Start a saved location or route when a specific app or screen opens during a chosen time window. Stop when you leave.

[GitHub releases](https://github.com/wchunlin1006/LocusMimic/releases/latest) · [LSPosed releases](https://github.com/Xposed-Modules-Repo/com.locusmimic.app/releases/latest)

### Terms of use

Use this software only for lawful, authorized testing, development, debugging, and research. Do not use it to evade platform rules, falsify attendance, obtain improper benefits, interfere with services, or infringe others' rights.
