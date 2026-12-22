# Hand2Act

**로봇 없이, 사람의 손으로 로봇의 Action Label을 수집한다.**

서울과학기술대학교 컴퓨터비전 텀프로젝트 (2026)  
팀 수제(手製) — 박민수, 정수환, 정제유

## 프로젝트 목표

수제(手製)는 로봇이나 전용 조작 장비가 아닌 우리의 손만으로 데이터를 제작한다는 의미다.

로봇의 모방학습에 필요한 Action Label을 수집하려면 일반적으로 실제 로봇을 조작해야 한다. Hand2Act는 이 과정을 사람의 시연 영상으로 대체하고자 시작한 프로젝트다.

한 대의 RGB 카메라로 맨손을 촬영하고, 손의 움직임을 비전 기반으로 복원해 로봇의 End-effector(EE) 위치·자세(6-DoF)와 그리퍼 상태(1-DoF)를 시간에 따른 trajectory로 추출한다. 특정 로봇의 관절값 대신 EE pose를 기록하므로 서로 다른 로봇에 적용할 수 있는 형태의 데이터를 얻는 것이 목표다.

이번 프로젝트에서는 추출한 trajectory의 유효성을 오프라인 로봇 행동 재생과 실제 로봇의 실시간 Teleoperation을 통해 검증했다. **Teleoperation 자체가 프로젝트의 목적은 아니다.**

## 데모

### 1. 사람의 시연 영상 → Trajectory 추출 → 비동기 로봇 행동 재생

[![맨손 시연 영상과 추출한 trajectory의 MuJoCo 재생](demos/offline-replay.gif)](demos/offline-replay.mp4)

왼쪽은 로봇 없이 촬영한 사람의 큐브 쌓기 시연, 오른쪽은 해당 영상에서 추출한 EE trajectory와 그리퍼 동작을 재현하는 MuJoCo 양팔 로봇이다.

두 화면을 나란히 배치했지만 실시간으로 연결되어 있지는 않다. 사람의 시연을 먼저 촬영하고, 영상에서 action을 추출한 뒤 저장된 trajectory를 로봇에서 비동기적으로 재생했다. 작업 공간과 물체 위치의 정합에는 depth 정보를 별도로 사용했다.

이 실험을 통해 공장과 같이 작업 환경과 물체의 배치가 일정한 반복 작업에서는 실제 로봇을 사용하지 않고도 맨손 시연으로 행동 데이터를 수집할 수 있다는 가능성을 확인했다.

[영상 보기](demos/offline-replay.mp4)

### 2. 실제 로봇 Teleoperation을 통한 검증

| 양팔 Pick-and-Place | 양팔 반복 Pick-and-Place |
| --- | --- |
| [![PiPER 양팔 Pick-and-Place](demos/bimanual-piper.gif)](demos/bimanual-piper.mp4) | [![PiPER 양팔 반복 작업](demos/bimanual-piper-repeat.gif)](demos/bimanual-piper-repeat.mp4) |
| [영상 보기](demos/bimanual-piper.mp4) | [영상 보기](demos/bimanual-piper-repeat.mp4) |

비전으로 추정한 손의 EE trajectory가 실제 로봇 조작에도 사용될 수 있는지 확인하기 위해 PiPER 양팔에 실시간으로 전달했다. 동일한 Pick-and-Place 작업을 VR Teleoperation(PICO)과 Hand2Act로 수행하고 에피소드당 소요 시간을 비교했다.

| 조작 방식 | 에피소드당 평균 소요 시간 |
| --- | ---: |
| VR Teleoperation (PICO) | 약 54초 |
| Hand2Act | 약 67초 |

Hand2Act가 VR보다 약 13초 더 소요되었지만, VR 헤드셋이나 컨트롤러 없이 RGB 영상으로 추정한 행동만으로 동일한 작업을 수행할 수 있었다. 이를 통해 추출된 action이 실제 조작에 활용될 수 있음을 확인했다. 이 결과는 해당 실험의 시간 비교이며, 다양한 작업이나 사용자에 대한 일반화 성능을 의미하지는 않는다.

*GIF는 미리보기이며 일부 영상은 배속 편집되어 있다.*

## 구현

```text
RGB 영상
  → MediaPipe 손 관절점 검출 (21개)
  → 손바닥 PnP (IPPE + LM)
  → SteadyPalm + 손가락 굽힘 추정
  → EE pose (6-DoF) + Gripper (1-DoF)
       ├─ Action trajectory 기록 및 오프라인 재생
       └─ 실시간 IK 및 로봇 제어 (검증)
```

### Hand Pose 추정

단안 영상에서 손의 절대 깊이를 복원하기 위해 실제 손 크기를 사용했다. 손목과 네 개의 MCP 관절을 손바닥의 평면 템플릿으로 구성하고, 손목–중지 MCP 사이의 실측 거리로 크기를 정한다. ChArUco 보드를 이용한 손 모델 및 좌표계 보정도 지원한다.

MediaPipe에서 검출한 관절점에 IPPE를 적용한다. 두 자세 후보 중 재투영 오차와 이전 프레임과의 회전 연속성, MediaPipe의 손바닥 법선을 기준으로 하나를 선택한 뒤 LM으로 정밀화한다.

### SteadyPalm

주먹을 쥘 때 가림으로 인해 관절점이 흔들리면 깊이 추정값이 크게 변한다. One Euro Filter로 손바닥 회전을 안정화하고, 해당 회전을 고정한 상태에서 위치를 다시 추정한다. 관측점과 손 모델이 일치하지 않는 프레임은 제외한다. 그리퍼 상태는 네 손가락의 굽힘 정도로 결정한다.

### 로봇 매핑

추정된 손 pose를 로봇 EE 목표로 변환한 뒤 DLS IK를 적용한다. 오프라인 재생에서는 작업 공간의 좌표를 정합하고 기록된 trajectory를 사용한다. 실제 양팔 Teleoperation은 절대 좌표 정합 없이 clutch-relative mapping을 사용하며, 최종 설정에서는 yaw를 추종하고 주먹을 쥔 동안 방향을 고정한다.

## 추정 정확도

최종 실험은 고정된 RealSense D435i의 RGB 스트림(640×480, 30 FPS)을 사용했다. 개발 과정에서는 D415도 사용했다. Depth는 온라인 손 자세 추정 및 Teleoperation의 입력으로 사용하지 않았다.

| 평가 항목 | 결과 |
| --- | ---: |
| X / Y축 이동량 RMSE | 8.8 / 6.6 mm |
| Z축 이동량 RMSE | 23.2 mm |
| 3D 이동량 RMSE | 25.7 mm |
| Depth 비교 기준 유효 프레임 비율 | 98.4% |
| 주먹 상태에서 프레임 간 35 mm 초과 위치 변화 비율 | 3.27% → 0.34% |
| 주먹 상태 깊이 방향 떨림 | 4.26 → 2.19 mm |

이동량 오차는 D415 개발 세션의 depth 기반 추정값을 비교 기준으로 사용했으며, 절대적인 ground truth는 아니다. 35 mm 초과 변화 비율은 파라미터 조정에도 사용된 녹화 세션 4개를 대상으로 했고, 깊이 방향 떨림은 라이브 세션 1개에서 측정했다.

## 실행

Python 3.12 권장.

```bash
git clone https://github.com/swaaniida/Hand2Act.git
cd Hand2Act
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

웹캠으로 손 pose 추정 확인:

```bash
python -m handdata.apps.quicktest --wrist-middle 0.09
```

`0.09`는 손목–중지 MCP 사이의 거리(m)이며 사용자에 맞게 수정한다. 웹캠만 사용하는 경우 필요에 따라 `pyrealsense2`를 제외할 수 있다.

RealSense RGB 영상 기록 및 손 모델 생성:

```bash
python -m handdata.apps.mono_realsense --serial <camera_serial> --wrist-middle 0.09 --record
```

MuJoCo 양팔 Teleoperation:

```bash
mjpython -m handdata.apps.bimanual_realsense --serial <camera_serial> \
    --hand-model data/mono_d415/<session>/hand_model.json --record
```

Linux에서는 `mjpython` 대신 `python`을 사용한다. 실제 PiPER 구동에는 Linux, CAN, `piper_sdk==0.6.1`이 필요하다. 하드웨어 구동 전 [원본 실행 가이드](https://github.com/MIMI-MINSOO/Hand2Act#54-실제-piper-양팔-linux-can)의 check 및 dry-run 절차를 참고한다.

## 코드 구조

| 경로 | 내용 |
| --- | --- |
| `handdata/core/` | 카메라 모델, 손 검출, pose 추정 및 필터 |
| `handdata/calib/` | 카메라·손 모델 보정 |
| `handdata/robot/` | 그리퍼, EE 매핑, IK, PiPER 제어 |
| `handdata/apps/` | 추적, 기록, 재생 및 평가 |
| `configs/` | 카메라·로봇 환경별 설정 |
| `demos/` | 시연 및 검증 영상 |
| `tests/` | 테스트 |

테스트: `python -m pytest tests -q`  
기존 검증 결과(2026-12-09, Linux): 128 passed, 3 skipped, 1 failed(타이밍 관련 실패로 보고됨).

## 한계 및 향후 연구

단안의 깊이 추정 오차와 개인별 손 크기 차이, 가림이 남은 문제다. 현재의 고정 카메라 구성을 egocentric 시점으로 확장하고, 다양한 로봇 플랫폼에서 trajectory를 재사용하는 것이 다음 목표다.

이번에는 action trajectory 추출과 로봇 조작을 검증했으며, 수집한 데이터로 모방학습 정책을 학습·평가하는 단계는 진행하지 않았다.

## 참고

[원본 팀 저장소](https://github.com/MIMI-MINSOO/Hand2Act) · [전체 개발 및 실험 기록](https://github.com/MIMI-MINSOO/Hand2Act/tree/full-dev)

외부 프로젝트: MediaPipe, [hand-control-robot](https://github.com/advaithdasu/hand-control-robot), [agx_arm_urdf](https://github.com/agilexrobotics/agx_arm_urdf). 라이선스 및 출처는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고한다.
