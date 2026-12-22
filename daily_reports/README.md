# Daily Reports

最近三天日报（最新在前）：

# [20261221](./202612/20261221.md)
## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 3 篇；最终纳入日报 3 篇。

今日研究聚焦遥感多模态检索、跨模态分类与合成数据迁移。FGSC-RSCIR提出细粒度语义组合方法，提升遥感组合图像检索的细节匹配能力；CPTFNet利用类别原型引导注意力与任务反馈校正，增强高光谱与LiDAR融合分类；第三篇探索合成到真实机器学习，从无人机LiDAR反演森林叶面积指数。整体趋势显示，语义精细建模、跨模态交互与数据驱动迁移成为提升遥感解译性能的关键路径。

## ✨ 今日亮点

- FGSC-RSCIR以细粒度语义组合与视觉细节聚合改进遥感组合图像检索。
- CPTFNet引入类别原型注意力与任务反馈校正，服务HSI-LiDAR分类。
- 合成到真实迁移学习被用于UAV LiDAR森林叶面积指数反演。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261221] FGSC-RSCIR: Fine-Grained Semantic Composition for Remote Sensing Composed Image Retrieval | Wang Shuhuai, Cao Zhi, Pei Songwei, Liu Bingfeng, Huang Yuanzhou, Chai Duo, Li Qian, Wang Shangguang | School of Computer Science (National Pilot Software Engineering School)；Beijing University of Posts and Telecommunications, Beijing, China | 提出FGSC-RSCIR，通过细粒度语义组合与文本引导聚合视觉细节，提升遥感组合图像检索精度。 | [#1997](https://github.com/thinson/RS-PaperClaw/issues/1997) |
| [20261221] CPTFNet: Category-Prototype Guided Attention and Task-Feedback Correction Network for HSI-LiDAR Classification | Song Qiya, Liu Huiyun, Li Shutao, Dian Renwei, Ji Yuanfa, Liu Xiangbin | center loss pulls samples toward their corresponding class；centers [27], and the conditional boundary loss in [28] uses | 提出CPTFNet，以类别原型引导注意力并引入任务反馈校正，实现高光谱与LiDAR跨模态分类。 | [#1998](https://github.com/thinson/RS-PaperClaw/issues/1998) |
| [20261221] Synthetic-to-real machine learning enables retrieval of forest leaf area index from UAV LiDAR | Jaksztat Tom, Sperlich Maximilian, Gassilloud Matthias, Weiser Hannah, Höfle Bernhard, Lotz Simon, Soltani Salim, Göritz Anna, Frey Julian, Seifert Thomas, Kattenborn Teja | Chair of Sensor-based Geoinformatics, University of Freiburg, Tennenbacher Str. 4；XR Future Forests Lab, University of Freiburg, Tennenbacher Str. 4；Chair of Forest Growth and Dendroecology, University of Freiburg, Tennenbacher Str. 4；DGeo Research Group, Institute of Geography, Heidelberg University, Im Neuenheimer Feld 368；Interdisciplinary Center for Scientific Computing (IWR), Heidelberg University, Im Neuenheimer Feld 205；Future Forests, University of Freiburg, Stadtstr. 5；Department of Forest and Wood Science, Stellenbosch University, Private Bag X1, Matieland 7602, South Africa | 利用合成到真实机器学习，从无人机LiDAR数据中反演森林叶面积指数，缓解真实标注不足。 | [#1999](https://github.com/thinson/RS-PaperClaw/issues/1999) |

## 🔎 观察

- 三篇工作均强调细粒度或原型级语义约束，显示遥感AI正从粗粒度特征匹配转向可解释的语义对齐。
- 合成数据迁移与跨模态融合并行推进，反映标注稀缺与多源观测互补是当前遥感解译的主要瓶颈。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261221", "source": "oai", "checked_at": "2026-12-22T11:59:46+00:00", "source_complete": true, "candidate_count": 8, "paper_count": 3} -->

---

# [20261220](./202612/20261220.md)
## 📌 今日概况

今日共检索候选论文 3 篇；关键词+LLM 智能匹配遥感交叉论文 1 篇；最终纳入日报 1 篇。

今日候选仅一篇，聚焦低轨卫星网络中的地球观测数据传输。研究提出FreeRide机制，利用残余低轨服务实现“托管—排空”式数据运输，并结合地理转发优化传输路径。整体看，该方向关注在受限星间资源下提升遥感数据回传效率，属于网络传输层与遥感数据分发的交叉探索，尚缺多篇对照验证。

## ✨ 今日亮点

- 提出FreeRide机制，利用残余低轨服务承载地球观测数据运输。
- 采用托管—排空与地理转发结合，优化受限星间资源下的数据回传。
- 候选仅一篇，属网络传输与遥感数据分发交叉方向。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261220] FreeRide: Custody-and-Drain Earth Observation Data Transport over Residual Low Earth Orbit Services | Wu Bo, Zhou Pengfei | University of Pittsburgh | 提出FreeRide，利用残余低轨服务以托管—排空和地理转发运输地球观测数据。 | [#1995](https://github.com/thinson/RS-PaperClaw/issues/1995) |

## 🔎 观察

- 单篇候选难以判断趋势，但残余服务复用思路值得关注其资源调度与可靠性。
- 该工作偏网络传输层，后续需与遥感数据时效性和完整性指标对照评估。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261220", "source": "api", "checked_at": "2026-12-22T04:38:05+00:00", "source_complete": true, "candidate_count": 3, "paper_count": 1} -->

---

# [20261219](./202612/20261219.md)
## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦遥感基础模型与高效适配。量子机器学习综述系统梳理其在遥感中的组件定位与证据边界；地理空间基础模型提出轻量图像引导分割头，强调像素信息对令牌解码的补充；变化检测工作以目标特定时序表示与仅训练期边界监督提升精度；无人机指代视频分割则发布基准并提出表示中心适配方法。整体趋势是面向实际部署的轻量化、任务特定化与证据导向评估。

## ✨ 今日亮点

- 量子机器学习遥感综述强调组件定位与证据边界，而非宣称优势。
- 地理空间基础模型分割头以图像引导弥补令牌解码的空间信息不足。
- 无人机指代视频分割发布新基准，并采用参数高效适配策略。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261219] A Critical Review of Quantum Machine Learning for Remote Sensing: Where Quantum Components Fit and What the Evidence Shows | Md Aminur Hossain, Rajeev Ranjan Dwivedi, Vinod K. Kurmi, Sanjay K. Singh, Banerjee Biplab | Biplab Banerjeec；aSpace Applications Centre, Indian Space Research Organisation, Ahmedabad, India；bDepartment of Data Science and Engineering, Indian Institute of Science Education and Research Bhopal, Bhopal, India | 系统评述量子机器学习在遥感中的组件位置与证据强度，强调混合模型与可验证优势。 | [#1990](https://github.com/thinson/RS-PaperClaw/issues/1990) |
| [20261219] What from Tokens, Where from Pixels: A Lightweight Image-Guided Segmentation Head for Geospatial Foundation Models | Guarino Giuseppe, Cássio F. Dantas, Interdonato Roberto, Gaetano Raffaele, Ciotola Matteo, Ienco Dino | Inria, EVERGREEN, Univ. of Montpellier, Montpellier, France；INRAE, UMR TETIS, Univ. of Montpellier, Montpellier, France | 提出轻量图像引导分割头，用像素信息增强地理空间基础模型的令牌解码分割。 | [#1991](https://github.com/thinson/RS-PaperClaw/issues/1991) |
| [20261219] ORBIT-Mamba: Objective-Specific Temporal Representations and Training-Only Boundary Supervision for Remote Sensing Change Detection | Perera Dineth, Firdous Thaariq, Samarakoon Oshadha, Godaliyadda Roshan, Herath Vijitha, Ekanayake Parakrama | Department of Electrical and Electronic Engineering, University of Peradeniya, Peradeniya, Sri Lanka ( | ORBIT-Mamba以目标特定时序表示和仅训练期边界监督提升遥感变化检测。 | [#1992](https://github.com/thinson/RS-PaperClaw/issues/1992) |
| [20261219] UAV-RVOS: A Benchmark and Representation-Centric Adaptation for Online Aerial Referring Video Object Segmentation | Ye Kai, Meng Guangyue, Lin Jianghang, Ji Jiayi, Dai Pingyang, Cao Liujuan | the Key Laboratory of Multimedia Trusted Perception and Efficient Computing, Ministry of Education of China, Xiamen University, Xiamen, China；the National University of Singapore, Singapore (；School of Informatics, Xiamen University, Xiamen, China ( | 发布UAV-RVOS基准，并提出表示中心的参数高效适配用于在线航拍指代视频分割。 | [#1993](https://github.com/thinson/RS-PaperClaw/issues/1993) |

## 🔎 观察

- 综述类工作开始强调证据边界，反映遥感量子机器学习从概念热度转向可验证评估。
- 基础模型适配趋向轻量解码与参数高效，任务特定监督设计仍是精度提升关键。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261219", "source": "api", "checked_at": "2026-12-22T04:33:10+00:00", "source_complete": true, "candidate_count": 8, "paper_count": 4} -->

---
