# Daily Reports

最近三天日报（最新在前）：

# [20261130](./202611/20261130.md)
## 📌 今日概况

今日共检索候选论文 18 篇；关键词+LLM 智能匹配遥感交叉论文 13 篇；最终纳入日报 13 篇。

今日研究呈现三条主线：合成数据与物理仿真加速遥感模型训练，涵盖多光谱地雷检测、场景级SAR模拟与知识驱动合成世界；视觉语言模型向多光谱、高光谱及零样本多检索扩展，强调跨模态对齐与真实光谱理解；基础模型与自监督学习持续深化，涉及线性时间SAR预训练、语义数据筛选与长时序地球观测动态建模。此外，跨视图定位与弱对齐RGBT检测关注空间归纳偏置与区域证据匹配。

## ✨ 今日亮点

- 合成数据与物理仿真成为遥感密集预测与SAR训练数据的重要补充路径。
- 多光谱/高光谱视觉语言模型向真实光谱理解与零样本多检索任务延伸。
- SAR基础模型探索线性时间编码器与信息稀疏图像预训练策略。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261130] Synthetic-to-Real Imagery Substitution and Augmentation for Multispectral Landmine Detection | Li Evan, Mandakolathur Bhargav, Ruia Aryan, Raghavan Kabir, James E. Gallagher, Edward J. Oughton | Department of Geography and Geoinformation Science, George Mason University, Fairfax, VA | 研究合成到真实影像替换与增强策略，用于多光谱地雷检测，基于无人机平台验证。 | [#1835](https://github.com/thinson/RS-PaperClaw/issues/1835) |
| [20261130] HyperUAV: Local Hypergraph Correspondence for Weakly Aligned RGBT Object Detection in UAV Imagery | Liang Ben, Han Meng, Liu Yuan, Bai Junqi, Wei Hongguang, Sui Xiubao, Chen Qian | Nanjing University of Science and Technology；The 28th Research Institute of China Electronics Technology Group Corporation | 提出局部超图对应方法，处理无人机RGBT检测中弱对齐模态的跨模态特征匹配。 | [#1836](https://github.com/thinson/RS-PaperClaw/issues/1836) |
| [20261130] Pretraining Linear-Time Foundation Models on Information-Thin SAR Images | Wang Ke, Liu Jiale, Chen Lei, Wang Nanzhe, Ai Xiaofeng, Zhao Feng, Pan Xiaoyi | National University of Defense Technology；University of Edinburgh；Heriot-Watt University | 在信息稀疏SAR图像上预训练线性时间基础模型，采用Mamba-3编码器与掩码建模。 | [#1837](https://github.com/thinson/RS-PaperClaw/issues/1837) |
| [20261130] Match Before You Merge: Region Evidence as a Spatial Inductive Bias for Cross-View Localization | Liu Jialang, Tong Tianfang, Zhou Le, Wei Yingmei, Guo Yanming | National Key Laboratory for Big Data and Decision；National University of Defense Technology (NUDT), Hunan, China；Changsha University of Science and Technology (CSUST), Hunan, China；Shanghai Jiao Tong University, Shanghai, China | 提出先匹配后合并策略，以区域证据作为空间归纳偏置用于跨视图卫星-无人机定位。 | [#1838](https://github.com/thinson/RS-PaperClaw/issues/1838) |
| [20261130] HyperGPT: Toward Hyperspectral Image Understanding via Multimodal Large Language Models | Xu Mingzhen, Wu Chunyao, Yang Liqing, Si Dongchen, Wang Di, Guo Haonan, Du Bo | Wuhan University；Zhongguancun Academy | 构建HyperGPT多模态大语言模型，通过光谱-空间建模实现高光谱图像理解与视觉问答。 | [#1839](https://github.com/thinson/RS-PaperClaw/issues/1839) |
| [20261130] TellusLoom: Weaving Knowledge into Synthetic Worlds for Dense Prediction in Remote Sensing | Song Jian, Chen Hongruixuan, Dai Pengyu, Chen Yuzeng, Ou Yafei, Xuan Weihao, Yang Jiaqi, Zhang Yiming, Xia Junshi, Yokoya Naoto | University of Tokyo；University of Wisconsin--Madison；University of Texas at Austin | TellusLoom将领域知识与世界规则融入合成世界生成，服务遥感密集预测任务。 | [#1840](https://github.com/thinson/RS-PaperClaw/issues/1840) |
| [20261130] SynSAR: A Scene-Scale Physics-Based SAR Simulator and Dataset for Remote Sensing | Song Jian, Chen Hongruixuan, Zheng Hao, Dai Pengyu, Ou Yafei, Chen Yuzeng, Yang Songxiao, Wang Junjue, Xia Junshi, Natsuaki Ryo, Yokoya Naoto | RIKEN 2 The University of Tokyo 3 Institute of Science Tokyo；SynSAR at a glance. A procedural 3 D world (left) is rendered into a physics-based SAR image over the outlined region (center; VV | 发布SynSAR场景级物理SAR模拟器与数据集，支持深度学习训练数据生成。 | [#1841](https://github.com/thinson/RS-PaperClaw/issues/1841) |
| [20261130] Towards True Multispectral Vision-Language Models for Earth Observation | Wolf Filip, Rolih Blaž, Luka Čehovin Zajc | University of Ljubljana, Faculty of Computer and Information Science, Slovenia | 面向地球观测构建真正多光谱视觉语言模型，实现零样本分类与语义分割。 | [#1842](https://github.com/thinson/RS-PaperClaw/issues/1842) |
| [20261130] SPMR: Bridging Set Prediction and Multi-Positive Recognition for Fine-Grained Object Detection in Remote Sensing Images | Li Wentao, Zhao Danpei, Yuan Bo, Li Tian, Shi Zhenwei | the Tianmushan Laboratory, Beihang University, Hangzhou, China. ( | SPMR融合集合预测与多正样本识别，提升遥感图像细粒度目标检测性能。 | [#1843](https://github.com/thinson/RS-PaperClaw/issues/1843) |
| [20261130] Remote Sensing Vision-Language Models for Zero-Shot Multi-Retrieval | Hachnochi Roy, Jaber Bolous, Silverman Vered, Gigi Yotam, Leifman George, Shekel Tomer, Beryozkin Genady | Google Research | 面向零样本多检索任务，构建遥感视觉语言模型并采用对比学习对齐多模态表征。 | [#1844](https://github.com/thinson/RS-PaperClaw/issues/1844) |
| [20261130] EO-JEPA: Learning Long-Horizon Dynamics of Earth Observation | Diaa Addeen abuhani, Mohamed Atef Abouelhadid, Muhammad Akhtar Munir, Debary Hiyam, Fahad Shahbaz Khan, Khan Salman | Mohamed bin Zayed University of Artificial Intelligence；Massachusetts Institute of Technology；Link\"oping University；Australian National University | EO-JEPA学习地球观测长时序动态，以动作条件潜世界模型进行地表预测。 | [#1845](https://github.com/thinson/RS-PaperClaw/issues/1845) |
| [20261130] Less Is More: Semantic Curation of Earth Observation Data for Self-Supervised Learning | Astruc Guillaume, Gonthier Nicolas, Mallet Clément, Landrieu Loic | LIGM, Ecole Nationale des Ponts et Chaussées, IP Paris, Univ Gustave Eiffel, CNRS；LASTIG, Univ Gustave Eiffel, IGN, ENSG | 提出语义筛选策略为自监督学习精选地球观测数据，主张少而精优于盲目扩量。 | [#1846](https://github.com/thinson/RS-PaperClaw/issues/1846) |
| [20261130] Quantum-Inspired Multispectral Range Finding | Autumn Rose Landwehr, Thilini Bamunu Arachchige, Bashaiah Elaganuru, Allgaier Markus | Department of Physics and Astrophysics, University of North Dakota, Grand Forks, North Dakota, USA | 探索量子启发多光谱测距方法，结合高光谱成像与多光谱LiDAR进行色散辅助光谱测距。 | [#1847](https://github.com/thinson/RS-PaperClaw/issues/1847) |

## 🔎 观察

- 合成数据研究从图像替换增强走向物理仿真与知识驱动世界生成，但真实感与域差距评估仍是关键瓶颈。
- 视觉语言模型在遥感领域加速向多光谱/高光谱原生支持演进，零样本多检索与细粒度理解成为新竞争点。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261130", "source": "oai", "checked_at": "2026-12-01T23:01:11+00:00", "source_complete": true, "candidate_count": 18, "paper_count": 13} -->

---

# [20261129](./202611/20261129.md)
## 📌 今日概况

今日共检索候选论文 5 篇；关键词+LLM 智能匹配遥感交叉论文 2 篇；最终纳入日报 2 篇。

今日两篇论文分别聚焦农业近端土壤测绘与多模态地球观测。前者系统梳理精准农业中近端土壤测绘的问题定义、总体架构与开放挑战，强调多模态同步与不确定性感知预测；后者提出证据感知生成潜变量框架，面向任意模态地球观测数据融合与缺失数据重建。整体趋势体现为对多模态数据协同与不确定性建模的重视，以及从方法设计向系统架构与开放问题梳理的延伸。

## ✨ 今日亮点

- 近端土壤测绘综述提出总体架构与开放研究问题，强调多模态同步与不确定性感知。
- EAGLE框架以证据感知生成潜变量实现任意模态地球观测融合与缺失数据重建。
- 两篇工作均关注多模态数据协同与不确定性建模，反映遥感AI系统化趋势。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261129] Proximal Soil Mapping in Precision Agriculture: Problem Formulation, Grand Architecture, and Open Research Questions | Sossou Yann-Méric, Tanaka Kanji | Graduate School of Engineering, University of Fukui, Japan | 系统梳理精准农业近端土壤测绘的问题定义、总体架构与开放研究问题，强调多模态同步与不确定性感知预测。 | [#1832](https://github.com/thinson/RS-PaperClaw/issues/1832) |
| [20261129] EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation | Wijenayake Buddhi, Mocharla Rohita, Jayasundara Dhananjaya, Vishal M. Patel | Johns Hopkins University；Johns Hopkins Applied Physics Lab | 提出证据感知生成潜变量框架EAGLE，面向任意模态地球观测实现传感器融合与缺失数据重建。 | [#1833](https://github.com/thinson/RS-PaperClaw/issues/1833) |

## 🔎 观察

- 两篇论文均将多模态同步与不确定性建模置于核心位置，表明遥感AI正从单一模态方法转向系统级数据协同设计。
- 一篇侧重问题架构与开放问题梳理，一篇侧重生成式框架实现，反映该领域方法创新与系统反思并行的研究格局。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261129", "source": "api", "checked_at": "2026-12-01T04:46:55+00:00", "source_complete": true, "candidate_count": 5, "paper_count": 2} -->

---

# [20261128](./202611/20261128.md)
## 📌 今日概况

今日共检索候选论文 13 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦遥感视觉模型的多场景适配与生成式方法。跨区域建筑属性评估对比通用与专用视觉模型，强调标签时间校验；SAR到光学图像翻译提出分阶段像素空间扩散，摆脱VAE依赖；开放词汇变化检测探索多模态大模型反馈实现免训练校正；地球观测领域则尝试冻结特征与高斯令牌空间的无梯度核预测。整体趋势显示，研究正从单一模型性能转向跨域泛化、生成质量与免训练适配的平衡。

## ✨ 今日亮点

- 跨区域评估揭示通用与专用视觉模型在建筑属性提取上的差异。
- SAR到光学翻译采用分阶段像素空间扩散，降低生成步骤依赖。
- 多模态大模型反馈驱动免训练开放词汇变化检测校正。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261128] Generalist vs. Specialist Vision Models for Building Attributes: A Cross-Region Evaluation with Time-Checked Labels | Seyedeh Mobina Noorani, Karla Saldana Ochoa | College of Design, Construction and Planning, University of Florida, Gainesville, FL 32611, USA；Department of Electrical and Computer Engineering, University of Florida, Gainesville, FL 32611, USA | 跨区域评估通用与专用视觉模型提取建筑属性，并引入时间校验标签。 | [#1827](https://github.com/thinson/RS-PaperClaw/issues/1827) |
| [20261128] SPACE-SET: Staged Pixel-Space Adaptation of Conditioning and EO Generation for Low-Step SAR-to-EO Translation | Lee Hyunseo, Do Jeonghyeok, Kim Munchurl | KAIST | 提出分阶段像素空间扩散框架，实现低步数SAR到光学图像翻译。 | [#1828](https://github.com/thinson/RS-PaperClaw/issues/1828) |
| [20261128] Look Back Before You Change: Exploring Multimodal LLM Feedback for Training-free Open-Vocabulary Change Detection | Guo Qirui, Wang Libo, Su Yuanchao, Ma Xianping, Zhang Xiaokang | Nanjing University of Information Science and Technology；University of Macau；Xi'an University of Science and Technology；Southwest Jiaotong University；Wuhan University | 利用多模态大模型反馈进行免训练开放词汇变化检测与校正。 | [#1829](https://github.com/thinson/RS-PaperClaw/issues/1829) |
| [20261128] From Frozen Features to Gaussian Token Spaces: Gradient-Free Kernel Prediction for Earth Observation | Dominik J. Mühlematter, Janz Philip, Xia Xue, Schindler Konrad, Aasen Helge, Mehmet Ozgur Turkoglu | Institution1；Institution1 address；Institution2；First line of institution2 address | 基于冻结特征与高斯令牌空间的无梯度核预测用于地球观测。 | [#1830](https://github.com/thinson/RS-PaperClaw/issues/1830) |

## 🔎 观察

- 免训练与无梯度方法增多，反映对计算效率与部署灵活性的关注上升。
- 生成式翻译与变化检测均强调反馈或分阶段策略，以提升结果可靠性。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261128", "source": "api", "checked_at": "2026-12-01T04:30:58+00:00", "source_complete": true, "candidate_count": 13, "paper_count": 4} -->

---
