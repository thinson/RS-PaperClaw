# Daily Reports

最近三天日报（最新在前）：

# [20261207](./202612/20261207.md)
## 📌 今日概况

今日共检索候选论文 17 篇；关键词+LLM 智能匹配遥感交叉论文 10 篇；最终纳入日报 9 篇。

今日论文聚焦生成模型与多模态基础模型在遥感中的深度融合。生成方向涵盖布局引导图像生成、稀疏卫星观测驱动的城市级三维重建；多模态方向强调光学-SAR-文本跨模态对齐与证据到行动的灾害推理。同时，基准数据集与评估框架受到关注，包括全球SAR变化检测基准和基础模型训练评估。跨视角地理定位与时序分割则体现对结构一致性和时序建模的持续优化。

## ✨ 今日亮点

- 生成模型向遥感可控生成与训练免费三维重建延伸
- 多模态大模型强化跨模态对齐与证据可审计推理
- 基准与评估框架建设成为基础模型落地关键支撑

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261207] ReInsGen: Visual Prior-Guided Layout-to-Image Generation for Remote Sensing | Zuo Yi, Li Lingling, Zhang Xiaowen, Wang Mengjia, Liu Fang | School of Artificial Intelligence, Xidian University, Xi’an, 710071, China；Key Laboratory of Intelligent Perception and Image Understanding of Ministry of Education | 提出视觉先验引导的布局到遥感图像生成方法，利用参考实例增强可控性。 | [#1902](https://github.com/thinson/RS-PaperClaw/issues/1902) |
| [20261207] DisasterSAGE: Evidence-to-Action Learning for Disaster Response from Remote Sensing | Yan Yuhang, Tan Xuning, Yao Junsheng, Yang Bokang, Li Qingyu | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen)；endpoint-centered supervision limits the auditability of answergeneration.Acorrectanswermaystillbeproducedfrom | 构建证据到行动的灾害响应学习框架，提升遥感视觉语言模型推理可审计性。 | [#1903](https://github.com/thinson/RS-PaperClaw/issues/1903) |
| [20261207] SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting | Wang Yixiao, Huang Xuejun, Wan Yi, Zhang Yongjun | School of Remote Sensing and Information Engineering, Wuhan University, Wuhan, China | 融合稀疏卫星观测与三维生成先验，实现免训练城市级高斯泼溅重建。 | [#1904](https://github.com/thinson/RS-PaperClaw/issues/1904) |
| [20261207] Ground3: Large Multimodal Model for Grounded Detection across Optical, SAR, and Text Modalities | Yu Ruiqing, Pan Jiancheng, Liu Yanxing, Wang Jiuniu, Xu Wenjia | State Key Laboratory of Networking and Switching Technology, Beijing University of Posts and Telecommunications；Beijing Key Laboratory of Convergent Communications and Networking Technologies in LEO Satellite Systems；Tsinghua University；City University of Hong Kong | 提出跨光学、SAR与文本模态的大模型接地检测框架，强化跨模态对齐。 | [#1905](https://github.com/thinson/RS-PaperClaw/issues/1905) |
| [20261207] GloSAR-CDC: A Global-Scale Benchmark for Bi-Temporal SAR Change Detection and Change Captioning | Zhang Jinqi, Zhuang Di, Wang Shengren, Zhang Lamei, Zou Bin | Department of Information Engineering, Harbin Institute of Technology, Harbin, China | 发布全球尺度双时相SAR变化检测与变化描述基准，支撑多任务评估。 | [#1906](https://github.com/thinson/RS-PaperClaw/issues/1906) |
| [20261207] StructGeo: Beyond Element Similarity via Scene Structure Consistency for UAV-Satellite Geo-Localization | Chen Xuhao, Wei Zhiwei, Zhang Yuanben, Peng Mugen, Xu Wenjia | State Key Laboratory of Networking and Switching Technology, Beijing University of Posts and Telecommunications；Beijing Key Laboratory of Convergent Communications and Networking Technologies in LEO Satellite Systems；School of Geographic Sciences, Hunan Normal University；Aerospace Information Research Institute, Chinese Academy of Sciences | 利用场景结构一致性超越元素相似度，提升无人机-卫星跨视角地理定位。 | [#1907](https://github.com/thinson/RS-PaperClaw/issues/1907) |
| [20261207] Automated Evaluation Framework for Training Remote Sensing Foundation Models | Sarkar Shivangi, Cabrera Heidys, Wickrema Charith, Mace Eliza, Lape Nicole, Kotamraju Sravya, Hughes Eric, Zarrella Guido | The MITRE Corporation | 构建遥感基础模型训练自动化评估框架，覆盖多下游任务评测。 | [#1908](https://github.com/thinson/RS-PaperClaw/issues/1908) |
| [20261207] Dual-Branch Adaptation of Geospatial Foundation Models for Satellite Image Time Series | Philipps Jan, Büyüktaş Barış, Demir Begüm | the Faculty of Electrical Engineering and Computer Science, Technische Universität Berlin, Germany | 提出双分支适配方法，将地理空间基础模型用于卫星图像时间序列分割。 | [#1909](https://github.com/thinson/RS-PaperClaw/issues/1909) |
| [20261207] Parallel Instance Decoding for Language-Guided Localization in Aerial Images | Patle Shubham, Muhammad Zaigham Zaheer, Fiaz Mustansar, Hanoona Abdul Rasheed, Fahad Shahbaz Khan, Khan Salman | Mohamed bin Zayed University of Artificial Intelligence；IBM Research | 设计并行实例解码策略，实现航空图像中语言引导的目标定位。 | [#1910](https://github.com/thinson/RS-PaperClaw/issues/1910) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| Evaluation of a Cross-Domain SSL-Pretrained Point-Cloud Encoder on Aerial LiDAR | [2612.10974v1](https://arxiv.org/abs/2612.10974v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 生成与多模态基础模型正从单一任务走向可控生成与跨模态推理，遥感领域适配加速。
- 基准与评估框架的集中出现，反映社区对基础模型可复现、可比较评测的迫切需求。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261207", "source": "api", "checked_at": "2026-12-09T04:35:55+00:00", "source_complete": true, "candidate_count": 17, "paper_count": 9, "partial": true, "skipped_arxiv_ids": ["2612.10974v1"]} -->

---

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
