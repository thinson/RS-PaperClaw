# Daily Reports

最近三天日报（最新在前）：

# [20261209](./202612/20261209.md)
## 📌 今日概况

今日共检索候选论文 17 篇；关键词+LLM 智能匹配遥感交叉论文 7 篇；最终纳入日报 6 篇。

今日研究趋势呈现多模态融合与几何感知的深度融合。遥感基础模型嵌入被用于根区土壤湿度反演，突破传统观测限制；无星历姿态的卫星影像地理配准与多视点图预测推动三维重建自动化；扩散模型在阴影去除与全色锐化中引入几何引导与自适应卷积，提升细节保真度；无人机路面裂缝分割则强调拓扑感知与集成学习。整体上，方法创新聚焦于减少对辅助数据的依赖、增强物理可解释性，并拓展至低空与地面应用场景。

## ✨ 今日亮点

- 卫星基础模型嵌入实现全球根区土壤湿度时空动态反演，减少对地面观测依赖。
- 无星历姿态地理配准与多视点图预测方法提升卫星影像三维重建自动化水平。
- 扩散模型结合几何引导与自适应卷积，改进阴影去除与全色锐化细节恢复。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261209] TerraMoisture: satellite foundation-model embeddings reveal global root-zone soil moisture dynamics across space and time | Khanal Prajwal, Zeng Yijian, Beckers Joost, Cai Jiangtao, Su Zhongbo | Faculty of Geo-Information Science and Earth Observation (ITC), University of Twente | 利用卫星基础模型嵌入反演全球根区土壤湿度，揭示时空动态并降低对地面站依赖。 | [#1921](https://github.com/thinson/RS-PaperClaw/issues/1921) |
| [20261209] GeoRefiner: Ephemeris- and Attitude-Free Georeferencing of Satellite Imagery via Deep Feature Matching and Rational Function Models | Marini Luca, Timmermans Joris, Meoni Gabriele, Guo Jian | Faculty of Aerospace Engineering, Delft University of Technology；lab, ESRIN, European Space Agency (ESA)；Faculty of Civil Engineering and Geosciences, Delft University of Technology；Implementation Office, Technology Department, ESRIN, European Space Agency (ESA) | 提出无需星历与姿态的卫星影像地理配准框架，结合深度特征匹配与有理函数模型。 | [#1922](https://github.com/thinson/RS-PaperClaw/issues/1922) |
| [20261209] MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery | Wang Jingfeng, Liu Ganchao, Yang Yichen, Bi Cheng, Zhao Yang | Northwestern Polytechnical University, China | 从正射卫星影像预测多视点图，实现建筑物高度估计与三维重建。 | [#1923](https://github.com/thinson/RS-PaperClaw/issues/1923) |
| [20261209] GeoSurprise: Geometry-Aware Spatial Surprise Diffusion for Low-Altitude Remote Sensing Shadow Removal | Meng Yuqian, Yuan Ding, Deng Yangyan, Yang Yifan, Wan Jiaxu | Beihang University, China；Tianmushan Laboratory, China | 面向低空遥感阴影去除，提出几何感知空间惊喜扩散模型以增强结构一致性。 | [#1924](https://github.com/thinson/RS-PaperClaw/issues/1924) |
| [20261209] Topology-Aware Ensemble Learning with Native-Resolution Refinement for UAV Pavement Crack Segmentation | Dejene Mengistu Sime | Faculty of Infor-X, Xidian University, Xi’an, China；Guangzhou Institute of Technology, Xidian University, Guangzhou, China | 针对无人机路面裂缝分割，设计拓扑感知集成学习与原生分辨率细化策略。 | [#1925](https://github.com/thinson/RS-PaperClaw/issues/1925) |
| [20261209] DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening | Yue Chenghao, Ran Ran, Zhong Yu, Cao Zihan, Dou Hong-Xia, Deng Liang-Jian | University of Electronic Science and Technology of China, Chengdu, China；School of Sciences, Xihua University, Chengdu, China | 提出扩散驱动引导调制自适应卷积，用于全色锐化并保持结构引导。 | [#1926](https://github.com/thinson/RS-PaperClaw/issues/1926) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| H2RBoxGeo: Weakly Supervised Rotated Box Learning for Cross-View Object Geo-Localization | [2612.15206v1](https://arxiv.org/abs/2612.15206v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 基础模型嵌入正从分类分割向定量反演延伸，土壤湿度等连续变量成为新验证场景。
- 几何先验与扩散模型结合成为低层视觉任务主流，但计算效率与泛化性仍需系统评估。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261209", "source": "api", "checked_at": "2026-12-10T04:32:39+00:00", "source_complete": true, "candidate_count": 17, "paper_count": 6, "partial": true, "skipped_arxiv_ids": ["2612.15206v1"]} -->

---

# [20261208](./202612/20261208.md)
## 📌 今日概况

今日共检索候选论文 12 篇；关键词+LLM 智能匹配遥感交叉论文 8 篇；最终纳入日报 8 篇。

今日研究呈现多模态融合与生成式方法向遥感全流程渗透的趋势。数据集构建关注单木检测与树种识别，风险估计引入位置条件概率建模。SAR到光学翻译利用专家混合路由处理异质频率映射，图像编辑范式被用于统一生成与密集预测。地理空间基础模型成为热点，涉及表示融合与地形超分。开放词汇变化定位与超高分推理中的注视机制拓展了遥感解译的灵活性。

## ✨ 今日亮点

- Agroforestree数据集推动单木检测与树种识别多模态研究。
- 专家混合路由与图像编辑范式分别改进SAR翻译和密集预测。
- 地理空间基础模型嵌入用于表示融合与高分辨率地形制图。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261208] Agroforestree: A Multimodal Dataset for Individual Tree Detection and Species Identification | Sachdeva Siddharth, Tadeparti Sidharth, Ingelsson Hugo, Lopez Isabel, Nalawade Aaditya, Salecha Aadesh, Biradar Chandrashekhar, David B Lobell | 原文作者栏未列出单位 | 构建多模态数据集Agroforestree，支持单木检测与树种识别任务。 | [#1912](https://github.com/thinson/RS-PaperClaw/issues/1912) |
| [20261208] Location-Conditioned Crash Risk Estimation from Satellite Imagery | Elallaf Ahmad, Sizemore Noah, Zhang Yu, Jacobs Nathan, Liang Gongbo | Texas A\&M University-San Antonio；Boise State University；Washington University in St Louis | 提出位置条件概率模型，从卫星影像估计交通事故风险分布。 | [#1913](https://github.com/thinson/RS-PaperClaw/issues/1913) |
| [20261208] Learning Heterogeneous Spatial Frequency Mappings for SAR-to-Optical Image Translation via Mixture-of-Experts Routing | Gao He, Huang Baoxiang, Radenkovic Milena, Chen Ge | School of Computer Science and Technology, Qingdao University, China; b；Laboratory for；Center, China; c；Department of Marine Technology, Ocean University of China, Qingdao；Laboratory for Regional Oceanography and Numerical Modeling, Department of；Ocean Big Data and Prediction, Laoshan Laboratory, China; e；School of Computer Science；and Information Technology, The University of Nottingham, United Kingdom | 利用专家混合路由学习异质空间频率映射，改进SAR到光学图像翻译。 | [#1914](https://github.com/thinson/RS-PaperClaw/issues/1914) |
| [20261208] Alters: Unifying Remote Sensing Generation and Dense Prediction via Image Editing | Zhou Ziyu, Hua Zijian, Hu Keyan, Wang Junzhe, Liu Yinhe, Zhong Yanfei | State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan University；College of Artificial Intelligence and Automation, Hohai University；School of Geosciences and Info-Physics, Central South University | 将图像编辑范式统一遥感生成与密集预测，覆盖分割和变化检测。 | [#1915](https://github.com/thinson/RS-PaperClaw/issues/1915) |
| [20261208] PinMix: Image-Guided Coordinate-based Fusion of Geospatial Foundation Representations | Jia Yuru, Marsocci Valerio, Vergauwen Maarten, Nascetti Andrea | KTH Royal Institute of Technology；European Space Agency, -lab | 提出PinMix，以图像引导坐标网络融合地理空间基础模型表示。 | [#1916](https://github.com/thinson/RS-PaperClaw/issues/1916) |
| [20261208] Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation | Christopoulos Dionysis, Psomas Bill, Spanos Sotirios, Marsocci Valerio, Ntouskos Valsamis, Tolias Giorgos, Karantzalos Konstantinos | National Technical University of Athens；VRG, FEE, Czech Technical University in Prague；Mercatorum University | 面向地球观测的开放词汇变化定位，利用视觉语言模型发现变化。 | [#1917](https://github.com/thinson/RS-PaperClaw/issues/1917) |
| [20261208] High-resolution terrain mapping from global elevation products using geospatial foundation model embeddings | Hwang Jimin, Song Hunsoo | School of Civil Engineering, Chungbuk National University | 基于地理空间基础模型嵌入与残差学习，从全球高程产品生成高分辨率地形。 | [#1918](https://github.com/thinson/RS-PaperClaw/issues/1918) |
| [20261208] FOVIS: FOveated VISion for Ultra-High-Resolution Remote Sensing Reasoning | Zhou Yunqi, Jiang Chengjie, Zheng Haowen, Wang Xitian, Xu Shouzheng, Long Zexing, Shi Letian, Fan Xiaofeng, Yan Jiafeng, Zhao Sihang, Yuan Chun, Li Jing | Central University of Finance and Economics；Tsinghua University；Peking University；China Agricultural University；East China Normal University | FOVIS采用注视视觉与选择性计算，支持超高分辨率遥感推理。 | [#1919](https://github.com/thinson/RS-PaperClaw/issues/1919) |

## 🔎 观察

- 地理空间基础模型正从特征提取转向表示融合与下游密集预测的即插即用组件。
- 生成式范式与开放词汇方法结合，降低遥感任务对标注和固定类别的依赖。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261208", "source": "oai", "checked_at": "2026-12-09T18:18:54+00:00", "source_complete": true, "candidate_count": 12, "paper_count": 8} -->

---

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
