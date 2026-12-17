<h1 align="center">
  Lei Wang (王雷)
  <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="28" height="28" alt="👋">
</h1>

<p align="center">
  <strong>Ph.D. Candidate at Nankai University</strong><br>
  PCA Lab, VCIP · College of Computer Science · Tianjin, China
</p>

<p align="center">
  <a href="https://gudaochangsheng.github.io/"><strong>Homepage</strong></a> ·
  <a href="https://scholar.google.com/citations?user=6Z66DAwAAAAJ&amp;hl=zh-CN">Google Scholar</a> ·
  <a href="https://huggingface.co/gudaochangsheng">Hugging Face</a> ·
  <a href="https://modelscope.cn/profile/gudaochangsheng98">ModelScope</a>
</p>

## Research Interests

I work on **efficient and controllable visual generation** with diffusion models. Two questions guide my research:

**How can a video model preserve a subject’s identity as the scene changes?**<br>
In [RefAlign](https://gudaochangsheng.github.io/RefAlign-Page/), we use **representation alignment** to keep the subject recognizable across frames. During training, we align the video model’s reference image features with those of a visual foundation model.

**How can we reduce denoising steps without sacrificing visual quality?**<br>
In [WaDi](https://gudaochangsheng.github.io/WaDi-Page/), we use low-rank rotations to adjust weight directions during **diffusion model distillation**. We extended this approach from one-step image synthesis to few-step video generation with Wan2.1 and the 33B MiniMax-H3 audio-video model.

My work spans text-to-image (T2I), text-to-video (T2V), image-to-video (I2V), and reference-to-video generation. Earlier, I studied **gait recognition** through spatiotemporal representation learning.

> **Open to collaboration.** I welcome [research collaborations](https://gudaochangsheng.github.io/) on video generation for top-tier conferences, especially on subject consistency and diffusion distillation.

## Selected Papers & Projects

| Paper | Focus | Resources |
| :--- | :--- | :--- |
| [**RefAlign**](https://arxiv.org/abs/2603.25743) · ECCV 2026 | Representation alignment for reference-to-video generation | [Project](https://gudaochangsheng.github.io/RefAlign-Page/) · [Code](https://github.com/gudaochangsheng/RefAlign) |
| [**WaDi (extended)**](https://arxiv.org/abs/2612.12549) · arXiv 2026 | Few-step image and video generation | [Code](https://github.com/gudaochangsheng/WaDi) · [Image demo](https://huggingface.co/spaces/gudaochangsheng/WaDi-1.5) · [Video demo](https://huggingface.co/spaces/gudaochangsheng/wadi_h3) |
| [**WaDi**](https://arxiv.org/abs/2603.08258) · CVPR 2026 | Weight direction-aware distillation for one-step image synthesis | [Project](https://gudaochangsheng.github.io/WaDi-Page/) · [Code](https://github.com/gudaochangsheng/WaDi) |
| [**MaskUNet**](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Not_All_Parameters_Matter_Masking_Diffusion_Models_for_Enhancing_Generation_Ability_CVPR_2025_paper.html) · CVPR 2025 | Parameter masking to improve diffusion model quality and generalization | [Project](https://gudaochangsheng.github.io/MaskUnet-Page/) · [Code](https://github.com/gudaochangsheng/MaskUnet) |
| [**TiUE**](https://openaccess.thecvf.com/content/CVPR2025/papers/Li_One-Way_Ticket_Time-Independent_Unified_Encoder_for_Distilling_Text-to-Image_Diffusion_Models_CVPR_2025_paper.pdf) · CVPR 2025 | Loop-free distillation for text-to-image diffusion models | [Code](https://github.com/sen-mao/Loopfree) |
| [**HSTL**](https://openaccess.thecvf.com/content/ICCV2023/html/Wang_Hierarchical_Spatio-Temporal_Representation_Learning_for_Gait_Recognition_ICCV_2023_paper.html) · ICCV 2023 | Coarse-to-fine spatiotemporal features for gait recognition | [Code](https://github.com/gudaochangsheng/HSTL) |
| [**GaitMM**](https://ieeexplore.ieee.org/abstract/document/10221893) · ICIP 2023 | Learning gait patterns at multiple motion scales | [Code](https://github.com/gudaochangsheng/ourcode) |

[Full publication list, author credits, and BibTeX →](https://gudaochangsheng.github.io/#publications)

## Tools & Training

- **Model development:** Python · PyTorch · Diffusers · DiffSynth-Studio · Hugging Face · OpenGait
- **Distributed training:** CUDA · NCCL · 100+ GPUs
- **Other tools:** C++ · Java · LaTeX

## Academic Service

**Conference reviewer** · CVPR, ECCV, NeurIPS, ACCV<br>
**Journal reviewer** · IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)

## Open Source & Writing

I’m [@gudaochangsheng](https://github.com/gudaochangsheng). I’m grateful to live in an open-source world.

[CSDN](https://gudaochangsheng.blog.csdn.net/) · 7,300+ followers · 1.1M+ views &nbsp; | &nbsp; [Zhihu](https://www.zhihu.com/people/gudaochangsheng) · 1,000+ followers

<p align="center">
  <a href="https://github.com/gudaochangsheng">
    <img width="56%" src="https://github-readme-stats-fork-alpha.vercel.app/api?username=gudaochangsheng&amp;custom_title=gudaochangsheng%27s%20GitHub%20Stats&amp;hide_border=false&amp;count_private=true&amp;show_icons=true&amp;rank_icon=percentile&amp;theme=transparent&amp;title_color=C58940&amp;icon_color=C58940" alt="gudaochangsheng’s GitHub statistics">
  </a>
  <a href="https://github.com/gudaochangsheng">
    <img width="40%" src="https://github-readme-stats-phi-one-19.vercel.app/api/top-langs?username=gudaochangsheng&amp;custom_title=Most%20Used%20Languages&amp;layout=compact&amp;langs_count=8&amp;card_width=320&amp;theme=transparent&amp;title_color=C58940" alt="Most used programming languages">
  </a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gudaochangsheng/gudaochangsheng/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gudaochangsheng/gudaochangsheng/output/github-contribution-grid-snake.svg">
  <img width="100%" alt="GitHub contribution graph with a snake animation" src="https://raw.githubusercontent.com/gudaochangsheng/gudaochangsheng/output/github-contribution-grid-snake.svg">
</picture>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=gudaochangsheng&amp;label=Profile%20Views&amp;color=C58940&amp;style=flat-square" alt="Profile views">
  &nbsp; 🌱 Born 1998-11-03
</p>

---

<div align="center">
<pre>
 █████╗     ██╗     ██████╗     ██████╗
██╔══██╗    ██║    ██╔════╝    ██╔════╝
███████║    ██║    ██║  ███╗   ██║
██╔══██║    ██║    ██║   ██║   ██║
██║  ██║    ██║    ╚██████╔╝   ╚██████╗
╚═╝  ╚═╝    ╚═╝     ╚═════╝     ╚═════╝
</pre>
<img src="https://readme-typing-svg.herokuapp.com/?font=Cascadia+Code&amp;weight=700&amp;size=17&amp;color=C58940&amp;center=true&amp;vCenter=true&amp;pause=5000&amp;width=320&amp;height=34&amp;lines=AI-Generated+Content" alt="AI-Generated Content">
</div>

> “Few recognize a tree destined for the clouds in its youth; only when it towers above the sky do they praise its height.”
