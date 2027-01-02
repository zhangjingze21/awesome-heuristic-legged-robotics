# ![Awesome Heuristic Legged Robotics](assets/banner.png)

[![Awesome list](https://img.shields.io/badge/awesome-list-fc60a8?style=flat)](#contents)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](CONTRIBUTING.md)
[![Last commit](https://img.shields.io/github/last-commit/zhangjingze21/awesome-heuristic-legged-robotics)](https://github.com/zhangjingze21/awesome-heuristic-legged-robotics/commits/main/)
[![GitHub stars](https://img.shields.io/github/stars/zhangjingze21/awesome-heuristic-legged-robotics?style=flat)](https://github.com/zhangjingze21/awesome-heuristic-legged-robotics/stargazers)

A curated list of papers, projects, and code for **heuristic learning and code-based control of legged robots**.

Inspired by [Heuristic Learning](https://github.com/Trinkle23897/learning-beyond-gradients), we track how coding agents and program search can develop, refine, and generalize controllers for humanoids, quadrupeds, and other legged robots.

🌟 **Code available** &nbsp; | &nbsp; 🤖 **Real-robot experiments** &nbsp; | &nbsp; ⚙️ **Non-neural controller** &nbsp; | &nbsp; 🔀 **Hybrid controller**

⚙️ Explicit low-level control without a learned policy at runtime; 🔀 uses a learned low-level policy in the execution stack, including skill transitions. Unverified labels are left blank.

Contributions are welcome! For quantitative results, observation interfaces, and important limitations, see [Evidence Notes](EVIDENCE.md).

## Contents

- [Start Here](#start-here)
- [Papers and Technical Reports](#papers-and-technical-reports)
  - [Explicit Code Policies](#explicit-code-policies)
  - [Hybrid Agentic Control](#hybrid-agentic-control)
- [Community Projects](#community-projects)
  - [Motion Tracking and Whole-Body Control](#motion-tracking-and-whole-body-control)
  - [Locomotion and Recovery](#locomotion-and-recovery)
  - [Perceptive Locomotion and Navigation](#perceptive-locomotion-and-navigation)
  - [Loco-Manipulation and Other Skills](#loco-manipulation-and-other-skills)
- [Related Research and Resources](#related-research-and-resources)
- [Contributing](#contributing)

---

## Start Here

- **[Learning Beyond Gradients](https://github.com/Trinkle23897/learning-beyond-gradients)** — Jiayi Weng. Learning control programs through iterative code generation and execution feedback.
- **[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)** — Heuristic Learning across control and other domains, including Gymnasium Humanoid. [[Code]](https://github.com/Trinkle23897/beating-neural-nets)

## Papers and Technical Reports

### Explicit Code Policies

- ⚙️ [2026.12.13] **AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control** — Humanoid tracking and box carrying through agent-generated MPC-style policies. [[Paper]](https://arxiv.org/abs/2612.20951) [[Project]](https://agencodeweb.github.io/)
- 🌟 ⚙️ [2026.12.04] **Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics** — A controlled comparison on simulated G1 bicycle riding. [[Paper]](https://arxiv.org/abs/2612.06920) [[Project]](https://by-crux.github.io/thinking-faster/) [[Code]](https://github.com/By-Crux/thinking-faster)

### Hybrid Agentic Control

These projects generate programs on top of learned controllers rather than replacing the low-level policy.

- 🤖 🔀 [2026.12.31] **StickRUA: From Mind to Humanoid Motion with Stick Figures** — Agent-generated six-keypoint motion programs with an adaptive learned whole-body tracker. [[Paper]](https://arxiv.org/abs/2612.50021)
- 🤖 🔀 [2026.12.21] **Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots** — Self-improving executable motion generation using HERO-S as the physical verifier. [[Paper]](https://arxiv.org/abs/2612.35514) [[Project]](https://simon-agentic-humanoid.github.io/)
- 🤖 🔀 [2026.12.20] **WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control** — Skill programs, autonomous challenge generation, and a whole-body foundation policy. [[Paper]](https://arxiv.org/abs/2612.32725) [[Project]](https://wbc-agent.github.io/)
- 🤖 🔀 [2026.09.24] **HuGo: LLMs as Whole-Body Policy Code Designers for Humanoid Loco-Manipulation** — High-level feedback code with a frozen whole-body policy. [[Paper]](https://arxiv.org/abs/2609.30594)

## Community Projects

Community experiments, technical blogs, and implementations. Results and dependencies are described independently in [Evidence Notes](EVIDENCE.md), not ranked across incompatible benchmarks.

### Motion Tracking and Whole-Body Control

- 🌟 ⚙️ **CBWBT** (14 humanoids, including AgiBot X2 Ultra / Booster T2) — Agent-designed whole-body tracking; a shared controller adapts across robot models without robot-specific tuning. [[Blog]](https://fxxie2.github.io/cbwbt_blog/) [[Code]](https://github.com/fxxie2/cbwbt_blog) [[Cross-embodiment]](https://github.com/fxxie2/cbwbt_blog/blob/main/code_cross/README.md)
- 🌟 ⚙️ **HeuristicMimic** (Unitree G1) — iLQR-MPC motion tracking and contact-aware feedback. [[Code]](https://github.com/han-xudong/HeuristicMimic)
- 🌟 🤖 🔀 **CodeTrack** (Unitree G1) — C++ feedback controller for a fixed-foot dance, with learned-policy transitions. [[Code]](https://github.com/Huy-Quang-Dao/codeTrack)
- 🌟 🤖 ⚙️ **Heuristic Mimic** (Unitree R1) — C++ motion tracking with physical dance trials. [[Code]](https://github.com/JiahuiLei/Heuristic-Mimic)

### Locomotion and Recovery

- 🌟 ⚙️ [2026.12.30] **G1 in 1,318 Bytes** (Zen Cao) — A compressed one-line Python controller for simulated walking, turning, fall recovery, and path resumption. [[X post + Code]](https://x.com/ZenCao2/status/2138370446269780158)
- 🌟 ⚙️ **Zero-NN Humanoid** (Unitree G1) — Compact feedback gait, derivative-free search, and recovery controllers. [[Code]](https://github.com/ottoctrl/zero-nn-humanoid)
- 🌟 ⚙️ **Robotics in 977 Bytes** (Multi-embodiment) — A tiny shared least-squares walking controller. [[Code]](https://github.com/Optimax14/robotics-in-977-bytes)
- 🌟 ⚙️ **ELF3 Heuristic Learning** (ELF3) — Python gait generation and foot-placement corrections. [[Code]](https://github.com/MineSunshineone/elf3-heuristic-learning)

### Perceptive Locomotion and Navigation

- 🌟 ⚙️ **Old Ideas, New Authors** (Unitree G1) — Agent-designed classical foothold planning over rough terrain. [[Project]](https://rpm-lab-umn.github.io/perceptive-locomotion/) [[Code]](https://github.com/sri299792458/perceptive-humanoid-locomotion)
- 🌟 ⚙️ **G1 Code as Policy** (Unitree G1) — Programmatic navigation using simulated maps and depth/LiDAR. [[Code]](https://github.com/linjiw/g1-code-as-policy)

### Loco-Manipulation and Other Skills

- 🌟 ⚙️ **G1 Mountain Trail Ride** (Unitree G1) — A code controller for mounting, pedaling, steering, and dismounting a bicycle. [[Code]](https://github.com/requiemk0612/hlrobot)

## Related Research and Resources

### Agent-Assisted Policy Learning

Complementary methods automate reward design or learning pipelines, rather than synthesizing a complete executable motor controller.

- [2024.06.04] **DrEureka: Language Model Guided Sim-to-Real Transfer** (RSS 2024) — Automated reward design and domain randomization for learned policies, including quadruped locomotion. [[Paper]](https://arxiv.org/abs/2406.01967)
- [2023.10.19] **Eureka: Human-Level Reward Design via Coding Large Language Models** (ICLR 2024) — Evolutionary search over reward code, followed by RL. [[Paper]](https://arxiv.org/abs/2310.12931)

### Agent-Assisted Motion Generation

- [2026.12.30] **Applications and Extensions of Heuristic Learning** — Compact motion retargeting refined using feedback from frozen learned trackers (G1 and H2). [[Paper]](https://arxiv.org/abs/2612.48653) [[Retargeter code]](https://github.com/giogio444/heuristic-learning)

### Other Awesome Lists

- [Awesome Humanoid Robot Learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning) — A broad paper list for humanoid robot learning.
- [Awesome Heuristic Learning (LV Robotics Lab)](https://github.com/LV-Robotics-Lab/awesome-heuristic-learning)
- [Awesome Heuristic Learning (Ryanhu2001)](https://github.com/Ryanhu2001/awesome-heuristic-learning)
- [Awesome Agentic Robot Learning](https://github.com/WeisonWEileen/awesome-agentic-robot-learning)
- [GitHub heuristic-learning topic](https://github.com/topics/heuristic-learning)

## Contributing

Know an interesting paper, project, or reproduction? Open a [pull request](https://github.com/zhangjingze21/awesome-heuristic-legged-robotics/pulls) with its original link and a short description. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

_Last updated: 2027-01-02._
