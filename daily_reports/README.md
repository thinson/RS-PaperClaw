# Daily Reports

最近三天日报（最新在前）：

# [20261217](./202612/20261217.md)
## 📌 今日概况

今日共检索候选论文 15 篇；关键词+LLM 智能匹配遥感交叉论文 7 篇；最终纳入日报 7 篇。

今日研究围绕遥感基础模型展开，涵盖压缩轻量化、通用光学表征与跨模态定位，显示基础模型正从规模扩张转向效率与泛化并重。同时，全色锐化、超分辨率与SAR层析等任务持续引入KAN、扩散模型与物理建模，强调细节保持与可解释性。农业多模态竞赛方案则体现集成学习在细粒度识别中的实用价值。整体趋势是模型轻量化、物理先验融合与多任务适配并行推进。

## ✨ 今日亮点

- 基础模型研究聚焦压缩剪枝与通用光学表征，兼顾效率与跨任务泛化。
- 超分与全色锐化引入扩散模型、KAN与细节先验，提升重建保真度。
- SAR层析与农业识别分别以物理建模和集成学习应对复杂场景。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261217] Faster, lighter, better: compressed earth observation foundation models | Ai Mengting, Alice L. Fan, He Xinrui, He Xinyu, Chen Sirui, Han Yikun, Zarekarizi Maggie, Weldemariam Kommy, Tong Hanghang, He Jingrui | University of Illinois Urbana-Champaign | 提出压缩地球观测基础模型方法，通过结构化剪枝实现更快更轻的模型并关注校准性能。 | [#1979](https://github.com/thinson/RS-PaperClaw/issues/1979) |
| [20261217] SC-KAN: Selective Conditional Injection for Pansharpening with Kolmogorov-Arnold Networks | Shen Yuxiang, Li Xueheng, He Xuanhua, Wang Yu, Wang Yingying, Xie Chengjun, Zhang Jie | Hefei Institutes of Physical Science, Chinese Academy of Sciences；University of Science and Technology of China；The Hong Kong University of Science and Technology；Huaqiao University | 提出SC-KAN框架，利用Kolmogorov-Arnold网络与选择性条件注入实现多光谱全色锐化。 | [#1980](https://github.com/thinson/RS-PaperClaw/issues/1980) |
| [20261217] Towards a Universal Optical Foundation Model for Earth Observation | Li Xuyang, Hong Danfeng, Li Chenyu, Chanussot Jocelyn | the Aerospace Information Research Institute, Chinese Academy of Sciences, Beijing, China；School of Electronic, Electrical and Communication Engineering, University of Chinese Academy of Sciences, Beijing, China；School of Automation, Southeast University, Nanjing, China；Univ | 构建面向地球观测的通用光学基础模型，采用光谱无关分词器与多尺度块嵌入。 | [#1981](https://github.com/thinson/RS-PaperClaw/issues/1981) |
| [20261217] Street to Earth: Image Geo-localization with Earth Embedding Fields | Zeng Zichao, Liu Junyuan, Wang Xinglei, Cheng Yitai, Klemmer Konstantin, Cheng Tao, Haworth James, Boehm Jan | center and neighboring Earth embeddings with；University College London, London, United Kingdom | 利用地球嵌入场将街景图像与卫星观测关联，实现跨视角图像地理定位。 | [#1982](https://github.com/thinson/RS-PaperClaw/issues/1982) |
| [20261217] A physically motivated layered-interface model for mapping alpine snowpack stratigraphy using SAR tomography | Mantuano Luca, Grassi Pietro, Petrushevsky Naomi, Manzoni Marco, Lodigiani Martina, Perret Paolo, Troilo Fabrizio, Pietro Di Sopra, Rustioni Sofia, Silvestri Lorenzo, Pasian Marco, Tebaldini Stefano | Radar Imaging and Digital Earth (RIDE) Laboratory, Department of Electronics, Information and Bioengineering, Politecnico di Milano；University of Pavia, Dept. of Electrical, Computer Science and Biomedical Engineering；University of Pavia, Dept. of Earth and Environmental Sciences | 提出物理驱动的层状界面模型，结合SAR层析与稀疏反演绘制高山积雪地层结构。 | [#1983](https://github.com/thinson/RS-PaperClaw/issues/1983) |
| [20261217] IIT Patna at "ICPR 2026 Competition on Beyond Visible Spectrum: AI for Agriculture 2026" | Mohanta Soumyajyoti, Shashwat Sasmit, Kasyap Shresth, Bansal Ayush, Tejas Tanmay Singh, Abhay V. Hegde, Akram Saba, Priya Kumari, Utsav Kumar Nareti, Das Bibek, Adak Chandranath | Dept. of CSE, Indian Institute of Technology Patna, India-801106 | IIT Patna团队在ICPR 2026农业竞赛中采用集成学习与多模态遥感进行作物病害识别。 | [#1984](https://github.com/thinson/RS-PaperClaw/issues/1984) |
| [20261217] Latent Diffusion with a Detail Prior for Continuous Remote Sensing Super-Resolution | Liu Yunan, Hu Yueming, Wu Man, Li Chen, Yang Hao, Wang Lu | Hainan University, Haikou, China；Hainan Provincial Engineering Research Center for Spatial Data Application, Qionghai, China | 提出带细节先验的潜在扩散模型，结合神经算子实现连续遥感图像超分辨率重建。 | [#1985](https://github.com/thinson/RS-PaperClaw/issues/1985) |

## 🔎 观察

- 基础模型压缩与通用化同步推进，表明遥感大模型正从追求参数规模转向部署效率与跨传感器适配。
- 物理建模与生成式方法在超分和SAR层析中并行发展，反映遥感任务对可解释性与细节保真的双重需求。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261217", "source": "api", "checked_at": "2026-12-18T04:34:13+00:00", "source_complete": true, "candidate_count": 15, "paper_count": 7} -->

---

# [20261216](./202612/20261216.md)
## 📌 今日概况

今日共检索候选论文 13 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 5 篇。

今日研究覆盖地图生成、高光谱恢复、时空表征、星上联邦学习与SAR对抗攻击五个方向。趋势上，多层级一致性与频域-图结构联合建模受到关注，扩散模型与稀疏先验结合用于高光谱恢复；地球观测表征学习强调结构化时空嵌入；星上资源约束下的联邦学习聚焦压缩传输与存储；SAR物理对抗攻击则通过三维相干散射与闭环优化提升攻击真实性。整体呈现模型结构化、物理约束增强与星上部署导向的特点。

## ✨ 今日亮点

- 多层级地图翻译引入层级感知融合，强调跨尺度一致性。
- 高光谱恢复联合频域扩散与自适应图组稀疏，兼顾频域与结构先验。
- SAR物理对抗攻击采用增量三维相干散射与闭环优化，提升物理可实现性。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261216] Level-Aware Consistent Multilevel Map Translation From Satellite Imagery | Fu Ying, Fang Zheng, Chen Linwei, Song Tao, Lin Defu | School of information and electronics, Beijing Institute of Technology, Beijing, China ( | 提出层级感知的多层级地图翻译方法，从卫星影像生成一致的多尺度地图。 | [#1973](https://github.com/thinson/RS-PaperClaw/issues/1973) |
| [20261216] Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity | Cai Yifan, Hu Ting, Li Zhe, Feng Jinchao, Zhao Xiaobin, Zhou Nanrun, Tao Ran | University of Science and Technology Beijing, Beijing, China (；School of Electronic and Electrical Engineering, Shanghai University of Engineering Science, Shanghai, China (；Beijing Institute of Technology, Zhuhai, Guangdong, China ( | 联合频域特化扩散与自适应图组稀疏，实现高光谱图像恢复与子空间分解。 | [#1974](https://github.com/thinson/RS-PaperClaw/issues/1974) |
| [20261216] RingMo-Embedding: Structured Spatiotemporal Representation Learning for Earth Observation | Jiang Di, Ge Chang, Lu Wanxuan, Tan Yang, Hou Yingyan, Yu Hongfeng, Hong Wen, Sun Xian | 原文作者栏未列出单位 | RingMo-Embedding构建结构化时空表征学习框架，用于地球观测嵌入。 | [#1975](https://github.com/thinson/RS-PaperClaw/issues/1975) |
| [20261216] Resource-Aware Satellite Federated Learning with Compressed Feature Delivery and Storage | Wang Haoyu, Zhu Yan, Guo Xinfei, Wang Ting | Software Engineering Institute, East China Normal University, Shanghai 200062, China；Global College, Shanghai Jiao Tong University, Shanghai 200240, China | 面向星上资源约束的联邦学习，采用压缩特征传输与存储应对间歇通信。 | [#1976](https://github.com/thinson/RS-PaperClaw/issues/1976) |
| [20261216] Closed-Loop Physical Adversarial Attacks Against SAR Target Recognition via Incremental 3-D Coherent Scattering | Wang Shuo, Tian Dayong, Li Xiaoyang | School of Electronics and Information, Northwestern Polytechnical University, Xi'an, China ( | 利用增量三维相干散射与闭环优化，对SAR目标识别实施物理对抗攻击。 | [#1977](https://github.com/thinson/RS-PaperClaw/issues/1977) |

## 🔎 观察

- 多篇工作将物理先验与深度模型结合，显示遥感AI正从纯数据驱动转向物理约束增强。
- 星上部署与资源约束成为新焦点，联邦学习与压缩传输设计更贴近实际卫星场景。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261216", "source": "api", "checked_at": "2026-12-17T04:57:14+00:00", "source_complete": true, "candidate_count": 13, "paper_count": 5} -->

---

# [20261215](./202612/20261215.md)
## 📌 今日概况

今日共检索候选论文 23 篇；关键词+LLM 智能匹配遥感交叉论文 17 篇；最终纳入日报 17 篇。

今日研究呈现三条主线：一是视觉语言模型与智能体在遥感中的深化应用，涵盖证据驱动的土地利用表征、工具增强迭代感知及开放词汇分割；二是基础模型与高效适配成为焦点，包括InSAR基础模型、地球观测分割策略反思及计算复用；三是三维重建与几何处理持续优化，涉及大规模高斯泼溅训练、在线语义重建及RPC精化。此外，多模态变化检测、光伏评估基准与零样本地理定位等任务也出现新方法。

## ✨ 今日亮点

- 智能体与工具增强的视觉语言模型正从静态问答走向证据驱动、迭代推理的遥感分析。
- 基础模型研究从构建转向高效适配与任务反思，强调轻量解码与计算复用。
- 三维重建与几何处理聚焦大规模场景的效率与在线语义融合，推动实用化。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261215] Agentic visual retrieval-augmented generation for evidence-grounded land-use characterization | Cheng Evania, Ushizima Daniela | Lawrence Berkeley National Laboratory；Georgia Institute of Technology；University of California, San Francisco；University of California, Berkeley | 提出智能体视觉检索增强生成框架，以证据支撑土地利用表征，提升可解释性。 | [#1955](https://github.com/thinson/RS-PaperClaw/issues/1955) |
| [20261215] GeoCooker: Gain-Aware Recipe Search for Remote Sensing Vision Models | Bai Jin, Wu Bingxian, Yu Zhounan, Zhang Huiyao, Zhang Yidan, Liu Tang, Sun Maosong, Guo Zonghao | University of Chinese Academy of Sciences；Tsinghua University | GeoCooker利用增益感知配方搜索与蒙特卡洛树搜索，优化遥感视觉模型开发流程。 | [#1956](https://github.com/thinson/RS-PaperClaw/issues/1956) |
| [20261215] LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction | Chen Lin, Guo Yuhang, Xia Zhenyu, Han Pengcheng, Bu Shuhui | School of Aeronautics, Northwestern Polytechnical University, Xi’an 710072, China；National Key Laboratory of Aircraft Configuration Design, Xi’an 710072, China | LargeGS面向大规模无人机场景，提出视图自适应训练与内存高效的高斯泼溅优化。 | [#1957](https://github.com/thinson/RS-PaperClaw/issues/1957) |
| [20261215] Separate Changes from Differences: Common-Feature Learning for Multimodal Remote Sensing Change Detection | Wei Kan, Cui Jiahui, Zhu Enze, Luo Yichang, Zhou Haoran, Wang Lei, Zhao Xinyu, Vivone Gemine, Yao Jing | Aerospace Information Research Institute (AIR), Chinese Academy of Sciences (CAS), Beijing, China；Key Laboratory of Target Cognition and Application Technology (TCAT), Beijing, China；University of Chinese Academy of Sciences (UCAS), Beijing, China；School of Electronic, Electrical and Communication Engineering, UCAS, Beijing, China；Institute of Methodologies for Environmental Analysis, National Research Council (CNR-IMAA), Tito, Italy；State Key Laboratory of Remote Sensing and Digital Earth, AIR, CAS | 通过共同特征学习分离变化与差异，结合流匹配提升多模态遥感变化检测性能。 | [#1958](https://github.com/thinson/RS-PaperClaw/issues/1958) |
| [20261215] HelioBench: A Multispectral Remote Sensing Vision-Language Benchmark for Photovoltaic Assessment and Energy Reasoning | Wei Kan, Lin Hengyu, Zhu Xukun, Cui Jiahui, Wang Yanru, Sun Lang, Xu Luxiao, Chen Zhan, He Min, Liu Yinglu, Zhou Haoran, Wang Lei, Zhao Xinyu, Yao Jing | Aerospace Information Research Institute (AIR), Chinese Academy of Sciences (CAS), Beijing, China；Key Laboratory of Target Cognition and Application Technology (TCAT), Beijing, China；University of Chinese Academy of Sciences (UCAS), Beijing, China；School of Electronic, Electrical and Communication Engineering, UCAS, Beijing, China；School of Environment, Tsinghua University, Beijing, China；College of Computer Science and Technology, Zhejiang University, Hangzhou, China；School of Computer Science, University of Bristol, Bristol, United Kingdom；Department of Earth System Science, Tsinghua University, Beijing, China；State Key Laboratory of Remote Sensing and Digital Earth, AIR, CAS | HelioBench构建多光谱视觉语言基准，用于光伏评估与能源推理，填补领域评测空白。 | [#1959](https://github.com/thinson/RS-PaperClaw/issues/1959) |
| [20261215] Reusing Computation to Maintain Earth Embeddings of Dynamic Rasters | Nelson-Archer Adam, Ordonez Carlos | Department of Computer Science；University of Houston | 提出计算复用与I/O高效算法，动态维护栅格地球嵌入，降低重复编码开销。 | [#1960](https://github.com/thinson/RS-PaperClaw/issues/1960) |
| [20261215] InFORM: InSAR Foundation Model for Observation and Risk Monitoring | Tiwari Ashutosh, Shirzaei Manoochehr, Lucy Jonathan, Atkins Carmen, Mahmoud Reshadati Jobeni, Dasho Oluwaseyi, Anand Abhishek, Ohenhen Leonard, Werth Susanna | Department of Geosciences, Virginia Tech, Blacksburg, VA, USA；United Nations University Institute for Water, Environment and Health (UNU-INWEH), Richmond Hill, ON, Canada；Department of Earth System Sciences, University of California, Irvine, USA | InFORM构建InSAR基础模型，面向地面形变与风险监测，推动大地测量位移分析。 | [#1961](https://github.com/thinson/RS-PaperClaw/issues/1961) |
| [20261215] Frequency-Aware Spatial Alignment for Oriented Object Detection in Remote Sensing Images | Gu Changyu, Fu Ying, Chen Linwei, Gu Lin | School of Computer Science and Technology, Beijing Institute of Technology, Beijing, China (；School of Computer Science and Technology and the State Key Laboratory of CNS/ATM, Beijing Institute of Technology, Beijing, China (；University of Hong Kong, Hong Kong SAR, China. (；the Research Institute of Electrical Communication, Tohoku University, Sendai, Japan ( | 引入频率感知空间对齐与可变形小波对齐，改进遥感图像定向目标检测的特征金字塔。 | [#1962](https://github.com/thinson/RS-PaperClaw/issues/1962) |
| [20261215] ReDAT: Reasoning-Enriched Description-Anchored Transfer for Open-Vocabulary Remote Sensing Scene Segmentation | Wang Ziyi, Wang Maonan, Wang Ziyao, Zhang Hongyang, Ma Xianping, Man On Pun | School of Science and Engineering, The Chinese University of Hong Kong, Shenzhen；Department of Mechanical and Automation Engineering, The Chinese University of Hong Kong；Faculty of Geosciences and Engineering, Southwest Jiaotong University | ReDAT以推理增强的描述锚定迁移，实现开放词汇遥感场景分割，提升泛化能力。 | [#1963](https://github.com/thinson/RS-PaperClaw/issues/1963) |
| [20261215] Modality-View Collaborative Expert Learning for Multi-Modal Aerial Person Re-Identification: A New Benchmark | Wu Fuhu, He Zhixing, Wan Xixi, Wang Zi, Zheng Aihua, Geng Dong | School of Computer Science and Technology, Anhui University, Hefei, China (；School of Artificial Intelligence and the State Key Laboratory of Opto-Electronic Information Acquisition and Protection Technology, Anhui University, Hefei, China；Anhui Provincial Key Laboratory of Intelligent Detection and Diagnosis for Traffic Infrastructure, Hefei, China (；School of Biomedical Engineering, Anhui Medical University, Hefei, China；the Anhui Provincial Key Laboratory of Multimodal Cognitive Computation, Anhui University, Hefei, China (；Anhui Jiaojian Traffic Development \& Research Center Co., LTD. ( | 提出模态-视角协同专家学习与新基准，应对多模态航拍行人重识别的异质性与视角变化。 | [#1964](https://github.com/thinson/RS-PaperClaw/issues/1964) |
| [20261215] Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models | Wolf Filip, Rolih Blaž, Luka Čehovin Zajc | The authors are with the University of Ljubljana, Faculty of Computer and Information Science | 反思地球观测基础模型的语义分割策略，探讨轻量适配与解码器架构的设计取舍。 | [#1965](https://github.com/thinson/RS-PaperClaw/issues/1965) |
| [20261215] Product-Level RPC Refinement from Sparse Local Bundle Adjustment for High-Resolution Remote Sensing Imagery | Bou Xavier, Marí Roger, Facciolo Gabriele, Ehret Thibaud | Eurecat, Centre Tecnològic de Catalunya, Barcelona, Spain；Université Paris-Saclay, CNRS, ENS Paris-Saclay, Centre Borelli, Gif-sur-Yvette, France；Institut Universitaire de France | 利用稀疏局部光束法平差精化产品级RPC，提升高分辨率遥感影像几何定位精度。 | [#1966](https://github.com/thinson/RS-PaperClaw/issues/1966) |
| [20261215] On-the-Fly S3D: Online Open-Vocabulary Semantic 3D Reconstruction from UAV Imagery | Dou Chunyu, Yu Yifei, Wang Tengfei, Zhan Zongqian, Wang Xin | School of Geodesy and Geomatics, Wuhan University, Wuhan, 430079, China | On-the-Fly S3D从无人机影像在线重建开放词汇语义三维场景，融合TSDF与分割。 | [#1967](https://github.com/thinson/RS-PaperClaw/issues/1967) |
| [20261215] Image Quality Improvement based on the Variance of Diffusion Restoration Models : an Application to SAR and Medical Ultrasound Imagery | Zhang Yuxin, Huneau Clément, Idier Jérôme, Mateus Diana | Nantes Universite, Ecole Centrale Nantes, CNRS, LS2 N, UMR 6004, F-44000 Nantes, France | 基于扩散恢复模型方差改进图像质量，应用于SAR去斑与医学超声成像。 | [#1968](https://github.com/thinson/RS-PaperClaw/issues/1968) |
| [20261215] MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series | Chenu Gatien, Perron Yohann, Fayad Ibrahim, Ciais Philippe, Landrieu Loic | LIGM, CNRS, Univ Gustave Eiffel, ENPC, IP Paris；LSCE/IPSL, CEA-CNRS-UVSQ, Univ Paris-Saclay | MOSS利用离散流匹配与卫星影像时间序列，生成超分辨率语义分割结果。 | [#1969](https://github.com/thinson/RS-PaperClaw/issues/1969) |
| [20261215] When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation | Dev Atul, Garg Shivank, Gaurav Kumar Nayak | Indian Institute of Technology (IIT) Roorkee | 提出工具增强的迭代感知框架，让视觉语言模型在地球观测中按需二次观察与推理。 | [#1970](https://github.com/thinson/RS-PaperClaw/issues/1970) |
| [20261215] TokenGeo: Dense Differential Token Matching for Zero-Shot UAV-Satellite Geo-Localization | Pan Cong, Tang Yueqiang, Li Wentong, Qin Jie | College of Artificial Intelligence, Nanjing University of Aeronautics and Astronautics | TokenGeo以密集差分令牌匹配实现零样本无人机-卫星地理定位，无需训练。 | [#1971](https://github.com/thinson/RS-PaperClaw/issues/1971) |

## 🔎 观察

- 视觉语言模型正从通用问答转向领域专用智能体，强调证据链、工具调用与迭代推理，遥感分析的可解释性需求上升。
- 基础模型研究重心从规模扩张转向高效适配与计算复用，轻量解码、增量计算和训练免费框架成为降低落地成本的关键。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261215", "source": "oai", "checked_at": "2026-12-16T15:36:07+00:00", "source_complete": true, "candidate_count": 23, "paper_count": 17} -->

---
