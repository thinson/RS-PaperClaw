# Daily Reports

最近三天日报（最新在前）：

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
