# ScreenMapTool v0.0.1

Android 画面采集与按键映射工具（Windows x64）。

本仓库只分发**用户运行所需的文件**，不包含源码。源码维护在私有仓库中。

## 下载

| 文件 | 说明 | 位置 |
|---|---|---|
| `ScreenMapTool-Environment-v1-win64.zip` | 运行环境（Qt / FFmpeg / adb / scrcpy，约 175 MB） | [Release v0.0.1](https://github.com/2eit/ScreenMapTool/releases/download/v0.0.1/ScreenMapTool-Environment-v1-win64.zip) |
| `ScreenMapTool-v0.0.1-app-win64.zip` | 应用包（主程序，本仓库内） | `ScreenMapTool-v0.0.1-app-win64.zip` |
| `SHA256SUMS-v0.0.1.txt` | 全部产物的 SHA256 | 本仓库内 |

> 环境包含多个超过 100 MB 的 FFmpeg 动态库，超过 Git 单文件限制，因此单独放在 Release 资产里，不放进仓库。

## 安装

1. 把环境包解压到普通本地目录（例如 `D:\ScreenMapTool`）。
2. 把应用包解压到同一个目录，覆盖同名文件。
3. 手机上打开「USB 调试」，连上电脑并允许调试授权。
4. 运行 `ScreenMapTool.exe`。

首次运行后会生成 `data\` 目录，配置都保存在里面；卸载直接删除整个目录即可。

## 快捷键

- `F9` 开关映射
- `F7` 开关映射编辑

## 功能范围

包含：安卓画面采集（scrcpy / ADB）、实时画面显示、鼠标 / 手柄按键映射到安卓触摸（点击、摇杆、WASD、滑动、宏）、映射编辑器、全局热键。

不包含：目标检测 / YOLO / ONNX / TensorRT、视觉锁定、FOV、移动控制、PC 本机画面采集、罗技驱动后端。

## 校验

```powershell
Get-FileHash .\ScreenMapTool-Environment-v1-win64.zip -Algorithm SHA256
Get-FileHash .\ScreenMapTool-v0.0.1-app-win64.zip -Algorithm SHA256
```

与 `SHA256SUMS-v0.0.1.txt` 对比即可。

## License

MIT，见 [LICENSE](LICENSE)。本项目与 Ultralytics YOLO 无关，不包含任何模型权重。

---

# ScreenMapTool v0.0.1 (English)

Android screen capture and input mapping for Windows x64.

This repository ships **runtime files only**; source code lives in a private repository.

## Download

1. Environment package (Qt/FFmpeg/adb/scrcpy, ~175 MB) — Release asset:
   https://github.com/2eit/ScreenMapTool/releases/download/v0.0.1/ScreenMapTool-Environment-v1-win64.zip
2. Application package: `ScreenMapTool-v0.0.1-app-win64.zip` (in this repository)
3. Checksums: `SHA256SUMS-v0.0.1.txt`

The environment package is a Release asset because it contains FFmpeg DLLs larger than GitHub's 100 MB per-file limit.

## Install

1. Extract the environment package into a normal local folder.
2. Extract the application package into the same folder.
3. Enable USB debugging on the phone and authorize the PC.
4. Run `ScreenMapTool.exe`.

## Scope

Included: Android capture (scrcpy/ADB), live preview, mouse/gamepad mapping to Android touch, mapping editor, global hotkeys.

Not included: detection / YOLO / ONNX / TensorRT, visual lock, FOV, movement control, PC-local capture, Logitech driver backend.

## License

MIT, see [LICENSE](LICENSE).
