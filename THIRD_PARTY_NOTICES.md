# Third-Party Notices — ScreenMapTool

ScreenMapTool bundles the following runtime components. Their licenses remain
with their respective projects.

## Qt 6

- Project: https://www.qt.io/
- License: LGPL-3.0 / commercial
- Files: `runtime/bin/Qt6*.dll`, `platforms/`, `styles/`, `imageformats/`

Qt 6 is used under the LGPL-3.0. Source and license information:
https://www.qt.io/licensing/open-source-lgpl-obligations

## FFmpeg

- Project: https://ffmpeg.org/
- License: LGPL-2.1-or-later (this build is the shared GPL package; see the
  bundled FFmpeg license files if present)
- Files: `runtime/bin/avcodec-*.dll`, `avutil-*.dll`, `swscale-*.dll`

FFmpeg is used only for H.264 decoding. No FFmpeg source is modified.

## scrcpy

- Project: https://github.com/Genymobile/scrcpy
- License: Apache-2.0
- Files: `runtime/scrcpy/scrcpy-server-v5.0.1`, `runtime/scrcpy-client/`

`scrcpy-server` is executed on the connected Android device through adb.

## Android SDK Platform-Tools (adb)

- Project: https://developer.android.com/tools/releases/platform-tools
- License: Android SDK license
- Files: `runtime/adb/adb.exe`, `AdbWinApi.dll`, `AdbWinUsbApi.dll`

## Microsoft Visual C++ Runtime

- Project: https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist
- Files: `redist/vc_redist.x64.exe` (optional installer)

## Icons

The ScreenMapTool icon is an original asset created for this project.
