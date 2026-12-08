# 🌱 Plant Care Tamagotchi (화분 키우기 다마고치)

ESP32-C3 기반의 화분 키우기 다마고치입니다.
derdacavga(DSN Industries)님의 [Esp32-Tamagotchi](https://github.com/derdacavga/Esp32-Tamagotchi)를
기반으로, 다마고치(고양이) 컨셉을 화분 키우기로 전면 재설계했습니다.

A plant-growing tamagotchi built on ESP32-C3, based on
[Esp32-Tamagotchi](https://github.com/derdacavga/Esp32-Tamagotchi) by derdacavga (DSN Industries).
The original cat-tamagotchi concept was redesigned into a plant-care simulator.

---

## 📋 License

This project is licensed under **GPL-3.0**, inheriting the license of the original project.
이 프로젝트는 원본 프로젝트의 라이선스를 이어받아 **GPL-3.0**으로 배포됩니다.

- Original software: [Esp32-Tamagotchi](https://github.com/derdacavga/Esp32-Tamagotchi) (GPL-3.0)
- Display library: [DSN-Esp32C3-St7789](https://github.com/derdacavga/DSN-Esp32C3-St7789) (GPL-3.0)

3D 프린팅 케이스(STL)는 별도의 독립 창작물로, 소프트웨어 라이선스와 무관합니다.
The 3D-printed case (STL files) is an independent original design, separate from the software license.
- case:https://makerworld.com/en/models/3476394-potgotchi-diy-mini-game-plant-tamagotchi#profileId-3968646
---

## ✨ 주요 변경사항 / Key Changes

| 항목 / Item | 원본 / Original | 변경 후 / Changed |
|---|---|---|
| 스탯 체계 / Stats | Hunger, Happiness, Energy | Moisture, Sunlight, Growth |
| 생명 시스템 / Life system | Energy 기반 사망 | 신규 Vitality(생명력) 시스템 |
| 성장 표현 / Growth | 없음 | 5단계(씨앗→새싹→줄기→봉오리→꽃) |
| 그래픽 / Sprites | 고양이 애니메이션 | 화분 정지 이미지 + 이펙트(물방울/하트) |
| 상호작용 / Interactions | Feed, Play, Sleep, Clean | Water, Sunlight(미니게임), Clean, Love |
| 메뉴 / Menu | 6개 항목 | 4개 항목 (Sleep/Settings 제거) |

## 🛠 하드웨어 / Hardware

- ESP32-C3 개발보드 (Type-C) / ESP32-C3 development board (Type-C)
- 1.69인치 TFT LCD 디스플레이 (ST7789V3, 240×280, SPI) / 1.69" TFT LCD display (ST7789V3, 240×280, SPI)
- 1x4 버튼 모듈 / 1x4 button module

자세한 조립 가이드는 [제작 가이드 페이지](https://oddystudio.github.io/PotGotchi/)를 참고하세요.
See the [build guide](https://oddystudio.github.io/PotGotchi/) for full assembly instructions.

## 📦 라이브러리 / Library

디스플레이 라이브러리: [DSN-Esp32C3-St7789](https://github.com/derdacavga/DSN-Esp32C3-St7789)

## 🚀 시작하기 / Getting Started

**제작 가이드 · 펌웨어 자동설치 / Build guide · web installer:** https://oddystudio.github.io/PotGotchi/

가이드 페이지의 "펌웨어 자동설치" 버튼을 쓰면 아두이노 IDE와 라이브러리 설정 없이 바로 설치됩니다 (PC 크롬/엣지).
The "Auto-install firmware" button on the guide page installs it with no Arduino IDE or library setup (Chrome/Edge on a computer).

### 아두이노 IDE로 직접 올리기 / Upload with Arduino IDE

1. Arduino IDE에 ESP32 보드 패키지(`esp32` by Espressif Systems) 설치
2. 위 디스플레이 라이브러리 다운로드 및 설치
3. 라이브러리의 `src/User_Setup.h` 수정 (아래 표)
4. 이 저장소를 다운로드하고 `PotGotchi/PotGotchi.ino`를 Arduino IDE로 열기 (`.h`, `.cpp` 파일은 같은 폴더에 둡니다)
5. 보드를 `ESP32C3 Dev Module`로 설정 후 업로드

1. Install the ESP32 board package (`esp32` by Espressif Systems) in the Arduino IDE
2. Download and install the display library above
3. Edit `src/User_Setup.h` in the library (see the table below)
4. Download this repository and open `PotGotchi/PotGotchi.ino` (keep the `.h` and `.cpp` files in the same folder)
5. Select `ESP32C3 Dev Module` as the board and upload

**`User_Setup.h`** (`Documents/Arduino/libraries/DSN_Esp32C3_St7789/src/User_Setup.h`)

| 항목 / Item | 수정 전 / Before | 수정 후 / After |
|---|---|---|
| Panel type | `#define ST7789_1_30_LCD` | `// #define ST7789_1_30_LCD` |
| | `// #define ST7789_1_69_LCD` | `#define ST7789_1_69_LCD` |
| `TFT_HEIGHT` | 240 | 280 |
| `TFT_CS` | -1 | 1 |
| `TFT_DC` | 8 | 2 |
| `TFT_RST` | 5 | 3 |
| `TFT_MOSI` | 6 | 4 |
| `TFT_SCLK` | 4 | 5 |
| `TFT_BL` | 2 | 0 |

> 라이브러리 최신 버전은 패널 종류를 고르는 설정이 있고 기본값이 1.30인치입니다. 1.69인치로 바꾸지 않으면 화면이 20픽셀 밀려 두 화면이 겹친 것처럼 보입니다. PDF 가이드에는 이 단계가 빠져 있으니 위 표를 따라 주세요.
>
> Newer versions of the library select the panel type in `User_Setup.h` and default to the 1.30" panel. If you don't switch to 1.69", the picture shifts by 20 px and looks like two overlapping screens. The PDF guides predate this setting, so follow the table above.

---

Made with 🌱 based on an open-source foundation.
