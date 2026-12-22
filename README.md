# Hand2Act

**한 대의 RGB 카메라로 사람의 맨손 시연을 로봇 행동 데이터로 변환하는 시스템**

서울과학기술대학교 컴퓨터비전 텀프로젝트 (2026) · 팀 수제(手製): 박민수, 정수환, 정제유

## 프로젝트 목적

로봇의 모방학습(Imitation Learning)에는 관측 영상뿐 아니라 각 시점에 로봇이 어떻게 움직여야 하는지를 나타내는 **Action Label**이 필요하다. 이를 수집하기 위해 실제 로봇을 직접 조작하거나 VR 컨트롤러, 전용 그리퍼 등의 장비를 사용하는 경우가 많다.

Hand2Act는 별도의 착용형 장비 없이 사람의 손을 촬영한 RGB 영상으로부터 로봇 조작에 필요한 정보를 추출한다. 궁극적으로는 실제 로봇이 없는 환경에서도 사람의 시연을 로봇 학습 데이터로 활용할 수 있게 하는 것이 목표다.

- **입력:** 고정된 단안 RGB 카메라로 촬영한 맨손 동작
- **출력:** 로봇 End-effector의 위치·자세(6-DoF)와 그리퍼 개폐 상태(1-DoF)
- **검증:** 추출한 행동을 MuJoCo에서 재생하고 실제 PiPER 양팔 로봇의 실시간 제어에 적용

이번 프로젝트에서는 행동 추출과 로봇 조작까지 구현했다. 추출한 데이터로 정책을 학습시키는 단계는 후속 연구 범위다.

## 데모

### 1. 사람의 시연 영상 → Trajectory 추출 → 비동기 로봇 행동 재생

[![비전 기반 궤적 추출 및 MuJoCo 양팔 행동 재생](demos/offline-replay.gif)](demos/offline-replay.mp4)

왼쪽은 사람이 맨손으로 큐브를 쌓는 시연 영상이고, 오른쪽은 해당 영상에서 비전 기반으로 추출한 End-effector trajectory(6-DoF)와 그리퍼 동작을 따라가는 MuJoCo 양팔 로봇이다.

두 화면은 비교를 위해 함께 재생했지만, **실시간 Teleoperation이 아니다.** 사람의 시연을 먼저 촬영한 뒤 trajectory를 추출·저장하고, 이후 로봇이 저장된 궤적을 비동기적으로 재생하는 방식이다. 이 실험에서는 작업 공간과 물체의 절대 위치 정합에 depth 정보를 별도로 사용했다.

이를 통해 공장과 같이 작업 환경과 물체의 배치가 일정한 반복 작업에서는, **실제 로봇을 사용하지 않고 사람의 시연만으로 로봇 행동 데이터를 수집할 수 있다는 가능성**을 확인했다.

[원본 영상 보기](demos/offline-replay.mp4)

### 2. 실제 로봇 양팔 실시간 Teleoperation

| 양팔 Pick-and-Place (상단 시점) | 양팔 반복 Pick-and-Place |
| --- | --- |
| [![PiPER 양팔 로봇 Pick-and-Place](demos/bimanual-piper.gif)](demos/bimanual-piper.mp4) | [![PiPER 양팔 반복 작업](demos/bimanual-piper-repeat.gif)](demos/bimanual-piper-repeat.mp4) |
| [원본 영상 보기](demos/bimanual-piper.mp4) | [원본 영상 보기](demos/bimanual-piper-repeat.mp4) |

1번 데모와 달리, 고정된 RGB 카메라로 양손의 움직임을 실시간 추정하고 각 손의 움직임을 대응하는 PiPER 로봇팔에 전달한다. 손을 쥐면 그리퍼가 닫히고 펴면 열린다. 실제 로봇의 반복적인 Pick-and-Place 작업에 적용하여 실시간 제어 가능성을 확인했다.

*일부 데모는 동작 확인을 위해 배속 편집된 영상 또는 GIF 미리보기다.*

## 구현 방법

```text
단안 RGB 영상
  │
  ├─ MediaPipe: 손 관절점 21개 검출
  ├─ 실측 손 크기 + PnP(IPPE): 손바닥 3D 위치·회전 복원
  ├─ 자세 후보 선택 및 LM refinement
  ├─ SteadyPalm: 주먹을 쥘 때 발생하는 깊이 추정 불안정 완화
  └─ 손가락 굽힘 기반 그리퍼 상태 추정
           │
           ▼
     EE pose (6-DoF) + Gripper (1-DoF)
           │
           ├─ 행동 데이터 기록 및 오프라인 재생
           └─ 상대 위치 매핑 + DLS IK → MuJoCo / 실제 PiPER
```

### 단안 영상의 깊이 추정

일반적인 2D 손 관절점만으로는 실제 공간에서 손이 얼마나 멀리 있는지 알기 어렵다. 손목부터 중지 MCP 관절까지의 길이를 직접 측정하여 손바닥 모델의 실제 크기를 정하고, 손목과 네 개의 MCP 관절(총 5점)에 대한 planar PnP로 metric 3D 자세를 추정했다.

IPPE가 반환하는 자세 후보는 재투영 오차, 이전 프레임과의 회전 연속성, MediaPipe의 상대 깊이로 계산한 손바닥 법선을 기준으로 선택한다.

### SteadyPalm

주먹을 쥘 때 손가락 관절점이 가려지거나 검출 위치가 달라져 깊이가 순간적으로 튀는 문제가 발생한다. 회전을 One Euro Filter로 안정화한 뒤, 회전을 고정하고 translation을 다시 추정한다. 손 모델과 일치하지 않는 관측은 제외한다.

### 로봇 제어

추정된 손의 움직임을 End-effector 목표로 변환하고 Damped Least Squares IK를 적용한다. 실제 양팔 제어에서는 카메라와 로봇 base 사이의 절대 외부 파라미터를 요구하지 않는 상대 매핑(clutch)을 사용했다. 최종 설정에서는 yaw 회전을 추종하며 그리퍼를 닫은 동안 방향을 고정한다.

## 실험 결과

최종 실험 환경은 RealSense D435i 한 대(고정, RGB 640×480, 30 FPS 카메라 스트림), MuJoCo 및 실제 AgileX PiPER 양팔이다. 개발 과정에서는 D415도 사용했으며, RealSense depth는 온라인 손 추적과 로봇 제어에 입력하지 않고 비교 평가용으로 기록했다.

| 평가 항목 | 결과 |
| --- | ---: |
| X축 / Y축 이동량 RMSE | 8.8 / 6.6 mm |
| 깊이(Z축) 이동량 RMSE | 23.2 mm |
| 3차원 이동량 RMSE | 25.7 mm |
| depth 비교 기준 유효 프레임 비율 | 98.4% |
| 주먹 상태의 프레임 간 35 mm 초과 위치 변화 비율 | 3.27% → 0.34% |
| 주먹 상태 깊이 방향 떨림 | 4.26 → 2.19 mm |

- 이동량 RMSE는 D415 개발 세션에서 RGB 추정 결과를 depth 기반 비교 기준과 대조한 값이다. 절대적인 ground truth를 측정한 결과는 아니다.
- 35 mm 초과 위치 변화 비율은 파라미터 조정에도 사용한 녹화 세션 4개에서 SteadyPalm 적용 전후를 비교한 것이다.
- 깊이 방향 떨림은 라이브 세션 1개의 결과다.

## 실행

Python 3.12를 권장한다.

```bash
git clone https://github.com/swaaniida/Hand2Act.git
cd Hand2Act
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

일반 웹캠에서 손 위치·자세 추정 확인:

```bash
python -m handdata.apps.quicktest --wrist-middle 0.09
```

`0.09`는 손목부터 중지 MCP까지의 길이를 미터 단위로 지정한 예시다. RealSense가 없는 환경은 필요에 따라 `requirements.txt`에서 `pyrealsense2`를 제외할 수 있다.

RealSense RGB 영상으로 손 모델 생성 및 기록:

```bash
python -m handdata.apps.mono_realsense --serial <camera_serial> --wrist-middle 0.09 --record
```

양손을 이용한 MuJoCo 양팔 제어:

```bash
mjpython -m handdata.apps.bimanual_realsense --serial <camera_serial> \
    --hand-model data/mono_d415/<session>/hand_model.json --record
```

Linux에서는 `mjpython` 대신 `python`을 사용한다. 실제 PiPER 연결에는 Linux, CAN 및 `piper_sdk==0.6.1`이 필요하며, 실제 동작 전 [원본 실행 가이드](https://github.com/MIMI-MINSOO/Hand2Act#54-실제-piper-양팔-linux-can)의 읽기 전용 점검과 dry-run 절차를 따라야 한다.

## 저장소 구조

| 경로 | 내용 |
| --- | --- |
| `handdata/core/` | 손 검출, 카메라 모델, 3D 자세 추정 및 필터링 |
| `handdata/calib/` | 카메라 및 손 모델 보정 |
| `handdata/robot/` | 그리퍼 추정, 로봇 매핑, IK 및 PiPER 제어 |
| `handdata/apps/` | 실시간 제어, 기록, 재생 및 평가 |
| `configs/` | 카메라·로봇별 설정 |
| `demos/` | 실제 로봇 및 오프라인 재생 영상 |
| `tests/` | 합성 데이터 및 시뮬레이션 기반 테스트 |

```bash
python -m pytest tests -q
```

기존 프로젝트 검증 결과(2026-12-09, Linux): 128 passed, 3 skipped, 1 failed(타이밍 관련 실패로 보고됨).

## 한계 및 향후 방향

- 단안 카메라는 깊이 방향 오차가 상대적으로 크며, 실제 손 크기 측정의 정확도에 의존한다.
- 손의 가림, 주먹 자세 및 카메라 시야 이탈에 따라 손 관절점 추정이 불안정해질 수 있다.
- 현재는 고정 카메라 기반이며, 움직이는 카메라나 1인칭 시점으로의 확장은 후속 과제다.
- 기록된 행동을 학습용 데이터셋으로 구성하고 실제 모방학습 정책의 성능을 검증하는 단계는 아직 진행하지 않았다.

## 공동 개발 및 참고 자료

[원본 팀 저장소](https://github.com/MIMI-MINSOO/Hand2Act) · [전체 개발 및 실험 기록(full-dev)](https://github.com/MIMI-MINSOO/Hand2Act/tree/full-dev)

사용한 외부 프로젝트: MediaPipe, [hand-control-robot](https://github.com/advaithdasu/hand-control-robot), [agx_arm_urdf](https://github.com/agilexrobotics/agx_arm_urdf). 외부 코드와 모델의 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고한다.
