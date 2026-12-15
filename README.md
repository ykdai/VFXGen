# Procedural VFX Generation with AI Agents

[Paper](https://arxiv.org/abs/2612.22765) | [Project Page](https://ykdai.github.io/projects/VFXGen)

[Yuekun Dai](https://ykdai.github.io/)<sup>1</sup>, [Weifeng Chen](https://wfchen-umich.github.io/)<sup>2</sup>, [Yijun Li](https://yijunmaverick.github.io/)<sup>2</sup>, [Xinyu Gong](https://gongxinyuu.github.io/)<sup>2</sup>, [Dong Liu](https://www.ee.columbia.edu/~dongliu/)<sup>2</sup>, [Shangchen Zhou](https://shangchenzhou.com/)<sup>1</sup>, [Chen Change Loy](https://www.mmlab-ntu.com/person/ccloy/)<sup>1</sup>

<sup>1</sup>S-Lab, Nanyang Technological University · <sup>2</sup>Adobe

<p align="center">
  <img src="https://ykdai.github.io/projects/Packages/VFXGen/media/figures/teaser.jpg" alt="Left, the VFX graph of textures, 3D geometry, and the main composition. Center, the procedural VFX from several viewpoints. Right, edits by a text instruction, a color change, and a shape change." width="60%">
</p>

Code will be released soon. Please stay tuned.

### Abstract

Visual effects (VFX) are essential to modern film and game production, yet existing generative approaches primarily synthesize flattened videos, offering limited editability and failing to produce the structured assets required by professional workflows. We present Procedural VFX Generation with AI Agents, a framework that generates editable 2D and 3D VFX as structured After Effects projects rather than flattened videos. Our system adopts a two-stage agentic architecture: a Planner converts a text prompt and a reference image into a structured VFX plan, and an Executor translates this plan into concrete operations and parameters that construct an executable project file. To overcome the scarcity of high-quality VFX project data, we introduce a hybrid training strategy that learns effect composition and timeline structure from online tutorials and VFX assets from other software, while learning executable operations and parameters from artist-authored After Effects projects. We further construct a benchmark of 200 test cases, each pairing a text prompt with a reference image, covering 120 movie effects across 20 categories and 80 game effects. Experiments show that our trained agent achieves performance comparable to strong commercial baselines such as Claude Code and Codex, while producing structured, editable project files that integrate directly into professional production pipelines.
