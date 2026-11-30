# 🏭 컨베이어 QC 모니터링 시스템

카메라 영상으로 지우개의 품질을 판정하고, STM32로 물품을 분류하는 자동화 시스템입니다.

Jetson의 영상 판정, STM32의 하드웨어 제어, MySQL의 검사 이력 저장을 연결한 팀 프로젝트입니다.

---

## 👤 담당 역할

**STM32 기반 트래킹 센서·서보모터·LCD 제어를 담당했습니다.**

| 구성 요소 | 담당 내용 |
| --- | --- |
| 트래킹 센서 | 물품의 통과 여부를 감지하는 센서 입력 처리 |
| 서보모터 | 가이드판을 움직여 물품의 이동 경로 변경 |
| LCD | 시스템 정보를 표시하는 LCD 제어 |

센서 입력과 구동장치를 연동해 물품이 실제로 분류되는 동작을 구현했습니다.

---

## 🛠 사용 기술

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=flat&logo=nvidia&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

| 구분 | 사용 기술 |
| --- | --- |
| MCU | STM32F411RE |
| 펌웨어 | C, STM32 HAL/CMSIS |
| 하드웨어 | 컨베이어, 서보모터, 트래킹 센서, LCD, Wi-Fi 모듈 |
| 영상 판정 | Jetson, Python, OpenCV, Ultralytics YOLO 분류 모델 |
| 통신 | TCP/IP |
| 데이터베이스 | MySQL |
| 개발 도구 | STM32CubeIDE, CMake |

---

## 1. 프로젝트 개요

컨베이어로 이동하는 제품을 카메라로 촬영하고 정상·불량 여부를 판정합니다.

판정 결과는 TCP 중계 서버를 통해 STM32와 SQL 클라이언트에 전달됩니다. STM32는 센서 상태와 판정 결과에 따라 물품을 분류하고, SQL 클라이언트는 검사 결과를 데이터베이스에 저장합니다.

### 주요 기능

- 카메라 영상 기반 제품 품질 판정
- 센서 입력을 이용한 물품 감지
- 서보모터를 이용한 분류 경로 전환
- 정상·불량 개수 집계 및 LCD 표시
- 검사 결과와 신뢰도의 데이터베이스 저장
- 판정 누락 및 분류 이상에 대한 오류 처리

## 2. 시스템 구성

```mermaid
flowchart TD
    A[카메라] --> B[Jetson · 제품 품질 판정]
    B --> C[TCP 중계 서버]
    C --> D[STM32 · 분류 장치 제어]
    C --> E[SQL 클라이언트]
    E --> F[MySQL · 검사 이력 저장]
    G[트래킹 센서] --> D
    D --> H[컨베이어]
    D --> I[서보모터 · 가이드판]
    D --> J[LCD]
```

## 3. 시스템 동작

1. 컨베이어 위의 제품을 카메라로 촬영합니다.
2. Jetson에서 제품 이미지를 분류합니다.
3. 배경이 아닌 분류 결과 5개를 모아 다수결로 최종 클래스를 결정합니다.
4. 정상·불량 판정과 신뢰도를 STM32 및 SQL 클라이언트에 전송합니다.
5. STM32는 센서 상태와 판정 결과를 바탕으로 분류 장치를 제어합니다.
6. 정상·불량 개수를 관리하고 검사 결과를 MySQL에 저장합니다.

## 4. STM32 제어

### 트래킹 센서 입력

제품의 통과 여부를 감지해 분류 동작에 활용합니다.

입구와 정상 출구 센서는 입력 상태가 50 ms 이상 유지되는 경우에만 상태를 변경하도록 구성해 순간적인 입력 변화를 걸러냅니다.

### 서보모터 분류

서보모터에 연결한 가이드판의 위치를 바꿔 제품의 이동 경로를 전환합니다.

센서 입력과 판정 결과를 연동해 제품이 분류 경로로 이동하도록 제어합니다.

### LCD 표시

LCD에 시스템 정보를 표시해 장치의 동작 상태를 확인할 수 있도록 구성했습니다.

### 오류 처리

전체 STM32 펌웨어에서는 다음 상황을 확인하고 오류 정지를 처리합니다.

- 제품 판정 누락
- 출구 감지 시간 초과
- 판정과 실제 분류 경로의 불일치

## 5. 통신 및 데이터 저장

Jetson은 제품의 판정 결과를 STM32와 SQL 클라이언트에 전달합니다.

```text
[UTW_ARD]IMAGE@PASS@NULL@98.5
[UTW_ARD]IMAGE@FAIL@<불량_클래스>@92.1

[UTW_SQL]IMAGE@PASS@NULL@98.5
[UTW_SQL]IMAGE@FAIL@<불량_클래스>@92.1
```

| 항목 | 내용 |
| --- | --- |
| `PASS` / `FAIL` | 정상·불량 판정 |
| 불량 클래스 | 불량 유형 |
| 신뢰도 | 최종 분류 결과의 평균 신뢰도 |

SQL 클라이언트는 수신한 결과를 `qc_db.qc_result`에 저장합니다.

| 저장 항목 | 내용 |
| --- | --- |
| `inspected_at` | 검사 시각 |
| `qc_pass` | 정상·불량 여부 |
| `fail_reason` | 불량 유형 |
| `confidence` | 판정 신뢰도 |

## 6. 시행착오와 개선

팀 프로젝트를 진행하며 다음 사항을 개선했습니다.

| 문제 | 개선 내용 |
| --- | --- |
| 트래킹 센서 간 간섭으로 오감지 발생 | 센서 설치 방향과 각도를 조정해 간섭 감소 |
| 센서 입력이 순간적으로 변하는 현상 | 입력 상태가 50 ms 이상 유지될 때 상태를 변경하도록 처리 |
| 이송 속도에 비해 품질 판정이 늦어짐 | 판정에 사용하는 프레임 수를 조정하고 5개 결과의 다수결 적용 |
| 빛 반사와 옅은 스크래치로 인한 오분류 | 학습 이미지와 에폭 수를 늘려 분류 모델 재학습 |

## 7. 코드 구성

```text
kccistc_jetson_stm_project/
├── README.md
├── jetson_client/
│   └── qc_client.py          # 영상 분류 및 판정 결과 전송
├── stm32_client/            # STM32 펌웨어
│   ├── Core/
│   │   ├── Inc/
│   │   └── Src/
│   ├── Drivers/
│   └── conveyor_control.ioc
└── sql_client/
    └── sql_client.c         # 검사 결과 수신 및 MySQL 저장
```

- [STM32 펌웨어](./stm32_client/)
- [Jetson 영상 판정 코드](./jetson_client/qc_client.py)
- [SQL 클라이언트 코드](./sql_client/sql_client.c)
- [STM32 빌드 및 설정 안내](./stm32_client/README.md)

## 8. 프로젝트를 통해 얻은 경험

- STM32를 이용한 센서 입력과 구동장치 제어
- 서보모터의 움직임을 이용한 물품 분류 경로 구현
- LCD를 활용한 시스템 정보 표시
- 하드웨어의 실제 동작을 확인하며 제어 코드를 적용하는 경험
- 영상 판정·통신·하드웨어 제어를 연결하는 팀 프로젝트 참여

## 🔗 원본 팀 저장소

https://github.com/ruruo1385/kccistc_jetson_stm_project
