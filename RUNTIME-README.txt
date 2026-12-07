ScreenMapTool Runtime
=====================

This folder contains the portable runtime for ScreenMapTool.

runtime\app\ScreenMapTool_core.exe   main application
runtime\bin\                         Qt 6 and FFmpeg runtime DLLs
runtime\adb\                         adb.exe and USB DLLs
runtime\scrcpy\                      scrcpy-server
runtime\scrcpy-client\               scrcpy client binaries
platforms\ styles\ imageformats\    Qt plugins

The application does not write to the registry. User data is stored in the
portable data\ directory next to the launcher.

If Windows reports a missing MSVC runtime, install:
redist\vc_redist.x64.exe

No monitoring, recording, model or personal profile is included.
