# Daily Reports

最近三天日报（最新在前）：

# [20261206](./202612/20261206.md)
## 📌 今日概况

今日共检索候选论文 6 篇；关键词+LLM 智能匹配遥感交叉论文 3 篇；最终纳入日报 3 篇。

今日三篇论文聚焦遥感视觉语言模型的实用化：一篇面向指令驱动分割，强调跨尺度一致性；两篇围绕无人机场景，分别从内容感知token剪枝与规则增强数据集、边缘部署模型族切入。整体趋势是从通用模型向资源受限平台迁移，注重推理效率、数据监督可靠性与尺度鲁棒性，数据集与部署导向明显增强。

## ✨ 今日亮点

- 指令驱动分割引入尺度一致性，应对多地面采样距离变化。
- UAV场景VLM通过内容感知token剪枝提升实时推理效率。
- 规则增强UAV视觉语言数据集与边缘可部署模型族同步提出。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261206] GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing | Si Dongchen, Wang Di, Xu Mingzhen, Gao Erzhong, Zhang Jing, Du Bo | Wuhan University；Zhongguancun Academy；University of Science and Technology of China | 提出GeoScaleSeg，面向遥感指令驱动分割，强调跨尺度一致性并构建多GSD数据集。 | [#1898](https://github.com/thinson/RS-PaperClaw/issues/1898) |
| [20261206] UAVLM: Efficient Real-Time VLMs for UAVs through Content-Aware Token Pruning | Minne A. Schalekamp, Alexander van der Werff, Maruf A. Dhali | Anonymous Institution；Artificial Intelligence, Bernoulli Institute, University of Groningen | 提出UAVLM，通过内容感知token剪枝，实现无人机上高效实时视觉语言模型推理。 | [#1899](https://github.com/thinson/RS-PaperClaw/issues/1899) |
| [20261206] UAVLM: A Large-Scale Rule-Augmented UAV Vision-Language Dataset and Edge-Deployable Model Family | Elhagry Ahmed, Salwa K. Al Khatib, Swikir Abdalla | center right, one grey car the bottom left | 构建规则增强的大规模UAV视觉语言数据集，并提供面向边缘部署的模型族。 | [#1900](https://github.com/thinson/RS-PaperClaw/issues/1900) |

## 🔎 观察

- 两篇UAVLM工作分别从推理效率与数据监督切入，显示无人机VLM正形成效率与数据并重路线。
- 遥感分割开始显式处理多尺度一致性，表明尺度变化仍是指令驱动分割的关键瓶颈。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261206", "source": "api", "checked_at": "2026-12-08T04:42:25+00:00", "source_complete": true, "candidate_count": 6, "paper_count": 3} -->

---

# [20261205](./202612/20261205.md)
## 📌 今日概况

今日共检索候选论文 6 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日论文聚焦无人机与空间平台的感知与建模能力提升。空间态势感知方面，利用多星敏感器实现天基监视的可行性研究；无人机领域出现多机具身问答基准与动态空域4D语义占据生成基准，强调协同与动态环境理解；林业点云则提出体素熵用于高效单木树干检测。整体趋势体现为多平台协同、动态场景建模与轻量化高效算法的结合。

## ✨ 今日亮点

- 多星敏感器天基监视方案探索近赤道与太阳同步轨道可行性。
- 多无人机具身问答基准SwarmEQA推动户外协同理解评测。
- 动态空域4D语义占据基准面向无人机世界模型与6-DoF控制。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261205] Mission and Feasibility Study of Space-Based Surveillance using MOST: Multi-Observer Star-trackers | Ranaraja Sithija, Sean Keyuan Yeo, Srivastava Ankit, Shu Ting Goh, Veeravalli Bharadwaj, Sheral Crescent Tissera | National University of Singapore | 研究多观测者星敏感器用于天基空间目标监视的任务与可行性，分析近赤道和太阳同步轨道方案。 | [#1893](https://github.com/thinson/RS-PaperClaw/issues/1893) |
| [20261205] SwarmEQA: Multi-UAV Embodied Question Answering | Wu Maojia, Zhang Bairong, Yu Hangzheng, Wu Qingle, Suo Wei, Zeng Zhenxuan, Liu Zetong, Wang Peng | School of Computer Science, Northwestern Polytechnical University, China | 提出SwarmEQA多无人机具身问答户外基准，基于AirSim仿真评估团队协同与环境理解能力。 | [#1894](https://github.com/thinson/RS-PaperClaw/issues/1894) |
| [20261205] Voxel Entropy for Efficient Individual Tree Stem Detection | Karlauskas Kasparas, Treigys Povilas | Institute of Data Science and Digital Technologies, Vilnius University, LT-0841 Vilnius, Lithuania | 引入体素熵度量用于3D点云森林扫描中的高效单木树干检测，提升检测效率。 | [#1895](https://github.com/thinson/RS-PaperClaw/issues/1895) |
| [20261205] Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV | Nong Wenli, Zhou Mingkang, Zhou Wenzhuo, Zhang Yixin, Wang Lei, Wang Tianyu, Yao Yue | Xi'an Jiaotong University；Shandong University；Griffith University | 构建Dynamic Airspace基准，面向无人机4D语义占据生成与6-DoF控制的世界模型评测。 | [#1896](https://github.com/thinson/RS-PaperClaw/issues/1896) |

## 🔎 观察

- 无人机研究正从单机感知转向多机协同与动态环境建模，基准数据集成为推动具身智能评测的关键基础设施。
- 空间监视与林业点云均强调在资源受限条件下提升感知效率，轻量化与熵度量方法值得持续关注。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261205", "source": "api", "checked_at": "2026-12-08T04:31:51+00:00", "source_complete": true, "candidate_count": 6, "paper_count": 4} -->

---

# [20261204](./202612/20261204.md)
## 📌 今日概况

今日共检索候选论文 15 篇；关键词+LLM 智能匹配遥感交叉论文 11 篇；最终纳入日报 11 篇。

今日论文聚焦遥感多模态感知与基础模型应用。多光谱跟踪、光学-SAR融合检测与跨模态特征分解提升复杂场景鲁棒性；视觉语言模型向零样本地物分类、证据充分性判别与通用对地观测扩展；不确定性量化与免训练制图方法降低标注依赖；LLM智能体开始用于多卫星调度与高光谱修复规划，基准与评估体系同步推进。

## ✨ 今日亮点

- 多光谱与跨模态融合成为提升航空/光学-SAR感知鲁棒性的主线。
- 视觉语言模型向零样本分类、证据充分性判别与通用对地观测延伸。
- 免训练制图与不确定性量化方法着力降低遥感任务对标注的依赖。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261204] Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains | Leandro Di Bella, Mimassi Joseph, Denis Leon, Munteanu Adrian | IMEC, Kapeldreef 75, B- Leuven, Belgium. 2 Joseph Mimassi is with the Robotics and Autonomous Systems Lab, Royal Military Academy of Belgium (RMA), Brussels, Belgium | 提出光谱感知多目标跟踪方法，面向恶劣航空感知场景提升数据关联鲁棒性。 | [#1881](https://github.com/thinson/RS-PaperClaw/issues/1881) |
| [20261204] Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer | Patrick N. Hadinata, Crennen Zachary, Rodman R. Linn, Atchley Adam, Taciroglu Ertugrul | University of California, Los Angeles；Los Alamos National Laboratory；University of California, San Diego | 评估AlphaEarth基础模型用于树种分类，分析站点效应与标签迁移影响。 | [#1882](https://github.com/thinson/RS-PaperClaw/issues/1882) |
| [20261204] Sensing Downstream Uncertainty via Spectral-Adaptive Conformal Prediction | Luis Marchante Arjona, Bhattacharjee Protim, Jung Peter | the German Aerospace Center (DLR), Institute of Space Research, Berlin, Germany ( | 提出光谱自适应保形预测方法，量化遥感下游任务在分布偏移下的不确定性。 | [#1883](https://github.com/thinson/RS-PaperClaw/issues/1883) |
| [20261204] Dual Encoder Vision Language Model for Transductive Zero-shot Land Usage Classification | Panda Aditya, Usha K H, Hazra Vivekananda, S Laxmi, Rakshith K N | the CSIR National Institute of Data Science and AI, India | 构建双编码器视觉语言模型，实现直推式零样本土地利用分类。 | [#1884](https://github.com/thinson/RS-PaperClaw/issues/1884) |
| [20261204] Rethinking Drone-View Geo-Localization under Long-Term Temporal Drift | Liu Tao, Pang Youwei, Zuo Jiaming, Ren Kan, Zhao Xiaoqi | School of Electronic and Optical Engineering；Nanjing University of Science and Technology；College of Computing and Data Science；Nanyang Technological University | 重新审视长期时间漂移下的无人机视角地理定位，并构建多时相基准。 | [#1885](https://github.com/thinson/RS-PaperClaw/issues/1885) |
| [20261204] AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling | Yan Yu, Sun Ran, Zhang Chengxi, Wang Jihe | School of Aeronautics and Astronautics, Sun Yat-sen University；School of Aeronautics and Astronautics, Shenzhen Campus of Sun Yat-sen University；School of Optical-Electrical and Computer Engineering, University of Shanghai for Science and Technology；School of Internet of Things Engineering, Jiangnan University | 提出AgentEOS-Bench，用于评测LLM智能体在多卫星对地观测调度中的表现。 | [#1886](https://github.com/thinson/RS-PaperClaw/issues/1886) |
| [20261204] SHARP: A Self-Improving Hyperspectral Agent for Restoration and Planning | Wu Zhehui, Chen Yong, Huang He, Sheng Yu, He Wei, Yokoya Naoto | University of Tokyo；Jiangxi Normal University；Wuhan University | 提出自改进高光谱智能体SHARP，联合修复与规划并适配工具链应对复合退化。 | [#1887](https://github.com/thinson/RS-PaperClaw/issues/1887) |
| [20261204] Where Sight Ends, Silence Begins: CLEG, an Evidence-Sufficiency Discriminator for Vision-Language Models | Hu Yuxuan, Liang Haojian, Wang Hao, Liu Xinyi, Zhou Zijun, Wang Shaohua | Aerospace Information Research Institute, Chinese Academy of Sciences (aircas.ac.cn) - CN；Wuhan University (whu.edu.cn) - CN；China University of Geoscience Beijing (cugb.edu.cn) - CN；Tsinghua University (thu.edu.cn) - CN | 提出CLEG证据充分性判别器，识别视觉语言模型在遮挡与空间推理下的证据不足。 | [#1888](https://github.com/thinson/RS-PaperClaw/issues/1888) |
| [20261204] F$^{2}$DFNet: Frequency Feature Decomposition and Fusion Network With Differential Feature Enhancement for Optical-SAR Oriented Object Detection | Zhang Guohui, Wu Wencong, Sun Hengyi, Yan Qingsen, Zhang Xiuwei | School of Computer Science, Northwestern Polytechnical University, and Xi'an ASN Technology Group Co., Ltd., Xi'an, China ( | 提出频率特征分解与差分增强网络，用于光学-SAR跨模态旋转目标检测。 | [#1889](https://github.com/thinson/RS-PaperClaw/issues/1889) |
| [20261204] COIN: Training-Free Remote-Sensing Mapping From a Few Labeled Regions via TabPFN In-Context Learning | Lu Sha, Liu Jixue, Liu Lin, Li Jiuyong, Smith Kaylen, Peters Stefan | Adelaide University, Adelaide, SA, Australia | 利用TabPFN上下文学习，从少量标注区域实现免训练遥感制图。 | [#1890](https://github.com/thinson/RS-PaperClaw/issues/1890) |
| [20261204] Generalist VLMs Are (Almost) Natural Earth Observers | Avogaro Niccolo, Selk Adrian, Mi Li, Blumenstiel Benedikt, Schindler Konrad, Rigotti Mattia | IBM Research | 评估通用视觉语言模型作为自然对地观测器的能力，涉及地理空间编码与RGB重投影。 | [#1891](https://github.com/thinson/RS-PaperClaw/issues/1891) |

## 🔎 观察

- 多篇工作围绕跨模态与多时相信息融合展开，显示遥感感知正从单源静态向多源动态鲁棒性演进。
- 基础模型与智能体方法密集出现，但评估基准和标签迁移问题仍是落地关键制约。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261204", "source": "api", "checked_at": "2026-12-07T04:31:16+00:00", "source_complete": true, "candidate_count": 15, "paper_count": 11} -->

---
