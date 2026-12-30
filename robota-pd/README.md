<p align="left">
  <a href="../README.md">← Back to Robota Family</a>
</p>

<p align="center">
  <a href="https://robota-ai.github.io/robota-pd/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <img src="./assets/banner-light.svg" width="100%" alt="Robota-PD: Privileged distillation within pure RL.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://robota-ai.github.io/robota-pd/"><img src="./assets/btn-project.svg" alt="Project Page" height="34"></a>
  <a href="https://robota-ai.github.io/robota-pd/#case"><img src="./assets/btn-case.svg" alt="Case Study" height="34"></a>
  <a href="https://arxiv.org/abs/2612.46308"><img src="./assets/btn-arxiv.svg" alt="arXiv 2612.46308" height="34"></a>
  <a href="#release"><img src="./assets/btn-code.svg" alt="Code (Coming Soon)" height="34"></a>
</p>

<p align="center">
  Peiran Wu<sup>*</sup>, Yunze Liu<sup>*</sup>, Jing Wang, Haonan Ge, Yuchao Gu, Jin Cao, Yunong Liu, Zhuoyang Zhang,<br>
  Wenkun He, Yecheng Wu, Dantong Niu, Zhen Dong, Yuke Zhu, Linxi "Jim" Fan, Song Han, Han Cai<sup>†</sup>
  <br><br>
  <strong>NVIDIA</strong>
  <br>
  <sub><sup>*</sup> Equal contribution&nbsp;&nbsp;·&nbsp;&nbsp;<sup>†</sup> Corresponding author</sub>
</p>

<p align="center"><strong>Tech report: <a href="https://arxiv.org/abs/2612.46308">arXiv:2612.46308</a>&nbsp;&nbsp;·&nbsp;&nbsp;Code: coming soon</strong></p>
<p align="center"><strong>If you find Robota-PD useful, please star this repo and stay tuned for the release!</strong></p>

---

## What's New

- **2026.12.29**: Robota-PD is released. Visit the [project page](https://robota-ai.github.io/robota-pd/) and explore the interactive [case study](https://robota-ai.github.io/robota-pd/#case), or read the [tech report](https://arxiv.org/abs/2612.46308). Code is coming soon.

## TL;DR

**Robota-PD embeds privileged teacher-to-student distillation directly into pure RL.** A frozen teacher runs alongside the student on the same episode with extra training-time privilege—either a higher thinking budget or simulator 3D grounding—and transfers that behavior purely through outcome-gated RL rewards, with no privileged inputs at deployment:

| | Variant | Teacher privilege (training only) | Student at deploy | Outcome |
| :-: | --- | --- | --- | --- |
| **01** | **Robota-PD-Fast** | High-effort reasoning (`xhigh` CoT) | Low thinking effort | **46.3%** LIBERO-4 (**2.5×** fewer tokens), **29.3%** zero-shot RoboDojo (**2.7×** fewer) |
| **02** | **Robota-PD-Lite** | Simulator 3D grounding | RGB-only multi-view | **72.7%** LIBERO-3 (`4k+` GPU-h), **71.3%** LIBERO-4 (`6k+` GPU-h, **>3×** less compute) |

<p align="center">
  <a href="https://robota-ai.github.io/robota-pd/"><img src="./assets/teaser.png" width="100%" alt="Robota-PD overview: compressing reasoning (Robota-PD-Fast) and accelerating robot-use RL training (Robota-PD-Lite) via frozen-teacher privileged distillation."></a>
</p>

## Highlights

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/results-dark.svg">
    <img src="./assets/results-light.svg" width="100%" alt="Robota-PD benchmark results: Robota-PD-Fast reaches 46.3% on LIBERO-4 and 29.3% on zero-shot RoboDojo with 2.5 to 2.7x fewer thinking tokens; Robota-PD-Lite reaches 72.7% on LIBERO-3 in 4k+ GPU-hours and 71.3% on LIBERO-4 in 6k+ GPU-hours.">
  </picture>
</p>

- ⚡ **Compresses reasoning at low effort (Robota-PD-Fast).** In 40 RL steps (~0.2k GPU-h), low-effort LIBERO 4-suite success climbs from **13.3% to 46.3%** with **2.5× fewer thinking tokens** (0.92k → 0.37k / turn), and zero-shot RoboDojo rises from **17.7% to 29.3%** with **2.7× fewer tokens** (1.12k → 0.42k / turn).
- 🚀 **Accelerates robot-use RL by over 3× (Robota-PD-Lite).** Deploying RGB-only at test time, Robota-PD-Lite reaches **72.7%** on LIBERO 3-suite in `4k+` eq. H100 GPU-h (matching PEAR `73.6%` at `13k+`) and **71.3%** on LIBERO 4-suite in `6k+` GPU-h (close to PEAR `74.4%` at `20k+`, and **+7.6** points higher on LIBERO-Goal).
- 🌍 **Robust under perturbations and real-world RGB.** Across 18,028 perturbed episodes, Robota-PD-Lite (`6k+`) scores **61.3%** on LIBERO-Plus (**+23.8** over PEAR on Initial State) and **61.7%** on LIBERO-Pro (matching PEAR `62.2% / 62.1%` at `20k+`). Zero-shot on real-world BOP YCB-Video stereo pairs, 3D MAE drops from **3.30 cm to 2.85 cm** and depth MAE from **1.89 cm to 1.58 cm**.
- 🧠 **Preserves general reasoning and multimodal skills.** Across four text reasoning benchmarks, mean accuracy rises from **87.2% to 89.0%** (AIME 2026 **100.0%**, LiveCodeBench v6 **91.4%**), while five multimodal benchmarks stay level (**77.0%** vs. **77.2%** base).

## How it works

<p align="center">
  <a href="https://robota-ai.github.io/robota-pd/"><img src="./assets/method-pd.png" width="100%" alt="Dual-branch frozen-teacher privileged distillation within pure RL."></a>
</p>

Each training episode runs a **frozen privileged teacher** and a **trainable deployable student** in parallel on the same task instance, optimized purely with group-relative RL (no critic, no extra SFT/KL loss, no gradient through the teacher):

1. **Privileged teacher (frozen)** solves the episode using training-only privilege—high thinking effort in **Robota-PD-Fast**, or simulator 3D grounding in **Robota-PD-Lite**.
2. **Deployable student (updated)** acts under deployment constraints—low thinking effort or RGB-only multi-view perception—and is scored against both task completion and the teacher's trajectory.

| Student | Teacher | Learning signal |
| :---: | :---: | --- |
| Succeeds | Fails | **Beat-teacher boost** — amplified positive update for outperforming the teacher |
| Succeeds | Succeeds | **Full trajectory reward** — reinforces deployable success |
| Fails | Succeeds | **Negative update** — penalizes gap relative to a solvable episode |
| Fails | Fails | **Zero / low weight** — avoids noisy gradients on unsolved layouts |

## Results

**Robota-PD-Fast (low thinking effort)**: 40 RL steps (~0.2k GPU-h) on Qwen3.8-27B.

| Benchmark | Model | Success | Thinking tok / turn |
| --- | --- | ---: | ---: |
| LIBERO 4-suite (2,000 eps) | PEAR (`low`) | 13.3% | 0.92k |
| LIBERO 4-suite (2,000 eps) | **Robota-PD-Fast (`low`)** | **46.3%** | **0.37k (2.5× fewer)** |
| RoboDojo (328 eps, zero-shot) | PEAR (`low`) | 17.7% | 1.12k |
| RoboDojo (328 eps, zero-shot) | **Robota-PD-Fast (`low`)** | **29.3%** | **0.42k (2.7× fewer)** |

**Robota-PD-Lite (RGB-only at deployment)**: LIBERO 3-suite (1,500 eps) and 4-suite (2,000 eps).

| Method | Compute (eq. H100 GPU-h) | Spatial | Object | Goal | Long | 3-Suite Avg | 4-Suite Avg |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base Qwen3.8-27B (Harness) | 0 | 6.2% | 11.8% | 14.4% | – | 10.8% | – |
| PEAR reproduction | `4k+` | 39.2% | 30.0% | 32.4% | – | 33.9% | – |
| PEAR LIBERO-only (3-suite) | `13k+` | 79.6% | 87.8% | 53.4% | 38.6%* | 73.6% | 64.9% |
| **Robota-PD-Lite (3-suite)** | **`4k+`** | **72.8%** | **81.4%** | **64.0%** | **33.4%*** | **72.7%** | **62.9%** |
| PEAR LIBERO-only (4-suite) | `20k+` | 85.8% | 97.0% | 61.4% | 53.2% | 81.4% | 74.4% |
| **Robota-PD-Lite (4-suite)** | **`6k+`** | **77.0%** | **91.0%** | **69.0%** | **48.0%** | **79.0%** | **71.3%** |

<sub><sup>*</sup> Zero-shot evaluation on LIBERO-Long for 3-suite models.</sub>

**Perturbation robustness** (4-suite models):

| Benchmark | Metric | PEAR (`20k+` GPU-h) | Robota-PD-Lite (`6k+` GPU-h) |
| --- | --- | ---: | ---: |
| LIBERO-Plus (10,029 eps) | Overall / Initial State | 62.2% / 37.9% | **61.3%** / **61.7%** |
| LIBERO-Pro (7,999 eps) | Overall / Task / Position | 62.1% / 57.4% / 57.5% | **61.7%** / **62.0%** / **58.4%** |

**Zero-shot real-world 3D grounding** (BOP YCB-Video, 500 real stereo pairs):

| Model | S<sub>perc</sub> (↑) | MaskBoth (↑) | Depth MAE (↓) | 3D MAE (↓) | Reproj (↓) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.8-27B Base | 0.7880 | 83.8% | 1.72 cm | 3.11 cm | 7.94 |
| PEAR LIBERO-only | 0.7756 | 85.8% | 1.89 cm | 3.30 cm | 7.84 |
| **Robota-PD-Lite** | **0.7938** | **86.1%** | **1.58 cm** | **2.85 cm** | **6.96** |

For full tables, ablations, and interactive episode traces, see the [Project Page](https://robota-ai.github.io/robota-pd/).

## Release

- [x] [Project page](https://robota-ai.github.io/robota-pd/) and [interactive case study](https://robota-ai.github.io/robota-pd/#case)
- [x] Tech report ([arXiv:2612.46308](https://arxiv.org/abs/2612.46308))
- [ ] Code & training scripts: coming soon in `robota-pd/`

## Citation

Cite the [paper](https://arxiv.org/abs/2612.46308) using the following [BibTeX](../CITATION.bib):

```bibtex
@misc{wu2026robotapd,
  title={Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation},
  author={Peiran Wu and Yunze Liu and Jing Wang and Haonan Ge and Yuchao Gu and Jin Cao and Yunong Liu and Zhuoyang Zhang and Wenkun He and Yecheng Wu and Dantong Niu and Zhen Dong and Yuke Zhu and Linxi Fan and Song Han and Han Cai},
  year={2026},
  eprint={2612.46308},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2612.46308}
}
```

<p align="center">
  <sub><a href="https://robota-ai.github.io/robota-pd/">Project Page</a> · <a href="https://robota-ai.github.io/robota-pd/#case">Case Study</a> · <a href="https://arxiv.org/abs/2612.46308">arXiv</a> · <a href="../README.md">Robota Family</a></sub>
</p>
