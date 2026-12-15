# Daily Reports

最近三天日报（最新在前）：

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
