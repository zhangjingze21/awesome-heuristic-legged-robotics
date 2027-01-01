# Contributing

This list focuses on legged robot control improved through explicit code, rules, optimization, or feedback-driven program search, especially coding-agent-driven Heuristic Learning. Humanoids, quadrupeds, bipeds and other legged platforms are in scope.

## Inclusion criteria

- Link to an original project page, repository, paper, or traceable author report.
- Explain the task, platform and controller type. Label any neural component in the execution stack (including pretrained low-level policies); put hybrid systems in a separate section if necessary.
- Report what observations the controller consumes. Distinguish actual onboard measurements, estimated states, simulator ground truth, and privileged scene/map/reference data.
- State evaluation conditions, tested generalization, and limitations. Separate development from frozen/held-out evaluation, simulation from physical experiments, and successful completion from precise tracking.
- Where practical, include reproducible code, dependency instructions, fixed seeds and failure traces. Demo-only reports may be included clearly labeled, not as validated performance results.
- Avoid claiming independent verification unless we actually reproduced the experiment. Do not copy source code, images, motion datasets, or videos into this repository; link to them and respect the original licenses.
- Academic work and community experiments are both welcome. Negative results are valuable.

## Submission format

Open a pull request with one short bullet in the relevant section of README.md. Include the date when verified, the original paper/project link, public controller-code link if available, and applicable legend markers (🌟 public controller code; 🤖 experiments with the listed controller on a physical legged robot; ⚙️ explicit non-neural low-level controller; 🔀 learned low-level policy used during execution, including skill transitions). Apply route labels based on the actual deployed control stack, not whether an AI agent wrote the program; leave unverified labels blank. A simulation model, reference trajectory, offline parameter search, or classical MPC does not in itself imply a learned policy. Add quantitative results, observation interfaces and key limitations to EVIDENCE.md rather than crowding the main list. Cite the original source. If you are the author, disclose that. Do not submit unverifiable rankings, promotional claims, or duplicate entries.

Maintain the list in English, keep links current, and label reported results rather than imply a shared benchmark when protocols differ.
