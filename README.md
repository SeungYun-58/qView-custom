# qView-custom

한국어 | [English](README.en.md)

오픈 소스 이미지 뷰어 [qView](https://github.com/jurplel/qView)를 더 편하게 쓸 수 있도록 수정한 버전입니다.

## 다운로드

- [Windows용 실행 파일 받기 (Google Drive)](https://drive.google.com/file/d/1PS0BXmI-iNdj3i6JNI6JhGZuGB0qGBfe/view?usp=sharing)

## 출처 및 라이선스

- 원본 프로젝트: [jurplel/qView](https://github.com/jurplel/qView) (공식 사이트: <https://interversehq.com/qview/>)
- 이 저장소는 qView 7.0 소스를 기반으로 수정한 비공식 버전이며, 원작자와는 관련이 없습니다.
- 원본과 동일하게 [GPLv3](LICENSE)로 배포됩니다.

## 원본과 다른 점

- 창 안의 이미지를 마우스로 잡고 끌면 창이 이동합니다.
  - 이미지 자체를 움직이려면 `Ctrl` + 드래그를 사용합니다.
- 스크롤 동작 방식에 다음/이전 이미지가 보이도록 하는 기능을 추가했습니다.
- 설정 창에서 한국어로 번역되지 않던 부분을 번역했습니다.
- 일부 설정의 기본값을 변경했습니다.
- 마지막 페이지 이후에 첫 페이지로 돌아갈지 선택할 수 있는 설정을 추가했습니다.

## 실행 파일 만드는 방법 (Windows)

아래 명령은 PowerShell 기준이며, Qt 6.8.3 + MinGW 13.1.0 조합으로 확인했습니다.

### 1. 준비물

- [CMake](https://cmake.org/download/) 3.16 이상
- Python 3 (Qt 설치 도구인 `aqtinstall` 실행용)
- Qt 6, MinGW, Ninja — 아래 명령으로 `C:\Qt`에 설치합니다.

```powershell
pip install aqtinstall
aqt install-qt windows desktop 6.8.3 win64_mingw -O C:\Qt
aqt install-tool windows desktop tools_mingw1310 -O C:\Qt
aqt install-tool windows desktop tools_ninja -O C:\Qt
```

Qt 공식 온라인 설치 프로그램으로 같은 구성 요소를 설치해도 됩니다.

### 2. 빌드

저장소 폴더에서 실행합니다. `PATH` 설정은 현재 PowerShell 창에만 적용됩니다.

```powershell
$env:PATH = "C:\Qt\6.8.3\mingw_64\bin;C:\Qt\Tools\mingw1310_64\bin;C:\Qt\Tools\Ninja;$env:PATH"

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:\Qt\6.8.3\mingw_64
cmake --build build --parallel
```

빌드가 끝나면 `build\qView.exe`가 만들어집니다. 이 파일은 Qt DLL이 없으면 실행되지 않으므로 다음 단계가 필요합니다.

### 3. 배포용 폴더 만들기

`windeployqt`가 실행에 필요한 Qt DLL, 플러그인, MinGW 런타임을 실행 파일 옆에 모아 줍니다.

```powershell
New-Item -ItemType Directory -Force bin\qView
Copy-Item build\qView.exe bin\qView\
windeployqt --release --compiler-runtime bin\qView\qView.exe
```

이제 `bin\qView` 폴더를 통째로 다른 PC에 복사하면 Qt 설치 없이 `qView.exe`를 실행할 수 있습니다.

### 4. 압축 (선택)

```powershell
Compress-Archive -Path bin\qView -DestinationPath qView-custom-win64.zip
```
