# mkRun

숫자 핫키와 키워드로 프로그램/폴더를 실행하는 윈도우 런처 (Win32 / C++17, 외부 라이브러리 없음)

## 빌드

**Visual Studio 2022**: `mkRun.sln` 을 열고 `Release | x64` 로 빌드 (결과: `bin\x64\Release\mkRun.exe`)

**CMake (MSVC / MinGW-w64)**

```
cmake -S . -B build
cmake --build build --config Release
```

## 구조

| 파일 | 역할 |
|---|---|
| `src/main.cpp` | 진입점, 트레이 아이콘, 전역 핫키 수신, 우클릭 메뉴 |
| `src/Launcher.*` | 200x30 입력 창 + 드롭다운 (키워드 / 핫키 계층 모드) |
| `src/Settings.*` | 설정 창 (숫자 핫키 / 키워드 / 프로그램 탭) |
| `src/Config.*`, `src/Json.h` | 설정 데이터 구조, JSON 로드/저장 |
| `src/Hotkey.*` | `Alt+Q` 문자열 <-> RegisterHotKey 변환 |
| `src/Util.*` | 문자열 변환, 시작프로그램 등록, 명령 실행, 아이콘 생성 |

설정 파일: `%APPDATA%\mkRun\settings.json`
