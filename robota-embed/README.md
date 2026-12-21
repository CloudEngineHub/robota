<p align="left">
  <a href="../README.md">← Back to Robota Family</a>
</p>

<h1 align="center">Robota-Embed</h1>
<h3 align="center">Unified VLA Embeddings for Robot In-Context Learning and Evolution</h3>

<p align="center">
  <a href="https://robota-ai.github.io/robota-embed/"><img src="https://img.shields.io/badge/Project_Page-Robota--Embed-00796B" alt="Project page"></a>
  <a href="https://arxiv.org/abs/2610.19495"><img src="https://img.shields.io/badge/Paper-arXiv:2610.19495-b31b1b" alt="arXiv paper"></a>
  <a href="https://robota-ai.github.io/robota-embed/#retrieval-comparison"><img src="https://img.shields.io/badge/Demo-Retrieval-1565C0" alt="Interactive retrieval examples"></a>
  <a href="https://robota-ai.github.io/robota-embed/#real-robot"><img src="https://img.shields.io/badge/Demos-Real_Robot-455A64" alt="Real-robot demos"></a>
</p>

<p align="center">
  Yunze Liu<sup>1,*</sup>, Jing Wang<sup>1,*</sup>, Shenrui Wu<sup>3</sup>, Wenkun He<sup>2</sup>, Guanqi Zhan<sup>1</sup>, Xianzheng Ma<sup>4</sup>, Junyu Chen<sup>1</sup>,<br>
  Wenhang Ge<sup>1</sup>, Haozhan Tang<sup>5</sup>, Yuchao Gu<sup>1</sup>, Zhuoyang Zhang<sup>2</sup>, Zekai Wang<sup>3</sup>, Dantong Niu<sup>3</sup>,<br>
  Zhen Dong<sup>1</sup>, Yuke Zhu<sup>1</sup>, Trevor Darrell<sup>3</sup>, Linxi "Jim" Fan<sup>1</sup>, Song Han<sup>2</sup>, Han Cai<sup>1,†</sup>
  <br><br>
  <strong><sup>1</sup>NVIDIA &nbsp; <sup>2</sup>MIT &nbsp; <sup>3</sup>UC Berkeley &nbsp; <sup>4</sup>University of Oxford &nbsp; <sup>5</sup>Carnegie Mellon University</strong><br>
  <sub>* Equal contribution &nbsp;·&nbsp; † Corresponding author</sub>
</p>

<p align="center">
  <a href="https://robota-ai.github.io/robota-embed/video/Robota-Embed_30s_Animated_Intro.mp4"><b>Watch the 30-second overview</b></a> &nbsp;·&nbsp; <a href="#release">Release status</a>
</p>

---

## TL;DR

**Which demonstration shows what the robot should do next?** From a single frame, it can be hard to tell whether a gripper is grasping a cup or letting go. The direction of motion distinguishes the two stages.

Robota-Embed maps vision, language, and actions (VLA) into a shared embedding space. Training pairs the current observation, instruction, and action history with the **next four seconds** of recorded video and actions. At inference time, the robot uses that same representation to retrieve useful continuations from human and robot demonstrations.

<p align="center">
  <a href="https://arxiv.org/html/2610.19495#S0.F1"><img src="assets/overview.png" width="100%" alt="Robota-Embed combines vision, language, and actions to retrieve experience for Embed2ICL and Embed2Evolve."></a>
</p>

## Why actions matter

In a controlled DROID experiment, adding native actions raised clip Recall@1 from **59.8% to 78.7%** with the same backbone, training data, and training budget. Recall@1 measures how often the correct continuation ranks first.

[Robota-Embed-Bench](https://robota-ai.github.io/robota-embed/#benchmark) tests 4,000 queries against a shared gallery of 8,000 clips from EgoDex, DROID, LIBERO, and RoboMIND Franka Dual. Clip retrieval requires the paired continuation. Episode retrieval accepts a clip from the same recording.

| Model | Inputs | Clip Recall@1 | Episode Recall@1 |
| --- | --- | ---: | ---: |
| Gemini Embedding 2 | Vision + language | 25.24% | 48.30% |
| Omni-Embed-Nemotron-3B | Vision + language | 24.50% | 48.59% |
| **Robota-Embed** | **Vision + language + actions** | **47.33%** | **81.77%** |

[Inspect the retrieval examples](https://robota-ai.github.io/robota-embed/#retrieval-comparison) to see how a model can find the right episode but miss the exact moment.

## Embed2ICL

**A robot can use a human demonstration to separate two cups.** Robota-Embed retrieves a human reference from EgoDex. A fine-tuned Fast-WAM policy receives cached context tokens from that demonstration while controlling the two arms.

<table>
<tr>
<th width="33%">Retrieved human reference</th>
<th width="33%">Fast-WAM without ICL</th>
<th width="34%">Fast-WAM + Embed2ICL</th>
</tr>
<tr>
<td><a href="https://robota-ai.github.io/robota-embed/video/split-cup-reference.mp4"><img src="assets/reference.gif" width="100%" alt="Retrieved human demonstration of cup handling"></a></td>
<td><a href="https://robota-ai.github.io/robota-embed/video/fastwam-split-cup-baseline-t1-e0002.mp4"><img src="assets/fastwam.gif" width="100%" alt="Fast-WAM attempts to separate two cups without a retrieved reference"></a></td>
<td><a href="https://robota-ai.github.io/robota-embed/video/fastwam-split-cup-embed2icl-e0002.mp4"><img src="assets/embed2icl.gif" width="100%" alt="Fast-WAM uses retrieved context to stabilize the stack and lift one cup"></a></td>
</tr>
</table>

<sub>Click any preview for the original video. The human demonstration plays at 2× speed and both robot examples at 4×.</sub>

On [Split Cup](https://robota-ai.github.io/robota-embed/#split-cup-task-title), mean normalized task progress rose from **66.67% to 87.50%** across 12 real-robot rollouts per condition. This measures how far the robot got through the task. Each clip shows one example.

| Simulation evaluation | How the policy uses the demonstration | Baseline success | With Embed2ICL |
| --- | --- | ---: | ---: |
| DROID-Sim, 3 tasks | DreamZero uses a retrieved video to initialize its visual cache without further training | 47.0% | **56.3%** |
| LIBERO, 5 difficult tasks | Fine-tuned Fast-WAM attends to cached context tokens | 86.4% | **92.8%** |

## Embed2Evolve

[Embed2Evolve](https://robota-ai.github.io/robota-embed/#embed2evolve) stores experience from earlier attempts and uses execution feedback to improve what the agent retrieves, when it refreshes context, and how much history it keeps. Both GPT-6 Astra and the embedding model stay frozen.

| GPT-6 Astra on five selected ManiSkill tasks | Success |
| --- | ---: |
| Direct control | 24% |
| Harness evolved with Omni-Embed-Nemotron-3B | 33% |
| **Embed2Evolve with Robota-Embed** | **68%** |

Each condition used 20 matched test starts per task, for 100 trials. Embed2Evolve with Robota-Embed used **43.7% fewer policy tokens per rollout** than direct control. These results compare the complete systems, including how each uses memory.

## Release

- [x] [Technical report](https://arxiv.org/abs/2610.19495)
- [x] [Project page](https://robota-ai.github.io/robota-embed/), [retrieval examples](https://robota-ai.github.io/robota-embed/#retrieval-comparison), and [robot videos](https://robota-ai.github.io/robota-embed/#real-robot)
- [ ] Code, model, and benchmark · [Release updates](https://robota-ai.github.io/robota-embed/#release-details)

## Citation

Cite the [paper](https://arxiv.org/abs/2610.19495) using the entry in [CITATION.bib](../CITATION.bib).

```bibtex
@article{liu2026robotaembed,
  title={Robota-Embed: Unified VLA Embeddings for Robot In-Context Learning and Evolution},
  author={Liu, Yunze and Wang, Jing and Wu, Shenrui and He, Wenkun and Zhan, Guanqi and Ma, Xianzheng and Chen, Junyu and Ge, Wenhang and Tang, Haozhan and Gu, Yuchao and others},
  journal={arXiv preprint arXiv:2610.19495},
  year={2026}
}
```
