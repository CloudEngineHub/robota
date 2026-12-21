<h1 align="center">Robota Family</h1>

<p align="center">
  <b>Unified Robot-Use Agents &amp; Closed-Loop Real-to-Sim for Sim-to-Real Agent Evolution</b>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.26114"><img src="https://img.shields.io/badge/Paper-Narcissus-2E7D32" alt="Paper: Narcissus"></a>
  <a href="https://arxiv.org/abs/2612.13193"><img src="https://img.shields.io/badge/Paper-Robota--RSI-76B900" alt="Paper: Robota-RSI"></a>
  <br>
  <a href="https://jin-cao-tma.github.io/narcissus/"><img src="https://img.shields.io/badge/Project-Narcissus-2E7D32" alt="Project Page: Narcissus"></a>
  <a href="https://robota-ai.github.io/robota-rsi/"><img src="https://img.shields.io/badge/Project-Robota--RSI-76B900" alt="Project Page: Robota-RSI"></a>
  <a href="https://robota-ai.github.io/robota-rsi/tools.html#terminal"><img src="https://img.shields.io/badge/Demo-Robota--RSI-1565C0" alt="Demo: Robota-RSI"></a>
  <a href="https://robota-ai.github.io/robota-rsi/blog.html"><img src="https://img.shields.io/badge/Blog-Robota--RSI-455A64" alt="Blog: Robota-RSI"></a>
</p>

<p align="center">
  <strong>NVIDIA</strong>
</p>

<p align="center">
  <strong>This repository is the unified official home for the Robota family of projects — including <a href="narcissus/">Narcissus</a> and <a href="robota-rsi/">Robota-RSI</a>.</strong><br>
  Full code releases for both projects are coming soon. Please star and watch this repo for updates!
</p>

---

## Projects

<table>
<tr>
<td width="40%" align="center">
  <a href="https://jin-cao-tma.github.io/narcissus/"><img src="narcissus/assets/teaser.jpg" width="100%" alt="Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution"></a>
</td>
<td width="60%">
  <a href="narcissus/"><b>Narcissus</b></a><br>
  Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution.<br>
  <sub>Turn ordinary robot video and a 3D CAD model into an editable MuJoCo Code World Model across 24 robot platforms, evolve controllers in simulation, and calibrate from real execution logs for zero-retuning real-robot transfer (Cat 35/35 + 5 unseen layouts 99/99, 0 halts; open-loop baselines 0/9).</sub><br>
  <sub><a href="https://arxiv.org/abs/2612.26114">Paper</a> · <a href="https://jin-cao-tma.github.io/narcissus/">Project Page &amp; Demos</a> · <a href="narcissus/">Overview</a> · Code (Coming Soon)</sub>
</td>
</tr>
<tr>
<td width="40%" align="center">
  <a href="https://robota-ai.github.io/robota-rsi/"><img src="assets/readme/paper-teaser.png" width="100%" alt="Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents"></a>
</td>
<td width="60%">
  <a href="robota-rsi/"><b>Robota-RSI</b></a><br>
  Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents.<br>
  <sub>Train a shared strategy and 42 native tools across tasks, backbones, and platforms while model weights stay fixed — lifting RoboDojo success from 9.1% to 49.4% (Opus 5.5) and 40.0% to 65.3% (GPT-6.2 Astra), and LIBERO-Long from 56% to 80%.</sub><br>
  <sub><a href="https://arxiv.org/abs/2612.13193">Paper</a> · <a href="https://robota-ai.github.io/robota-rsi/">Project Page</a> · <a href="https://robota-ai.github.io/robota-rsi/tools.html">Harness &amp; Demo</a> · <a href="https://robota-ai.github.io/robota-rsi/blog.html">Blog</a> · <a href="robota-rsi/">Overview</a> · Code (Coming Soon)</sub>
</td>
</tr>
</table>

<p align="center"><sub>Click a project title to view its full overview inside this repo, or click a thumbnail to open its project page and demos.</sub></p>

## What's New

- **2026.12.17**: **Narcissus** is released! Visit the [project page & real-robot demos](https://jin-cao-tma.github.io/narcissus/), read the [tech report](https://arxiv.org/abs/2612.26114), and check the repo overview in [`narcissus/`](narcissus/). Full code release coming soon.
- **2026.12.09**: **Robota-RSI** paper is available on [arXiv](https://arxiv.org/abs/2612.13193). The [blog](https://robota-ai.github.io/robota-rsi/blog.html) and interactive [terminal demo](https://robota-ai.github.io/robota-rsi/tools.html#terminal) are live.
- **2026.12.08**: **Robota-RSI** is released. Visit the [website](https://robota-ai.github.io/robota-rsi/) and [`robota-rsi/`](robota-rsi/).

## Release Status

| Project | Tech Report | Project Page & Demos | Code Release |
| --- | :---: | :---: | --- |
| [**Narcissus**](narcissus/) | [arXiv:2612.26114](https://arxiv.org/abs/2612.26114) | [Project Page](https://jin-cao-tma.github.io/narcissus/) | Coming soon in [`narcissus/`](narcissus/) |
| [**Robota-RSI**](robota-rsi/) | [arXiv:2612.13193](https://arxiv.org/abs/2612.13193) | [Project Page](https://robota-ai.github.io/robota-rsi/) · [Demo](https://robota-ai.github.io/robota-rsi/tools.html#terminal) | Coming soon in [`robota-rsi/`](robota-rsi/) |

## Citation

If you find any work in the Robota family useful, please cite the corresponding paper(s) (see [`CITATION.bib`](CITATION.bib)):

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

@article{liu2026robota,
  title={Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents},
  author={Liu, Yunze and Wang, Jing and Cao, Jin and Ge, Haonan and He, Wenkun and Zhang, Zhuoyang and Niu, Dantong and Liu, Yunong and Li, Boyi and Dong, Zhen and others},
  journal={arXiv preprint arXiv:2612.13193},
  year={2026}
}
```

## Star History

<a href="https://www.star-history.com/#robota-ai/robota&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=robota-ai/robota&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=robota-ai/robota&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=robota-ai/robota&type=Date" />
 </picture>
</a>

<p align="center">
  <sub><a href="narcissus/">Narcissus</a> (<a href="https://jin-cao-tma.github.io/narcissus/">Page</a> · <a href="https://arxiv.org/abs/2612.26114">arXiv</a>) &nbsp;·&nbsp; <a href="robota-rsi/">Robota-RSI</a> (<a href="https://robota-ai.github.io/robota-rsi/">Page</a> · <a href="https://arxiv.org/abs/2612.13193">arXiv</a> · <a href="https://robota-ai.github.io/robota-rsi/tools.html">Harness</a> · <a href="https://robota-ai.github.io/robota-rsi/blog.html">Blog</a>)</sub>
</p>
