# Daily Reports

最近三天日报（最新在前）：

# [20261205](./202612/20261205.md)
## 📌 今日概况

今日共检索候选论文 6 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日论文聚焦无人机与空间平台的感知与建模能力提升。空间态势感知方面，利用多星敏感器实现天基监视的可行性研究；无人机领域出现多机具身问答基准与动态空域4D语义占据生成基准，强调协同与动态环境理解；林业点云则提出体素熵用于高效单木树干检测。整体趋势体现为多平台协同、动态场景建模与轻量化高效算法的结合。

## ✨ 今日亮点

- 多星敏感器天基监视方案探索近赤道与太阳同步轨道可行性。
- 多无人机具身问答基准SwarmEQA推动户外协同理解评测。
- 动态空域4D语义占据基准面向无人机世界模型与6-DoF控制。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261205] Mission and Feasibility Study of Space-Based Surveillance using MOST: Multi-Observer Star-trackers | Ranaraja Sithija, Sean Keyuan Yeo, Srivastava Ankit, Shu Ting Goh, Veeravalli Bharadwaj, Sheral Crescent Tissera | National University of Singapore | 研究多观测者星敏感器用于天基空间目标监视的任务与可行性，分析近赤道和太阳同步轨道方案。 | [#1893](https://github.com/thinson/RS-PaperClaw/issues/1893) |
| [20261205] SwarmEQA: Multi-UAV Embodied Question Answering | Wu Maojia, Zhang Bairong, Yu Hangzheng, Wu Qingle, Suo Wei, Zeng Zhenxuan, Liu Zetong, Wang Peng | School of Computer Science, Northwestern Polytechnical University, China | 提出SwarmEQA多无人机具身问答户外基准，基于AirSim仿真评估团队协同与环境理解能力。 | [#1894](https://github.com/thinson/RS-PaperClaw/issues/1894) |
| [20261205] Voxel Entropy for Efficient Individual Tree Stem Detection | Karlauskas Kasparas, Treigys Povilas | Institute of Data Science and Digital Technologies, Vilnius University, LT-0841 Vilnius, Lithuania | 引入体素熵度量用于3D点云森林扫描中的高效单木树干检测，提升检测效率。 | [#1895](https://github.com/thinson/RS-PaperClaw/issues/1895) |
| [20261205] Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV | Nong Wenli, Zhou Mingkang, Zhou Wenzhuo, Zhang Yixin, Wang Lei, Wang Tianyu, Yao Yue | Xi'an Jiaotong University；Shandong University；Griffith University | 构建Dynamic Airspace基准，面向无人机4D语义占据生成与6-DoF控制的世界模型评测。 | [#1896](https://github.com/thinson/RS-PaperClaw/issues/1896) |

## 🔎 观察

- 无人机研究正从单机感知转向多机协同与动态环境建模，基准数据集成为推动具身智能评测的关键基础设施。
- 空间监视与林业点云均强调在资源受限条件下提升感知效率，轻量化与熵度量方法值得持续关注。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261205", "source": "api", "checked_at": "2026-12-08T04:31:51+00:00", "source_complete": true, "candidate_count": 6, "paper_count": 4} -->

---

# [20261204](./202612/20261204.md)
## 📌 今日概况

今日共检索候选论文 15 篇；关键词+LLM 智能匹配遥感交叉论文 11 篇；最终纳入日报 11 篇。

今日论文聚焦遥感多模态感知与基础模型应用。多光谱跟踪、光学-SAR融合检测与跨模态特征分解提升复杂场景鲁棒性；视觉语言模型向零样本地物分类、证据充分性判别与通用对地观测扩展；不确定性量化与免训练制图方法降低标注依赖；LLM智能体开始用于多卫星调度与高光谱修复规划，基准与评估体系同步推进。

## ✨ 今日亮点

- 多光谱与跨模态融合成为提升航空/光学-SAR感知鲁棒性的主线。
- 视觉语言模型向零样本分类、证据充分性判别与通用对地观测延伸。
- 免训练制图与不确定性量化方法着力降低遥感任务对标注的依赖。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261204] Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains | Leandro Di Bella, Mimassi Joseph, Denis Leon, Munteanu Adrian | IMEC, Kapeldreef 75, B- Leuven, Belgium. 2 Joseph Mimassi is with the Robotics and Autonomous Systems Lab, Royal Military Academy of Belgium (RMA), Brussels, Belgium | 提出光谱感知多目标跟踪方法，面向恶劣航空感知场景提升数据关联鲁棒性。 | [#1881](https://github.com/thinson/RS-PaperClaw/issues/1881) |
| [20261204] Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer | Patrick N. Hadinata, Crennen Zachary, Rodman R. Linn, Atchley Adam, Taciroglu Ertugrul | University of California, Los Angeles；Los Alamos National Laboratory；University of California, San Diego | 评估AlphaEarth基础模型用于树种分类，分析站点效应与标签迁移影响。 | [#1882](https://github.com/thinson/RS-PaperClaw/issues/1882) |
| [20261204] Sensing Downstream Uncertainty via Spectral-Adaptive Conformal Prediction | Luis Marchante Arjona, Bhattacharjee Protim, Jung Peter | the German Aerospace Center (DLR), Institute of Space Research, Berlin, Germany ( | 提出光谱自适应保形预测方法，量化遥感下游任务在分布偏移下的不确定性。 | [#1883](https://github.com/thinson/RS-PaperClaw/issues/1883) |
| [20261204] Dual Encoder Vision Language Model for Transductive Zero-shot Land Usage Classification | Panda Aditya, Usha K H, Hazra Vivekananda, S Laxmi, Rakshith K N | the CSIR National Institute of Data Science and AI, India | 构建双编码器视觉语言模型，实现直推式零样本土地利用分类。 | [#1884](https://github.com/thinson/RS-PaperClaw/issues/1884) |
| [20261204] Rethinking Drone-View Geo-Localization under Long-Term Temporal Drift | Liu Tao, Pang Youwei, Zuo Jiaming, Ren Kan, Zhao Xiaoqi | School of Electronic and Optical Engineering；Nanjing University of Science and Technology；College of Computing and Data Science；Nanyang Technological University | 重新审视长期时间漂移下的无人机视角地理定位，并构建多时相基准。 | [#1885](https://github.com/thinson/RS-PaperClaw/issues/1885) |
| [20261204] AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling | Yan Yu, Sun Ran, Zhang Chengxi, Wang Jihe | School of Aeronautics and Astronautics, Sun Yat-sen University；School of Aeronautics and Astronautics, Shenzhen Campus of Sun Yat-sen University；School of Optical-Electrical and Computer Engineering, University of Shanghai for Science and Technology；School of Internet of Things Engineering, Jiangnan University | 提出AgentEOS-Bench，用于评测LLM智能体在多卫星对地观测调度中的表现。 | [#1886](https://github.com/thinson/RS-PaperClaw/issues/1886) |
| [20261204] SHARP: A Self-Improving Hyperspectral Agent for Restoration and Planning | Wu Zhehui, Chen Yong, Huang He, Sheng Yu, He Wei, Yokoya Naoto | University of Tokyo；Jiangxi Normal University；Wuhan University | 提出自改进高光谱智能体SHARP，联合修复与规划并适配工具链应对复合退化。 | [#1887](https://github.com/thinson/RS-PaperClaw/issues/1887) |
| [20261204] Where Sight Ends, Silence Begins: CLEG, an Evidence-Sufficiency Discriminator for Vision-Language Models | Hu Yuxuan, Liang Haojian, Wang Hao, Liu Xinyi, Zhou Zijun, Wang Shaohua | Aerospace Information Research Institute, Chinese Academy of Sciences (aircas.ac.cn) - CN；Wuhan University (whu.edu.cn) - CN；China University of Geoscience Beijing (cugb.edu.cn) - CN；Tsinghua University (thu.edu.cn) - CN | 提出CLEG证据充分性判别器，识别视觉语言模型在遮挡与空间推理下的证据不足。 | [#1888](https://github.com/thinson/RS-PaperClaw/issues/1888) |
| [20261204] F$^{2}$DFNet: Frequency Feature Decomposition and Fusion Network With Differential Feature Enhancement for Optical-SAR Oriented Object Detection | Zhang Guohui, Wu Wencong, Sun Hengyi, Yan Qingsen, Zhang Xiuwei | School of Computer Science, Northwestern Polytechnical University, and Xi'an ASN Technology Group Co., Ltd., Xi'an, China ( | 提出频率特征分解与差分增强网络，用于光学-SAR跨模态旋转目标检测。 | [#1889](https://github.com/thinson/RS-PaperClaw/issues/1889) |
| [20261204] COIN: Training-Free Remote-Sensing Mapping From a Few Labeled Regions via TabPFN In-Context Learning | Lu Sha, Liu Jixue, Liu Lin, Li Jiuyong, Smith Kaylen, Peters Stefan | Adelaide University, Adelaide, SA, Australia | 利用TabPFN上下文学习，从少量标注区域实现免训练遥感制图。 | [#1890](https://github.com/thinson/RS-PaperClaw/issues/1890) |
| [20261204] Generalist VLMs Are (Almost) Natural Earth Observers | Avogaro Niccolo, Selk Adrian, Mi Li, Blumenstiel Benedikt, Schindler Konrad, Rigotti Mattia | IBM Research | 评估通用视觉语言模型作为自然对地观测器的能力，涉及地理空间编码与RGB重投影。 | [#1891](https://github.com/thinson/RS-PaperClaw/issues/1891) |

## 🔎 观察

- 多篇工作围绕跨模态与多时相信息融合展开，显示遥感感知正从单源静态向多源动态鲁棒性演进。
- 基础模型与智能体方法密集出现，但评估基准和标签迁移问题仍是落地关键制约。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261204", "source": "api", "checked_at": "2026-12-07T04:31:16+00:00", "source_complete": true, "candidate_count": 15, "paper_count": 11} -->

---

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
