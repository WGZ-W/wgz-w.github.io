# Paper Reading

本目录按**研究方向**分类收录论文阅读笔记，每个方向对应一个英文文件夹；阅读方法与笔记模板见 [如何阅读论文](./how-to-read-a-paper.md)。

## 视觉语言导航（VLN）

> 文件夹：`vln/`

| 论文 | 发表 | 单位 | 关键词 | 核心结论 | 论文链接 | 笔记 |
|---|---|---|---|---|---|---|
| NaVILA: Legged Robot Vision-Language-Action Model for Navigation | RSS 2025 | UC San Diego、USC、NVIDIA | 腿式机器人导航、VLA、中层语言动作、视觉运动策略、人类漫游视频、Isaac Sim | 用自然语言输出中层动作（如“前进 75cm”“右转 30°”）并由单阶段 LiDAR 高度图 RL 运动策略执行；R2R-CE / RxR-CE val-unseen SR 54.0% / 49.3%（较 NaVid +17.0），提出 VLN-CE-Isaac 基准，实机 25 条指令 SR 88%、复杂指令 75% | [arXiv](https://arxiv.org/abs/2412.04453) · [PDF](https://arxiv.org/pdf/2412.04453) · [项目页](https://navila-bot.github.io/) | [阅读笔记](./vln/navila.md) |
| OpenFly: A Comprehensive Platform for Aerial Vision-Language Navigation | ICLR 2026 | 上海人工智能实验室、西北工业大学、上海交通大学、复旦大学等 11 家单位 | 空中 VLN、UAV、数据自动生成、多渲染引擎、3D GS、关键帧选择、OpenFly-Agent | 提出 OpenFly 平台（4 种渲染引擎 + 自动化数据工具链）与 10 万条轨迹 / 18 场景的空中 VLN 基准；关键帧感知的 OpenFly-Agent 在 test-seen / test-unseen 达 34.3% / 22.6% SR，较此前最好方法高 14.0 / 7.9 个点，实机 SR 26.09% | [arXiv](https://arxiv.org/abs/2502.18041) · [PDF](https://arxiv.org/pdf/2502.18041) | [阅读笔记](./vln/openfly.md) |
| AerialVLN: Vision-and-Language Navigation for UAVs | ICCV 2023 | 西北工业大学、阿德莱德大学 | UAV、Aerial VLN、三维导航、仿真器、数据集、LAG | 提出面向无人机户外连续环境的 AerialVLN 任务与数据集（25 个城市场景、8,446 条路径、25,338 条指令、4-DOF/8 动作），经典基线 SR 仅 1.6%–5.1%，远低于人类 80.8% | [arXiv](https://arxiv.org/abs/2308.06735) · [PDF](https://arxiv.org/pdf/2308.06735) · [代码](https://github.com/AirVLN/AirVLN) | [阅读笔记](./vln/aerialvln.md) |
| SimpleVLN: Towards Simple and Frontier Vision-Language Navigation | arXiv 预印本（2026-11） | 复旦大学、南洋理工大学、联想研究院 | MLLM、全局–局部记忆、动作块、DAgger、RL | 不改原生 MLLM 架构，通过单轮决策输入、固定预算全局–局部记忆、动作块预测与 IL–DAgger–RL 训练，在 R2R-CE / RxR-CE 达到 76.7% / 80.1% SR | [arXiv](https://arxiv.org/abs/2610.23203) · [PDF](https://arxiv.org/pdf/2610.23203) | [阅读笔记](./vln/simplevln.md) |
| NaVid: Video-based VLM Plans the Next Step for Vision-and-Language Navigation | RSS 2024 | 北京大学、北京智源人工智能研究院、中科院自动化所、阿德莱德大学、澳大利亚国立大学、Galbot | 视频 VLM、LLaMA-VID、单目 RGB、VLN-CE、DAgger、Sim2Real | 仅用单目 RGB 视频与指令端到端输出语言动作（类型 + 距离/角度），无需地图/里程计/深度；510k 导航样本 + 763k 网络数据共同训练，在 R2R-CE / RxR-CE val-unseen 达 37.4% / 23.8% SR，真实室内场景约 84% 简单指令、48% 复合指令成功 | [arXiv](https://arxiv.org/abs/2402.15852) · [PDF](https://arxiv.org/pdf/2402.15852) · [项目页](https://pku-epic.github.io/NaVid/) | [阅读笔记](./vln/navid.md) |

## 具身智能（Embodied AI）

> 计划文件夹：`embodied-ai/`（暂无笔记）

## 机械臂与机器人操作（Manipulation）

> 计划文件夹：`manipulation/`（暂无笔记）

## 其他方向（待分类）

> 计划文件夹：`others/`（暂无笔记）
