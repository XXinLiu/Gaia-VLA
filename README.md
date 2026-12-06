# Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model

Xin Liu, Qichen Tan<sup>*</sup>, Ziyi Liu, Pingfu Chao<sup>*</sup>, Zhijun Li  
Soochow University  
<sup>*</sup>Corresponding authors.

> **Code coming soon.** The implementation will be released in this repository.

## Abstract

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training. Existing VLAs enhance spatial perception through multi-view fusion or explicit geometric representations, yet often cannot effectively model the relative geometry between visual observations and the robot's end-effector or integrate this geometry into action generation. To address this limitation, we propose Gaia-VLA, a hierarchical VLA framework with Visual–Action Spatial Guidance. Gaia-VLA transforms spatial geometric embeddings corresponding to external-view image regions into the end-effector coordinate frame, with global task semantics extracted by a vision-language model (VLM). With a task-guided geometry-aware attention mechanism, the model jointly fuses global task semantics, explicit visual-action geometric representations, and local observations for low-level action generation. This builds an explicit spatial bridge between high-level task understanding and local action execution. We evaluate Gaia-VLA on robosuite, ManiSkill, LIBERO-Spatial, and a real robotic platform. Across three simulation benchmarks, Gaia-VLA achieves the highest average success rates among the compared baselines under all three out-of-distribution settings. Under jointly unseen object and camera poses, Gaia-VLA achieves an average success rate of 59.3%, outperforming the representative geometry-aware VLA baseline and a large-scale VLA model by 7.3% and 14.3%, respectively.

## Release status

The code is not yet available. Release updates will be posted in this repository.

## Contact

- Xin Liu: [20234027009@stu.suda.edu.cn](mailto:20234027009@stu.suda.edu.cn)
- Qichen Tan: [qctan@suda.edu.cn](mailto:qctan@suda.edu.cn)
- Pingfu Chao: [pfchao@suda.edu.cn](mailto:pfchao@suda.edu.cn)
