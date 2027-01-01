# Awesome Heuristic Legged Robotics

A curated, evidence-first collection of **heuristic learning, code-as-policy, and agent-designed controllers for legged robots**.

Inspired by Jiayi Weng's work on [Heuristic Learning](https://github.com/Trinkle23897/learning-beyond-gradients), this list focuses on humanoids, quadrupeds, and other legged platforms. Can coding agents discover useful control laws, improve them through feedback, and make them generalize beyond the conditions used to develop them?

Unlike a generic list of robot-learning papers, we separate explicit executable controllers from learned controllers, and report the limits of the evidence alongside the headline results.

> **Evidence policy:** results below are reported by project authors. They are not independently reproduced by this list. Simulation completion, tracking accuracy, robustness, and physical deployment are distinct claims. A controller that uses simulator state is not automatically deployable. Code size excludes external dependencies unless explicitly stated.

## Contents

- [Motion tracking and whole-body control](#motion-tracking-and-whole-body-control)
- [Locomotion and recovery](#locomotion-and-recovery)
- [Perceptive locomotion and navigation](#perceptive-locomotion-and-navigation)
- [Loco-manipulation and unconventional skills](#loco-manipulation-and-unconventional-skills)
- [Foundations and related collections](#foundations-and-related-collections)
- [Contributing](#contributing)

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

## Foundations and related collections

- [Learning Beyond Gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — initial formulation of iterative coding-agent policy improvement through feedback, logs and regression tests; includes Ant and HalfCheetah experiments.
- [Beating Neural Nets with Code](https://github.com/Trinkle23897/beating-neural-nets) — follow-up experiments across control, games and vision, including Gymnasium Humanoid.
- [Awesome Heuristic Learning (LV Robotics Lab)](https://github.com/LV-Robotics-Lab/awesome-heuristic-learning) — broader project collection and interactive demos.
- [Awesome Heuristic Learning (Ryanhu2001)](https://github.com/Ryanhu2001/awesome-heuristic-learning) — wider theory, benchmarks and program-synthesis literature.
- [Awesome Agentic Robot Learning](https://github.com/WeisonWEileen/awesome-agentic-robot-learning) — related code-as-policy, agentic self-improvement, curriculum design and task planning papers.
- [GitHub heuristic-learning topic](https://github.com/topics/heuristic-learning) — discovery feed for new implementations.

## Contributing

Contributions, replications and negative results are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the scope and evidence checklist. Please link the original project and distinguish physical demonstrations from simulation trials.

_Last reviewed: 2027-01-01._
