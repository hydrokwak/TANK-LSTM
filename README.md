## 오른쪽 메뉴의 [Releases](../../releases) 버튼을 누르면<br>프로그램과 사용설명서를 받을 수 있습니다.

## Click the [Releases](../../releases) button in the right-hand menu<br>to download the program and the user manual.


# TANK-LSTM
Dr. Kwak's TANK Model Package is a Windows program that simulates runoff with TANK-LSTM, a serial tank model embedded in an LSTM. It builds basin networks from a map of Korea, uses built-in hourly rainfall and discharge data, and runs daily long-term, daily water balance and hourly flood event simulations. Korean/English UI; works offline.

곽박사 탱크모형팩은 직렬 탱크(TANK)모형을 LSTM 안에 넣은 TANK-LSTM으로 유역의 유출을 모의하는 윈도 프로그램입니다. 지도에서 유역을 고르면 소유역과 하도로 된 유역 네트워크를 자동으로 구성하고, 내장된 전국 1시간 강수량(1980년 이후)과 수위·유량자료(2000년 이후)로 입력 자료를 만듭니다. 1일 단위 장기간 모의와 물수지 모의, 1시간 단위 홍수사상 모의를 할 수 있고, 결과는 엑셀과 그림으로 저장합니다. 국문·영문 화면을 지원하며 인터넷이 없는 PC에서도 실행됩니다.

# 곽박사 탱크모형팩 (Dr. Kwak's TANK Model Package)

**한국어** | [English](#english)

유역평균강수자료와 유량자료를 기반으로 선택한 유역을 탱크(TANK)모형으로 학습하고, 학습한 모형으로 유출을 모의하는 윈도 프로그램입니다. 모의방식은 장기간 모의, 홍수사상 모의, 물수지 모의 가운데 고릅니다. 모든 설정에 기본값이 들어 있으므로 유역과 자료만 정하면 된다는 장점이 있습니다.

| 항목 | 내용 |
|---|---|
| 버전 | Version 0.9 |
| 실행 환경 | 윈도 10·11(64비트) |
| 화면 언어 | 국문, 영문 |
| 제작 | 기후에너지환경부 한강홍수통제소 곽재원, 인하대학교 사회인프라공학과 김수전 |

## 주요 기능

- **유역 네트워크 자동구성**: 지도에서 유역을 고르고 「유역망 자동구성」을 누르면 소유역, 하도, 합류점, 유출구가 만들어집니다. 내장된 한국의 유역도를 쓰거나, 가지고 있는 유역도와 하천망도(SHP)를 넣을 수 있습니다.
- **강수자료 생성**: 내장된 강우관측소 자료로 티센 유역평균강수량을 산정합니다. 10분, 1시간, 일, 월 단위로 만들 수 있습니다.
- **유량자료 확인**: 유역 안의 수위관측소를 찾아 내장된 1시간 수위·유량자료를 자동으로 넣습니다. 가지고 있는 유량자료 파일도 쓸 수 있습니다.
- **이상값 거르기**: 강수량과 유량에서 잘못된 것이 분명한 값을 찾아 결측으로 처리하고 그 목록을 보여 줍니다. 자료 파일은 고치지 않습니다.
- **모형 학습과 유출모의**: TANK-LSTM을 학습하고, 학습한 모형으로 정한 기간이나 홍수사상의 유출을 모의합니다.
- **결과 확인**: 수문곡선, 매개변수와 탱크 모식도, 평가함수, 연별·월별 물수지, 유황곡선을 화면에서 보고 엑셀, CSV, PNG 파일로 저장합니다.
- **화면 안내**: 어느 창에서나 「안내」(F1)를 누르면 화면의 부분마다 설명이 나옵니다.

## 모의방식

| 모의방식 | 계산 단위 | 탱크 | 하도추적 | 쓰임 |
|---|---|---|---|---|
| 장기간 모의(기본) | 1일 | 4단 | Muskingum | 분석 기간 전체를 이어서 모의 |
| 홍수사상 모의 | 1시간 | 2단(기본) 또는 3단 | Muskingum | 기준강수량(기본 60&nbsp;mm)이나 기준수위상승량(기본 1.0&nbsp;m)으로 고른 홍수사상을 모의 |
| 물수지 모의 | 1일 | 4단 | 하지 않음 | 표준유역마다 상류의 유출량을 더한 자연유출량을 산정 |

10분, 1시간 단위의 홍수예보 모의는 곽박사 저류함수모형팩을 이용해 주십시오.

## 모형

TANK-LSTM은 직렬 탱크모형을 LSTM 셀 안에 넣은 모형입니다. LSTM이 1단 탱크의 침투 계수(b1)와 아래 유출공의 높이(h11), 증발산 계수(kE, 장기간·물수지 모의)를 시각마다 정하고, 저류량과 유출량은 탱크모형의 식으로 계산합니다. 나머지 매개변수는 유역마다 고정합니다. 매개변수를 모두 고정한 탱크모형(F0)도 함께 계산하므로 두 모형의 결과를 비교할 수 있습니다.

학습은 유역의 매개변수를 보정하는 1단계와 신경망을 학습하는 2단계로 이루어집니다. 자료는 학습, 검증, 시험에 8:1:1로 나누어 사용합니다(장기간·물수지 모의는 시간 순서, 홍수사상 모의는 무작위).

하도추적에는 Muskingum 방법을 사용합니다. 하류 유역의 하도를 상류의 물이 들어오는 합류점마다 구간으로 나누고, 상류 구간부터 차례로 추적합니다(구간 분할 순차 하도추적). 구간의 K와 X는 상·하류에 유량자료가 있으면 자료에 맞추어 구합니다. 유량자료가 없으면 K는 유역면적 경험식이나 하도 길이로 구하고 X는 0.2로 둡니다.

## 내려받기와 설치

[Releases](../../releases)에서 하나를 골라 내려받습니다. 인터넷이 차단된 PC에서도 실행되며, 파이썬이나 다른 프로그램을 따로 설치할 필요가 없습니다.

| 파일 | 내용 | 크기 | 설치 후 크기 |
|---|---|---|---|
| `TankModelPackage_0.9_Setup.exe` | 정식버전 설치 파일 | 434&nbsp;MB | 약&nbsp;700&nbsp;MB |
| `TankModelPackage_0.9_Trial_Setup.exe` | 테스트용 버전 설치 파일 | 332&nbsp;MB | 약&nbsp;550&nbsp;MB |
| `TankModelPackage_0.9.zip` | 정식버전의 실행 파일, 소스코드, 예시 프로젝트, 사용설명서 | 567&nbsp;MB | 약&nbsp;800&nbsp;MB (압축을 푼 크기) |

- **설치 파일**: 실행하고 안내를 따릅니다. 관리자 권한은 필요 없습니다. 기본 설치 폴더는 `C:\Dr_KwaksTool\TankModelPackage`(테스트용 버전은 `C:\Dr_KwaksTool\TankModelPackage_Trial`)이고, 설치한 뒤 시작 메뉴에서 실행합니다.
- **ZIP**: 압축을 모두 푼 뒤 `1_실행파일\TankModelPackage\TankModelPackage.exe`를 실행합니다. 이 폴더의 파일은 따로 옮기지 않습니다.
- **윈도 보안 경고**: 실행 파일에 전자서명이 없어 SmartScreen 경고가 뜰 수 있습니다. 이때는 「추가 정보」 → 「실행」을 누릅니다.

## 빠른 시작

### 예시 열어 보기

1. 「파일」 > 「예시 프로젝트 폴더 열기(3_예시프로젝트)」를 누릅니다.
2. `예시_1일_장기간_섬강` 폴더의 `섬강_장기간.tkprj`를 엽니다. 테스트용 버전에서는 `예시_1일_장기간_서울시(너부대교)` 폴더의 `너부대교_장기간.tkprj`를 엽니다.
3. 학습 결과가 들어 있으므로 「수문곡선 확인」과 「평가 요약」을 바로 열어 봅니다.
4. 「모형 학습」에서 「빠른 학습」을 고르고 「계산 시작」을 눌러 전체 과정을 시험해 봅니다.

### 새 프로젝트 만들기

메인 창의 아이콘을 왼쪽부터 차례로 누릅니다. 끝낸 단계에는 「(완료)」가 표시됩니다.

1. **새 프로젝트**: 폴더와 이름을 정합니다. 설정, 자료, 결과가 이 폴더에 모입니다.
2. **프로젝트 설정**: 모의방식을 고릅니다.
3. **유역 네트워크**: 지도에서 유역을 고르고 「유역망 자동구성」을 누릅니다.
4. **강수자료 생성** 또는 **강수자료 확인**: 내장된 강수량자료로 유역평균강수량을 만들거나, 가지고 있는 자료를 고릅니다.
5. **유량자료 확인**: 유역마다 자동으로 고른 수위관측소의 유량자료를 확인합니다.
6. **모의기간 확인**: 학습, 검증, 시험으로 나눈 기간을 확인합니다. 홍수사상 모의에서는 **사상분리 확인**과 **홍수사상 확인**을 합니다.
7. **모형 학습**: 「계산 시작」을 누릅니다. 학습한 모형은 프로젝트에 저장됩니다.
8. **유출모의(예측)**: 학습한 모형으로 기간이나 사상을 정해 유출을 모의합니다.
9. **수문곡선 확인**, **매개변수 확인**, **평가 요약**에서 결과를 보고, **학습결과**로 엑셀을 엽니다.

화면 그림이 든 자세한 설명과 「따라하기」는 사용설명서에 있습니다. 「도움말」 > 「사용설명서 열기」로 엽니다.

## 정식버전과 테스트용 버전

| 항목 | 정식버전 | 테스트용 버전 |
|---|---|---|
| 학습 방법 | 전체 학습, 빠른 학습 | 빠른 학습 |
| 유역 네트워크 | 제한 없음 | 대권역 1개, 중권역 3개, 표준유역과 AI세부표준유역 5개까지 |
| 물수지 모의 | 가능 | 불가 |
| 실행 횟수·기간 | 제한 없음 | 제한 없음 |
| 홍수사상 예시 | 괴산군(비도교), 서울시(너부대교), 서울시(대곡교) | 같음 |
| 장기간 예시 | 섬강, 서울시(너부대교), 서울시(중랑교), 여주시(원부교), 홍천군(홍천교) | 서울시(너부대교) |
| 물수지 예시 | 섬강 | 없음 |
| 가상유역 예시 | 장기간, 홍수사상 | 같음 |

## 내장 자료

| 자료 | 내용 |
|---|---|
| 강수량 | 강우관측소 697곳의 1시간 자료(1980년～2026년 12월)와 10분 자료(2008년～2026년 12월) |
| 수위·유량 | 수위관측소 1,348곳(유량자료가 있는 곳은 632곳)의 1시간 자료(2000년～2026년 12월) |
| 유역 경계 | 대권역 21개, 중권역 117개, 표준유역 850개, AI세부표준유역 1,965개 |
| 하천망도 | 전국의 국가하천, 지방1급하천, 지방2급하천 |

강수량과 수위·유량은 기후에너지환경부, 한국수자원공사, 한국수력원자력 등이 관측한 자료입니다. 자료 기간은 관측소마다 다르며 결측은 채우지 않았습니다. 새 자료는 업데이트 파일(`TANK-LSTM_Update_날짜.exe`)을 실행하여 넣습니다.

한국 밖의 유역은 유역 네트워크의 「매뉴얼 입력」에 가지고 있는 유역도와 하천망도를 넣고, 가지고 있는 강수자료와 유량자료를 사용합니다.

## 입력 자료와 결과 파일

| 자료 | 형식 |
|---|---|
| 유역평균강수자료 | 엑셀(.xlsx). 시트 이름은 소유역 이름과 같게 하고, 열은 관측시각과 유역평균강수량(mm)입니다. |
| 수위-유량자료 | 표준양식 엑셀, 홍수통제소 RAW 자료(.dat), 댐 자료, 그 밖의 엑셀(관측시각, 수위(m), 유량(m³/s)). 형식은 자동으로 알아봅니다. |
| 유역도, 하천망도 | 셰이프파일(.shp). 좌표계 파일(.prj)이 함께 있어야 합니다. 「매뉴얼 입력」에서 둘 다 필요합니다. |

자료의 시간 간격은 10분, 1시간, 1일이며, 계산 단위보다 간격이 짧은 자료는 모아서 사용합니다. 홍수사상 모의에는 1일 자료를 쓸 수 없습니다.

결과는 프로젝트 폴더의 `결과` 폴더에 학습한 모형(`.tanklstm`), 결과 엑셀(`.xlsx`), 날짜별 값(`.csv`, 장기간·물수지 모의), 그림(`.png`), 계산 기록(`.txt`)으로 저장됩니다. 결과 파일은 화면 언어와 관계없이 국문으로 만들어집니다.

## 명령 줄로 실행하기

`TankModelPackage_Core.exe`를 사용하면 화면 없이 학습과 유출모의를 할 수 있습니다. 이 파일이 있는 `1_실행파일\TankModelPackage` 폴더에서 명령 프롬프트를 열어 실행합니다.

```bat
rem 사용법 보기
TankModelPackage_Core.exe help

rem 예시 프로젝트(가상유역) 꺼내기
TankModelPackage_Core.exe examples D:\유출분석

rem 빠른 학습, 유출모의
TankModelPackage_Core.exe train --project "D:\유출분석\예시_가상유역\가상유역_장기간.tkprj" ^
  --prefix 학습2_ --fast --update-project
TankModelPackage_Core.exe simulate --project "D:\유출분석\예시_가상유역\가상유역_장기간.tkprj" ^
  --prefix 모의2_

rem 내장된 수위·유량자료에서 관측소를 찾아 엑셀로 저장
TankModelPackage_Core.exe flowdata stations --find 왕숙천
TankModelPackage_Core.exe flowdata export --code 1018630 --out D:\유출분석
```

다른 프로그램에서 부를 때는 `--progress json`과 `--result-json 파일.json`으로 진행 상황과 결과를 받습니다. 종료 코드 0은 성공입니다. 전체 사용법은 「도움말」 > 「핵심 계산 모듈 사용법(코드 설명)」에서도 볼 수 있습니다.

## 폴더 구성

ZIP을 풀면 다음과 같습니다. 설치 파일로 설치한 폴더에는 `2_소스코드`가 없습니다.

```text
1_실행파일/TankModelPackage/   TankModelPackage.exe(화면), TankModelPackage_Core.exe(명령 줄), data(내장 자료)
2_소스코드/
  run_gui.py, run_core.py      화면과 명령 줄의 시작 파일
  tanklstm/                    핵심 계산: TANK-LSTM, 하도추적, 유역 네트워크, 결과 파일
  tanklstm_gui/                화면
  thrain/, thrain_gui/         「강수자료 생성」의 계산과 화면
  update_stub/, tools/         자료 업데이트 파일의 실행부, 개발용 도구
  wheels/, 설치파일/           인터넷 없이 설치할 파이썬 꾸러미와 Python 3.12.10 설치 파일
  README_코드설명.md           모듈, 계산식, 파일 형식의 설명
3_예시프로젝트/                예시 프로젝트
곽박사 탱크모형팩_사용설명서.hwpx, TANK Model Package_User_Manual_EN.docx
```

## 소스에서 실행하기

윈도용 Python 3.12(64비트)가 필요합니다. `2_소스코드` 폴더에서 명령 프롬프트를 열어 실행합니다.

```bat
python -m pip install --no-index --find-links wheels -r requirements.txt
python run_gui.py
```

- 소스코드에는 내장 자료를 여는 열쇠 파일이 들어 있지 않습니다. 소스로 실행하거나 소스로 만든 실행 파일에서는 유역 네트워크의 「자동 선택(한국)」, 「강수자료 생성」, 내장된 수위·유량자료를 사용할 수 없습니다. 「매뉴얼 입력」과 가지고 있는 자료로는 학습과 유출모의를 할 수 있습니다.
- 실행 파일은 `build_exe.bat`로 만듭니다. 이때 필요한 C 컴파일러(ziglang, 약 102 MB)는 인터넷에서 자동으로 받습니다.
- 코드의 구성과 계산식은 `2_소스코드\README_코드설명.md`에 있습니다.

## 알아 둘 점

- 분석에는 「전체 학습」을 사용합니다. 「빠른 학습」은 화면과 결과 파일을 확인할 때 사용합니다.
- 모의 정확도는 학습에 쓰지 않은 시험 자료의 값으로 판단합니다.
- 장기간 모의와 물수지 모의는 학습 기간에 유량 관측이 3년 이상 있는 것이 좋습니다. 홍수사상 모의에는 지점마다 학습 10개, 검증 2개, 시험 2개 이상의 사상이 필요합니다.
- 유량자료가 없는 유역은 하류의 유량자료가 있는 유역과 합쳐 학습합니다.
- 물수지 모의는 자연유출량까지 계산합니다. 물수지분석은 앞으로 추가되는 물수지분석 모듈에서 할 수 있습니다.

## 라이선스

라이선스는 아직 정하지 않았습니다. 소스코드나 내장 자료를 고쳐 쓰거나 다시 배포하려면 제작자에게 문의해 주십시오.

이 프로그램은 Python, NumPy, Matplotlib, openpyxl, python-calamine, Pillow, XlsxWriter, pyclipper 등의 공개 소프트웨어를 사용하며, 각 소프트웨어에는 해당 라이선스가 적용됩니다.

## 제작자

- 곽재원, 기후에너지환경부 한강홍수통제소, firstsword@korea.kr
- 김수전, 인하대학교 사회인프라공학과, sk325@inha.ac.kr

프로그램과 관련된 모든 연락을 환영합니다.

---

# English

[한국어](#곽박사-탱크모형팩-dr-kwaks-tank-model-package) | **English**

This Windows program trains a TANK model for a basin from basin-average rainfall and discharge data, and then simulates runoff with the trained model. There are three simulation modes: long-term, flood event and water balance. Every setting has a default value, so only the basins and the data need to be set.

| Item | Details |
|---|---|
| Version | Version 0.9 |
| System | Windows 10 or 11 (64-bit) |
| Interface | Korean and English |
| Developers | Jaewon Kwak, Han River Flood Control Office (HRFCO) - The Ministry of Climate, Energy and Environment; Soojun Kim, Department of Civil Engineering, Inha University |

## Features

- **Automatic basin network**: pick basins on the map and press **Auto-build Network** to create the subbasins, reaches, junctions and sink. Use the built-in basin map of Korea, or add your own basin map and river network (SHP).
- **Rainfall data**: computes Thiessen basin-average rainfall from the built-in rain gauge data at 10-minute, hourly, daily or monthly intervals.
- **Flow data**: finds the water-level stations inside each basin and uses their built-in hourly stage and discharge data. You can also use your own files.
- **Outlier screening**: finds clearly wrong rainfall and discharge values, treats them as missing and lists them. The data files are not changed.
- **Model training and runoff simulation**: trains TANK-LSTM and simulates runoff for a chosen period or for flood events with the trained model.
- **Results**: shows hydrographs, parameters with a tank diagram, evaluation metrics, annual and monthly water balance, and flow duration curves, and saves them as Excel, CSV and PNG files.
- **On-screen guide**: press **Guide** (F1) in any window for an explanation of each part of the screen.

## Simulation modes

| Simulation mode | Time step | Tanks | Channel routing | Use |
|---|---|---|---|---|
| Long-term (default) | 1 day | 4 | Muskingum | Simulates the whole analysis period continuously |
| Flood event | 1 hour | 2 (default) or 3 | Muskingum | Simulates flood events chosen by a rainfall threshold (default 60&nbsp;mm) or a stage-rise threshold (default 1.0&nbsp;m) |
| Water balance | 1 day | 4 | None | Gives the natural flow of each standard basin by adding the runoff from upstream |

For flood forecasting at 10-minute and 1-hour time steps, please use Dr. Kwak's Storage Function Model Package.

## Model

TANK-LSTM embeds a serial tank model in an LSTM cell. At each time step, the LSTM sets the infiltration coefficient of the first tank (b1), the height of its lower side outlet (h11) and, in long-term and water balance simulation, the evapotranspiration coefficient (kE). Storage and runoff are computed with the tank model equations. The other parameters are constant for each basin. A tank model with all parameters fixed (F0) is also computed, so the two models can be compared.

Training has two stages: the basin parameters are calibrated first, and then the neural network is trained. The data are split 8:1:1 into training, validation and test sets, in time order for long-term and water balance simulation and at random for flood events.

Channel routing uses the Muskingum method. The river of a downstream basin is divided into reaches at each junction where water from upstream enters, and the reaches are routed in order from upstream to downstream (segment-wise sequential routing). If there are discharge data both upstream and downstream of a reach, K and X are fitted to the data. Otherwise, K comes from a drainage area formula or the reach length, and X is 0.2.

## Download and installation

Choose one file from [Releases](../../releases). The program also runs on PCs without internet access. Neither Python nor any other program needs to be installed.

| File | Contents | Size | Installed size |
|---|---|---|---|
| `TankModelPackage_0.9_Setup.exe` | Installer of the full version | 434&nbsp;MB | about&nbsp;700&nbsp;MB |
| `TankModelPackage_0.9_Trial_Setup.exe` | Installer of the trial version | 332&nbsp;MB | about&nbsp;550&nbsp;MB |
| `TankModelPackage_0.9.zip` | Full version: executables, source code, example projects and user manuals | 567&nbsp;MB | about&nbsp;800&nbsp;MB (extracted) |

- **Installer**: run the file and follow the steps. No administrator rights are needed. The default folder is `C:\Dr_KwaksTool\TankModelPackage` (`C:\Dr_KwaksTool\TankModelPackage_Trial` for the trial version). Start the program from the Start menu.
- **ZIP**: extract all files, and then run `1_실행파일\TankModelPackage\TankModelPackage.exe`. Keep all files of this folder together.
- **Windows security warning**: the files are not digitally signed, so SmartScreen may show a warning. In that case, click **More info** and then **Run anyway**.

To use the program in English, press **English Menu** at the right end of the icon bar.

## Quick start

### Open an example

1. Click **File** > **Open example projects folder (3_예시프로젝트)**.
2. Open `섬강_장기간.tkprj` (Seomgang River, long-term simulation) in the folder `예시_1일_장기간_섬강`. In the trial version, open `너부대교_장기간.tkprj` in the folder `예시_1일_장기간_서울시(너부대교)`.
3. The project contains training results, so **Hydrographs** and **Evaluation summary** can be opened at once.
4. In **Model training**, choose **Fast training** and press **Start computation** to try the whole process.

### Create a new project

Press the icons of the main window from left to right. **(done)** appears under each finished step.

1. **New project**: choose a folder and a name. All settings, data and results go into this folder.
2. **Project settings**: choose the simulation mode.
3. **Basin network**: pick basins on the map and press **Auto-build Network**.
4. **Make rainfall data** or **Rainfall data**: make basin-average rainfall from the built-in data, or choose your own data.
5. **Flow data**: check the discharge data of the water-level station found for each basin.
6. **Simulation period**: check the training, validation and test periods. For flood events, use **Event separation** and **Flood event check** instead.
7. **Model training**: press **Start computation**. The trained model is saved in the project.
8. **Runoff simulation**: simulate runoff for a period or for events with the trained model.
9. View the results in **Hydrographs**, **Parameter check** and **Evaluation summary**, and open the workbook with **Training results**.

The user manual has detailed instructions with screenshots and a step-by-step tutorial. Open it with **Help** > **Open user manual**.

## Full version and trial version

| Item | Full version | Trial version |
|---|---|---|
| Training method | Full training, fast training | Fast training |
| Basin network | No limit | Up to 1 major basin, 3 middle basins, and 5 standard or AI-detailed standard basins |
| Water balance simulation | Available | Not available |
| Runs and period of use | No limit | No limit |
| Flood event examples | Goesan-gun (Bidogyo), Seoul (Neobudaegyo), Seoul (Daegokgyo) | Same |
| Long-term examples | Seomgang River, Seoul (Neobudaegyo), Seoul (Jungnanggyo), Yeoju-si (Wonbugyo), Hongcheon-gun (Hongcheongyo) | Seoul (Neobudaegyo) |
| Water balance example | Seomgang River | None |
| Synthetic basin examples | Long-term, flood event | Same |

## Built-in data

| Data | Contents |
|---|---|
| Rainfall | 697 rain gauges; hourly data from 1980 and 10-minute data from 2008, up to December 2026 |
| Stage and discharge | Hourly data of 1,348 water-level stations (632 with discharge data) from 2000 to December 2026 |
| Basin boundaries | 21 major, 117 middle, 850 standard and 1,965 AI-detailed standard basins |
| River network | National rivers, and class 1 and class 2 local rivers |

The rainfall, stage and discharge were observed by the Ministry of Climate, Energy and Environment, K-water, Korea Hydro & Nuclear Power and others. The period differs from station to station, and missing values are not filled in. New data are installed by running an update file (`TANK-LSTM_Update_date.exe`).

For basins outside Korea, use **Manual input** in the basin network with your own basin map and river network, and use your own rainfall and discharge data.

## Input data and result files

| Data | Format |
|---|---|
| Basin-average rainfall | Excel (.xlsx). Give each sheet the name of its subbasin. The columns are 관측시각 (time) and 유역평균강수량 (basin-average rainfall, mm). |
| Stage and discharge | Standard workbook, raw file of the Flood Control Offices (.dat), dam data, or another workbook with 관측시각 (time), 수위(m) (stage) and 유량(m³/s) (discharge). The layout is recognized automatically. |
| Basin map and river network | Shapefiles (.shp) with their projection files (.prj). **Manual input** requires both. |

The data interval can be 10 minutes, 1 hour or 1 day. Data finer than the time step are aggregated. Daily data cannot be used for flood event simulation.

Results are saved in the folder `결과` (results) of the project: the trained model (`.tanklstm`), workbooks (`.xlsx`), daily values (`.csv`, long-term and water balance simulation), figures (`.png`) and logs (`.txt`). Result files are always written in Korean.

## Command line

`TankModelPackage_Core.exe` trains models and simulates runoff without the graphical interface. Open a command prompt in the folder `1_실행파일\TankModelPackage`, where the file is located.

```bat
rem Show the usage (in Korean)
TankModelPackage_Core.exe help

rem Extract the example projects (synthetic basin)
TankModelPackage_Core.exe examples D:\Runoff

rem Fast training and runoff simulation
TankModelPackage_Core.exe train --project "D:\Runoff\예시_가상유역\가상유역_장기간.tkprj" ^
  --prefix Train2_ --fast --update-project
TankModelPackage_Core.exe simulate --project "D:\Runoff\예시_가상유역\가상유역_장기간.tkprj" ^
  --prefix Sim2_

rem Find stations in the built-in stage and discharge data, and save the data of one station to Excel
TankModelPackage_Core.exe flowdata stations --find 왕숙천
TankModelPackage_Core.exe flowdata export --code 1018630 --out D:\Runoff
```

To call it from another program, use `--progress json` and `--result-json file.json` to receive the progress and the results. Exit code 0 means success. The full usage in English is under **Help** > **Core computation module usage (code guide)** in the English interface.

## Folder structure

The ZIP contains the following. The folder made by the installer has no `2_소스코드`.

```text
1_실행파일/TankModelPackage/   TankModelPackage.exe (GUI), TankModelPackage_Core.exe (CLI), data (built-in data)
2_소스코드/                    Source code
  run_gui.py, run_core.py      Entry points of the GUI and the command line
  tanklstm/                    Core computation: TANK-LSTM, channel routing, basin network, result files
  tanklstm_gui/                GUI
  thrain/, thrain_gui/         Computation and windows of "Make rainfall data"
  update_stub/, tools/         Executable part of the data update file, development tools
  wheels/, 설치파일/           Python packages and the Python 3.12.10 installer for offline installation
  README_코드설명.md           Modules, equations and file formats (in Korean)
3_예시프로젝트/                Example projects
곽박사 탱크모형팩_사용설명서.hwpx, TANK Model Package_User_Manual_EN.docx
```

## Run from source

Python 3.12 (64-bit) for Windows is required. Open a command prompt in the folder `2_소스코드`.

```bat
python -m pip install --no-index --find-links wheels -r requirements.txt
python run_gui.py
```

- The source code does not include the key file that opens the built-in data. **Automatic selection (Korea)**, **Make rainfall data** and the built-in stage and discharge data are therefore not available when the program is run or built from source. Training and runoff simulation work with **Manual input** and your own data.
- Build the executables with `build_exe.bat`. The required C compiler (ziglang, about 102 MB) is downloaded automatically.
- The code and equations are explained in `2_소스코드\README_코드설명.md` (in Korean).

## Notes

- Use full training for analysis. Fast training is for checking the windows and result files.
- Judge the accuracy by the test data, which are not used for training.
- For long-term and water balance simulation, at least 3 years of discharge observations in the training period are recommended. Flood event simulation needs at least 10 training, 2 validation and 2 test events at each gauging point.
- A basin without discharge data is trained together with a downstream basin that has discharge data.
- Water balance simulation gives the natural flow. Water balance analysis will be possible in the water balance analysis module to be added later.

## License

No license has been chosen yet. Please contact the developers before modifying or redistributing the source code or the built-in data.

This program uses open-source software such as Python, NumPy, Matplotlib, openpyxl, python-calamine, Pillow, XlsxWriter and pyclipper. Each is subject to its own license.

## Developers

- Jaewon Kwak, Han River Flood Control Office (HRFCO) - The Ministry of Climate, Energy and Environment, firstsword@korea.kr
- Soojun Kim, Department of Civil Engineering, Inha University, sk325@inha.ac.kr

All inquiries about the program are welcome.
