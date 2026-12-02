# qView-custom

English | [한국어](README.ko.md)

A modified version of the open-source image viewer [qView](https://github.com/jurplel/qView), tweaked to be more comfortable to use.

## Download

- [Download the Windows executable (Google Drive)](https://drive.google.com/file/d/1PS0BXmI-iNdj3i6JNI6JhGZuGB0qGBfe/view?usp=sharing)

## Origin and License

- Original project: [jurplel/qView](https://github.com/jurplel/qView) (official site: <https://interversehq.com/qview/>)
- This repository is an unofficial version based on the qView 7.0 source and is not affiliated with the original author.
- Like the original, it is distributed under the [GPLv3](LICENSE).

## Differences from the Original

- Dragging the image inside the window moves the window.
  - To move the image itself, use `Ctrl` + drag.
- Added a scroll behavior option that shows the next/previous image.
- Translated the parts of the settings window that were not translated into Korean.
- Changed the default values of some settings.
- Added a setting to choose whether to return to the first page after the last page.

## Building the Executable (Windows)

The commands below are for PowerShell and were verified with Qt 6.8.3 + MinGW 13.1.0.

### 1. Prerequisites

- [CMake](https://cmake.org/download/) 3.16 or later
- Python 3 (to run `aqtinstall`, the Qt installation tool)
- Qt 6, MinGW, Ninja — the commands below install them to `C:\Qt`.

```powershell
pip install aqtinstall
aqt install-qt windows desktop 6.8.3 win64_mingw -O C:\Qt
aqt install-tool windows desktop tools_mingw1310 -O C:\Qt
aqt install-tool windows desktop tools_ninja -O C:\Qt
```

You can also install the same components with the official Qt online installer.

### 2. Build

Run these from the repository folder. The `PATH` setting applies only to the current PowerShell window.

```powershell
$env:PATH = "C:\Qt\6.8.3\mingw_64\bin;C:\Qt\Tools\mingw1310_64\bin;C:\Qt\Tools\Ninja;$env:PATH"

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:\Qt\6.8.3\mingw_64
cmake --build build --parallel
```

When the build finishes, `build\qView.exe` is created. This file will not run without the Qt DLLs, so the next step is required.

### 3. Create a Distributable Folder

`windeployqt` gathers the Qt DLLs, plugins, and MinGW runtime needed to run the program next to the executable.

```powershell
New-Item -ItemType Directory -Force bin\qView
Copy-Item build\qView.exe bin\qView\
windeployqt --release --compiler-runtime bin\qView\qView.exe
```

You can now copy the whole `bin\qView` folder to another PC and run `qView.exe` without installing Qt.

### 4. Compress (Optional)

```powershell
Compress-Archive -Path bin\qView -DestinationPath qView-custom-win64.zip
```
