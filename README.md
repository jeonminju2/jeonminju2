<div align="center">

# Jeon Minju

### _Robotics SW Developer · Autonomous Driving · Embodied AI_

[![Profile Views](https://komarev.com/ghpvc/?username=jeonminju2&color=blueviolet&style=flat-square)](https://github.com/jeonminju2)
[![GitHub followers](https://img.shields.io/github/followers/jeonminju2?style=flat-square&color=blue)](https://github.com/jeonminju2)
[![Tistory](https://img.shields.io/badge/Tistory-Paper_Reviews-FF5A4A?style=flat-square&logo=tistory&logoColor=white)](https://minjustudy.tistory.com/)

</div>

---

## 🙋‍♀️ About Me

```yaml
🎓 University: Kookmin University, School of Software
💡 Focus: Software that runs end-to-end on real robots and vehicles
🛠️ Roles: Driving Logic · ROS2 Integration · Embedded Firmware · AI Modeling · Team Lead
🔭 Interests:
  - Autonomous Driving / Mobile Robot Navigation (ROS2, SLAM)
  - Vision-Language-Action (VLA) × World Model
  - Embedded Systems (ESP32, STM32 + FreeRTOS, CAN)
```

> 센서 값을 읽는 펌웨어부터 그 값으로 판단하고 차량·로봇을 실제로 움직이는 주행 SW까지,
> 시뮬레이션이 아니라 **실물 위에서 끝까지 돌아가는** 시스템을 만듭니다.

---

## 🎓 Education

| Period | Institution | Details |
|:---:|:---|:---|
| `2026.03 ~ 2028.02 expected` | **Kookmin University** | School of Software (Transfer) |

---

## 🛠️ Tech Stack

<div align="center">

**Robotics**
![ROS2](https://img.shields.io/badge/ROS_2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=yolo&logoColor=white)
![LiDAR](https://img.shields.io/badge/LiDAR_·_SLAM-0A66C2?style=for-the-badge)

**Embedded**
![C++](https://img.shields.io/badge/C/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-8BC34A?style=for-the-badge)

**AI & Data**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

**Backend & Infra**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

> `SLAM · EKF` · `Pure Pursuit · Lattice Planner` · `HSV / BEV` · `CAN` · `TinyML` · `Rule-Gated LLM & Fallback Design`

---

## 🤖 Robotics & Autonomous Driving

### 🏁 AutoRace 2026 — LIMO Autonomous Driving Stack &nbsp;🚗 `Full Lap on Real Car`
> 8개 미션(총 100점)이 이어진 10m × 6m 트랙을 제한시간 10분 안에 한 바퀴 완주하는 ROS2 주행 스택

[![Repo](https://img.shields.io/badge/GitHub-Autosan-181717?style=for-the-badge&logo=github)](https://github.com/jeonminju2/Autosan)

- 웨이포인트 주행과 속도 조정, 그리고 신호등 · A/B 갈림길 · 보행자 정지 · 방지턱 서행 · 장애물 회피의 **미션별 상태 전환 로직**을 설계했습니다.
- 규정 허용 오차가 ±5cm인 정지선에서, 카메라 정지선 보정을 붙여 **실측 약 2cm 오차**로 멈추게 했습니다.
- 정적 장애물 · 라바콘 구간에 **quintic 오프셋을 샘플링하는 lattice planner**를 붙이고, 막히면 1.5초 정지 후 경로를 다시 찾도록 했습니다.
- 방지턱 감속 시점을 지도 좌표가 아닌 **카메라로 실제 방지턱을 본 직후**로 바꿔(1.5 m/s² 제동) 위치 오차를 없앴습니다.
- 조향 지연 보상과, 차체 옆 박스 기반 LiDAR 비상정지(속도 비례 길이, 스캔 0.3초 타임아웃)를 구현했습니다.
- 현장 조명에서 바로 임계값을 맞추기 위해 **HSV 뷰어 도구**를 직접 만들었고, 신호등·표지판 YOLO 라벨링을 맡았습니다.
- 팀원 4명의 브랜치를 통합해, 실차에서 실제로 돌아가는 기준 코드를 관리했습니다.
- **Role**: 판단·제어 파트 팀장 (4인 팀)
- **Period**: `2026.09 ~ 2026.11`
- **Tech**: `ROS2` `LiDAR` `YOLO` `EKF` `OpenCV` `Lattice Planner`
- **Result**: 실차 **0.9~1.0 m/s 전 구간 완주** · 정지 오차 **약 2cm** · 1차 개발 기준 **65개 테스트 통과**

<br>

### 🏎️ H-Mobility Autonomous Driving &nbsp;🚙 `Hyundai Motor Group`
> 현대자동차그룹 H-Mobility 심화교육 자율주행 대회용 ROS2 파이프라인

[![Repo](https://img.shields.io/badge/GitHub-H--Mobility--ros2__ws-181717?style=for-the-badge&logo=github)](https://github.com/jeonminju2/H-Mobility-ros2_ws)

- 팀의 주행 코드를 **단독으로** 맡았습니다.
- 차선 정보 추출 → 경로 계획 → 모션 계획 노드를 분리하고, 신호등 검출 노드를 붙인 파이프라인을 구성했습니다.
- **Role**: 주행 SW 단독
- **Period**: `2026.03 ~ 2026.08`
- **Tech**: `ROS2` `OpenCV`

<br>

### 🚙 Kookmin Autonomous Driving Competition (Auto-k) &nbsp;👑 `Team Lead`
> Xycar 플랫폼 미션 트랙 주행 + SLAM 기반 자율주차

- 4인 팀의 팀장으로 참가해 **신호등 출발 · 라바콘 회피 · 추월**을 구현하고, 막혀 있던 보행자 회피 구간도 이어받아 마무리했습니다.
- Sliding Window 차선 검출 + Pure Pursuit 추종을 ROS2로 구현했습니다.
- ROS1 기반 SLAM 자율주차 코드를 ROS2로 이식하고 개발계획서를 작성했습니다.
- **Role**: 팀장 (4인 팀)
- **Period**: `2026 상반기`
- **Tech**: `ROS2` `SLAM` `Pure Pursuit` `Sliding Window`
- **Result**: 예선 1차 **140개 팀 중 20위권**

<br>

### 🤖 TurtleBot4 Autonomous Exploration &nbsp;👑 `Team Lead`
> 처음 보는 공간을 스스로 탐사하며 ArUco 마커를 찾는 모바일 로봇

- 운영체제의 실제 Final Project로, 레포 구조 설계와 작업 분담을 맡았습니다.
- 자율 탐사와 마커 탐지를 연결해 자율주행스튜디오에서 시연했습니다.
- **Role**: 팀장
- **Period**: `2026.09 ~ 2026.12`
- **Tech**: `ROS2` `TurtleBot4` `ArUco`

<br>

### 🛰️ SLAM-based Indoor Autonomous Robot &nbsp;👑 `KOBOT Dev Team A Lead`
> 저가 하드웨어로 실시간 지도 작성과 경로 탐색을 하는 실내 로봇

- RPLiDAR A1 + Raspberry Pi 4 + 4WD 엔코더 플랫폼 구성을 직접 정했습니다. 하위 제어는 Arduino Nano, 모터 드라이버는 L298N, 전원부는 XL4015입니다.
- 장애물 회피와 물건 전달이 가능한 배달 로봇으로 확장하는 것이 목표입니다.
- **Role**: 팀장
- **Period**: `2026.08 ~ 진행 중`
- **Tech**: `ROS2` `SLAM` `RPLiDAR` `Raspberry Pi`

---

## 🚀 Featured Projects

### 🛏️ SmartCare-Bed — Fall-Prevention Smart Care Bed &nbsp;🏅 `ICT Hanium Dream-Up`
> 침대 센서 6종으로 낙상을 **일어나기 전에** 잡아내고, 보호자에게 **검증된 조언만** 내보내는 시스템

[![Repo](https://img.shields.io/badge/GitHub-SmartCare--Bed-181717?style=for-the-badge&logo=github)](https://github.com/AI-IoT-SmartCare-Bed/SmartCare-Bed)

- 팀원 3명이 따로 작성한 센서 코드(FSR 4채널 · MPU6050 · 60GHz 레이더 · 초음파 · PIR · 진동)를 **하나의 ESP32 통합 펌웨어**로 합쳤습니다.
- **ESP32 → MQTT → Python subscriber → TimescaleDB** 수집 파이프라인을 구축하고, 6주간 **약 9.3만 건의 센서 기록**(18개 채널)을 쌓았습니다.
- 센서 통계와 생체 신호로 **13개 특징**을 설계하고, RandomForest로 **3초마다 정상 / 경고(0.3) / 위험(0.6)**의 3단계를 판정했습니다.
- 연속된 시계열이 학습·테스트에 섞이지 않도록 **시간 기준으로 분리**하고, 라벨 경계에서 rolling 통계가 오염되지 않게 처리했습니다.
- 보호자용 AI 케어 조언은 **LLM이 직접 판단하지 않는 구조**로 설계했습니다.
  - 실제 고령자 데이터 대신 한국인 합성 페르소나 206명으로 **개인정보 없이** 검증했습니다.
  - 10개 온톨로지 규칙이 센서 지표를 먼저 판정하고, 사전 승인된 문장 8개 중에서만 답을 고르게 했습니다. LLM은 고른 문장을 다듬기만 합니다.
  - ID 응답 제약, 금칙어·지어낸 숫자 검사, 저장 단계 등급 제한의 **3중 통제**와, LLM이 실패해도 규칙 문장이 나가는 **무중단 폴백**을 두었습니다.
  - **82,400개 조합**(페르소나 206명 × 시나리오 400개)으로 검증해 긴급 항목 누락을 찾아 고쳤습니다.
- **Role**: AI 모델링 · 데이터 파이프라인 · ESP32 통합 펌웨어 (3인 팀)
- **Period**: `2026.03 ~ 2026.09`
- **Tech**: `ESP32` `MQTT` `TimescaleDB` `scikit-learn` `LLM` `Ontology Rules`
- **Result**: 낙상 위험 분류 **검증 정확도 91.4%** · 긴급 항목 처리 **79.2% → 100%** · 자동화 테스트 **195건**

<br>

### 🛡️ HackLLM — Learn LLM Security by Hacking &nbsp;🎓 `Lectured at Hansei Cyber Security H.S.`
> OWASP LLM Top 10 취약점 10종을 직접 공격해 보며 배우는 실습형 CTF + 교육 플랫폼 (화이트햇 스쿨 3기 · Team LLL)

[![Repo](https://img.shields.io/badge/GitHub-HackLLM-181717?style=for-the-badge&logo=github)](https://github.com/hanataba227/HackLLM)
[![Live](https://img.shields.io/badge/Live-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://whs-hackllm.streamlit.app/)

- **CTF 05 · 부적절한 출력 처리**를 개발했습니다. LLM 출력이 검증 없이 렌더링되면서 XSS로 쿠키가 탈취되는 시나리오입니다.
  - 실제 브라우저에서 페이로드가 실행됐는지 **Selenium으로 판정**하도록 채점을 설계했습니다.
  - XSS가 아닌 입력에도 flag가 나오던 **채점 우회 취약점**을 찾아 막았습니다.
- **CTF 09 · 허위 정보**를 개발했습니다. LLM1의 답변을 LLM2가 사실 검증하는 구조를 뚫고 허위 정보를 출력하게 유도하는 시나리오입니다.
- 시나리오 명세서와 문제별 **매뉴얼(MD)을 작성**하고, 테스트 케이스와 전체 flag 형식을 정리했습니다.
- **한세사이버보안고등학교에서 강의**를 진행했습니다. 플랫폼을 소개하고 CTF 실습을 운영했고, 그 과정에서 드러난 Supabase API 비정상 호출과 세션 유지 문제를 고쳤습니다.
- 2025 공개SW 개발자대회에 출품했고, 프로젝트 성과는 팀원 저자로 학술대회 논문에 게재됐습니다.
- **Role**: 개발 · 문서 (8인 팀)
- **Period**: `2025.04 ~ 2025.07`
- **Tech**: `Python` `Streamlit` `OpenAI API` `Selenium` `Supabase`
- **Result**: 고교 강의 · 4일간 CTF **89명 참여** · 참가자 보안 인식 **67% 향상** (SA-16) · ⭐ 8 · 🍴 5

<br>

### 🔐 Mouse Dynamics Continuous Authentication &nbsp;👑 `Team Lead`
> 로그인 이후의 세션 탈취를 막기 위해, 마우스를 쓰는 동안 계속 본인인지 확인하는 시스템

[![Repo](https://img.shields.io/badge/GitHub-Mouse--dynamics-181717?style=for-the-badge&logo=github)](https://github.com/jeonminju2/Mouse-dynamics-user-authentication)

- Arduino Nano 33 BLE IMU와 FSR402 압력 센서로 **간이 마우스 회로**를 만들어 실시간으로 수집했습니다.
- 실제 사용자 1명과 침입자 5명이 각 10회씩 반복 조작해 데이터셋을 직접 만들었습니다.
- SVM(RBF) 예측 확률을 **신뢰도 점수로 누적**하고, 임계값 아래로 떨어지면 잠그는 구조를 설계했습니다.
- 고정 임계값 대신 **개인별 임계값(96)**을 실험으로 찾아, 본인이 쓰는 동안 잠금 0회를 만들었습니다.
- **Role**: 팀장
- **Period**: `2024`
- **Tech**: `Arduino` `IMU` `FSR` `scikit-learn (SVM)`
- **Result**: 침입자 탐지 정확도 **74.9% / 88.0% / 79.9%**

<br>

### 📝 QuizLoop — AI Quiz Generation & Mistake Analysis &nbsp;💼 `Used in Study Group`
> 강의자료를 올리면 생성 → 채점 → 오답 분석 → 재출제까지 자동으로 도는 학습 도구

[![Repo](https://img.shields.io/badge/GitHub-quizloop-181717?style=for-the-badge&logo=github)](https://github.com/jeonminju2/quizloop)

- 근거 없는 문제가 나오지 않도록 **임베딩 유사도로 관련 청크만 골라 grounding**했습니다.
- 오답을 "단순 실수 / 개념 혼동 / 미학습"으로 분류하고, 보기와 개념을 생성 시점에 미리 연결해 **오답마다 LLM을 다시 부르지 않게** 했습니다.
- 단답형은 정확 일치를 먼저 보고, 실패하면 임베딩 유사도로 동의어까지 인정합니다.
- JWT · RQ+Redis 백그라운드 처리 · Alembic · Docker Compose · GitHub Actions CI까지 구성했습니다.
- **Role**: 기획 · Backend · Frontend (단독)
- **Period**: `2026.09 ~`
- **Tech**: `FastAPI` `PostgreSQL + pgvector` `Redis` `Claude API` `React + TS` `Docker`
- **Result**: 팀장을 맡은 **모각공 알고리즘 스터디(5인)에서 실제 스터디 자료로 사용**

<br>

### ⚙️ Embedded Mini Projects

| Project | Description | Repo |
|:---|:---|:---:|
| **Mini ECU over CAN** | STM32 + FreeRTOS 기반 CAN 통신 미니 ECU 시스템 | [![Repo](https://img.shields.io/badge/-can--mini--ecu-181717?style=flat-square&logo=github)](https://github.com/jeonminju2/can-mini-ecu) |
| **On-device TinyML** | Arduino Nano 33 BLE 온디바이스 추론 | [![Repo](https://img.shields.io/badge/-arduino--nano--tinyml-181717?style=flat-square&logo=github)](https://github.com/jeonminju2/arduino-nano-tinyml) |

<br>

### 💻 Other Projects

| Project | Description | Role | Period | Link |
|:---|:---|:---|:---:|:---:|
| **Chectime** &nbsp;🥉 `GURU2 우수상` | 안드로이드 일정·시간 관리 앱 | 타이머 · 스톱워치 기능 개발 | `2025.01` | [![Repo](https://img.shields.io/badge/-Chectime-181717?style=flat-square&logo=github)](https://github.com/jeonminju2/Chectime) |
| **THE MAZE ESCAPE** &nbsp;🥉 `GURU1 우수상` | Unity 3D 미로 탈출 게임 (첫 개발 프로젝트) | 개발 | | 비공개 |
| **Tiny Second-Hand Platform** | 시큐어 코딩을 적용한 Flask 중고거래 백엔드 (JWT 인증, 해시 저장, 입력값 화이트리스트 검증) | 단독 | | [![Repo](https://img.shields.io/badge/-tiny--second--hand-181717?style=flat-square&logo=github)](https://github.com/jeonminju2/tiny-second-hand-platform) |
| **Socket Boiler Monitor** | `select()` 기반 TCP 소켓 보일러 온도 제어·모니터링, Wireshark로 프로토콜 검증 | 팀원 | `2024` | [![Repo](https://img.shields.io/badge/-socket--boiler--monitor-181717?style=flat-square&logo=github)](https://github.com/jeonminju2/socket-boiler-monitor) |
| **VibeGuard** | AI로 짠 Python 웹서비스의 배포 전 보안·개인정보 점검 도구 (소프트웨어개발보안경진대회) | 팀원 | `2026` | - |
| **ARP Spoofing** | 화이트햇 스쿨 3기 네트워크 공격·탐지 실습 | 개발 | `2025` | [![Repo](https://img.shields.io/badge/-ARPSPOOFING-181717?style=flat-square&logo=github)](https://github.com/jeonminju2/ARPSPOOFING) |

---

## 🔬 Research

### 🎧 MAIR Lab, Kookmin University — Undergraduate Researcher

> **Period**: `2026.06 ~ 2026.11` · **Topic**: Embodied AI — World Model × VLA

- World Model (Dreamer V1–V4 · Plan2Explore · LEXA), VLN (HAM-Nav · FloorPlan-VLN), Semantic SLAM (FindAnything), NeRF 논문을 리뷰하고 랩미팅에서 발표했습니다.
- Dual-system VLA의 Fast 모듈로 **Transformer와 Mamba(SSM)를 비교**하는, 로봇 실시간성 관점의 연구 방향을 제안했습니다.
- **Tech**: `PyTorch` `World Models` `VLA`

<br>

### ▸ Audio-Aware World Model for Self-Improving VLA &nbsp;`Independent Research`

<details>
<summary><b>Research Summary</b></summary>

- **문제의식**: VLA는 시각에만 의존해, 소리로만 드러나는 상황(충돌음, 기계 이상음)을 놓칩니다.
- 청각 VLA(HEAR) + 월드모델 기반 정책 개선(RISE) + 태스크별 VLA 병합(MergeVLA)을 엮어, **듣고 → 상상하고 → 스스로 개선하는** 범용 정책 구조를 설계하고 있습니다.
- 장기적으로는 소리가 중요한 재난·구조 현장 로봇으로 특화하는 방향을 생각하고 있습니다.

</details>

---

## 🌱 Activities

<table>
<tr>
<td width="70" align="center">🤖</td>
<td>
<b>KOBOT</b> — Robotics Club · <i>Dev Team A Lead</i> · <code>2026</code><br>
<sub>SLAM 기반 실내 자율주행 로봇 팀을 이끌며 하드웨어 구성을 정하고, ROS 스터디와 신입 부원 온보딩을 맡았습니다.</sub>
</td>
</tr>
<tr>
<td width="70" align="center">📘</td>
<td>
<b>모각공 · 모각코</b> — Algorithm Study · <i>Team Lead</i> · <code>2026.03 ~ 2026.12</code><br>
<sub>1학기 3인 팀, 2학기 5인 팀의 팀장으로 알고리즘 스터디를 운영했고, 직접 만든 QuizLoop을 스터디 자료로 썼습니다.</sub>
</td>
</tr>
<tr>
<td width="70" align="center">🔐</td>
<td>
<b>화이트햇 스쿨 3기</b> — Security Training Program · <code>2025</code><br>
<sub>웹·시스템 해킹, 포렌식, 시큐어코딩 과정을 수료하고, 팀 프로젝트로 HackLLM을 개발했습니다.</sub>
</td>
</tr>
<tr>
<td width="70" align="center">✍️</td>
<td>
<b>Tech Blog</b> — <a href="https://minjustudy.tistory.com/">minjustudy.tistory.com</a><br>
<sub>World Model · VLA · NeRF 등 읽은 논문을 정리해 올리고 있습니다.</sub>
</td>
</tr>
</table>

---

## 🏆 Awards

| 구분 | 내용 | 프로젝트 |
|:---|:---|:---|
| 🥈 **최우수상** | 2026 국민대 유레카프로젝트 (Future Vision Day 전시 선정 · 기획·발표) | MicroMedic |
| 🥉 **우수상** | GURU2 안드로이드 해커톤 | Chectime |
| 🥉 **우수상** | GURU1 Unity 게임 해커톤 | THE MAZE ESCAPE |

---

## 📜 Certifications

<div align="center">

| Certification | Score |
|:---|:---:|
| ![TOEIC](https://img.shields.io/badge/TOEIC-English-00A4E4?style=flat-square) | `865` |
| ![PCCE](https://img.shields.io/badge/PCCE-Programmers-5A29E4?style=flat-square) | |

</div>

---

## 🔗 Links

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jeonminju2)
[![Tistory](https://img.shields.io/badge/Tistory-FF5A4A?style=for-the-badge&logo=tistory&logoColor=white)](https://minjustudy.tistory.com/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:julia2059@kookmin.ac.kr)

</div>

<div align="center">
<sub>Thanks for visiting my profile!</sub>
</div>
