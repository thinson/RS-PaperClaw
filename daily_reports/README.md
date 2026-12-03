# Daily Reports

最近三天日报（最新在前）：

# [20261202](./202612/20261202.md)
## 📌 今日概况

今日共检索候选论文 22 篇；关键词+LLM 智能匹配遥感交叉论文 8 篇；最终纳入日报 7 篇。

今日研究聚焦遥感基础模型的高效化与异构数据融合，同时涌现多个面向地球观测的评测基准。计算高效预训练与元数据条件化专家混合模型代表基础模型向实用化演进；SAR视觉语言理解、开放词汇分割及LLM智能体评测则推动任务标准化与多模态推理。整体趋势显示，社区正从模型规模竞赛转向数据效率、异构适应与可解释评测并重。

## ✨ 今日亮点

- 基础模型预训练强调计算效率与数据采样策略，降低遥感应用门槛。
- 元数据条件化专家混合架构应对异构地球观测数据，提升模型适应性。
- 多个基准覆盖SAR视觉语言、开放词汇分割与LLM智能体，推动标准化评测。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261202] Pale Blue Dot on a Dime: Compute-Efficient Foundation Model Pretraining for Remote Sensing | Wickrema Charith, Mace Eliza, Cabrera Heidys, Sarkar Shivangi, Kotamraju Sravya, Hughes Eric, Zarrella Guido | The MITRE Corporation | 提出计算高效的基础模型预训练方法，通过数据采样策略降低遥感预训练成本。 | [#1864](https://github.com/thinson/RS-PaperClaw/issues/1864) |
| [20261202] HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation | Sun Jin, Wang Xue, Niu Chao, Ji Renjie, Yue Xikang, Feng Jingyi, Pan Yuqing, Tan Kun | (Ministry of Natural Resources), East China Normal University, Shanghai, 200241, China；School of Geospatial Artificial Intelligence, East China Normal University, Shanghai, 200241, China；Key Laboratory of Geographic Information Science, East China Normal；University, Shanghai, 200241, China；School of Geographic Sciences, East China Normal University, Shanghai, 200241, China | 设计元数据条件化的专家混合基础模型，统一处理异构地球观测数据。 | [#1865](https://github.com/thinson/RS-PaperClaw/issues/1865) |
| [20261202] SARFACT: Benchmarking Task Answers and Visual Evidence for SAR Vision-Language Understanding | Wang Fengyun, Tian Zichen, Tang Jinhui, Liang Yun, Liu Qingshan, Sun Qianru | Singapore Management University；Nanjing Forestry University；South China Agricultural University；Nanjing University of Posts and Telecommunications | 构建SAR视觉语言理解基准，同时评估任务答案与视觉证据定位能力。 | [#1866](https://github.com/thinson/RS-PaperClaw/issues/1866) |
| [20261202] FFSeg: Freeze-and-Fuse for Remote Sensing Reasoning Segmentation | Zhang Yifan, Zeng Haoying, Jiang Zhiguo, Vivone Gemine, Zhang Haopeng | Tianmushan Laboratory, Hangzhou 311115, China；Beihang University, Beijing 100191, China | 提出冻结-融合策略，结合视觉语言模型与分割一切模型实现遥感推理分割。 | [#1867](https://github.com/thinson/RS-PaperClaw/issues/1867) |
| [20261202] SciOVS: Benchmarking Open-Vocabulary Segmentation for Scientific Applications in Earth Observation | Zhang Zaiyan, Wan Yu, Luo Junwei, Liu Ruizhong, Tong Xinyu, Huang Wenke, Cao Yinxia, Ling Fenghua, Zhuang Peiqin, Li Jie, Chen Hao, Yuan Qiangqiang | Wuhan University；Shanghai AI Laboratory；University of Hong Kong；The Hong Kong University of Science and Technology (Guangzhou)；University of Chinese Academy of Sciences；Nanyang Technological University；IGSNRR, Chinese Academy of Sciences | 发布科学应用开放词汇分割基准，面向地球观测零样本评估。 | [#1868](https://github.com/thinson/RS-PaperClaw/issues/1868) |
| [20261202] PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation | D'Ercole Riccardo, Pillalamarri Kaushik, Eva Gmelich Meijling, Chiara Maria Cocchiara, Ranga Raju Vatsavai, Longépé Nicolas | European Space Agency -lab, ESRIN, Frascati, Italy；North Carolina State University, Raleigh, NC, USA | 构建LLM智能体框架评测基准，检验地球观测任务中的多智能体协作能力。 | [#1869](https://github.com/thinson/RS-PaperClaw/issues/1869) |
| [20261202] GeoSeek: Are We Ready for Planetary-Scale Earth Observation? | Stefan Maria Ailuro, Markov Mario, Verma Aman, Luc Van Gool, Danda Pani Paudel | Indian Institute of Technology Bombay | 探讨行星尺度地球观测的搜索与因果推理需求，评估现有方法就绪度。 | [#1870](https://github.com/thinson/RS-PaperClaw/issues/1870) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| The Change You Want To Talk About: Spatial and narrative Change Detection in Earth Observation with a single VLM architecture | [2612.03848v1](https://arxiv.org/abs/2612.03848v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 基础模型研究从追求规模转向计算效率与异构数据适配，实用化导向明显。
- 评测基准密集出现，覆盖多模态理解与智能体任务，反映社区对标准化评估的迫切需求。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261202", "source": "api", "checked_at": "2026-12-03T04:33:43+00:00", "source_complete": true, "candidate_count": 22, "paper_count": 7, "partial": true, "skipped_arxiv_ids": ["2612.03848v1"]} -->

---

# [20261201](./202612/20261201.md)
## 📌 今日概况

今日共检索候选论文 26 篇；关键词+LLM 智能匹配遥感交叉论文 14 篇；最终纳入日报 14 篇。

今日研究呈现三条主线：一是面向遥感基础模型的数据与评测瓶颈，如OFA-HSI数据集与Sentinel-2超分评估；二是融合与复原方法持续深化，涵盖全色锐化、频率小波融合及证据约束的智能体推理；三是星上处理与硬件加速受到关注，涉及高光谱压缩、FPGA加速与软件定义地球敏感器。此外，可解释分类、类别发现与掩膜修复等方向亦有进展，整体体现从模型创新向数据、可靠性与部署效率并重的趋势。

## ✨ 今日亮点

- OFA-HSI数据集针对高光谱基础模型数据瓶颈，推动多模态预训练。
- FusionArbiter以证据约束智能体推理提升遥感图像融合可靠性。
- 多篇工作聚焦星上高光谱压缩与FPGA加速，强调实时处理能力。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261201] Seeing Hurricane Damage Before It Happens: Multimodal GeoAI for Street-Level Prediction and Visualization | Yang Yifan, Zou Lei | Department of Geography, Texas A\&M University | 利用AlphaEarth嵌入与街景影像，多模态GeoAI预测飓风街道级损害并可视化。 | [#1849](https://github.com/thinson/RS-PaperClaw/issues/1849) |
| [20261201] Breaking Data Bottlenecks in Hyperspectral Remote Sensing: The OFA-HSI Dataset | Wang Sirui, He Jiang, Yuan Zhenghang, Wang Shanwen, Sun Xin, Xiao Xiang Zhu | Technical University of Munich, Arcisstraße 21；City University of Macau | 发布OFA-HSI多模态高光谱数据集，旨在缓解遥感基础模型数据瓶颈。 | [#1850](https://github.com/thinson/RS-PaperClaw/issues/1850) |
| [20261201] HELIOS: Hyperbolic Generalized Category Discovery for Remote Sensing | Hussain Sadia, Rathore Vaibhav, Gupta Divyam, Prasad Saurabh, Pizurica Aleksandra, Banerjee Biplab | Biplab Banerjee1；Indian Institute of Technology Bombay, India; 2；Northeastern University, Boston, USA；University of Houston, USA; 4；Ghent University, Belgium | 提出HELIOS双曲广义类别发现方法，用于遥感未知类别识别。 | [#1851](https://github.com/thinson/RS-PaperClaw/issues/1851) |
| [20261201] PanWSR: Frequency Conditioned Wavelet Scale Recurrent Fusion for Pansharpening | Wang Jiancheng, Wang Wei, Peng Lipu, Chen Yannan, Zhang Sicheng, Wang Cong, Xia Haifeng, Yan Yuanting, Huang Chao | 原文作者栏未列出单位 | PanWSR采用频率条件小波尺度循环融合，提升全色锐化效果。 | [#1852](https://github.com/thinson/RS-PaperClaw/issues/1852) |
| [20261201] Interpretable Remote Sensing Image Classification with Limited Labels Based on Active Learning of Deep Belief Rules | Jiao Lianmeng, Wang Zijing, Wu Jiawei | School of Automation, Northwestern Polytechnical University, Xi'an, P；the MOE Laboratory of Information Fusion Technology (LIFT), Xi’an, P | 基于深度置信规则主动学习，实现少标签遥感图像可解释分类。 | [#1853](https://github.com/thinson/RS-PaperClaw/issues/1853) |
| [20261201] FusionArbiter: Evidence-Constrained Agentic Reasoning for Reliable Remote Sensing Image Fusion | Liu Chuang, Wu Xiao, Wang Mi, Ren Bin, Huang Ting-Zhu, Deng Liang-Jian | State Key Laboratory of Information Engineering in Surveying, Mapping, and Remote Sensing, Wuhan University, Wuhan, China；the Hubei Luojia Laboratory, Wuhan, China and Oriental Space Port Research Institute, Yantai, China (；School of Mathematical Sciences, University of Electronic Science and Technology of China, Chengdu, China (；the Mohamed bin Zayed University of Artificial Intelligence, Abu Dhabi, United Arab Emirates ( | FusionArbiter以证据约束智能体推理，保障遥感图像融合可靠性。 | [#1854](https://github.com/thinson/RS-PaperClaw/issues/1854) |
| [20261201] Euler-LUT: Deep Unfolding with Complex Lookup Priors for Pansharpening | Ma Mengting, Zhu Anqi, Li Jiaxin, Pan Zhaoyan, Wan Luanbo, Zeng Yisen, Zhang Wei | Zhejiang University；Chongqing University of Posts and Telecommunications | Euler-LUT结合深度展开与复数查找表先验，改进全色锐化重建。 | [#1855](https://github.com/thinson/RS-PaperClaw/issues/1855) |
| [20261201] A Parallel Architecture and Implementation for Near-Lossless Hyperspectral Image Compression Based on CCSDS 123.0-B-2 With Scalable Data-Rate Performance | Chatziantoniou Panagiotis, Tsigkanos Antonis, Theodoropoulos Dimitris, Kranitis Nektarios, Paschalis Antonis | Department of Informatics and Telecommunications, National and Kapodistrian University of Athens, Athens, Greece；Department of Aerospace Science and Technology, National and Kapodistrian University of Athens,, Psahna Evias, Greece | 基于CCSDS 123.0-B-2的并行架构，实现近无损高光谱压缩与可扩展码率。 | [#1856](https://github.com/thinson/RS-PaperClaw/issues/1856) |
| [20261201] High-Performance Hardware Accelerators for Next Generation On-Board Data Processing | Paschalis Antonis, Chatziantoniou Panagiotis, Theodoropoulos Dimitris, Tsigkanos Antonis, Kranitis Nektarios | National & Kapodistrian University of Athens (NKUA)；and Computer Architecture Laboratory (DSCAL), applicable | 综述并实现面向下一代星上数据处理的高性能硬件加速器。 | [#1857](https://github.com/thinson/RS-PaperClaw/issues/1857) |
| [20261201] Software-Defined Earth Sensor for Precision Attitude Determination in CubeSats: AI-Driven Landmark Recognition and FPGA-Accelerated Visual Navigation | Göktürk Kaan, Cengiz Esra, Kaplan Yakup, Omer Burak Iskender, Alim Rüstem Aslan | a Istanbul Technical University, Türkiye；c Nanyang Technological University, Singapore | 软件定义地球敏感器结合AI地标识别与FPGA加速，用于立方星姿态确定。 | [#1858](https://github.com/thinson/RS-PaperClaw/issues/1858) |
| [20261201] Simulation-based uncertainty quantification implementation for the Orbiting Carbon Observatory-2/3 missions | Hobbs Jonathan, Braverman Amy, Teixeira Joaquim, Lamminpää Otto, Shen Matthew | Jet Propulsion Laboratory, California Institute of Technology；University of California, Los Angeles；Columbia University | 针对OCO-2/3任务，实现基于仿真的不确定性量化以评估CO2反演。 | [#1859](https://github.com/thinson/RS-PaperClaw/issues/1859) |
| [20261201] AgroMap3D: Reliability-Aware Dense Mapping from Agricultural UAV Video | Ahmad Javed, Ahmad Shafiq, Amiri Dario, Pirri Fiora | DeepPlants | AgroMap3D从农业无人机视频构建可靠性感知的密集三维地图。 | [#1860](https://github.com/thinson/RS-PaperClaw/issues/1860) |
| [20261201] Evaluating Super-Resolution Models for Real-World Sentinel-2 Applications: A Case Study | Mühlhaus Ron, Sandeep Kumar Jangir, Curreli Cecilia, Karlshöfer Paul, Cremers Daniel | Technical University of Munich (TUM)；German Aerospace Center (DLR) | 评估扩散与Transformer超分模型在真实Sentinel-2应用中的表现。 | [#1861](https://github.com/thinson/RS-PaperClaw/issues/1861) |
| [20261201] ReliableSAM-RS: Learning When and How to Repair Remote Sensing Masks | Li Youlin, He Hongjie, Li Yu, Liang Tianlong, Zhao Jingyu, Li Jonathan | School of GeoAI and Hinton STAI Institute, East China Normal University, Shanghai 200241, China；Key Laboratory of Geographic Information Sciences (Ministry of Education)；East China Normal University, Shanghai 200241, China；Department of Geography and Environmental Management, University of Waterloo, Waterloo, ON, N2 L | ReliableSAM-RS学习何时及如何修复遥感掩膜，提升分割可靠性。 | [#1862](https://github.com/thinson/RS-PaperClaw/issues/1862) |

## 🔎 观察

- 数据与评测类工作增多，反映社区正从模型竞赛转向基础数据与真实场景验证。
- 星上处理与硬件加速集中出现，表明遥感AI正加速向在轨实时部署延伸。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261201", "source": "oai", "checked_at": "2026-12-03T04:11:10+00:00", "source_complete": true, "candidate_count": 26, "paper_count": 14} -->

---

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
