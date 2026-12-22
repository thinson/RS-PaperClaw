# Daily Reports

最近三天日报（最新在前）：

# [20261219](./202612/20261219.md)
## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦遥感基础模型与高效适配。量子机器学习综述系统梳理其在遥感中的组件定位与证据边界；地理空间基础模型提出轻量图像引导分割头，强调像素信息对令牌解码的补充；变化检测工作以目标特定时序表示与仅训练期边界监督提升精度；无人机指代视频分割则发布基准并提出表示中心适配方法。整体趋势是面向实际部署的轻量化、任务特定化与证据导向评估。

## ✨ 今日亮点

- 量子机器学习遥感综述强调组件定位与证据边界，而非宣称优势。
- 地理空间基础模型分割头以图像引导弥补令牌解码的空间信息不足。
- 无人机指代视频分割发布新基准，并采用参数高效适配策略。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261219] A Critical Review of Quantum Machine Learning for Remote Sensing: Where Quantum Components Fit and What the Evidence Shows | Md Aminur Hossain, Rajeev Ranjan Dwivedi, Vinod K. Kurmi, Sanjay K. Singh, Banerjee Biplab | Biplab Banerjeec；aSpace Applications Centre, Indian Space Research Organisation, Ahmedabad, India；bDepartment of Data Science and Engineering, Indian Institute of Science Education and Research Bhopal, Bhopal, India | 系统评述量子机器学习在遥感中的组件位置与证据强度，强调混合模型与可验证优势。 | [#1990](https://github.com/thinson/RS-PaperClaw/issues/1990) |
| [20261219] What from Tokens, Where from Pixels: A Lightweight Image-Guided Segmentation Head for Geospatial Foundation Models | Guarino Giuseppe, Cássio F. Dantas, Interdonato Roberto, Gaetano Raffaele, Ciotola Matteo, Ienco Dino | Inria, EVERGREEN, Univ. of Montpellier, Montpellier, France；INRAE, UMR TETIS, Univ. of Montpellier, Montpellier, France | 提出轻量图像引导分割头，用像素信息增强地理空间基础模型的令牌解码分割。 | [#1991](https://github.com/thinson/RS-PaperClaw/issues/1991) |
| [20261219] ORBIT-Mamba: Objective-Specific Temporal Representations and Training-Only Boundary Supervision for Remote Sensing Change Detection | Perera Dineth, Firdous Thaariq, Samarakoon Oshadha, Godaliyadda Roshan, Herath Vijitha, Ekanayake Parakrama | Department of Electrical and Electronic Engineering, University of Peradeniya, Peradeniya, Sri Lanka ( | ORBIT-Mamba以目标特定时序表示和仅训练期边界监督提升遥感变化检测。 | [#1992](https://github.com/thinson/RS-PaperClaw/issues/1992) |
| [20261219] UAV-RVOS: A Benchmark and Representation-Centric Adaptation for Online Aerial Referring Video Object Segmentation | Ye Kai, Meng Guangyue, Lin Jianghang, Ji Jiayi, Dai Pingyang, Cao Liujuan | the Key Laboratory of Multimedia Trusted Perception and Efficient Computing, Ministry of Education of China, Xiamen University, Xiamen, China；the National University of Singapore, Singapore (；School of Informatics, Xiamen University, Xiamen, China ( | 发布UAV-RVOS基准，并提出表示中心的参数高效适配用于在线航拍指代视频分割。 | [#1993](https://github.com/thinson/RS-PaperClaw/issues/1993) |

## 🔎 观察

- 综述类工作开始强调证据边界，反映遥感量子机器学习从概念热度转向可验证评估。
- 基础模型适配趋向轻量解码与参数高效，任务特定监督设计仍是精度提升关键。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261219", "source": "api", "checked_at": "2026-12-22T04:33:10+00:00", "source_complete": true, "candidate_count": 8, "paper_count": 4} -->

---

# [20261218](./202612/20261218.md)
## 📌 今日概况

今日共检索候选论文 7 篇；关键词+LLM 智能匹配遥感交叉论文 2 篇；最终纳入日报 2 篇。

今日研究聚焦于跨模态感知与遥感时序监测两个方向。一方面，AnyVIA提出通用可见光-红外适配器，面向无人机感知场景，强调编码器无关的跨光谱建模，试图降低多模态融合的部署门槛。另一方面，ODADi利用Sentinel-1与Sentinel-2数据，将森林扰动检测从离线分析推进至在线检测与归因，兼顾时效性与可解释性。整体来看，研究趋势体现为：轻量化适配器设计以兼容多种视觉基础模型，以及多源卫星时序数据驱动的动态监测与事件归因。

## ✨ 今日亮点

- AnyVIA提出编码器无关的可见光-红外适配器，面向无人机跨光谱感知。
- ODADi基于Sentinel-1/2实现在线森林扰动检测与归因，提升监测时效。
- 两项工作分别代表多模态适配与多源时序监测的实用化方向。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261218] AnyVIA: A Universal Visible-Infrared Adapter for UAV Perception | Yao He, Lu Yujie, Liu Yisong, Deng Lingzhu, Yao Shixi, Cheng Junlong, Zhu Min | College of Computer Science, Sichuan University；College of Electronic and Information Engineering；Nanjing University of Aeronautics and Astronautics | 提出通用可见光-红外适配器AnyVIA，编码器无关，面向无人机跨光谱感知。 | [#1987](https://github.com/thinson/RS-PaperClaw/issues/1987) |
| [20261218] ODADi: Online Detection and Attribution of Forest Disturbances | Perron Yohann, Robert Damien, Viehweger Jonas, Hirschmugl Manuela, Landrieu Loic, Jan Dirk Wegner | University of Zurich 2；Karl-Franzens-Universität Graz 4；Joanneum Research | ODADi利用Sentinel-1/2实现在线森林扰动检测与归因，兼顾时效与可解释性。 | [#1988](https://github.com/thinson/RS-PaperClaw/issues/1988) |

## 🔎 观察

- 适配器路线正从特定骨干转向编码器无关设计，利于复用视觉基础模型并降低多模态部署成本。
- 森林扰动监测由离线制图转向在线检测与归因，反映遥感时序应用对时效性和事件解释的需求上升。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261218", "source": "api", "checked_at": "2026-12-21T04:39:31+00:00", "source_complete": true, "candidate_count": 7, "paper_count": 2} -->

---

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
