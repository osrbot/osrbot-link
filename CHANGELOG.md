# Release notes

[Product overview](README.md) · [简体中文](README_CN.md) · [Downloads](https://github.com/osrbot/osrbot-link/releases)

## OSRBOT Link 1.0.2

- Improved remote desktop input for Shift and Ctrl combinations, punctuation and the numeric keypad.
- Fixed missed single wheel steps and pointer jumps when connecting or disconnecting. Back and forward mouse buttons are now supported.
- In desktop mode, moving the pointer outside the LAN viewer's picture pauses keyboard and mouse input without stopping video. Click the picture to resume control.
- Windowed and fullscreen modes now use the same control area. Moving into the black bars or leaving the workspace releases input and cancels quick paste.
- Improved Shift+Esc handling and reduced the risk of stuck keys when USB writes stall.
- Ubuntu: fixed keypad decimal input and extra Num Lock toggles on X11. The DEB now includes the missing dependency declaration.
- Updated the Go runtime and networking libraries to include HTTP security fixes.

[Downloads / 下载](https://github.com/osrbot/osrbot-link/releases/tag/v1.0.2)

## OSRBOT Link 1.0.1

- Restarting LAN control invalidates pending connections from the previous session.
- Revoking control releases a remote drag without releasing locally held mouse buttons.
- Relative pointer movements within one frame are combined; stale movement is dropped after congestion.
- Updated Wails, Go and Gorilla WebSocket to include upstream security fixes.

[Downloads / 下载](https://github.com/osrbot/osrbot-link/releases/tag/v1.0.1)

## OSRBOT Link 1.0.0

Local USB keyboard and mouse control, optional video capture, trusted-LAN browser access and network sharing on supported systems.

- Native OSRBOT HID device selection, recovery and keyboard/mouse forwarding.
- Computer absolute mode and Android relative mode, with a consistent Shift+Esc exit.
- Optional capture-card video, device refresh, capture parameters, fit/fill/original/stretch and fullscreen.
- Compact draggable fullscreen toolbar and consistent menus and settings.
- Screenshots, recording and GIF export with timestamped filenames.
- ASCII command paste with preview, limits, speed selection, Stop and configurable Ctrl+Alt+V quick paste.
- LAN/WebRTC video with one-time pairing, explicit remote permission and concurrent local input.
- Independent network sharing, existing sharing-state recognition and target-side reachability display on supported systems.
- Chinese and English UI, system-following appearance and optional local diagnostic logs.

LAN streaming keeps the selected quality profile during idle periods; actual performance still depends on hardware and the network.

### Fixes in the current 1.0.0 download

- Capture exports are saved in order so overlapping saves do not discard recordings.
- Linux can recognize and disable active network sharing even when the Internet connection is unavailable or changes.
- Small wheel and touchpad scroll movements are preserved in LAN browser control.
- Browser input now forwards additional keys, including Num Lock, the context-menu key and F13-F24.

[Full release notes and installation reminders](docs/releases/v1.0.0.md) · [中文更新说明](docs/releases/v1.0.0_CN.md)

## 简体中文

1.0.0 支持本地键鼠共享、可选视频采集、局域网 WebRTC 控制与独立网络共享，提供可拖动工具栏、跟随系统外观、时间戳文件名、快捷粘贴与本地诊断日志。局域网串流在空闲期间保持所选画质模式。

当前 1.0.0 下载已修复录制文件重叠保存丢失、Linux 断网后共享状态识别与关闭、局域网小幅滚动丢失及扩展按键转发问题。

## Licensing records

Current and historical licensing records are available in [third-party notices](docs/third-party-notices.md).
