# Daily Reports

最近三天日报（最新在前）：

# [20261213](./202612/20261213.md)
## 📌 今日概况

今日共检索候选论文 10 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 4 篇。

今日研究呈现三条主线：一是变化分析从检测向语义理解演进，强调多源时序信息的语义解释；二是生成式基础模型向遥感领域渗透，TerraWorld探索稀疏观测到连续表达的生成范式，GeoBanana以统一生成学习支撑感知任务；三是面向卫星图像传输的系统优化，通过任务感知的瓦片准入与容量自适应控制提升交付效率。整体看，遥感AI正从单一任务模型走向基础模型与系统协同，生成式方法成为连接感知与理解的桥梁。

## ✨ 今日亮点

- 变化分析由检测转向理解，强调多源时序语义解释
- 生成式基础模型进入遥感，覆盖稀疏到连续观测与统一感知
- 卫星图像交付引入任务感知瓦片准入，优化网络内传输

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261213] The Evolution of Multisource Remote Sensing Change Analysis: From Change Detection to Change Understanding | Zheng Yongjie, Liu Hao, Liu Sicong, Bruzzone Lorenzo | Department of Information Engineering and Computer Science, University of Trento, Trento, Italy (；College of Surveying and Geoinformatics, Tongji University, Shanghai, China ( | 综述多源遥感变化分析从变化检测到变化理解的演进路径与语义解释方向。 | [#1940](https://github.com/thinson/RS-PaperClaw/issues/1940) |
| [20261213] TerraWorld: A Conditional Generative Foundation Model for Sparse-to-Continuous Earth Observation | Hou Yingyan, Dong Xianchi, Tan Fangjie, Lin Boqian, Zhu Jinzhao, Lu Wanxuan, Ren Chao, Wang Yixiao, Yu Hongfeng, Wang Peijin, Sun Xian | 原文作者栏未列出单位 | 提出条件生成基础模型TerraWorld，实现稀疏观测到连续地球观测表达。 | [#1941](https://github.com/thinson/RS-PaperClaw/issues/1941) |
| [20261213] In-Network Task-Aware Tile Admission for Satellite Image Delivery | Qin Guangcheng, Ren Zhiyuan, Li Yuehan, Cheng Wenchi | National Key Laboratory of Multi-domain Data Collaborative Processing and Control, Yard No. 13, Dacheng Road, Fengtai District, Beijing, China；School of Telecommunications Engineering, Xidian University, Xi'an 710071, China | 设计网络内任务感知瓦片准入机制，结合二值神经网络与容量自适应控制。 | [#1942](https://github.com/thinson/RS-PaperClaw/issues/1942) |
| [20261213] GeoBanana: Unified Generative Learning for Remote Sensing Perception | Ou Ruizhe, Li Yong, Li Jiapeng, Zhang Fan | Peking University * | 提出GeoBanana统一生成学习框架，以指令-响应对语料支撑遥感感知任务。 | [#1943](https://github.com/thinson/RS-PaperClaw/issues/1943) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| ATRNet-SOS: A new dataset around the world in 1,800 pairs of high-resolution, large-size, near-synchronous, semantic-enriched optical-SAR images | [2612.20400v1](https://arxiv.org/abs/2612.20400v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 生成式基础模型正从通用视觉迁移至遥感，稀疏到连续与统一感知成为两条并行路线。
- 变化分析综述与系统级传输优化并现，显示遥感AI研究同时向语义深度与工程效率延伸。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261213", "source": "api", "checked_at": "2026-12-15T04:44:30+00:00", "source_complete": true, "candidate_count": 10, "paper_count": 4, "partial": true, "skipped_arxiv_ids": ["2612.20400v1"]} -->

---

# [20261212](./202612/20261212.md)
## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 3 篇；最终纳入日报 3 篇。

今日三篇论文聚焦遥感智能感知的不同层次：RingMo-World提出面向动态遥感的世界建模框架，统一感知、理解、预测与生成；第二篇探索免训练零样本高光谱分类，借助视觉语言模型与光谱原型实现跨模态引导；第三篇将自监督学习与Mamba架构结合，用于高光谱图像的光谱-空间分类。整体呈现从通用世界模型到细分任务高效适配的趋势，强调免训练、自监督与多模态融合。

## ✨ 今日亮点

- RingMo-World构建动态遥感世界建模框架，覆盖感知到生成全链路
- 免训练零样本高光谱分类借助CLIP注意力调制与光谱原型引导
- SIGMA以自监督各向同性高斯正则Mamba实现光谱-空间自适应门控融合

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261212] RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation | Hou Yingyan, Jiang Yi, Lu Wanxuan, Xu Liangyu, Zhang Yilong, Ren Chao, Yu Hongfeng, Wang Yixiao, Sun Xian | 原文作者栏未列出单位 | 提出RingMo-World世界建模框架，面向动态遥感实现感知、理解、预测与生成一体化。 | [#1936](https://github.com/thinson/RS-PaperClaw/issues/1936) |
| [20261212] Associate, Match, and Propagate: Full-Spectrum Guidance for Training-free Zero-Shot Hyperspectral Classification | Wang Zhiyu, Liu Wang, Duan Puhong, Sun Bin, Kang Xudong, Li Shutao | School of Artificial Intelligence and Robotics, Hunan University, China | 提出免训练零样本高光谱分类方法，通过关联、匹配与传播实现全光谱引导。 | [#1937](https://github.com/thinson/RS-PaperClaw/issues/1937) |
| [20261212] SIGMA: Self-supervised Isotropic-Gaussian-regularized Mamba Architecture for Spectral-Spatial Hyperspectral Image Classification with Adaptive Gated Fusion | Sen Parthiv, Hussain Sadia, Banerjee Biplab | Biplab Banerjee；Indian Institute of Technology Bombay, Mumbai, India；and Pavia University benchmarks. SIGMA attains the best；points of the best baseline on Salinas and Pavia University, both | 提出SIGMA架构，结合自监督各向同性高斯正则与Mamba实现高光谱分类自适应门控融合。 | [#1938](https://github.com/thinson/RS-PaperClaw/issues/1938) |

## 🔎 观察

- 世界建模概念正从自然图像扩展至遥感，强调动态时空建模与生成能力的统一。
- 高光谱分类呈现两条路径：免训练视觉语言模型适配与自监督Mamba架构创新。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261212", "source": "api", "checked_at": "2026-12-15T04:32:02+00:00", "source_complete": true, "candidate_count": 8, "paper_count": 3} -->

---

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
