# NaVid：视频 VLM 规划下一步——仅靠单目 RGB 视频的连续环境视觉语言导航

> **一句话总结：** NaVid 基于视频 VLM（LLaMA-VID，Vicuna-7B）构建端到端导航智能体，**只输入单目 RGB 视频流与自然语言指令**，不依赖地图、里程计或深度，直接以自然语言输出下一步动作（动作类型 + 距离 / 角度）；通过 510k 连续环境导航样本（含 320k R2R、180k 非 oracle DAgger 轨迹）与 10k 轨迹摘要样本，辅以 763k 网络数据联合训练，在 VLN-CE R2R / RxR val-unseen 上取得 **37.4% / 23.8% SR**，并在四类真实室内场景达到约 **84% 简单指令 / 48% 复合指令成功率**。

## 一、论文信息

| 项目 | 内容 |
|---|---|
| 标题 | NaVid: Video-based VLM Plans the Next Step for Vision-and-Language Navigation |
| 编号 | arXiv:2402.15852v7 [cs.CV]（cs.RO），2024-06-30（v1：2024-02-24） |
| 发表 | RSS 2024（Robotics: Science and Systems） |
| 作者 | Jiazhao Zhang^{1,2*}, Kunyu Wang^{2*}, Rongtao Xu^{2,3*}, Gengze Zhou^{4}, Yicong Hong^{5}, Xiaomeng Fang^{2}, Qi Wu^{4}, Zhizheng Zhang^{6†}, He Wang^{1,2,6†} |
| 单位 | 1. 北京大学计算机学院（CFCS）；2. 北京智源人工智能研究院（BAAI）；3. 中国科学院自动化研究所（CASIA）；4. 阿德莱德大学；5. 澳大利亚国立大学；6. Galbot |
| 说明 | \* 共同第一作者；† 通讯作者 |
| 项目主页 | https://pku-epic.github.io/NaVid/ |

> 阅读方法参考同目录的 [如何阅读论文](./how-to-read-a-paper.md)。

## 二、研究背景与动机

**任务背景。** 视觉语言导航（VLN）要求智能体在未见环境中遵循自然语言指令导航。早期研究多在离散环境（如 MP3D 中的 R2R）进行，把环境抽象成连通图、导航等价于在路点间“传送”，需要地标图与局部导航模型；这与真实机器人部署存在差距。更真实的设定是连续环境 VLN-CE（R2R-CE、RxR-CE），智能体需在连续空间中执行低级动作。

**核心痛点：泛化。** 作者认为现有方法泛化受限主要来自两方面：

1. **输入模态的域差与噪声**：依赖 RGB-D、里程计或地图的方法，在仿真和真实世界之间存在深度/地图域差异，里程计噪声也会累积误差。
2. **训练数据稀缺与指令风格多样**：仿真导航数据在多样性、真实感、规模上都有限；不同风格的自由语言指令很难仅靠少量数据学会。

**本文思路。** 大模型（VLM）在大规模网络数据上预训练，具备强泛化与语言理解能力。NaVid 探索：**能否让视频 VLM 直接像人一样，仅凭单目 RGB 视频流与指令输出下一步可执行动作，从而绕开地图、里程计与深度带来的泛化问题？**

与三类工作的区别（论文自述）：

- 对比通用 AGI 模型 / 导航通才（只做粗粒度规划）：NaVid 是**可执行的 VLA 模型**，输出带定量参数（距离、角度）的动作；
- 对比用 LLM 做规划器的方法：NaVid 直接建模连续环境低级动作，并以**视频形式**编码历史观测，而非离散空间或用文本描述历史；
- 对比专用 VLN 模型：不依赖里程计、深度、地图，更容易部署到真实机器人。

## 三、核心贡献

1. **首个面向连续环境 VLN 的视频 VLM 智能体。** 仅输入在线单目 RGB 视频与指令，输出下一步低级动作，无需地图、里程计、深度输入，实现“类人”的纯视觉导航。
2. **视频化的 VLN-CE 建模范式。** 每帧用 **1 个 instruction-queried token + 若干 instruction-agnostic token** 表示；当前帧用 64 个、历史帧各用 4 个视觉 token；用 `<HIS>…</HIS>`、`<OBS>…</OBS>`、`<NAV>` 特殊 token 划分历史、当前观测与指令；输出自然语言形式的动作（类型 + 参数）。
3. **混合训练策略与数据。** 收集 **510k** 连续环境导航样本（320k R2R oracle 逐步样本 + 180k 策略在环境中交互采样得到的非 oracle 轨迹，受 DAgger 启发）与 **10k 轨迹摘要（instruction reasoning）样本**，联合 **763k** 网络规模视频问答数据共同训练，兼顾导航能力与通用知识不遗忘。
4. **仿真与真实世界的全面验证。** VLN-CE R2R / RxR、与 GPT-4V / LLaVA / LLaMA-VID / LM-Nav 等大模型对比、四种历史表示对比、真实机器人（Turtlebot 4）四类室内场景 200 条指令实验，以及 HM3D 零样本 ObjectNav 和单步预测分析。

## 四、方法总结

### 4.1 问题形式化

- 在时刻 `t`，给定自然语言指令 `I`（`l` 个词）与单目 RGB 视频观测 `O_t = {x_0, ..., x_t}`，输出下一步低级动作 `a_{t+1} ∈ A`。
- 建模为 POMDP：`{x_0, a_1, x_1, a_2, ..., x_t}`。
- 观测空间只用单目 RGB；动作空间包含**动作类型 + 定量参数**（`FORWARD + 距离`、`TURN-LEFT/RIGHT + 角度`、`STOP`）。

### 4.2 模型架构（基于 LLaMA-VID）

```text
历史帧 {x_0..x_{t-1}} ──► 每帧：1 个 instruction-queried token + 4 个 instruction-agnostic token
当前帧 x_t           ──► 1 个 instruction-queried token + 64 个 instruction-agnostic token
指令 I               ──► BERT 文本编码

输入序列：<HIS> 历史帧 token </HIS> <OBS> 当前帧 token </OBS> <NAV> 指令 token
         → Vicuna-7B → 自然语言动作（如 "The next action is move forward 75 cm."）
         → 正则表达式解析动作类型与参数
```

**两路视觉 token：**

- **Instruction-queried token（`E^Q_t`）**：用 Q-Former 风格的 query generator `Q_t = G_Q(X_t, I)` 生成指令感知 query，与视觉特征 `X_t` 做交叉注意力后沿 query 维平均池化 + 投影，每帧压缩为 1 个 token，提取与指令相关的视觉线索。
- **Instruction-agnostic token（`E^V_t`）**：对 `X_t` 做 **grid pooling** 后再投影，得到 `N_v` 个 token，保留细粒度几何/空间信息，供 LLM 推理动作的距离与角度。

**与 LLaMA-VID 的关键差异：** LLaMA-VID 每帧只用 2 个 token（面向高层问答），不足以支撑 VLN-CE 的定量动作推理；NaVid 改用 grid pooling 并区分当前帧与历史帧的 token 预算（当前帧 64、历史帧 4），在信息量与效率间折中。

**特殊 token 与输入模板：**

```text
Input : <HIS> {historical frames} </HIS> <OBS> {current frame} </OBS> <NAV> {instruction}
Output: {answer content}
```

`<NAV>` 提示 LLM 进入指令理解与动作输出；实验显示去掉 `<NAV>` 或去掉 `<HIS>/<OBS>` 都会掉点。

**动作输出与解析：** 动作以语言形式生成，包含动作类型与参数；用正则表达式解析器抽取，VLN-CE R2R val-unseen 上有效动作解析率 **100%**。

### 4.3 混合训练策略与数据

| 数据类别 | 规模 | 内容与作用 |
|---|---|---|
| Oracle 导航样本 | 320k 步 | 从 MP3D 的 61 个室内场景、R2R-CE 训练集收集的逐步 oracle 轨迹（视频观测 + 指令 + 动作） |
| 非 oracle 导航样本（DAgger） | 180k 步 | 先用 oracle 样本训练 NaVid，再把模型部署到 VLN-CE 环境中采样策略自身轨迹（与理想路径有差异的轨迹）并回灌训练，提升鲁棒性 |
| Instruction reasoning（轨迹摘要） | 10k 条轨迹 | 给定轨迹视频，让模型推断对应指令，增强场景理解与指令风格熟悉度 |
| 网络视频问答数据 | 763k | 沿用 LLaMA-VID 的视频 QA 数据，维持通用知识与指令跟随能力、防遗忘 |

- 导航数据共 **510k** 步（含 10k 摘要样本；文中表述为 320k R2R + 180k Dagger + 10k instruction reasoning）。
- 视频 QA 数据按 1 FPS 抽帧；导航数据保留全部帧（多数少于 300 帧）。
- 训练时所有模块（EVA-CLIP、Q-Former、BERT、Vicuna-7B）加载默认预训练权重，仅优化 LLaMA 与文本编码器 **1 个 epoch**。
- 训练成本：24×NVIDIA A100，约 28 小时（672 GPU 小时）。

### 4.4 推理与部署

- 单次动作预测耗时约 **1.2–1.5 秒**（远程 A100 服务器推理）。
- 真机流程：机器人上传压缩图像，服务器返回解析后的动作文本，机器人执行并持续跟踪自身运动以确认转向/前进量与指令一致。
- 真实实验成功判定：停在目标 **1.5 m** 内（仿真 VLN-CE 为 3 m）。

## 五、实验设置

- **仿真基准：** VLN-CE R2R（val-unseen 1,839 条）、RxR（val-unseen 1,517 条）；全部方法在 R2R train split（10,819 条）训练，RxR 上零样本评估。
- **指标：** TL、NE↓、OS↑、SR↑、SPL↑（论文称 SPL 为主要指标）。
- **真实环境：** 4 个室内场景（Meeting Room、Office、Lab、Lounge）；每场景 25 条简单指令（到单一地标）与 25 条复合指令（2–5 个连续地标跟随任务），共 **200 条**。
- **真实机器人：** Turtlebot 4 + Azure Kinect DK（只用 RGB）+ RPLiDAR A1M8（仅基线用于定位建图，NaVid 不用）。
- **对比基线：** Seq2Seq、CMA、RGB-Seq2Seq、RGB-CMA、WS-MGMap、LAW、CM2、ETPNav、GridMM、HAMT* 等 VLN-CE 方法；GPT-4V、Emu、LLaVA、LLaMA-VID、LLaVA-Nav、LLaMA-VID-Nav 等大模型；LM-Nav 及其变体。

## 六、主要结果

### 6.1 VLN-CE R2R val-unseen（Table I）

| 方法 | 观测 | TL | NE↓ | OS↑ | SR↑ | SPL↑ |
|---|---|---|---|---|---|---|
| RGB-Seq2Seq | 仅 RGB | 10.10 | 8.10 | 0.00 | 0.00 | 0.00 |
| RGB-CMA | 仅 RGB | 6.28 | 9.55 | 10.8 | 5.00 | 4.43 |
| Seq2Seq | RGB+Depth | 9.30 | 7.77 | 37.0 | 25.0 | 22.0 |
| CMA | RGB+Depth | 8.64 | 7.37 | 40.0 | 32.0 | 30.0 |
| WS-MGMap | RGB+Depth+Odo | 10.00 | 6.28 | 47.6 | 38.9 | 34.3 |
| ETPNav*（waypoint，高层动作） | 全景+RGB+深度+里程计 | 11.99 | 4.71 | 65.0 | 57.0 | 49.0 |
| GridMM*（waypoint） | 全景+RGB+深度+里程计 | 13.36 | 5.11 | 61.0 | 49.0 | 41.0 |
| **NaVid（Ours）** | **仅单目 RGB** | **7.63** | **5.47** | **49.1** | **37.4** | **35.9** |

- 与同样只用 RGB 的 Seq2Seq / CMA 相比，SR 从 5.00% 提升至 **37.4%**，SPL 从 4.43% 提升至 **35.9%**。
- 在**低级动作空间**的方法中，NaVid 的 NE、OS、SPL 最优（SPL 比 WS-MGMap 高 1.6 个点），SR 与 WS-MGMap（38.9%）基本相当。
- 与使用 waypoint predictor / 全景 / 深度的高层动作方法（ETPNav 57.0、GridMM 49.0 等）仍有差距，但 NaVid 的卖点是**输入最简、可真实部署**。
- 长程稳定性（Fig. 4）：指令步数从 <30 到 >90 步（约 5–20 m）SR 基本保持一致；训练集中超过 90 步的 episode 仅约 5.91%，主要分布在 35–75 步（约 74.3%）。

### 6.2 跨数据集 RxR val-unseen（Table II，仅用 R2R 训练）

| 方法 | 观测 | TL | NE↓ | OS↑ | SR↑ | SPL↑ |
|---|---|---|---|---|---|---|
| RGB-Seq2Seq | 仅 RGB | 4.43 | 11.2 | 12.2 | 0.0 | 0.0 |
| RGB-CMA | 仅 RGB | 13.56 | 9.55 | 14.8 | 0.0 | 0.0 |
| Seq2Seq | RGB+Depth | 1.16 | 11.8 | 5.02 | 3.51 | 3.43 |
| WS-MGMap | RGB+Depth+Odo | 10.80 | 9.83 | 29.8 | 15.0 | 12.1 |
| A2Nav（零样本 GPT 规划） | S.RGB | - | - | - | 16.8 | 6.3 |
| **NaVid（Ours）** | **仅单目 RGB** | 10.59 | **8.41** | **34.5** | **23.8** | **21.2** |

- RxR 指令更细粒度、轨迹更长、地标更丰富，语言与视觉域差更大；NaVid 在四项指标上大幅领先：相比零样本 SOTA A2Nav，SR **+41.7%**（16.8 → 23.8），SPL **+236.5%**（6.3 → 21.2）。
- 同样仅用 RGB 的 Seq2Seq / CMA 在 RxR 上 SR 为 0，说明纯 RGB 方法泛化难度很高，更凸显 NaVid 的作用。

### 6.3 与主流大模型对比（Table III，R2R val-unseen 100 条采样子集）

| 方法 | TL | NE↓ | OS↑ | SR↑ | SPL↑ |
|---|---|---|---|---|---|
| GPT-4V（精心设计 in-context prompt） | 5.79 | 11.4 | 10.0 | 5.0 | 3.11 |
| Emu / LLaVA / LLaMA-VID（零样本） | - | - | - | 无法输出有效动作 | - |
| LLaVA-Nav（在导航数据上微调） | 5.05 | 7.82 | 14.0 | 10.0 | 9.43 |
| LLaMA-VID-Nav（在导航数据上微调） | 10.7 | 8.73 | 40.0 | 29.0 | 27.5 |
| **NaVid（Ours）** | 8.02 | **5.52** | **45.0** | **38.0** | **35.4** |

- 未在导航数据上训练的通用大模型表现很差，经常输出环境描述等与动作无关的回答；GPT-4V 也只能勉强稳定输出有效动作，SR 仅 5%。
- 用本文导航数据微调后，LLaMA-VID-Nav 的**有效动作回答率从 0% 提升到 91.3%**，SR 达到 29.0%；完整的 NaVid 进一步提升到 38.0%（该 100 条子集），说明导航数据与任务建模（双 token、特殊 token、DAgger 等）都是关键。

### 6.4 历史表示对比（Table IV）

| 历史建模方式 | TL | NE↓ | OS↑ | SR↑ | SPL↑ |
|---|---|---|---|---|---|
| (A) Text-based（LLaVA 逐帧描述 + GPT-4 汇总） | 1.45 | 8.82 | 0.0 | 0.0 | 0.0 |
| (B) Map-text（文本历史 + 2D 俯视地图 256 tokens） | 2.76 | 7.12 | 9.51 | 9.13 | 8.97 |
| (C) Ego-view-text（文本历史 + 当前第一人称图 256 tokens） | 5.05 | 8.85 | 35.5 | 23.5 | 20.8 |
| **Video-based（NaVid）** | **7.63** | **5.47** | **49.1** | **37.4** | **35.9** |

- 把历史轨迹建模为**视频**明显优于文本或 2D 地图：SPL 35.9% vs 20.8% / 8.97%；文本历史推理也更慢（约 2.7 s/步，是视频表示的两倍，因为需额外 LLaVA 描述与 GPT 汇总）。
- 作者认为文本 / 地图压缩了丰富的视觉信息，增加轨迹理解难度。

### 6.5 与 LM-Nav 对比（Table V，RxR val-unseen）

| 方法 | OS↑ | SR↑ |
|---|---|---|
| LM-Nav*（GPT-3.5，CLIP） | 24.0 | 7.38 |
| LM-Nav（GPT-4，EVA-CLIP） | 18.3 | 9.89 |
| LM-Nav（Vicuna-7B，EVA-CLIP） | 15.7 | 8.20 |
| **NaVid（Vicuna-7B，EVA-CLIP）** | **35.5** | **23.5** |

- 即使给 LM-Nav 使用 Habitat 的**真值地标图**与真值最短路径，NaVid 仍大幅领先（SR 23.5% vs 7.38%–9.89%）。
- 作者分析：LM-Nav 只关注地标，忽略“转弯、面向”等动作指令与空间上下文；同类物体多的室内场景容易找错目标，CLIP / EVA-CLIP 在密集遮挡场景下 grounding 也受限。

### 6.6 真实世界实验（Table VI，Turtlebot 4，每场景 25 简单 + 25 复合指令）

| 方法 | Meeting Room 简单 / 复合 SR | Office 简单 / 复合 SR | Lab 简单 / 复合 SR | Lounge 简单 / 复合 SR |
|---|---|---|---|---|
| Seq2Seq | 4% / 0% | 0% / 0% | 0% / 0% | 0% / 0% |
| CMA | 0% / 0% | 8% / 0% | 4% / 0% | 0% / 0% |
| WS-MGMap | 52% / 24% | 60% / 20% | 44% / 12% | 48% / 32% |
| **NaVid** | **92% / 56%** | **84% / 48%** | **76% / 40%** | **88% / 44%** |

（NaVid 对应 NE：简单 0.55 / 0.63 / 0.83 / 0.72 m，复合 0.98 / 0.71 / 1.89 / 1.37 m。）

- 论文概括：只用 RGB 视频即可完成约 **84%** 的指令、约 **48%** 的复合指令；各场景、两类指令上均显著优于所有基线。
- 端到端 VLN-CE 方法（Seq2Seq、CMA）在真机几乎完全失效，说明仿真到真实存在严重的深度/颜色域差异；带在线语义地图的 WS-MGMap 是较强基线，但仍明显低于 NaVid。
- 定性案例（Fig. 5–7）：能根据 “Walk towards the door then stop.” / “Walk towards the white box then stop.” 等相似指令在正确位置停止；能在初始朝向同类物体（另一把椅子）时通过转向找到指令指定的椅子；能执行多步复合指令。

## 七、消融与补充实验

### 7.1 训练策略与架构消融（Table VII，R2R val-unseen）

| 消融项 | TL | NE↓ | OS↑ | SR↑ | SPL↑ |
|---|---|---|---|---|---|
| No co-training（去掉辅助/通用数据共同训练） | 6.76 | 6.33 | 30.8 | 24.7 | 23.6 |
| No instruction reasoning sample（去轨迹摘要） | 9.46 | 6.51 | 46.7 | 31.1 | 29.1 |
| No non-oracle navigation sample（去 DAgger 数据） | 8.73 | 5.82 | 46.4 | 34.2 | 32.0 |
| No [NAV]（去任务提示 token） | 8.71 | 5.62 | 48.1 | 35.9 | 33.5 |
| No [HIS] and [OBS]（去历史/观测区分 token） | 8.45 | 5.56 | 46.2 | 35.7 | 33.4 |
| Waypoints prediction（改为输出连续位置与朝向） | 13.65 | 10.8 | 11.5 | 0.00 | 0.00 |
| **Full pipeline（NaVid）** | **7.63** | **5.47** | **49.1** | **37.4** | **35.9** |

- **共同训练数据**很关键：去掉后 SR 从 37.4% 降到 24.7%，说明大模型容易“遗忘”通用能力。
- 轨迹摘要样本与非 oracle DAgger 样本分别贡献 +6.3 / +3.2 SR（31.1 / 34.2 → 37.4）。
- 特殊 token 有效；而让 VLM 直接回归**连续 waypoint**几乎完全失败（SR 0.00，附录称有效 waypoint 比例仅 16%），支持“语言形式动作更适合 VLM”的设计。

### 7.2 每帧视觉 token 数（Table VIII）

| 每帧 instruction-agnostic tokens | TL | NE↓ | OS↑ | SR↑ | SPL↑ | 平均耗时↓ |
|---|---|---|---|---|---|---|
| 1 token | 9.01 | 8.13 | 30.4 | 23.9 | 20.5 | 0.87 s |
| **4 tokens（默认）** | 7.63 | 5.47 | 49.1 | 37.4 | 35.9 | 1.22 s |
| 16 tokens | 9.10 | 5.38 | 51.1 | 38.0 | 36.1 | 2.72 s |

- 1 → 4 token：SR 提升 56.4%，耗时仅增 40.2%；4 → 16 token：SR 仅再提 1.6%，耗时却增 122%。4 token/帧（历史帧）是性价比最优点。
- 当前帧仍保留 64 tokens 以支撑定量动作推理。

### 7.3 数据规模与 DAgger 阶段（Fig. 8）

- 数据量从 0 增加到约 280k 时性能缓慢上升，之后有明显跃升；说明导航数据达到一定规模后模型才真正掌握任务。
- Pre-Dagger（0–330k）阶段提升明显，Post-Dagger（330k–510k）阶段增益变小；作者认为 R2R 训练集的场景与指令多样性有限，继续做 DAgger 难以带来更多新信息——这也指明后续需要更多样的导航数据。

### 7.4 零样本 ObjectNav（Table IX，HM3D，未在 HM3D 训练）

| 方法 | SR↑ | SPL↑ |
|---|---|---|
| WS-MGMap | 13.1 | 10.4 |
| ZSON | 25.5 | 12.6 |
| GoW | 32.0 | 18.1 |
| ESC（用真值位置/朝向/深度） | 35.5 | 23.5 |
| **NaVid（仅 RGB 视频）** | 32.5 | 21.6 |

- 把指令改成 “Search for {object}, move close to the object, and stop.” 后，NaVid 零样本即可超过 GoW、ZSON 等专用方法，SPL 接近使用真值定位与深度的 ESC，体现对稀疏指令的泛化。

### 7.5 单步预测分析

- 在 R2R val-unseen 新样本上：单步动作**成功率 69.4%**、停止动作成功率 52.1%、角度误差 6.82°、距离误差 16.7 cm。
- 单步成功率约 69.4% 最终对应完整任务 SR 37.4%——作者认为导航轨迹不必与 oracle 逐步一致，次优轨迹也可能成功，因此多步执行会累积误差但也保留很大容错空间。

## 八、结论与意义

NaVid 的意义在于首次证明：**通用视频 VLM 可以仅凭单目 RGB 视频与自然语言指令，端到端地在连续环境中完成 VLN，并在仿真与真实世界都达到有竞争力的水平。**

1. **输入极简化**：去掉地图、里程计、深度，从根源上避开这些模态的域差与噪声问题，真机部署更简单。
2. **历史建模视频化**：相比文本或 2D 地图，视频 token 保留了更丰富的时空信息；实验上 SPL 大幅领先。
3. **动作语言化**：让 VLM 输出自然语言动作而非连续 waypoint，显著更易学习，也与语言预训练对齐。
4. **数据与训练范式**：oracle + DAgger 非 oracle 轨迹 + 轨迹摘要 + 网络视频 QA 的混合训练，使模型兼具导航能力与通用泛化能力。

## 九、局限与个人思考

- **推理延迟较高。** 每步 1.2–1.5 秒，文本历史更是 2.7 秒/步；真实动态场景中的响应速度受限，论文提到可用动作块（action chunking）或量化加速，但未实验验证。
- **长程性能与上下文限制。** 虽然短/中程表现稳定，但超长指令（>90 步）依赖长上下文视频输入，论文承认长上下文 token 问题与高质量长视频标注缺失会影响表现。
- **历史帧数增长带来计算压力。** 导航数据保留全部帧（常接近 300 帧），每帧虽只有 4 个历史 token，视觉编码器仍需处理全部帧；动作频率受限时，模型难以快速响应。
- **真实实验规模和对比有限。** 200 条指令、4 个室内场景、单机器人平台；基线与评估协议沿用少量既有工作，缺少与其他 VLM 微调方法在真机上的同条件比较；真机成功阈值放宽到 1.5 m。
- **单步误差仍偏大。** 停止成功率 52.1%、距离误差 16.7 cm、角度误差 6.82°；长轨迹中误差会放大，停止判断尤其薄弱，这也是 SR 远低于 OS 的部分原因。
- **仿真 SOTA 的表述需要谨慎。** 论文称“与低级动作设置的方法相比取得 SOTA”，表中 WS-MGMap SR 38.9% 略高于 NaVid 37.4%，但 NaVid 的 SPL 略高；且与使用 waypoint predictor 或全景/深度的方法差距仍大（如 ETPNav SR 57%、SPL 49%）。
- **表 III 中有一处数值需留意。** LLaMA-VID-Nav 的 SR 为 29.0%，NaVid 为 38.0%（100 条子集）；与主表 37.4% 接近，阅读和引用时注意子集与全量 val-unseen 的差别。
- **泛化到更多场景/任务。** 论文展望移动操作（mobile manipulation）等任务，但当前动作空间只支持前进/转向/停止，尚不能操作或交互。

## 十、可借鉴点

1. **用视频 VLM 直接做端到端 VLN，输入只保留 RGB、指令。** 这是“输入越简单、部署越容易”的典型设计，避开深度/里程计/地图带来的 sim-to-real 域差。
2. **“1 个 instruction-queried token + N 个 instruction-agnostic token”的双 token 表示。** 既压缩了与指令相关的语义，又保留几何细节；并按当前帧与历史帧重要性分配不同 token 预算。
3. **用文本特殊 token 管理历史/当前/指令协议**（`<HIS>`、`</HIS>`、`<OBS>`、`</OBS>`、`<NAV>`），在单一 LLM 输入中清晰切分多模态结构。
4. **语言形式输出动作并辅以 DAgger 非 oracle 数据**：DAgger 采样策略自身轨迹，显著提升鲁棒性（+3.2 SR）；同时保留 10k 轨迹摘要任务与网络 QA 数据防遗忘。
5. **训练数据配方的经验结论**：去掉共同训练数据会大幅掉点；数据量到 ~280k 才出现明显跃升；token 数从 4 增到 16 的边际收益很低——这些量化观察对算力预算与数据准备很有指导意义。
6. **真实实验设计可复刻**：4 场景 × (25 简单 + 25 复合) = 200 条指令，含复合指令与语义相似干扰物（面对另一把椅子），比只测简单指令更能暴露泛化问题。

## 十一、关联工作与关键词

- **任务与基准：** R2R、RxR、VLN-CE（Krantz et al., 2020）、R2R-CE、RxR-CE、HM3D、ObjectNav、MP3D
- **对照方法：** Seq2Seq、CMA、WS-MGMap、LAW、CM2、GridMM、ETPNav、HAMT、Sim2Sim
- **大模型 / 基线：** GPT-4V、Emu、LLaVA、LLaMA-VID、LLaVA-Nav、LLaMA-VID-Nav、LM-Nav
- **组件：** EVA-CLIP、Q-Former、BERT、Vicuna-7B、DAgger、grid pooling
- **关键词：** 视觉语言导航（VLN）、连续环境（VLN-CE）、视频 VLM、单目 RGB、Sim-to-Real、指令推理、轨迹摘要

## 十二、引用格式

```text
Jiazhao Zhang, Kunyu Wang, Rongtao Xu, Gengze Zhou, Yicong Hong,
Xiaomeng Fang, Qi Wu, Zhizheng Zhang, and He Wang.
NaVid: Video-based VLM Plans the Next Step for Vision-and-Language Navigation.
In Robotics: Science and Systems (RSS), 2024. arXiv:2402.15852.
```
