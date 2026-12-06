<h1 align="center">Gaia-VLA</h1>

<p align="center"><strong>A Geometric Spatial-Adaptive Vision-Language-Action Model</strong></p>

<p align="center">
  <a href="#code-release"><img src="https://img.shields.io/badge/Code-Coming%20Soon-d97706?style=for-the-badge" alt="Code coming soon"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#framework">Framework</a> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="#code-release">Code Release</a> &nbsp;·&nbsp;
  <a href="#contact">Contact</a>
</p>

---

## Overview

**Gaia-VLA** is a hierarchical VLA framework that guides action generation with end-effector-relative observation geometry through **Task-guided Geometry-aware Attention (TGA)**.

By incorporating relative geometric guidance into action generation, Gaia-VLA improves spatial generalization to unseen object poses and camera viewpoints, without modifying the original action space.

## Framework

<p align="center">
  <a href="assets/framework.jpg"><img src="assets/framework.jpg" alt="Gaia-VLA framework: global task understanding, end-effector-centric Plücker geometry, local observations, and Task-guided Geometry-aware Attention for action generation." width="100%"></a>
</p>

<p align="center"><sub>Left: Overview of Gaia-VLA. Right: Overview of the TGA module. Click the figure to view it at full resolution.</sub></p>

- **Global task understanding.** The global VLM extracts task-conditioned features, while end-effector-centric Plücker rays provide relative geometric information.
- **Task-guided Geometry-aware Attention.** Task-conditioned global visual-semantic features and end-effector-relative geometric features form geometry-conditioned keys, while intermediate Action Expert representations serve as queries.
- **Local action generation.** The Action Expert extracts fine-grained manipulation features from local-view observations and incorporates spatial guidance from TGA to generate actions.

## Results

**Spatial generalization across robosuite, ManiSkill, and LIBERO-Spatial.**

Average success rates (SR, %) across the three simulation benchmarks, as reported in the paper. **Un-Obj** denotes unseen object poses; **Un-Cam** denotes unseen camera poses; **Un-ObjCam** denotes jointly unseen object and camera poses.

| Method | Un-Obj | Un-Cam | Un-ObjCam |
| :--- | ---: | ---: | ---: |
| ACT | 36.3 | 23.0 | 15.0 |
| DP | 24.7 | 9.3 | 4.3 |
| SmolVLA | 52.0 | 45.0 | 35.7 |
| SmolVLA+Pl | 58.7 | 62.3 | 52.0 |
| π<sub>0.5</sub> | 62.7 | 55.7 | 45.0 |
| **Gaia-VLA** | **64.7** | **68.3** | **59.3** |

Gaia-VLA achieves the highest average success rates of **64.7%**, **68.3%**, and **59.3%** under Un-Obj, Un-Cam, and Un-ObjCam, respectively.

## Code Release

**Code coming soon.** The implementation will be released in this repository. Release updates will be posted here.

## Contact

[20234027009@stu.suda.edu.cn](mailto:20234027009@stu.suda.edu.cn) · [qctan@suda.edu.cn](mailto:qctan@suda.edu.cn) · [pfchao@suda.edu.cn](mailto:pfchao@suda.edu.cn)
