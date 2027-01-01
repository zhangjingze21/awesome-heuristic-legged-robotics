# Evidence Notes

Companion to the [awesome list](README.md). Numbers are reported by the original authors, not independently reproduced. Keep protocol differences, observation interfaces and deployment limitations visible.

## Motion tracking and whole-body control

| Project | Robot | Controller / observations | Reported evidence | Important limitation |
| --- | --- | --- | --- | --- |
| [CBWBT](https://fxxie2.github.io/cbwbt_blog/) ([code](https://github.com/fxxie2/cbwbt_blog)) | AgiBot X2 Ultra, Booster T2 | Agent-written whole-body planning and feedback; joint encoders and IMU; reference preview | X2: 86% completion on 47 unseen motions vs 97% for SuperMimic; CPU real-time simulation | No hardware execution reported; results differ across motion categories |
| [HeuristicMimic](https://github.com/han-xudong/HeuristicMimic) | Unitree G1 | iLQR-MPC and contact-aware feedback; 200 ms reference preview, 50 Hz | LAFAN40: 40/40 completed, 4.15 cm horizontal pelvis RMSE; external holdout: 27/40 completed | Simulation only; some control deadlines missed; external holdout harder |
| [CodeTrack](https://github.com/Huy-Quang-Dao/codeTrack) | Unitree G1 | C++ balance feedback; IMU and encoders; constants refined across 23 agent-led iterations | 70/70 simulations and 2/2 hardware runs of one dance excerpt | Feet remain planted; tuned to one clip; learned policy handles the transitions before/after the dance |
| [Heuristic Mimic](https://github.com/JiahuiLei/Heuristic-Mimic) | Unitree R1 | C++ estimation, planning and feedback; joints and IMU | Four simulated dances; 12/26 completed physical trials | Frequent hardware failures; no robot driver included |

## Locomotion and recovery

| Project | Robot | Controller / observations | Reported evidence | Important limitation |
| --- | --- | --- | --- | --- |
| [G1 in 1,318 Bytes](https://x.com/ZenCao2/status/2138370446269780158) | Unitree G1 | Author-posted Python/NumPy controller, using MuJoCo sensor data; 1,318 bytes compressed (1,557 bytes unpacked) | Author reports walking, turning, recovering from falls and resuming the path at 500 Hz in MuJoCo | Social-post demonstration; no standardized held-out evaluation, complete runnable harness or hardware deployment established | 
| [Zero-NN Humanoid](https://github.com/ottoctrl/zero-nn-humanoid) | Unitree G1 | Compact NumPy feedback laws, derivative-free parameter search and separate recovery logic | ~2 m/s flat-ground gait; 32/32 randomized parkour simulations for the fast controller | Simulation only; different controllers for different skill families |
| [ELF3 Heuristic Learning](https://github.com/MineSunshineone/elf3-heuristic-learning) | ELF3 | Python gait, IMU/joint feedback and foot placement corrections | 27/48 independent flat-ground tests; 24/48 slope/disturbance tests | Current controller not demonstrated walking independently on hardware; early hardware footage included assistance |
| [Robotics in 977 bytes](https://github.com/Optimax14/robotics-in-977-bytes) | G1, H1, Go2, and other platforms | Compact whole-body least-squares controller; shared code and nine searched constants | 919/1,040 simulation tests passed; 10/18 untuned robots walked | Perfect simulator state and model; forward walking only; weak G1 slab results |

## Perceptive locomotion and navigation

| Project | Robot | Controller / observations | Reported evidence | Important limitation |
| --- | --- | --- | --- | --- |
| [Old Ideas, New Authors](https://rpm-lab-umn.github.io/perceptive-locomotion/) ([code](https://github.com/sri299792458/perceptive-humanoid-locomotion)) | Unitree G1 | Agent-designed classical foothold planning; body/joint states and two local terrain queries per cycle | Simulation comparison with the public Watch Your Step policy under a matched terrain-query budget | Simulated body and height observations; hardware perception not implemented/evaluated |
| [G1 Code as Policy](https://github.com/linjiw/g1-code-as-policy) | Unitree G1 | Explicit navigation and joint control; map plus simulated depth/LiDAR readings | Obstacle traversal and multi-stop navigation examples; public runner and result logs | Simulation only; map and sensor interface must be accounted for when comparing with other systems |

## Loco-manipulation and unconventional skills

| Project | Robot | Controller / observations | Reported evidence | Important limitation |
| --- | --- | --- | --- | --- |
| [G1 Mountain Trail Ride](https://github.com/requiemk0612/hlrobot) | Unitree G1 + bicycle | Explicit controller for mounting, pedaling, steering, braking and dismounting | 89/100 standard and 96/100 separate stress-test simulated rides | Simulation only; evaluation sets differ; pedal-contact recovery is a failure mode |

## Research papers

- **[AGenCode](https://arxiv.org/html/2612.20951v1)** — frozen code policies; humanoid simulated motion tracking 100% vs 96%, box carrying 71% vs 69% against SuperMimic. Full simulator state and online MuJoCo prediction make the humanoid comparison unmatched and not directly deployable. Physical experiments were on manipulation platforms, not humanoids.
- **[Thinking Faster](https://arxiv.org/abs/2612.06920)** — simulated G1 bicycle control: code controllers completed 122/126 held-out in-range rides vs 95/126 for PPO; outside-range 67 vs 55. Direct LLM control with a three-second action budget or real time completed no rides. No physical deployment.
- **[SIMON](https://arxiv.org/abs/2612.35514)** — agent writes and improves whole-body reference-motion programs; HERO-S is a learned tracker. Reports 53/60 real trials in an application using agent-generated data; not a from-scratch non-neural motor controller.
- **[WBC-Agent](https://arxiv.org/abs/2612.32725)** — high-level skill programs invoke a learned whole-body foundation policy; authors report about 200 skills after 1,300 agent-hours and real G1 demos. Distinguish program discovery from low-level policy learning.
- **[HuGo](https://arxiv.org/abs/2609.30594)** — high-level closed-loop code is refined from simulation rollouts on top of frozen whole-body policies; reports hardware transfer and improvement from real rollouts. It is a hybrid architecture, not a replacement for learned low-level control.

_Last reviewed: 2027-01-02._
