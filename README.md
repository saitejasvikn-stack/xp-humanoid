# XP-Humanoid

A Physical AI humanoid simulation using MuJoCo, MediaPipe, and YOLOv8 for real-time human pose mirroring, dynamic walking, and object detection.

## What this does

- **Teleoperation**: MediaPipe reads human arm pose from a webcam; a PD controller drives the simulated humanoid's arms to mirror it in real time.
- **Locomotion**: A scripted sinusoidal gait cycle drives leg motion independent of pose input, auto-triggered by detected ankle motion.
- **Perception**: YOLOv8 runs object detection on the same camera feed.
- **Balance**: An IMU-based (torso orientation) fall-prevention system adds corrective torque on top of both the mirroring and gait systems.

## Robot model

The humanoid is built from MuJoCo's built-in primitive shapes (capsules for limbs, boxes for torso/pelvis/feet, spheres for ankle joints) rather than custom STL meshes — this keeps the repo fully self-contained with **no external mesh files required**. The skeleton (joint layout, ranges, and actuator gear ratios) is a 21-actuator bipedal humanoid: 6 actuators per leg, 4 per arm, 1 torso yaw.

Right-side limbs render blue, left-side limbs render orange/red, so the two halves are easy to distinguish visually.

## Hardware & performance

- NVIDIA GeForce RTX 4050 Laptop GPU (or equivalent)
- CUDA-accelerated vision (YOLOv8) and physics (MuJoCo) pipelines
- Windows 11, Python 3.11

## Current architecture

- Fixed PD gains per body part (not per-joint): `KP_LEG=450, KD_LEG=35`, `KP_ARM=180, KD_ARM=8`
- Open-loop gait: fixed-frequency sine wave, no ground-contact or balance feedback
- Balance correction is summed additively on top of arm/leg torques for any actuator with "pitch"/"roll" in its name
- Contact physics uses MuJoCo defaults; stability relies partly on a small 0.0005s timestep
- Body mass/inertia auto-computed by MuJoCo from primitive geometry

## Roadmap

- [ ] Replace scripted gait with a learned RL locomotion policy (PPO via `stable-baselines3`, treating the MuJoCo model as a Gym environment)
- [ ] ACT-policy-based manipulation, trained from teleoperation-collected demonstration data
- [ ] Sim-to-real transfer to a physical humanoid via Jetson Orin Nano
- [ ] Per-joint PD gain tuning instead of uniform per-body-part gains
- [ ] Optional: swap primitive geometry back for detailed STL meshes if higher visual fidelity is needed later

## Setup

```powershell
pip install mujoco opencv-python mediapipe ultralytics numpy --break-system-packages
python main.py
```

No mesh files or additional assets needed — this runs standalone with just `main.py` and `XP_robot_v2.xml`.

## Repo structure

```
main.py               - core simulation loop (camera thread + physics thread)
XP_robot_v2.xml        - MuJoCo model definition (primitive-shape geometry, no external meshes)
requirements.txt
```

## Known limitations

This is a teleoperation + scripted-motion demo, not an autonomous policy. There is no learned decision-making yet — the "AI" components (YOLOv8, MediaPipe) provide perception, but locomotion and arm motion are driven by hand-tuned control loops, not a trained policy.
