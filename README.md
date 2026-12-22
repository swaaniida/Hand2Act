# Hand2Act

Monocular RGB hand tracking for robot action extraction and bimanual teleoperation.

Hand2Act estimates a metric 6-DoF hand pose and a gripper command from a single fixed RGB camera. We use the estimated motion to control simulated and physical AgileX PiPER arms, without a wearable controller or depth input to the online tracking pipeline.

Computer Vision term project, Seoul National University of Science and Technology (2026).

Team 수제 (手製): 박민수, 정수환, 정제유.

## Demonstrations

- [Physical PiPER arms — bimanual pick-and-place (top view)](demos/bimanual-piper.mp4)
- [Offline action reconstruction — cube stacking in MuJoCo](demos/offline-replay.mp4)

## Method

```text
RGB frame
  -> MediaPipe hand landmarks
  -> Hand-size calibration + planar PnP (IPPE)
  -> Pose disambiguation and LM refinement
  -> SteadyPalm (rotation filtering and translation re-estimation)
  -> Hand pose + fist-based gripper command
  -> Clutch-relative mapping + IK
  -> MuJoCo / PiPER
```

- **Metric pose:** five palm landmarks (wrist and four MCP joints) and a measured wrist-to-middle-MCP distance establish scale. IPPE candidates are selected using reprojection error, temporal consistency and the MediaPipe palm normal.
- **Grasp stability:** closing the hand can shift the detected palm landmarks and cause depth jumps. SteadyPalm filters the rotation and re-estimates translation while rejecting inconsistent observations.
- **Robot control:** hand displacement is mapped to end-effector motion. The final real-robot configuration uses relative mapping with yaw-only wrist control and orientation locking during grasping. It does not require camera-to-robot extrinsic calibration.

## Experiments

The final setup uses a fixed RealSense D435i (640 × 480 RGB, 30 fps camera stream). Depth is recorded separately for comparison, not supplied to online pose estimation.

| Metric | Result |
| --- | ---: |
| X / Y displacement RMSE | 8.8 / 6.6 mm |
| Depth-axis RMSE | 23.2 mm |
| 3D displacement RMSE | 25.7 mm |
| Depth-reference coverage | 98.4% |
| Frame-to-frame jumps over 35 mm during fist closure | 3.27% → 0.34% |
| Depth-axis jitter in a live session | 4.26 → 2.19 mm |

The RMSE values compare RGB-derived motion against a depth reference from a recorded D415 development session, rather than motion-capture ground truth. The final presentation setup uses the D435i. Jump-rate results use four recorded sessions also used for tuning; the jitter result is from one live session.

We demonstrated single- and dual-arm control in MuJoCo, cube stacking via offline replay, and bimanual pick-and-place with physical PiPER arms. The offline absolute replay uses depth to register the scene and is separate from the RGB-only online control pipeline.

[Bimanual simulation recordings](https://github.com/MIMI-MINSOO/Hand2Act/tree/full-dev/shared/bimanual) · [Offline replay experiments](https://github.com/MIMI-MINSOO/Hand2Act/tree/full-dev/shared/absolute_replay) · [Full development archive](https://github.com/MIMI-MINSOO/Hand2Act/tree/full-dev)

## Getting started

Python 3.12 is recommended.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Webcam pose preview (replace 0.09 with your measured hand length in metres)
python -m handdata.apps.quicktest --wrist-middle 0.09
```

To record a RealSense RGB session and generate a hand model:

```bash
python -m handdata.apps.mono_realsense --serial <camera_serial> --wrist-middle 0.09 --record
```

For dual-arm MuJoCo teleoperation:

```bash
mjpython -m handdata.apps.bimanual_realsense --serial <camera_serial> \
    --hand-model data/mono_d415/<session>/hand_model.json --record
```

Use `python` instead of `mjpython` on Linux. RealSense support is optional for webcam mode; omit `pyrealsense2` from the dependency list if unavailable. Physical PiPER control additionally requires Linux, CAN and `piper_sdk==0.6.1`. Follow the read-only check and dry-run procedure in the [original setup guide](https://github.com/MIMI-MINSOO/Hand2Act/blob/main/README.md) before connecting live hardware.

## Code

- `handdata/core/` — camera models, hand tracking, pose lifting and filters
- `handdata/calib/` — camera and hand calibration
- `handdata/robot/` — pose mapping, gripper, IK and PiPER interface
- `handdata/apps/` — live control, recording, replay and evaluation
- `configs/` — camera, single-arm and bimanual configurations
- `tests/` — synthetic and simulated tests

Run tests with `python -m pytest tests -q`. The original project's December 9, 2026 Linux test report records 128 passed, 3 skipped and 1 failure (reported as timing-dependent).

## Limitations

Depth remains the least accurate axis, and metric scale depends on the measured hand size. Occlusion, a closed fist and a hand leaving the camera view can degrade tracking. The project demonstrates action extraction and teleoperation, not a trained robot policy or a validated imitation-learning dataset.

## Credits

This is a team project; the [original repository](https://github.com/MIMI-MINSOO/Hand2Act) contains the shared development history. Third-party code and assets include MediaPipe, [hand-control-robot](https://github.com/advaithdasu/hand-control-robot) and [agx_arm_urdf](https://github.com/agilexrobotics/agx_arm_urdf). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and applicable third-party licenses.
