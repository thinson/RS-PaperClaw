# Daily Reports

最近三天日报（最新在前）：

# [20261222](./202612/20261222.md)
## 📌 今日概况

今日共检索候选论文 11 篇；关键词+LLM 智能匹配遥感交叉论文 7 篇；最终纳入日报 7 篇。

今日研究聚焦遥感与视觉基础模型融合：跨视角观测聚合与城市建模基准、UAV到地图前馈定位、地理先验偏差因果干预、多MLLM模型合并评测、零调优开放词汇变化检测、任意分辨率语义变化识别及可控卫星数据合成。趋势显示，基准构建与模型合并成为评估多模态地球观测能力的关键，同时因果分析与几何约束被用于提升定位与变化检测的鲁棒性，合成数据则支撑城市语义三维重建。

## ✨ 今日亮点

- 跨视角观测聚合基准与UAV前馈定位推动几何对齐与城市建模。
- 因果干预揭示地理先验偏差，模型合并评测多MLLM地球观测能力。
- 零调优开放词汇变化检测与任意分辨率语义变化识别提升泛化性。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261222] What Lies Beyond Cross-View Correspondence? A Benchmark for Satellite-Ground Observation Aggregation and Urban Modeling | Xia Panwang, Wu Qiong, Huang Pufeng, Zhu Changjun, Liu Yi, Xiong Mingtao, Zheng Zhi, Zhang Yongjun, Wan Yi | Wuhan University；The Hong Kong Polytechnic University | 提出卫星-地面观测聚合基准，评估跨视角对应与城市建模能力。 | [#2001](https://github.com/thinson/RS-PaperClaw/issues/2001) |
| [20261222] R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization | Ye Yibin, Teng Xichao, Chen Shuo, Song Xiaokai, Yu Qifeng, Li Zhang | 原文作者栏未列出单位 | 利用栅格与射线几何实现UAV到地图的前馈视觉定位。 | [#2002](https://github.com/thinson/RS-PaperClaw/issues/2002) |
| [20261222] When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs | Kazoom Roie, Leifman George, Beryozkin Genady | Google Research | 通过因果引导与激活修补缓解遥感视觉语言模型的地理偏差。 | [#2003](https://github.com/thinson/RS-PaperClaw/issues/2003) |
| [20261222] Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing | Li Qingyu, Mou Lichao | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen), Shenzhen, China (；Data Science in Earth Observation, Technische Universität München (TUM), Munich, Germany ( | 基准评测多模态大模型合并用于综合地球观测的效果。 | [#2004](https://github.com/thinson/RS-PaperClaw/issues/2004) |
| [20261222] TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection | Yang Zongyu, Li Haitao, Yan Li, Yang Yi, Kong Haozhu, Gu Haiyan | Chinese Academy of Surveying and Mapping；School of Geodesy and Geomatics, Wuhan University | 自适应多轨验证实现零调优开放词汇遥感变化检测。 | [#2005](https://github.com/thinson/RS-PaperClaw/issues/2005) |
| [20261222] Identifying Semantic Changes Across Arbitrary Resolutions | Luo Yuan, Li Shutao, Sun Bin, Duan Puhong | School of Artificial Intelligence and Robotics；Hunan University, Changsha, China | 面向任意分辨率双时相影像的语义变化识别与融合方法。 | [#2006](https://github.com/thinson/RS-PaperClaw/issues/2006) |
| [20261222] SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction | Jiang Jun, Ma Yixuan, Zhang Weizhou, Liu Jiahui, Chang Chirui, Ye Fengyang, Yang Donglin, Qi Xiaojuan, Wang Xuguang | University of Hong Kong | 基于扩散模型可控合成卫星数据，支撑城市语义三维重建。 | [#2007](https://github.com/thinson/RS-PaperClaw/issues/2007) |

## 🔎 观察

- 基准与评测类工作增多，反映遥感多模态模型从单任务走向系统能力评估。
- 因果分析与几何约束被用于定位和变化检测，强调可解释性与鲁棒性。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261222", "source": "api", "checked_at": "2026-12-23T04:50:38+00:00", "source_complete": true, "candidate_count": 11, "paper_count": 7} -->

---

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
