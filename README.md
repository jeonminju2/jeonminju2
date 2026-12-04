<div align="center">

# Jeon Minju · 전민주

**Robotics SW Developer · Autonomous Driving · Embedded Systems**

센서 값을 읽는 펌웨어부터, 그 값으로 판단하고 실제 차량·로봇을 움직이는 주행 SW까지 만듭니다.

[![Tistory](https://img.shields.io/badge/Tistory-Paper_Reviews-FF5A4A?style=flat-square&logo=tistory&logoColor=white)](https://minjustudy.tistory.com/)
[![Email](https://img.shields.io/badge/Email-julia2059@kookmin.ac.kr-0A66C2?style=flat-square&logo=gmail&logoColor=white)](mailto:julia2059@kookmin.ac.kr)

</div>

---

## 🙋‍♀️ About Me

- 🎓 **University**: Kookmin University, School of Software (2028.02 졸업 예정)
- 💡 **Focus**: 시뮬레이션이 아니라 **실차·실물 위에서 끝까지 돌아가는** 인지 → 판단 → 제어
- 🛠️ **Roles**: 주행 로직 · ROS2 시스템 통합 · 임베디드 펌웨어 · AI 모델링 · 팀 리딩
- 🔭 **Interests**
  - Autonomous Driving / Mobile Robot Navigation (ROS2, SLAM)
  - Vision-Language-Action (VLA) × World Model
  - Embedded Systems (ESP32, STM32 + FreeRTOS, CAN)

---

## 🛠️ Tech Stack

**Robotics**
<br>
<img src="https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white"> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white"> <img src="https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=yolo&logoColor=white">

**Embedded**
<br>
<img src="https://img.shields.io/badge/C/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"> <img src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white"> <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"> <img src="https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white"> <img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white"> <img src="https://img.shields.io/badge/FreeRTOS-8BC34A?style=for-the-badge&logoColor=white">

**AI & Data**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"> <img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">

**Tools**
<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">

`SLAM` · `EKF` · `Pure Pursuit` · `Lattice Planner` · `HSV/BEV` · `CAN` · `TinyML` · `RandomForest` · `SVM`

---

## 🚗 Featured — Robotics & Autonomous Driving

### 🏁 AutoRace 2026 — LIMO 자율주행 SW &nbsp;`판단·제어 파트 팀장`

**8개 미션(총 100점)이 이어진 10m × 6m 트랙을 제한시간 10분 안에 한 바퀴 완주하는 ROS2 주행 스택**

- 웨이포인트 주행과 속도 조정, 신호등 · A/B 갈림길 · 보행자 정지 · 방지턱 서행 · 장애물 회피의 **미션별 상태 전환 로직**을 설계했습니다.
- 규정 허용 오차는 ±5cm인데, 카메라로 정지선을 보정해 **실측 약 2cm 오차**로 멈추게 했습니다.
- 정적 장애물과 라바콘 구간에 **quintic 오프셋을 샘플링하는 lattice planner**를 붙였습니다. 길이 막히면 1.5초 정지 후 경로를 다시 찾습니다.
- 방지턱은 지도 좌표 대신 **카메라로 실제 방지턱을 본 직후 감속**(1.5 m/s² 제동)하게 바꿔 오차를 없앴습니다.
- 조향 지연 보상과, 차체 옆 박스 기반 LiDAR 비상정지(속도 비례 길이, 스캔 0.3초 타임아웃)를 구현했습니다.
- 현장 조명에서 임계값을 바로 맞추려고 **HSV 뷰어 도구**를 직접 만들었고, 신호등·표지판 YOLO 라벨링을 맡았습니다.
- 팀원 4명의 브랜치를 통합하고, 실차에서 실제로 돌아가는 기준 코드를 관리했습니다.

| Role | Period | Tech | Result |
|---|---|---|---|
| 판단·제어 팀장 (4인) | 2026.09 ~ 2026.11 | ROS2 · LiDAR · YOLO · EKF · OpenCV | 실차 **0.9~1.0 m/s 전 구간 완주** · 65개 테스트 통과 (1차 개발 기준) |

🔗 [Autosan](https://github.com/jeonminju2/Autosan)

---

### 🏎️ H-Mobility 자율주행 심화교육 &nbsp;`주행 코드 단독`

**현대자동차그룹 심화교육 과정의 자율주행 대회용 ROS2 파이프라인**

- 팀의 주행 코드를 혼자 맡았습니다.
- 차선 정보 추출 → 경로 계획 → 모션 계획 노드를 분리하고, 신호등 검출 노드를 붙였습니다.

| Role | Period | Tech |
|---|---|---|
| 주행 SW 단독 | 2026.03 ~ 2026.08 | ROS2 · OpenCV |

🔗 [H-Mobility-ros2_ws](https://github.com/jeonminju2/H-Mobility-ros2_ws)

---

### 🚙 국민대 자율주행 경진대회 (Auto-k) &nbsp;`팀장`

**Xycar 플랫폼 미션 트랙 주행 + SLAM 기반 자율주차**

- 4인 팀의 팀장을 맡았습니다.
- **신호등 출발 · 라바콘 회피 · 추월**을 구현했고, 막혀 있던 보행자 회피 구간도 이어받아 마무리했습니다.
- Sliding Window 차선 검출 + Pure Pursuit 추종을 ROS2로 구현했습니다.
- ROS1 기반 SLAM 자율주차 코드를 ROS2로 이식하고, 개발계획서를 작성했습니다.

| Role | Period | Tech | Result |
|---|---|---|---|
| 팀장 (4인) | 2026 상반기 | ROS2 · SLAM · Pure Pursuit | 예선 1차 **140개 팀 중 20위권** |

---

### 🤖 TurtleBot4 Autonomous Exploration &nbsp;`팀장`

**처음 보는 공간을 스스로 탐사하며 ArUco 마커를 찾는 모바일 로봇**

- 운영체제의 실제 Final Project로, 레포 구조 설계와 작업 분담을 맡았습니다.
- 자율 탐사와 마커 탐지를 연결해 자율주행스튜디오에서 시연했습니다.

| Role | Period | Tech |
|---|---|---|
| 팀장 | 2026.09 ~ 2026.12 | ROS2 · TurtleBot4 · ArUco |

---

### 🛰️ SLAM 기반 실내 자율주행 로봇 &nbsp;`KOBOT 개발 A팀 팀장`

**저가 하드웨어로 실시간 지도 작성과 경로 탐색을 하는 실내 로봇**

- RPLiDAR A1 + Raspberry Pi 4 + 4WD 엔코더 플랫폼 구성을 직접 정했습니다. 하위 제어는 Arduino Nano, 모터는 L298N, 전원은 XL4015입니다.
- 장애물 회피와 물건 전달이 가능한 배달 로봇으로 확장하는 것이 목표입니다.

| Role | Period | Tech |
|---|---|---|
| 팀장 | 2026.08 ~ 진행 중 | ROS2 · SLAM · LiDAR |

---

## 🔌 Featured — Embedded & IoT

### 🛏️ SmartCare-Bed — 고령자 낙상 예방 스마트 케어 침대 &nbsp;`AI 모델링 · ESP32 통합 펌웨어`

**침대 센서 6종으로 낙상을 "일어난 뒤"가 아니라 "일어나기 전"에 잡아내는 시스템** (2026 ICT 한이음 드림업 · 26_HC058)

- 팀원 3명이 따로 작성한 센서 코드를 **하나의 ESP32 통합 펌웨어**로 합쳤습니다.
  - 센서: FSR 4채널, MPU6050, 60GHz 레이더(심박·호흡), 초음파, PIR, 진동
- **ESP32 → MQTT → Python subscriber → TimescaleDB** 수집 파이프라인을 구축하고, 6주간 **약 9.3만 건의 센서 기록**(18개 채널)을 쌓았습니다.
- FSR 4채널 통계, 가속도 크기와 변동성, 생체 신호로 **13개 특징**을 설계했습니다.
- RandomForest로 위험 확률을 계산해 **3초마다 정상 / 경고(0.3) / 위험(0.6)**의 3단계로 판정합니다.
- 연속된 시계열이 학습과 테스트에 섞이지 않도록 **시간 기준으로 분리**(각 구간 뒤 20%)하고, 라벨 경계에서 rolling 통계가 오염되지 않게 처리했습니다.
- 위험 단계에서만 서보에 자세 보정 신호를 보내고, 경고 단계는 기록만 해서 **과잉 반응을 막았습니다**.
- **개인정보 없이 동작하는 보호자용 AI 케어 조언**을 설계했습니다.
  - 실제 고령자 데이터 대신 한국인 합성 페르소나(Nemotron-Personas-Korea) 206명을 사용했습니다.
  - 10개 온톨로지 규칙이 센서 지표를 먼저 판정하고, 사전 승인된 문장 8개 중에서만 답을 고르게 했습니다. LLM은 고른 문장을 다듬기만 합니다.
  - ID 응답 제약, 금칙어·지어낸 숫자 검사, 저장 단계 등급 제한의 **3중 통제**로 할루시네이션을 막았습니다.
  - LLM 호출이 실패해도 규칙 기반 문장이 그대로 나가는 **무중단 폴백**을 넣었습니다.
  - **82,400개 조합**(페르소나 206명 × 시나리오 400개)으로 검증해 긴급 항목 누락을 **79.2% → 100%** 처리로 개선했습니다.

| Role | Period | Tech | Result |
|---|---|---|---|
| AI · 데이터 · 펌웨어 (3인) | 2026 | ESP32 · MQTT · TimescaleDB · scikit-learn · LLM | 낙상 위험 분류 **검증 정확도 91.4%** · 긴급 항목 누락 **79.2% → 100%** · 자동화 테스트 **195건** |

🔗 [AI-IoT-SmartCare-Bed](https://github.com/AI-IoT-SmartCare-Bed/SmartCare-Bed)

---

### ⚙️ Mini ECU over CAN · 🧠 On-device TinyML

| Project | 내용 | Repo |
|---|---|---|
| Mini ECU | STM32 + FreeRTOS 기반 CAN 통신 미니 ECU 시스템 | [can-mini-ecu](https://github.com/jeonminju2/can-mini-ecu) |
| TinyML | Arduino Nano 33 BLE 온디바이스 추론 | [arduino-nano-tinyml](https://github.com/jeonminju2/arduino-nano-tinyml) |

---

## 🧩 Featured — Security & AI

### 🛡️ HackLLM — 해킹으로 배우는 LLM 보안 &nbsp;`화이트햇 스쿨 3기 · Team LLL`

**OWASP LLM Top 10 취약점 10종을 직접 공격해 보며 배우는 실습형 CTF + 교육 플랫폼**

- 8인 팀으로 취약점 10종을 CTF 문제로 구현하고, 취약점별 교육 페이지와 회원·점수 시스템을 갖춘 플랫폼을 배포했습니다.
- **CTF 05 · 부적절한 출력 처리**를 개발했습니다.
  - LLM 출력이 검증 없이 렌더링되면서 XSS로 쿠키가 탈취되는 시나리오입니다.
  - 실제 브라우저에서 페이로드가 실행됐는지 **Selenium으로 판정**하도록 채점을 설계했습니다.
  - XSS가 아닌 입력에도 flag가 나오던 **채점 우회 취약점**을 찾아 막았습니다.
- **CTF 09 · 허위 정보**를 개발했습니다.
  - LLM1의 답변을 LLM2가 사실 검증하는 구조에서, 검증을 뚫고 신뢰도 낮은 허위 정보를 출력하게 유도하는 시나리오입니다.
- 시나리오 명세서와 문제별 **매뉴얼(MD)을 작성**하고, 테스트 케이스를 만들고 전체 flag 형식을 통일했습니다.
- **한세사이버보안고등학교에서 강의**를 진행했습니다. 플랫폼을 소개하고 CTF 실습을 운영했습니다.
  - 강의 중 발견한 Supabase API 비정상 호출을 로직 수정으로 줄이고, 세션 정보가 유지되게 고쳤습니다.
- 2025 공개SW 개발자대회에 출품했고, 프로젝트 성과는 팀원 저자로 학술대회 논문에 게재됐습니다.

| Role | Period | Tech | Result |
|---|---|---|---|
| 개발 · 문서 (8인) | 2025.04 ~ 2025.07 | Python · Streamlit · OpenAI API · Selenium | **한세사이버보안고 강의** · CTF **89명 참여** · 보안 인식 **67% 향상** (SA-16) |

🔗 [HackLLM](https://github.com/hanataba227/HackLLM) · [Live Demo](https://whs-hackllm.streamlit.app/)

---

### 🔐 Mouse Dynamics 기반 연속 인증 &nbsp;`팀장`

**로그인 이후의 세션 탈취를 막기 위해, 마우스를 쓰는 동안 계속 본인인지 확인하는 시스템**

- Arduino Nano 33 BLE의 IMU와 FSR402 압력 센서로 **간이 마우스 회로**를 만들어 실시간으로 수집했습니다.
- 실제 사용자 1명과 침입자 5명이 각각 10회씩 반복 조작해 데이터셋을 직접 만들었습니다.
- SVM(RBF) 예측 확률을 **신뢰도 점수로 누적**하고, 임계값 아래로 떨어지면 잠그는 구조를 설계했습니다.
- 고정 임계값 대신 **개인별 임계값(96)**을 실험으로 찾아, 본인이 쓰는 동안 잠금 0회를 만들었습니다.

| Role | Period | Tech | Result |
|---|---|---|---|
| 팀장 | 2024 | Arduino · scikit-learn | 침입자 탐지 정확도 **74.9% / 88.0% / 79.9%** |

🔗 [Mouse-dynamics-user-authentication](https://github.com/jeonminju2/Mouse-dynamics-user-authentication)

---

### 📝 QuizLoop — AI 문제 생성 + 오답 분석 학습 도구 &nbsp;`단독`

**강의자료를 올리면 생성 → 채점 → 오답 분석 → 재출제까지 자동으로 도는 학습 도구**

- 직접 팀장을 맡은 **모각공 알고리즘 스터디(5인)에서 실제 스터디 자료로 사용**했습니다.

- 근거 없는 문제가 나오지 않도록 **임베딩 유사도로 관련 청크만 골라 grounding**했습니다.
- 오답을 "단순 실수 / 개념 혼동 / 미학습"으로 분류합니다. 보기와 개념을 생성 시점에 미리 연결해 **오답마다 LLM을 다시 부르지 않게** 했습니다.
- 단답형은 정확 일치를 먼저 보고, 실패하면 임베딩 유사도로 동의어까지 인정합니다.
- JWT · RQ+Redis 백그라운드 처리 · Alembic · Docker Compose · GitHub Actions CI까지 구성했습니다.

| Role | Period | Tech | Result |
|---|---|---|---|
| 단독 | 2026.09 ~ | FastAPI · PostgreSQL(pgvector) · Redis · Claude API · React + TS | 모각공 스터디 **실사용** |

🔗 [quizloop](https://github.com/jeonminju2/quizloop)

---

## 🔬 Research

### 📚 MAIR Lab, Kookmin Univ. — Undergraduate Researcher
**Period**: 2026.06 ~ 2026.11 · **Topic**: Embodied AI — World Model × VLA

- World Model (Dreamer V1–V4, Plan2Explore, LEXA), VLN (HAM-Nav, FloorPlan-VLN), Semantic SLAM (FindAnything), NeRF 논문을 리뷰하고 랩미팅에서 발표했습니다.
- Dual-system VLA의 Fast 모듈로 **Transformer와 Mamba(SSM)를 비교**하는, 로봇 실시간성 관점의 연구 방향을 제안했습니다.
- 논문 정리글은 [Tistory](https://minjustudy.tistory.com/)에 올리고 있습니다.

### 🎧 Audio-Aware World Model for Self-Improving VLA · 개인 연구
- **문제의식**: VLA는 시각에만 의존해, 소리로만 드러나는 상황(충돌음, 기계 이상음)을 놓칩니다.
- 청각 VLA(HEAR) + 월드모델 기반 정책 개선(RISE) + 태스크별 VLA 병합(MergeVLA)을 엮어, **듣고 → 상상하고 → 스스로 개선하는** 범용 정책 구조를 설계하고 있습니다.
- 장기적으로는 소리가 중요한 재난·구조 현장 로봇으로 특화하는 방향을 생각하고 있습니다.

---

## 💻 Other Projects

| Project | 내용 | 역할 |
|---|---|---|
| VibeGuard | AI로 짠 Python 웹서비스의 배포 전 보안·개인정보 점검 도구 (소프트웨어개발보안경진대회) | 팀원 |
| [ARP Spoofing](https://github.com/jeonminju2/ARPSPOOFING) | 화이트햇 스쿨 3기 네트워크 보안 프로젝트 | 개발 |
| [Chectime](https://github.com/jeonminju2/Chectime) | 안드로이드 앱 (Kotlin) | 개발 |

---

## 🌱 Activities

| | 활동 | 역할 | 기간 |
|:-:|---|---|---|
| 🤖 | **KOBOT** — 로보틱스 동아리 | 개발 A팀 팀장 | 2026 |
| 📘 | **모각공** — 알고리즘 스터디 (5인) | 팀장 | 2026-2 |
| 📗 | **모각코** — 알고리즘 스터디 (3인) | 팀장 | 2026-1 |
| 🔐 | **화이트햇 스쿨 3기** — 보안 교육 과정 | 수료 | |

---

## 🏆 Awards

| | 내용 | 프로젝트 |
|:-:|---|---|
| 🥈 | **최우수상** · 2026 국민대 유레카프로젝트 (Future Vision Day 전시 선정, 기획·발표) | MicroMedic |
| 🥉 | **우수상** · GURU2 안드로이드 해커톤 | Chectime |
| 🥉 | **우수상** · GURU1 Unity 게임 해커톤 | THE MAZE ESCAPE |

---

<div align="center">

📫 julia2059@kookmin.ac.kr · [Tistory](https://minjustudy.tistory.com/)

*Thanks for visiting!*

</div>
