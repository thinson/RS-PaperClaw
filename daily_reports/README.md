# Daily Reports

最近三天日报（最新在前）：

# [20261203](./202612/20261203.md)
## 📌 今日概况

今日共检索候选论文 18 篇；关键词+LLM 智能匹配遥感交叉论文 9 篇；最终纳入日报 8 篇。

今日研究呈现多模态大模型与物理模型深度融合的趋势。高分辨率遥感MLLM通过视觉token剪枝提升效率，红外辐射传输与热高光谱反演引入注意力与敏感性引导的神经代理。同时，生成式方法（路网引导图像生成）与鲁棒视觉定位（语言-目标对应维护）受到关注，农业热超分和零样本高光谱压缩则拓展了应用边界。整体上，物理约束与数据驱动结合、任务导向的轻量化设计成为主流。

## ✨ 今日亮点

- RSPrune以移除敏感性引导视觉token剪枝，提升超高分辨率遥感MLLM效率。
- IRRADIA用注意力神经代理替代红外辐射传输模型，服务高光谱数据同化。
- StableVG通过目标索引记忆与专家混合，维持遥感视觉定位的语言-目标对应。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261203] RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs | Zhao Sihang, Jiang Chengjie, Li Jing, Zhou Yunqi, Yan Jiafeng, Li Jonathan | East China Normal University；Tsinghua University；Zhejiang University；Central University of Finance and Economics；University of Waterloo | 提出RSPrune，基于移除敏感性引导视觉token剪枝，降低超高分辨率遥感MLLM计算开销。 | [#1872](https://github.com/thinson/RS-PaperClaw/issues/1872) |
| [20261203] IRRADIA: an Attention-based Neural emulation of Infrared Radiative Transfer Model for hyperspectral sensors | Raciti Simone, Martinazzo Michele, Giovanni De Cillis, Ortolani Alberto, Sgattoni Cristina, Stefano Della Fera, Maestri Tiziano, Masiello Guido, Carrassi Alberto | Department of Physics ``Augusto Righi'', University of Bologna, Viale Carlo Berti Pichat 6/2；National Research Council of Italy, Institute of BioEconomy, Via Madonna del Piano 10；National Research Council of Italy, Applied Physics Institute ``Nello Carrara'', Via Madonna del Piano 10；Department of Engineering, University of Basilicata, Via dell'Ateneo Lucano 10；Department of Meteorology, University of Reading, Brian Hoskins Building, Whiteknights, Reading RG6 | 构建IRRADIA，以注意力神经网络代理红外辐射传输模型，支持高光谱传感器数据同化。 | [#1873](https://github.com/thinson/RS-PaperClaw/issues/1873) |
| [20261203] Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs | Yin Pan, Cai Haotong, Yang Shuai, Tang Datao, Shou Yuntao, Wang Hao, Li Kaiyu, Zhao Cong, Cao Xiangyong | Xi'an Jiaotong University | 提出Graph2Road，利用路网图空间编码器引导生成立交场景遥感图像。 | [#1874](https://github.com/thinson/RS-PaperClaw/issues/1874) |
| [20261203] SensiTeX: Sensitivity-Guided Recovery of Temperature, Emissivity, and Texture from Thermal Hyperspectral Images | Lin Jiale, Chen Jiashuo, Song Bingxuan, Yuan Xin, Bao Fanglin | School of Engineering, Westlake University；School of Science, Westlake University | 提出SensiTeX，基于敏感性引导与物理渲染模型，从热高光谱图像恢复温度、发射率和纹理。 | [#1875](https://github.com/thinson/RS-PaperClaw/issues/1875) |
| [20261203] StableVG: Maintaining Language-Target Correspondence for Robust Remote Sensing Visual Grounding | Wan Yu, Zhang Zaiyan, Li Jie, Lin Liupeng, Shi Shaowei, Xiao Yi, Yu Rui, Zhang Yao, Yuan Qiangqiang | SGG, Wuhan University；Hubei Luojia Laboratory；SRES, Wuhan University；LIESMARS, Wuhan University；CSAI, Zhengzhou University | 提出StableVG，通过目标索引记忆与专家混合，保持遥感视觉定位中语言与目标的对应关系。 | [#1876](https://github.com/thinson/RS-PaperClaw/issues/1876) |
| [20261203] AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment | Phan Nguyen Phu, Minh Tran Quang, Sang Nguyen Quang, Dang Bui Dinh | Hanoi - Amsterdam High School for the Gifted, Hanoi, Vietnam；Department of Computer Science, National Yang Ming Chiao Tung University, Hsinchu, Taiwan；VNU University of Engineering and Technology, Hanoi, Vietnam | 提出AgriTATSR，面向农业任务的热红外超分辨率框架，结合RGB引导评估作物水分胁迫。 | [#1877](https://github.com/thinson/RS-PaperClaw/issues/1877) |
| [20261203] ObliqueLoc: Continuous Oblique-View UAV Geo-Localization Using a Georeferenced 2D Map | Liu Yu, Zhang Xiaoran, Li Kejie, Xiao Huaxin | College of Systems Engineering, National University of Defense Technology, Changsha, China ( | 提出ObliqueLoc，利用地理参考2D地图与单目序列，实现连续斜视无人机地理定位。 | [#1878](https://github.com/thinson/RS-PaperClaw/issues/1878) |
| [20261203] ZSHSI: Zero-Shot Hyperspectral Compression via Spectral Dimensionality Reduction | Zhao Mengyu, Xie Yongyu, Zafari Ali, Jalali Shirin | Rutgers University；Georgia Institute of Technology | 提出ZSHSI，通过光谱降维与神经编码实现零样本高光谱图像压缩。 | [#1879](https://github.com/thinson/RS-PaperClaw/issues/1879) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| Diagnosing Classification Uncertainty of Hyperspectral Land-Cover Maps with Conformal Prediction and Spectral Unmixing | [2612.06068v1](https://arxiv.org/abs/2612.06068v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 视觉token剪枝与神经代理成为降低大模型和高光谱计算成本的主流思路，强调任务感知的轻量化。
- 物理模型与学习先验的结合更紧密，热反演、辐射传输和超分任务均引入敏感性或渲染约束。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261203", "source": "api", "checked_at": "2026-12-04T04:30:42+00:00", "source_complete": true, "candidate_count": 18, "paper_count": 8, "partial": true, "skipped_arxiv_ids": ["2612.06068v1"]} -->

---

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
