<p align="left">
  <a href="../README.md">← Back to Robota Family</a>
</p>

<h1 align="center">Robota-PD</h1>
<h3 align="center">Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation</h3>

<p align="center">
  <a href="https://robota-ai.github.io/robota-pd/"><img src="https://img.shields.io/badge/Project_Page-Robota--PD-76B900" alt="Project Page"></a>
  <img src="https://img.shields.io/badge/arXiv-Coming_Soon-6c757d" alt="arXiv Coming Soon">
  <img src="https://img.shields.io/badge/Code-Coming_Soon-6c757d" alt="Code Coming Soon">
</p>

<p align="center">
  Peiran Wu<sup>*</sup>, Yunze Liu<sup>*</sup>, Jing Wang, Haonan Ge, Yuchao Gu, Jin Cao, Yunong Liu, Zhuoyang Zhang,<br>
  Wenkun He, Yecheng Wu, Dantong Niu, Zhen Dong, Yuke Zhu, Linxi &ldquo;Jim&rdquo; Fan, Song Han, Han Cai<sup>†</sup>
  <br><br>
  <strong>NVIDIA</strong>
  <br>
  <sub><sup>*</sup> Equal contribution&nbsp;&nbsp;·&nbsp;&nbsp;<sup>†</sup> Corresponding author</sub>
</p>

<p align="center"><strong>Code and arXiv tech report are coming soon. Please star and watch <a href="https://github.com/robota-ai/robota">robota-ai/robota</a> for updates!</strong></p>

---

<p align="center">
  <a href="https://robota-ai.github.io/robota-pd/">
    <img src="assets/teaser.png" width="100%" alt="Robota-PD overview: privileged distillation within pure RL for Robota-PD-Fast and Robota-PD-Lite">
  </a>
</p>

## Overview

**Robota-PD** is a frozen-teacher dual-branch privileged distillation method within pure RL for robot-use agents. A trainable student and a frozen teacher from the same VLM family roll out from the same initial state. The teacher holds a privilege—higher reasoning effort or simulator ground truth—and guides the student purely through rewards and advantages (**Trajectory reward** and **beat-teacher Boost**), without human demonstrations, external frontier teachers, or supervised loss.

- **Robota-PD-Fast** (inference efficiency): Distills xhigh-effort reasoning into a low-effort student with a CoT reward, raising low-effort success from **13.3% to 46.3%** on LIBERO four-suite (**2.5×** fewer thinking tokens per turn) and from **17.7% to 29.3%** on zero-shot RoboDojo (**2.7×** fewer).
- **Robota-PD-Lite** (training efficiency): Pairs privileged distillation with an explicit multi-view perception harness, reaching **72.7%** on LIBERO three-suite from RGB alone in **4k+** equivalent H100 GPU-hours (vs. 73.6% in 13k+ for PEAR LIBERO-only) and **71.3%** across all four suites in **6k+** GPU-hours (vs. 74.4% in 20k+). It also lowers real-world BOP YCB-Video 3D localization error from **3.30 to 2.85 cm** and preserves general capabilities of the base model.

Visit the **[Project Page](https://robota-ai.github.io/robota-pd/)** for interactive method visualizations, case-study videos, and full results.

## Release Status

- [x] [Project Page](https://robota-ai.github.io/robota-pd/)
- [ ] Tech Report (arXiv): coming soon
- [ ] Code release: coming soon in `robota-pd/`
