# PhysChain: Self-Evolving Chain-of-Action Reasoning in Robotic Manipulation

**Bocheng Pan<sup>1\*</sup>, Xingyu Gao<sup>1†</sup>, Qi Guo<sup>1</sup>, Chengde Tang<sup>2</sup>, Jianlong Fu<sup>3</sup>**

<sup>1</sup>Chinese Academy of Sciences &nbsp;·&nbsp; <sup>2</sup>Beijing Institute of Technology &nbsp;·&nbsp; <sup>3</sup>Microsoft Research Asia  
<sub><sup>\*</sup>Research conducted during an internship at Microsoft Research Asia. &nbsp;·&nbsp; <sup>†</sup>Corresponding author.</sub>

[![Project Page](https://img.shields.io/badge/Project%20Page-physchain.github.io-c84b24?style=flat-square)](https://physchain.github.io/)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF%20(with%20Appendix)-176b4f?style=flat-square)](https://physchain.github.io/assets/papers/PhysChain_Paper.pdf)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-2c436b?style=flat-square)](#release-roadmap)

> **Code Coming Soon** — We are currently cleaning up and organizing the PhysChain codebase, distilled physical memory banks, and evaluation scripts for public release. Stay tuned!

---

## Overview

![PhysChain Overview](assets/top.png)

Recursive Self-Improvement (RSI) enables robots to improve their behaviors through experience from previous attempts. Existing approaches primarily optimize action sequences to raise task-specific success rates, yet often fail to capture the underlying physical reasons behind action outcomes—limiting knowledge transfer across tasks and environments.

**PhysChain** compresses rollout episodes into cross-task **Physical Context** and task-specific **Action–Effect (A–E) Pairs**, induces explicit physical preconditions through dual-stream reasoning, and constructs scene-grounded **Action Chains** that transfer zero-shot across tasks, simulators (**CALVIN** ↔ **RoboDojo**), and real-world **Franka Emika** manipulation.

## Release Roadmap

- [x] Project Page & Multi-Domain Rollout Videos ([physchain.github.io](https://physchain.github.io/))
- [x] Preprint & Full Appendix ([PDF](https://physchain.github.io/assets/papers/PhysChain_Paper.pdf))
- [ ] Core PhysChain RSI Engine (Episode Compression, Knowledge Inspiration, Action Chain Execution, Generalization) — *Coming Soon*
- [ ] RoboDojo (42 tasks) & CALVIN (ABC→D) Evaluation Scripts — *Coming Soon*
- [ ] Distilled Physical Memory Banks & Real-World Franka Control Scripts — *Coming Soon*

## Citation

```bibtex
@misc{pan2026physchain,
  title         = {PhysChain: Self-Evolving Chain-of-Action Reasoning in Robotic Manipulation},
  author        = {Bocheng Pan and Xingyu Gao and Qi Guo and Chengde Tang and Jianlong Fu},
  year          = {2026},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://physchain.github.io/}
}
```
