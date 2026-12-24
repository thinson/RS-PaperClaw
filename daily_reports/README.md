# Daily Reports

最近三天日报（最新在前）：

# [20261223](./202612/20261223.md)
## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 5 篇。

今日研究聚焦遥感智能解译的鲁棒性与泛化能力：GEOID-Land构建泛欧季节鲁棒土地覆盖基准，DCSTD以退化条件蒸馏提升去雾性能，UAV-MapVQA评估基础模型跨无人机影像与矢量地图的定位问答，SPAR-GS利用语义先验优化卫星高斯泼溅重建，STS-CD通过时空语义因果去混淆增强无人机跟踪。整体呈现从单一任务精度向跨域、跨模态与因果建模演进的趋势。

## ✨ 今日亮点

- GEOID-Land提供泛欧季节鲁棒土地覆盖数据集与基准，推动跨季节泛化评估。
- DCSTD提出退化条件尺度过渡蒸馏，面向遥感图像去雾的教师学生框架。
- UAV-MapVQA构建无人机影像与矢量地图的实例到实体定位问答评测。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261223] GEOID-Land: a Pan-European Dataset and Benchmark for Season-Robust Land Cover Mapping | Barco Luca, Galatola Marco, Bragagnolo Andrea, Chiriaco Gaetano, Arnaudo Edoardo, Garza Paolo | Machine Intelligence and Data Science group (MINDS) of Department of Control and Computer Engineering (DAUIN), Politecnico di Torino, Corso Duca degli Abruzzi 24 | 发布泛欧GEOID-Land数据集与基准，面向季节鲁棒土地覆盖制图，基于Sentinel-2与语义分割。 | [#2009](https://github.com/thinson/RS-PaperClaw/issues/2009) |
| [20261223] DCSTD: Degradation-Conditioned Scale-Transition Distillation for Remote Sensing Image Dehazing | Wang Zitong, Li Jiahui, Li Xiulai, Wang Chengchao | Hainan University, Haikou 570228, China；Hainan Vocational University of Science and Technology, Haikou 571126, China | 提出DCSTD退化条件尺度过渡蒸馏方法，以教师学生框架提升遥感图像去雾性能。 | [#2010](https://github.com/thinson/RS-PaperClaw/issues/2010) |
| [20261223] UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps | Deng Zhiyun, Xing Shuo, Case Austin, Su Sichang, Liu Zeping, Cao Qian, Pang Yutian, Clarke John-Paul, Tu Zhengzhong, Mai Gengchen, Sentis Luis | University of Texas at Austin；Texas A\&M University；University of Georgia | 构建UAV-MapVQA基准，评估基础模型在无人机影像与矢量地图间的实例到实体定位问答。 | [#2011](https://github.com/thinson/RS-PaperClaw/issues/2011) |
| [20261223] SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting | Chakraborty Devjyoti, Rakandhiya D. Rachmanto, Sukma Zaki, In Kee Kim, Suchendra M. Bhandarkar, Ramaswamy Lakshmish, Deepak R. Mishra, Nancy K. O’Hare | School of Computing；Department of Geography 2；University of Georgia | 提出SPAR-GS语义先验引导表示分配，用于稀疏多时相卫星影像的高斯泼溅重建与DSM。 | [#2012](https://github.com/thinson/RS-PaperClaw/issues/2012) |
| [20261223] STS-CD: Spatio-Temporal Semantic Causal Deconfounding for UAV Tracking | Yao Rui, Fan Qiuli, Zhu Hancheng, Sun Kunyang, Li Xixi, Zhao Jiaqi, Zhou Yong | School of Computer Science and Technology / School of Artificial Intelligence, China University of Mining and Technology；Mine Digitization Engineering Research Center of the Ministry of Education, Xuzhou 221116, China；Jiangsu Provincial Industrial Technology Engineering Center for Intelligent Sensing and Emergency IoT in | 提出STS-CD时空语义因果去混淆方法，用于无人机跟踪中的身份保持与语义校准。 | [#2013](https://github.com/thinson/RS-PaperClaw/issues/2013) |

## 🔎 观察

- 今日工作多强调鲁棒性与泛化：季节变化、退化条件、跨模态地图与稀疏多时相成为共同挑战。
- 因果去混淆与语义先验被引入跟踪和重建，显示遥感AI正从数据驱动转向结构化先验约束。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261223", "source": "api", "checked_at": "2026-12-24T04:47:22+00:00", "source_complete": true, "candidate_count": 8, "paper_count": 5} -->

---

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
