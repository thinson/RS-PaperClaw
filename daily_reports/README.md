# Daily Reports

最近三天日报（最新在前）：

# [20261211](./202612/20261211.md)
## 📌 今日概况

今日共检索候选论文 5 篇；关键词+LLM 智能匹配遥感交叉论文 2 篇；最终纳入日报 2 篇。

今日研究聚焦遥感基础模型与少样本学习。EO-DINO提出无标签自蒸馏框架，结合传感器适配器统一处理光学与雷达影像，推动地球观测基础模型发展。OmniSAR构建统一数据集与基准，面向少样本SAR图像分类，融合视觉语言模型与视觉Transformer。两项工作均强调跨传感器泛化与数据效率，反映遥感AI向自监督、多模态和低标注依赖方向演进。

## ✨ 今日亮点

- EO-DINO以自蒸馏和传感器适配器实现光学雷达统一表征。
- OmniSAR发布少样本SAR分类统一数据集与基准。
- 两项工作共同关注跨传感器泛化与低标注依赖。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261211] EO-DINO: Self-Distillation with No Labels for Earth Observation | Ladhar Gajesh, Vasisht Shashank, Khanijo Bharati, S Prajwal, Singh Rohit | Esri R&D Center, New Delhi, India | 提出EO-DINO无标签自蒸馏框架，用传感器适配器统一光学与雷达影像表征。 | [#1933](https://github.com/thinson/RS-PaperClaw/issues/1933) |
| [20261211] OmniSAR: A Unified Dataset and Benchmark for Few-Shot SAR Image Classification | Qin Jiyao, Ma Qiwei, Zhu Junjie, Zhang Xichuan, Yang Ke, Duan Puhong, Kang Xudong | the Intelligent Game and Decision Lab (IGDL), Beijing, China (；School of Artificial Intelligence and Robotics, Hunan University, Changsha, China；the Yuelushan Center for Industrial Innovation, Changsha, China ( | 构建OmniSAR统一数据集与基准，面向少样本SAR图像分类评估视觉语言模型。 | [#1934](https://github.com/thinson/RS-PaperClaw/issues/1934) |

## 🔎 观察

- 遥感基础模型正从单传感器向多传感器统一表征演进，适配器成为关键设计。
- 少样本SAR分类基准的建立反映标注稀缺下评测标准化需求上升。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261211", "source": "api", "checked_at": "2026-12-14T04:30:43+00:00", "source_complete": true, "candidate_count": 5, "paper_count": 2} -->

---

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
