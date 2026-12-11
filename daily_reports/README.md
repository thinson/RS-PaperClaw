# Daily Reports

最近三天日报（最新在前）：

# [20261210](./202612/20261210.md)
## 📌 今日概况

今日共检索候选论文 13 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦遥感多模态理解与三维重建。一方面，针对超高分辨率VQA的视觉token分配问题，提出无需训练的注意力引导重分配方法；另一方面，变化描述任务向多任务语义标签与幻觉抑制方向拓展，强调可信度。同时，SAR三维重建引入分辨率解耦的2D高斯泼溅，提升显式表面重建能力。整体趋势显示，遥感AI正从单一任务精度优化转向效率、可信与几何一致性的协同提升。

## ✨ 今日亮点

- GeoFocus以注意力引导重分配视觉token，实现免训练超高分辨率遥感VQA。
- 变化理解从描述生成扩展到语义标签多任务，并关注幻觉抑制与可信性。
- SAR-2DGS解耦分辨率，用2D高斯泼溅实现多视角SAR显式三维表面重建。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261210] GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA | Chen Yuzeng, Dai Pengyu, Wang Junjue, Chen Hongruixuan, Song Jian, Xia Junshi, Yokoya Naoto | Graduate School of Frontier Sciences, The University of Tokyo, Kashiwa, 277-8561, Chiba, Japan | GeoFocus根据MLLM注意力重分配视觉token，免训练提升超高分辨率遥感VQA效率。 | [#1928](https://github.com/thinson/RS-PaperClaw/issues/1928) |
| [20261210] From Change Captions to Semantic Tags: Multi-Task Change Understanding in Remote Sensing | Kaymak Asim, Ozelbas Enes, Ali Can Karaca | Department of Computer Engineering, Yildiz Technical University, Istanbul, Türkiye | 构建多任务变化理解框架，将变化描述与语义标签结合，并配套新数据集。 | [#1929](https://github.com/thinson/RS-PaperClaw/issues/1929) |
| [20261210] SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images | Xu Hanhong, Lin Yuqing, Qiu Xiaolan, Li Rongyan, Chen Hong | College of Electronic and Information Engineering, Tongji University；National Key Laboratory of Microwave Imaging Technology, Aerospace Information Research Institute, Chinese Academy of Sciences | 提出分辨率解耦的2D高斯泼溅方法，从多视角SAR图像重建显式三维表面。 | [#1930](https://github.com/thinson/RS-PaperClaw/issues/1930) |
| [20261210] Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images | Xie Zhongxiang, Miao Shuangxi, Guan Pinzhou, Zeng Yelu, Su Wei, Huang Jianxi, Ghamisi Pedram, Jón Atli Benediktsson, Yao Jing | College of Land Science and Technology, China Agricultural University, Beijing, China (zx | 语义引导框架抑制遥感变化描述中的幻觉，提升变化描述的可信度。 | [#1931](https://github.com/thinson/RS-PaperClaw/issues/1931) |

## 🔎 观察

- 视觉token重分配与幻觉抑制表明，遥感多模态研究正从精度导向转向效率与可信并重。
- SAR三维重建引入高斯泼溅并解耦分辨率，反映显式几何重建与成像特性适配的趋势。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261210", "source": "api", "checked_at": "2026-12-11T04:34:35+00:00", "source_complete": true, "candidate_count": 13, "paper_count": 4} -->

---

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
