# Daily Reports

最近三天日报（最新在前）：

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

# [20261218](./202612/20261218.md)
## 📌 今日概况

今日共检索候选论文 7 篇；关键词+LLM 智能匹配遥感交叉论文 2 篇；最终纳入日报 2 篇。

今日研究聚焦于跨模态感知与遥感时序监测两个方向。一方面，AnyVIA提出通用可见光-红外适配器，面向无人机感知场景，强调编码器无关的跨光谱建模，试图降低多模态融合的部署门槛。另一方面，ODADi利用Sentinel-1与Sentinel-2数据，将森林扰动检测从离线分析推进至在线检测与归因，兼顾时效性与可解释性。整体来看，研究趋势体现为：轻量化适配器设计以兼容多种视觉基础模型，以及多源卫星时序数据驱动的动态监测与事件归因。

## ✨ 今日亮点

- AnyVIA提出编码器无关的可见光-红外适配器，面向无人机跨光谱感知。
- ODADi基于Sentinel-1/2实现在线森林扰动检测与归因，提升监测时效。
- 两项工作分别代表多模态适配与多源时序监测的实用化方向。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261218] AnyVIA: A Universal Visible-Infrared Adapter for UAV Perception | Yao He, Lu Yujie, Liu Yisong, Deng Lingzhu, Yao Shixi, Cheng Junlong, Zhu Min | College of Computer Science, Sichuan University；College of Electronic and Information Engineering；Nanjing University of Aeronautics and Astronautics | 提出通用可见光-红外适配器AnyVIA，编码器无关，面向无人机跨光谱感知。 | [#1987](https://github.com/thinson/RS-PaperClaw/issues/1987) |
| [20261218] ODADi: Online Detection and Attribution of Forest Disturbances | Perron Yohann, Robert Damien, Viehweger Jonas, Hirschmugl Manuela, Landrieu Loic, Jan Dirk Wegner | University of Zurich 2；Karl-Franzens-Universität Graz 4；Joanneum Research | ODADi利用Sentinel-1/2实现在线森林扰动检测与归因，兼顾时效与可解释性。 | [#1988](https://github.com/thinson/RS-PaperClaw/issues/1988) |

## 🔎 观察

- 适配器路线正从特定骨干转向编码器无关设计，利于复用视觉基础模型并降低多模态部署成本。
- 森林扰动监测由离线制图转向在线检测与归因，反映遥感时序应用对时效性和事件解释的需求上升。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261218", "source": "api", "checked_at": "2026-12-21T04:39:31+00:00", "source_complete": true, "candidate_count": 7, "paper_count": 2} -->

---
