<p align="left">
  <a href="../README.md">← Back to Robota Family</a>
</p>

<h1 align="center">Narcissus</h1>
<h3 align="center">Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution</h3>

<p align="center">
  <a href="https://jin-cao-tma.github.io/narcissus/"><img src="https://img.shields.io/badge/Project_Page-Narcissus-2E7D32" alt="Project Page"></a>
  <a href="https://arxiv.org/abs/2612.26114"><img src="https://img.shields.io/badge/Paper-arXiv:2612.26114-b31b1b" alt="arXiv Paper"></a>
  <a href="https://jin-cao-tma.github.io/narcissus/#real"><img src="https://img.shields.io/badge/Demos-Real_Robot_Transfer-1565C0" alt="Real-Robot Demos"></a>
</p>

<p align="center">
  <a href="https://jin-cao-tma.github.io/">Jin Cao</a>,
  <a href="https://wenkunhe.github.io/">Wenkun He</a>,
  <a href="https://alessange.github.io/">Shixun Huang</a>,
  <a href="https://haonan-ge.github.io/">Haonan Ge</a>,
  <a href="https://yunzeliu.github.io/">Yunze Liu</a><sup>+</sup>,
  <a href="https://scholar.google.com/citations?user=cdL5PqgAAAAJ&amp;hl=en">Jing Wang</a><sup>+</sup>,<br>
  <a href="https://yunongliu.com/">Yunong Liu</a>,
  <a href="https://peterchencyc.com/">Peter Yichen Chen</a>,
  <a href="https://dong-zhen.com/">Zhen Dong</a>,
  <a href="https://yukezhu.me/">Yuke Zhu</a>,
  <a href="https://jimfan.me/">Linxi "Jim" Fan</a>,
  <a href="https://hanlab.mit.edu/songhan">Song Han</a>,
  <a href="https://hanlab.mit.edu/team/hancai">Han Cai</a><sup>*</sup>
  <br><br>
  <strong>NVIDIA</strong>
  <br>
  <sub><sup>+</sup> Project Lead&nbsp;&nbsp;·&nbsp;&nbsp;<sup>*</sup> Corresponding Author</sub>
</p>

<p align="center"><strong>Full code release: coming soon in this folder (<code>narcissus/</code>)</strong></p>
<p align="center"><strong>Please star <a href="https://github.com/robota-ai/robota">robota-ai/robota</a> and watch for the release!</strong></p>

---

<p align="center">
  <a href="https://jin-cao-tma.github.io/narcissus/">
    <img src="assets/teaser.jpg" width="100%" alt="Narcissus: From ordinary robot video to executable digital twins across 24 robot platforms">
  </a>
</p>

## TL;DR

**Narcissus** turns ordinary robot video and a robot's 3D CAD model into an editable physics simulator written as code (a **Code World Model**). Rather than stopping at one-way visual replay, it closes the full **real-to-sim-to-real** loop:

1. **Any-Video, Any-Robot Reconstruction**: Reconstructs executable MuJoCo digital twins with realistic geometry, physics, cables, and camera optics across **24 robot platforms** — supporting both rigid and deformable manipulation.
2. **Agent Evolution in Simulation**: Coding agents practice, debug, and improve robot controllers inside fast physics without updating model weights (e.g., evolving a 120/120 tile-assembly controller and a 200-round bimanual friction-held pencil drawing controller).
3. **Closed-Loop Real-Feedback Calibration**: Real execution logs are fed back into the twin to calibrate hardware, contact, and optical gaps — cutting sim-vs-real replay landing error from **110 mm to 4.1 mm** (close to the physical arm's 3.5 mm repeatability).

## Real-to-Sim *for* Sim-to-Real Results

<p align="center">
  <a href="https://jin-cao-tma.github.io/narcissus/#sim2real-alignment">
    <img src="assets/r2s_sim2real_gap_closed.png" width="100%" alt="Real feedback closes the physical replay gap from 110 mm to 4.1 mm and enables zero-retuning real-robot transfer across Cat and five unseen layouts">
  </a>
</p>

### Physical YAM Benchmark (Cat Calibration + 5 Unseen Layouts)

All four protocols use RGB cameras for perception, the same coding model (**GPT-6.2 Astra**), identical external safety limits, and zero human resets:

| Protocol | Sim Score | Physical Cat Runs | Observed Real-Robot Outcome |
| --- | :---: | :---: | --- |
| Zero-Shot (No Sim) | — | 0 / 3 | No completed placement; startup abort (arm droop, occluded markers) |
| RoboSimStudio | 35 / 35 | 0 / 3 | No completed placement; safety halt (jaw offset, tracking-error stop) |
| Real2Worlds2Real | 35 / 35 | 0 / 3 | No completed placement; safety halt (enclosure collision at startup) |
| **Narcissus (Ours)** | **35 / 35** | **1 / 1 (+ 5 unseen)** | **Cat 35/35 + 5 unseen layouts 99/99 (134/134 cells), 0 retuning, 0 halts** |

<p align="center">
  <a href="https://jin-cao-tma.github.io/narcissus/#real">
    <img src="assets/cat35_real_vs_twin_0to35.jpg" width="100%" alt="Physical YAM robot vs. Narcissus calibrated twin completing 35/35 Cat from the exact same scattered start">
  </a>
  <sub><em>Click the image above to watch all uncut real-robot and side-by-side twin videos on the <a href="https://jin-cao-tma.github.io/narcissus/#real">project page</a>.</em></sub>
</p>

### Fresh-Session Harness Ablation

Both fresh **GPT-6.2 Astra** sessions receive identical YAM inputs:

| Metric | Bare Agent (No Harness) | With Narcissus Harness |
| --- | :---: | :---: |
| Mean keypoint error | 141.7 px | **3.0 px** |
| Tabletop fidelity (PSNR) | 16.4 dB | **22.2 dB** |
| Visuals & 3D cables | Fail (flat stickers, missing cables) | **Pass (path-traced, 3D cables)** |
| Blind VLM preference (GPT-6 Luna & GPT-6.2 Astra) | 0 / 7 each | **7 / 7 each (14 / 14)** |
| Readiness checks | 0 / 5 | **5 / 5** |

## Release

- [x] Tech report ([arXiv:2612.26114](https://arxiv.org/abs/2612.26114))
- [x] Project page & uncut real-robot demos ([jin-cao-tma.github.io/narcissus](https://jin-cao-tma.github.io/narcissus/))
- [ ] Real-to-sim harness, sim-to-real stress & calibration code: coming soon in `narcissus/`

## Citation

Cite the [paper](https://arxiv.org/abs/2612.26114) using the following [BibTeX](../CITATION.bib):

```bibtex
@misc{cao2026narcissusanyvideoanyrobotrealtosim,
  title={Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution},
  author={Jin Cao and Wenkun He and Shixun Huang and Haonan Ge and Yunze Liu and Jing Wang and Yunong Liu and Peter Yichen Chen and Zhen Dong and Yuke Zhu and Linxi "Jim" Fan and Song Han and Han Cai},
  year={2026},
  eprint={2612.26114},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2612.26114}
}
```
