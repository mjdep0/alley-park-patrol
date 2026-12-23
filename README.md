# Alley Park Patrol – 다중 AMR 기반 골목길 불법 주정차 관제 시스템

고정식 웹캠과 두 대의 자율이동로봇을 연동하여 불법 주정차 차량을 탐지하고, 번호판을 확인하는 무인 관제 시스템입니다.

---

## 1. Introduction

본 프로젝트는 고정식 카메라의 사각지대를 보완하기 위해 TurtleBot 4 두 대를 활용한 불법 주정차 관제 시스템을 개발하였습니다.

웹캠에서 감지한 차량의 위치를 지도 좌표계로 변환하고, 순찰 중인 AMR1이 해당 위치로 이동하여 번호판을 촬영합니다. AMR2는 전달받은 위치 또는 지정 구역으로 이동한 후 번호판을 확인하고, 구역별 판정 결과를 관제 서버에 반영합니다.

- 개발 기간: 2026.06.23 ~ 2026.06.30
- 개발 인원: 8명
- 주요 담당: AMR1 순찰 및 미션 경로 계획, 주행 제어, 복귀 경로 생성

<img src="assets/images/robot_environment.jpg" width="650" alt="robot_environment.jpg">

---

## 2. System Architecture

- **Webcam Infra**: YOLO 기반 차량 검출 및 Homography를 이용한 지도 좌표 변환
- **AMR1**: 기본 순찰, 탐지 이벤트에 따른 미션 경로 생성 및 번호판 촬영 위치 전달
- **AMR2**: 미션 큐 기반 출동, 번호판 재확인, 구역별 판정 결과에 따른 경보 및 도킹
- **OCR**: 번호판 영역 추출, Google Cloud Vision을 이용한 문자 인식 및 번호판 비교
- **Central Server**: Django, Supabase를 이용한 탐지 이벤트 및 번호판 정보 관리
- **System Monitor**: Flask 기반 단속 현황, 카메라 영상 및 등록 차량 정보 확인

<img src="assets/images/system_architecture.png" width="450" alt="system_architecture.png">

---

## 3. Key Features

- **Dynamic Patrol**: 기본 순찰 중 차량 탐지 이벤트가 발생하면 기존 순찰을 중단하고 미션 경로로 전환
- **Mission Ordering**: 순환 순찰 경로의 누적 거리를 이용한 다중 목표 방문 순서 계산
- **Patrol Recovery**: 미션 종료 후 가장 가까운 순찰 경로로 복귀하여 순찰 재개
- **Multi-AMR Relay**: 차량의 번호판 촬영 위치와 자세를 후속 로봇에 전달
- **Zone-based Verification**: 일반 주정차 금지 구역, 장애인 전용 구역, 소방차 전용 구역의 판정 로직 구현
- **Monitoring**: 탐지 이벤트, 번호판 정보 및 단속 상태를 관제 화면에 표시

---

## 4. System Details

### 4.1 Webcam Detection & Coordinate Transformation

- YOLO를 이용하여 차량을 검출하고 Bounding Box를 생성합니다.
- 차량과 지면이 접하는 위치를 나타내기 위해 Bounding Box의 하단 중앙점을 대표 좌표로 사용합니다.
- Homography를 이용하여 영상의 픽셀 좌표를 지도 좌표계로 변환하고, 지정 구역 내 검출 결과만 처리합니다.
- 탐지 객체의 이벤트 ID, 구역 및 위치 정보를 JSON 형태로 AMR과 서버에 전달합니다.

관련 코드: [webcam/](webcam/)

<img src="assets/images/vehicle_perception.png" width="650" alt="vehicle_perception.png">

<img src="assets/images/vehicle_detection.png" width="420" alt="vehicle_detection.png">

### 4.2 AMR1 Patrol & Mission Planning

순찰 중 탐지 이벤트가 발생했을 때 기존 순찰을 유지하면서 새로운 목표를 효율적으로 처리할 수 있도록 경로를 구성하였습니다.

| State | Description |
|---|---|
| PATROL | 현재 위치에서 다음 순찰 거점까지의 경로 생성 및 순찰 |
| MISSION | 순찰 중단 후 탐지 목표를 순차적으로 방문 |
| RETURN | 현재 위치에서 기존 순찰 경로로 복귀 |

- **Default Patrol**: 사전에 정의한 순찰 거점 사이의 경로를 Nav2의 `getPath()`로 계산합니다. 순찰 경로의 웨이포인트와 누적 거리를 저장합니다.
- **Mission Target Processing**: 웹캠에서 전달한 차량 위치에 구역별 접근 오프셋을 적용하고, 중복 목표를 제외합니다.
- **Mission Ordering**: 현재 로봇과 각 목표에 가장 가까운 순찰 웨이포인트를 찾고, 순환 경로의 진행 방향 기준 거리를 계산하여 목표를 정렬합니다.

  `distance = (target_s - robot_s + total_length) % total_length`

  위 식은 순환 경로상의 방문 순서를 설명하기 위한 표현입니다. 실제 코드는 누적 거리 차이가 음수일 경우 전체 순찰 경로 길이를 더합니다. 전체 방문 거리의 최적해를 보장하는 알고리즘은 아닙니다.

- **Path Regeneration**: 정렬된 목표 사이의 주행 경로를 순차적으로 계산한 뒤 `followPath()`로 이동합니다.
- **Patrol Recovery**: 미션 종료 위치에서 가장 가까운 순찰 웨이포인트까지 연결 경로를 생성하고, 해당 순찰 구간의 남은 경로를 이어 붙여 순찰을 재개합니다.
- **Pending Mission**: 기존 미션 진행 중 수신된 새로운 목표는 대기열에 저장합니다.

관련 코드: [amr/amr_move.py](amr/amr_move.py)

<img src="assets/images/slam_map.png" width="650" alt="slam_map.png">

<img src="assets/images/patrol_planning.png" width="650" alt="patrol_planning.png">

<img src="assets/images/navigation_path.png" width="420" alt="navigation_path.png">

### 4.3 AMR Relay & Mission Execution

AMR1은 목표에 도착한 뒤 번호판 확인을 수행하며, 번호판 이미지가 확보된 경우 현재 로봇의 위치와 자세를 AMR2에 전달합니다.

- **AMR1 → AMR2**: 이벤트 ID, 구역, 지도 기준 위치 및 Quaternion 자세 전달
- **Mission Queue**: AMR2는 AMR1 또는 웹캠에서 수신한 미션을 FIFO 방식으로 처리
- **Navigation**: Nav2의 `NavigateToPose` 액션을 이용하여 목표 위치로 이동
- **Verification**: 카메라 영상과 이벤트 정보를 OCR 노드에 전달하여 구역별 결과 수신
- **Docking**: 미션 완료 후 충전독 위치로 이동하여 자동 도킹 수행

관련 코드: [amr2/amr2_mission_yolo_depth.py](amr2/amr2_mission_yolo_depth.py)

### 4.4 Plate Detection & OCR

- AMR의 OAK-D 카메라 영상에서 YOLO를 이용하여 번호판 영역을 검출합니다.
- AMR1에는 LiDAR ROI와 RANSAC/PCA 기반 선형 추정, 보정 이동 및 번호판 재탐색 로직이 포함되어 있습니다.
- 번호판 영역의 이미지를 Google Cloud Vision OCR에 전달하여 문자 정보를 추출합니다.
- 일반 주정차 금지 구역에서는 1차 등록 번호판과 2차 번호판을 비교합니다.
- 장애인 전용 구역과 소방차 전용 구역은 데모용 등록 정보 및 차량 판정 규칙에 따라 분기 처리합니다.

관련 코드: [detect/plate_ocr_node.py](detect/plate_ocr_node.py)

<img src="assets/images/ocr_pipeline.png" width="650" alt="ocr_pipeline.png">

<img src="assets/images/robot_localization.png" width="650" alt="robot_localization.png">

### 4.5 Server & Monitoring

- **Django API**: ROS2 Bridge로 전달된 차량 탐지, 번호판 등록 및 판정 결과 처리
- **Supabase**: 차량 이벤트 및 번호판 정보 저장
- **Flask Dashboard**: 단속 목록, 카메라 영상, 등록 차량 목록 및 현황 조회
- **Event Status**: 탐지(`DETECTED`), 번호판 등록(`SCANNED`), 경고 처리(`WARNING_ISSUED`) 상태 관리

관련 코드: [server_monitor/](server_monitor/)

<img src="assets/images/server_architecture.png" width="650" alt="server_architecture.png">

<img src="assets/images/monitoring_dashboard.png" width="650" alt="monitoring_dashboard.png">

### 4.6 Troubleshooting

**순찰·미션 경로 전환 및 복귀**

- 문제: 순찰 도중 새로운 목표가 발생하면 기존 목표 순서와 무관하게 접근하여 불필요한 이동이 발생할 수 있습니다.
- 대응: 순찰 경로상의 누적 거리로 미션 방문 순서를 설정하고, 미션 종료 후 가까운 순찰 웨이포인트에 재합류하도록 경로를 구성하였습니다.

**Nav2 경로 추종 및 번호판 탐지**

- 문제: 일부 환경에서 경로는 생성되었지만 로봇이 벽 쪽에 가까워지거나 목표까지 주행하지 못하는 현상이 발생하였습니다.
- 대응: FollowPath의 PathAlign 및 PathDist 관련 파라미터를 조정하여 주행을 반복 테스트하였습니다.
- 결과: 파라미터 조정 후 일부 주행 실패가 줄었으나 벽면 접근 현상의 근본 원인은 규명하지 못하였습니다. 번호판 인식 및 통합 구동 문제도 남아 있어 최종 시연은 시나리오별로 나누어 진행하였습니다.

<img src="assets/images/navigation_issue.png" width="420" alt="navigation_issue.png">

### 4.7 ROS2 Communication

| Topic | Description |
|---|---|
| `/webcam_objects/map_detections` | 탐지 차량의 지도 좌표와 이벤트 정보 |
| `/webcam_images/webcam1/detections` | 웹캠 검출 영상 |
| `/robot2/amcl_pose` | AMR1 지도 기준 위치 및 자세 |
| `/robot2/mission_targets` | 미션 목표 RViz 시각화 |
| `/robot2/debug_path` | 생성 경로 RViz 시각화 |
| `/a_to_b` | AMR1에서 AMR2로 촬영 위치 및 이벤트 정보 전달 |
| `/robot2/target_plate_image`, `/robot2/plate_id` | AMR1 번호판 영상 및 이벤트 정보 |
| `/robot4/target_plate_image`, `/robot4/plate_id` | AMR2 번호판 영상 및 이벤트 정보 |
| `/match_result` | 일반 주정차 금지 구역 번호판 비교 결과 |
| `/disabled_result_amr` | 장애인 전용 구역 판정 결과 |
| `/firecar_result_amr` | 소방차 전용 구역 판정 결과 |

---

## 5. Demo

실습 환경에서 모형 차량을 대상으로 차량 검출, 순찰 주행 및 관제 기능을 테스트하였습니다. 최종 시연은 시나리오별로 나누어 진행하였습니다.

### 5.1 Webcam Detection

<img src="assets/demo/vehicle_detection.gif" width="480" alt="Webcam detection">

### 5.2 Patrol Navigation (5×)

<img src="assets/demo/patrol_navigation.gif" width="480" alt="Patrol navigation">

### 5.3 Monitoring Dashboard (2×)

<img src="assets/demo/monitoring_dashboard.gif" width="700" alt="Monitoring dashboard">

### 5.4 Robot Demonstration (3×)

<img src="assets/demo/integrated_demo.gif" width="640" alt="Robot demonstration">

---

## 6. Technical Specifications

| Component | Description |
|---|---|
| Robot | TurtleBot 4 × 2 |
| Sensor | RPLIDAR, OAK-D Pro, Fixed Webcam |
| OS | Ubuntu 22.04 |
| Middleware | ROS2 Humble |
| Navigation | Nav2, AMCL, SLAM |
| Vision | Ultralytics YOLO, OpenCV, Homography |
| OCR | Google Cloud Vision |
| Backend / DB | Django, Supabase |
| Monitoring | Flask |
| Programming Language | Python |

---

## 7. Project Structure

로봇 제어, 비전 인식, OCR, 서버 기능을 모듈별로 구성하였습니다.

```text
alley-park-patrol/
├── amr/                  # AMR1 순찰 및 미션 경로 제어
├── amr2/                 # AMR2 미션 및 도킹 제어
├── webcam/               # 차량 인식과 지도 좌표 변환
├── detect/               # 번호판 OCR 및 비교
├── ai_models/            # YOLO 모델 가중치
├── server_monitor/       # Django, ROS2 Bridge, Flask
├── test/                 # 기능 검증 스크립트
├── assets/               # 발표 이미지 및 시연 자료
│   ├── images/
│   └── demo/
├── README.md
├── .gitignore
└── LICENSE
```

---

## 8. Prerequisites & Installation

### 8.1 Software Dependencies

- ROS2 Humble, TurtleBot 4 ROS2 패키지, Nav2 및 Nav2 Simple Commander
- Python 3, NumPy, OpenCV, cv_bridge, transforms3d, Ultralytics
- Google Cloud Vision API 사용 환경
- Django 및 관련 서버 패키지 (`server_monitor/requirements.txt` 참고), Flask

### 8.2 Runtime Configuration

- 두 로봇의 ROS2 네임스페이스 및 통신 환경을 실제 장비 설정에 맞게 구성합니다.
- SLAM 지도, Nav2 설정, 순찰 거점, 구역 좌표, 도킹 좌표를 실습 환경에 맞게 설정합니다.
- 웹캠의 Homography 캘리브레이션 JSON과 모델 경로가 필요합니다.
- 모델 파일은 `ai_models/`에 포함되어 있으나 각 노드에서 사용하는 모델 경로를 별도로 맞춰야 합니다.
- Google Cloud Vision 인증 정보는 `GOOGLE_APPLICATION_CREDENTIALS` 환경변수를 통해 연결합니다.
- Django 데이터베이스 접속 정보와 비밀 키는 환경변수로 설정합니다.

본 저장소는 프로젝트에서 개발한 Python 노드 및 서버 코드를 포함하며, ROS2 워크스페이스 전체는 포함하지 않습니다. 별도의 장비에서 재현하려면 ROS2 패키지와 실제 지도, 네트워크 및 센서 환경 설정이 필요합니다. 새 장비에서의 전체 구동은 검증하지 않았습니다.

---

## 9. Team Contribution

AMR1의 순찰·미션·복귀 경로 계획은 서영채가 담당하였으며, AMR2 및 웹캠 인식 파트와 연동하여 미션 전달과 주행 제어를 구현하였습니다.

| Member | Role |
|---|---|
| 서영채 | AMR1 Patrol, Mission Planning & Navigation |
| 이동근 | AMR2 Mission Control & Navigation |
| 조해벽 | Plate Recovery & AMR Integration |
| 김봉준 | Webcam Detection & Coordinate Transformation |
| 김혜승 | Object Detection & OCR |
| 박현정 | OCR, Plate Verification & System Monitor |
| 김동민 | Backend, Database & System Monitor |
| 강하빈 | Project Management, Documentation & Presentation |

### Original Project

본 저장소는 팀 프로젝트 결과물을 개인 포트폴리오용으로 정리한 저장소입니다. 기존 라이선스와 팀원별 기여도를 유지하며, 전체 개발 이력은 원본 저장소에서 확인할 수 있습니다.

- [Original Repository – habin-k/Alley_Park_Patrol](https://github.com/habin-k/Alley_Park_Patrol)
- [Apache License 2.0](LICENSE)

## 10. Portfolio Repository Notes

본 저장소는 팀 프로젝트의 최종 결과물을 바탕으로 개인 포트폴리오용으로 정리한 저장소입니다.

- 기존 로봇 제어, 객체 인식, OCR 및 관제 시스템의 구현 로직을 유지했습니다.
- Google Cloud Vision API 키는 소스 코드에서 제거하고 환경변수로 관리하도록 변경했습니다.
- 프로젝트 구조, 기술 설명 및 시연 자료를 추가했습니다.
- 기존 라이선스와 팀원별 기여도를 유지했습니다.

OCR 기능을 실행하려면 Google Cloud Vision API 키를
GCP_API_KEY 환경변수에 설정해야 합니다.
.env.example 파일을 참고해 실행 환경을 구성할 수 있습니다.

원본 프로젝트의 개발 환경에 따라 모델 경로, 서버 IP,
ROS2 네임스페이스 등의 설정 변경이 필요할 수 있습니다.

원본 저장소: https://github.com/habin-k/Alley_Park_Patrol


### Development Environment

관제 서버의 로그인 및 세션 설정은 프로젝트 실습 환경을
기준으로 구성되어 있으며, 실제 서비스 운영을 위해서는
별도의 인증 및 보안 설정이 필요합니다.

## 11. Project Documents

- [최종 프로젝트 발표 자료 (PDF)](docs/final_presentation.pdf)
