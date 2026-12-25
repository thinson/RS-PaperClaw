# Daily Reports

最近三天日报（最新在前）：

# [20261224](./202612/20261224.md)
## 📌 今日概况

今日共检索候选论文 21 篇；关键词+LLM 智能匹配遥感交叉论文 14 篇；最终纳入日报 14 篇。

今日研究呈现三条主线：一是遥感基础模型与多模态融合，如层选择框架融合地理空间基础模型、指令驱动变化检测与LLM智能体配准；二是SAR专项任务深化，涵盖冰川相分割、溢油检测与地球同步SAR干涉评估；三是数据质量与评测反思，包括夜光卫星切换偏差、贫困制图标签噪声上限及专家实地调查基准。此外，无人机语义TDOM生成、小目标检测与星上处理链体现工程化趋势。

## ✨ 今日亮点

- 地理空间基础模型融合与LLM智能体配准成为多模态遥感新方向
- SAR冰川相分割、溢油检测与地球同步SAR干涉能力评估持续深化
- 夜光数据偏差、标签噪声与专家基准凸显数据质量与评测反思

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261224] Mixture of Earths: A Layer-Selection Framework for Fusing Geospatial Foundation Models | Athanasiou Georgios, Carmen Oliver Huidobro, Lange Christian, Arinloye Choukouriyah, Papoutsis Ioannis, Oscar J Pellicier, Gustau Camps Valls, Nikolaos Ioannis Bountos, Nath Shruti, Kai Hendrik Cohrs | National Technical University of Athens；Universitat de València；University of Edinburgh；AIMS Research and Innovation Centre；University of Oxford | 提出Mixture of Earths层选择框架，按任务融合多个地理空间基础模型层特征。 | [#2015](https://github.com/thinson/RS-PaperClaw/issues/2015) |
| [20261224] Drifting apart: Suomi NPP and NOAA-20 nighttime lights across the satellite switch | Iskakov Serik | Center for Strategic Research, Astana, Kazakhstan | 分析Suomi NPP与NOAA-20夜光数据在卫星切换前后的系统性差异。 | [#2016](https://github.com/thinson/RS-PaperClaw/issues/2016) |
| [20261224] SAR Pixel Transformation using Custom-Loss U-Net for Glacier Facies Segmentation | Bikash C. Mahato, Singh Gulab | Bikash C Mahato, Gulab Singh | 用自定义对比损失U-Net与像素变换提升SAR冰川相分割效果。 | [#2017](https://github.com/thinson/RS-PaperClaw/issues/2017) |
| [20261224] Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery | Vrenev Artem, Malyshko Artem, Kanev Anton | Department of Information Processing and Control Systems；Bauman Moscow State Technical University, Moscow 105005, Russia | 提出紧凑状态空间网络Mamba-oil，结合物理先验分割SAR溢油。 | [#2018](https://github.com/thinson/RS-PaperClaw/issues/2018) |
| [20261224] How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling | Biswas Shammo, Md. Fahmid-Ul-Alam Juboraj, Md. Golam Rabiul Alam, Md. Ashraful Alam | BRAC University, Dhaka, Bangladesh | 量化调查噪声对卫星贫困制图时间差距的影响并界定标签噪声上限。 | [#2019](https://github.com/thinson/RS-PaperClaw/issues/2019) |
| [20261224] Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery | Li Wanyun, Xu Zipeng, Liu Shiquan, Yu Yifei, Wang Tengfei, Zhan Zongqian, Wang Xin | School of Geodesy and Geomatics, Wuhan University, Wuhan, 430079, China | 结合开放词汇分割与3D高斯泼溅，从无人机影像生成语义TDOM。 | [#2020](https://github.com/thinson/RS-PaperClaw/issues/2020) |
| [20261224] Identifying Tropical Cyclone Track Equations for the North Indian Ocean from Meteosat-7 Imagery and SINDy | Naimish Mani B, Kappagantula Ram Narayan | namely the position on which the satellite features are centred | 用Meteosat-7影像与SINDy从光流识别北印度洋热带气旋路径方程。 | [#2021](https://github.com/thinson/RS-PaperClaw/issues/2021) |
| [20261224] DeCoRF-Net: Depth Consistency Enhancement and Cross-Modal Residual Fusion for Small Object Detection in UAV Imagery | Bai Jinqi, Liu Chang, Zhang Haimiao, Shi Ligen, Xu Mohan, Qiu Jun | School of Computer, University of Beijing Information Science and Technology, Beijing, China；School of Computer Science, University of Inner Mongolia, Inner Mongolia, China | DeCoRF-Net通过深度一致性增强与跨模态残差融合检测无人机小目标。 | [#2022](https://github.com/thinson/RS-PaperClaw/issues/2022) |
| [20261224] Repeat-pass interferometry for geosynchronous SAR: InSAR capability assessment of the LuTan-4 mission | Wang Ke, Zhai Ruikang, Zhang Qingjun, Wang Zhibin, Chen Jian, Chen Weirong, Qin Yuxiao | School of Electronics and Information, Northwestern Polytechnical University；Department of Remote Sensing Satellite Systems, China Academy of Space Technology | 基于TLE数据评估陆探四号地球同步SAR重复轨道干涉能力。 | [#2023](https://github.com/thinson/RS-PaperClaw/issues/2023) |
| [20261224] An Onboard Earth-Observation Processing Chain on a Dual-DPU CubeSat Module | Bui Trong-An, Chen Wei-Ming, Chou Shu-Hung, Hsu Fang-Hao, Chang Tien-Yu, Lin Hsin-Piao, Chang Yang-Lang, Yang Shih-Hsuan | Institute of Aerospace and System Engineering；National Taipei University of Technology；Department of Electronic Engineering；Department of Electrical Engineering；Department of Computer Science | 在双DPU立方星模块上部署FPGA加速的星上对地观测处理链。 | [#2024](https://github.com/thinson/RS-PaperClaw/issues/2024) |
| [20261224] Maps as Claims: OpenMapTrust for Verifying Open Vector Maps Against Earth Observation Evidence | Sun Yuzhe, Dong Zhe, Jiang Haochen, Ma Yuchen, Liu Tianzhu, Gu Yanfeng | School of Electronics and Information Engineering, Harbin Institute of Technology, 92 West Dazhi Street, Nangang District, Harbin, China ( | 提出OpenMapTrust，用对地观测证据对象级验证开放矢量地图。 | [#2025](https://github.com/thinson/RS-PaperClaw/issues/2025) |
| [20261224] InstructCD: A Unified Instruction-Following Frameworkfor Remote Sensing Change Detection | Wang Haoran, Yang Xu, Yao Jing, Zhang Yang, Chen Zhengchao | State Key Laboratory of Remote Sensing and Digital Earth；Aerospace Information Research Institute, Chinese Academy of Sciences, Beijing 100101, China；University of Chinese Academy of Sciences, Beijing 100049, China；The Hong Kong University of Science and Technology (Guangzhou), Guangzhou 511453, China | InstructCD以多模态大模型构建统一指令跟随遥感变化检测框架。 | [#2026](https://github.com/thinson/RS-PaperClaw/issues/2026) |
| [20261224] REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era | Dai Pengyu, Chen Hongruixuan, Song Jian, Broni-Bediako Clifford, Zheng Hao, Xuan Weihao, Chen Yuzeng, Xia Junshi, Yokoya Naoto | Graduate School of Frontier Sciences, The University of Tokyo, Kashiwa, 277-8561, Chiba, Japan | REGISTRAR用LLM智能体实现免训练多模态遥感影像配准。 | [#2027](https://github.com/thinson/RS-PaperClaw/issues/2027) |
| [20261224] VegBench: Evaluating the Ecological Resolution of Geospatial Models with Expert Field Surveys | Lauren E. Gillespie, Sierra Elena, Valencia Kevin, Wang Sherrie, Beery Sara | Massachusetts Institute of Technology；University of Michigan, Ann Arbor | VegBench以专家实地调查评估地理空间模型的生态分辨率。 | [#2028](https://github.com/thinson/RS-PaperClaw/issues/2028) |

## 🔎 观察

- 基础模型融合与智能体范式正从通用视觉向遥感专用任务渗透，但多依赖免训练或层选择策略。
- 数据偏差与标签噪声研究增多，提示遥感AI评测需更重视观测一致性与真实标签上限。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261224", "source": "api", "checked_at": "2026-12-25T04:40:41+00:00", "source_complete": true, "candidate_count": 21, "paper_count": 14} -->

---

# [20261223](./202612/20261223.md)
## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 5 篇。

今日研究聚焦遥感智能解译的鲁棒性与泛化能力：GEOID-Land构建泛欧季节鲁棒土地覆盖基准，DCSTD以退化条件蒸馏提升去雾性能，UAV-MapVQA评估基础模型跨无人机影像与矢量地图的定位问答，SPAR-GS利用语义先验优化卫星高斯泼溅重建，STS-CD通过时空语义因果去混淆增强无人机跟踪。整体呈现从单一任务精度向跨域、跨模态与因果建模演进的趋势。

## ✨ 今日亮点

- GEOID-Land提供泛欧季节鲁棒土地覆盖数据集与基准，推动跨季节泛化评估。
- DCSTD提出退化条件尺度过渡蒸馏，面向遥感图像去雾的教师学生框架。
- UAV-MapVQA构建无人机影像与矢量地图的实例到实体定位问答评测。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261223] GEOID-Land: a Pan-European Dataset and Benchmark for Season-Robust Land Cover Mapping | Barco Luca, Galatola Marco, Bragagnolo Andrea, Chiriaco Gaetano, Arnaudo Edoardo, Garza Paolo | Machine Intelligence and Data Science group (MINDS) of Department of Control and Computer Engineering (DAUIN), Politecnico di Torino, Corso Duca degli Abruzzi 24 | 发布泛欧GEOID-Land数据集与基准，面向季节鲁棒土地覆盖制图，基于Sentinel-2与语义分割。 | [#2009](https://github.com/thinson/RS-PaperClaw/issues/2009) |
| [20261223] DCSTD: Degradation-Conditioned Scale-Transition Distillation for Remote Sensing Image Dehazing | Wang Zitong, Li Jiahui, Li Xiulai, Wang Chengchao | Hainan University, Haikou 570228, China；Hainan Vocational University of Science and Technology, Haikou 571126, China | 提出DCSTD退化条件尺度过渡蒸馏方法，以教师学生框架提升遥感图像去雾性能。 | [#2010](https://github.com/thinson/RS-PaperClaw/issues/2010) |
| [20261223] UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps | Deng Zhiyun, Xing Shuo, Case Austin, Su Sichang, Liu Zeping, Cao Qian, Pang Yutian, Clarke John-Paul, Tu Zhengzhong, Mai Gengchen, Sentis Luis | University of Texas at Austin；Texas A\&M University；University of Georgia | 构建UAV-MapVQA基准，评估基础模型在无人机影像与矢量地图间的实例到实体定位问答。 | [#2011](https://github.com/thinson/RS-PaperClaw/issues/2011) |
| [20261223] SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting | Chakraborty Devjyoti, Rakandhiya D. Rachmanto, Sukma Zaki, In Kee Kim, Suchendra M. Bhandarkar, Ramaswamy Lakshmish, Deepak R. Mishra, Nancy K. O’Hare | School of Computing；Department of Geography 2；University of Georgia | 提出SPAR-GS语义先验引导表示分配，用于稀疏多时相卫星影像的高斯泼溅重建与DSM。 | [#2012](https://github.com/thinson/RS-PaperClaw/issues/2012) |
| [20261223] STS-CD: Spatio-Temporal Semantic Causal Deconfounding for UAV Tracking | Yao Rui, Fan Qiuli, Zhu Hancheng, Sun Kunyang, Li Xixi, Zhao Jiaqi, Zhou Yong | School of Computer Science and Technology / School of Artificial Intelligence, China University of Mining and Technology；Mine Digitization Engineering Research Center of the Ministry of Education, Xuzhou 221116, China；Jiangsu Provincial Industrial Technology Engineering Center for Intelligent Sensing and Emergency IoT in | 提出STS-CD时空语义因果去混淆方法，用于无人机跟踪中的身份保持与语义校准。 | [#2013](https://github.com/thinson/RS-PaperClaw/issues/2013) |

## 🔎 观察

- 今日工作多强调鲁棒性与泛化：季节变化、退化条件、跨模态地图与稀疏多时相成为共同挑战。
- 因果去混淆与语义先验被引入跟踪和重建，显示遥感AI正从数据驱动转向结构化先验约束。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261223", "source": "api", "checked_at": "2026-12-24T04:47:22+00:00", "source_complete": true, "candidate_count": 8, "paper_count": 5} -->

---

# [20261222](./202612/20261222.md)
## 📌 今日概况

今日共检索候选论文 11 篇；关键词+LLM 智能匹配遥感交叉论文 7 篇；最终纳入日报 7 篇。

今日研究聚焦遥感与视觉基础模型融合：跨视角观测聚合与城市建模基准、UAV到地图前馈定位、地理先验偏差因果干预、多MLLM模型合并评测、零调优开放词汇变化检测、任意分辨率语义变化识别及可控卫星数据合成。趋势显示，基准构建与模型合并成为评估多模态地球观测能力的关键，同时因果分析与几何约束被用于提升定位与变化检测的鲁棒性，合成数据则支撑城市语义三维重建。

## ✨ 今日亮点

- 跨视角观测聚合基准与UAV前馈定位推动几何对齐与城市建模。
- 因果干预揭示地理先验偏差，模型合并评测多MLLM地球观测能力。
- 零调优开放词汇变化检测与任意分辨率语义变化识别提升泛化性。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261222] What Lies Beyond Cross-View Correspondence? A Benchmark for Satellite-Ground Observation Aggregation and Urban Modeling | Xia Panwang, Wu Qiong, Huang Pufeng, Zhu Changjun, Liu Yi, Xiong Mingtao, Zheng Zhi, Zhang Yongjun, Wan Yi | Wuhan University；The Hong Kong Polytechnic University | 提出卫星-地面观测聚合基准，评估跨视角对应与城市建模能力。 | [#2001](https://github.com/thinson/RS-PaperClaw/issues/2001) |
| [20261222] R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization | Ye Yibin, Teng Xichao, Chen Shuo, Song Xiaokai, Yu Qifeng, Li Zhang | 原文作者栏未列出单位 | 利用栅格与射线几何实现UAV到地图的前馈视觉定位。 | [#2002](https://github.com/thinson/RS-PaperClaw/issues/2002) |
| [20261222] When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs | Kazoom Roie, Leifman George, Beryozkin Genady | Google Research | 通过因果引导与激活修补缓解遥感视觉语言模型的地理偏差。 | [#2003](https://github.com/thinson/RS-PaperClaw/issues/2003) |
| [20261222] Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing | Li Qingyu, Mou Lichao | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen), Shenzhen, China (；Data Science in Earth Observation, Technische Universität München (TUM), Munich, Germany ( | 基准评测多模态大模型合并用于综合地球观测的效果。 | [#2004](https://github.com/thinson/RS-PaperClaw/issues/2004) |
| [20261222] TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection | Yang Zongyu, Li Haitao, Yan Li, Yang Yi, Kong Haozhu, Gu Haiyan | Chinese Academy of Surveying and Mapping；School of Geodesy and Geomatics, Wuhan University | 自适应多轨验证实现零调优开放词汇遥感变化检测。 | [#2005](https://github.com/thinson/RS-PaperClaw/issues/2005) |
| [20261222] Identifying Semantic Changes Across Arbitrary Resolutions | Luo Yuan, Li Shutao, Sun Bin, Duan Puhong | School of Artificial Intelligence and Robotics；Hunan University, Changsha, China | 面向任意分辨率双时相影像的语义变化识别与融合方法。 | [#2006](https://github.com/thinson/RS-PaperClaw/issues/2006) |
| [20261222] SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction | Jiang Jun, Ma Yixuan, Zhang Weizhou, Liu Jiahui, Chang Chirui, Ye Fengyang, Yang Donglin, Qi Xiaojuan, Wang Xuguang | University of Hong Kong | 基于扩散模型可控合成卫星数据，支撑城市语义三维重建。 | [#2007](https://github.com/thinson/RS-PaperClaw/issues/2007) |

## 🔎 观察

- 基准与评测类工作增多，反映遥感多模态模型从单任务走向系统能力评估。
- 因果分析与几何约束被用于定位和变化检测，强调可解释性与鲁棒性。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261222", "source": "api", "checked_at": "2026-12-23T04:50:38+00:00", "source_complete": true, "candidate_count": 11, "paper_count": 7} -->

---
