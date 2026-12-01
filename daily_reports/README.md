# Daily Reports

最近三天日报（最新在前）：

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

# [20261127](./202611/20261127.md)
## 📌 今日概况

今日共检索候选论文 7 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 5 篇。

今日论文聚焦遥感智能解译的开放性与鲁棒性。一方面，开放词汇分割成为热点，两篇工作分别通过图像自适应配置与短语选择校正提升模型对未知类别的泛化能力；另一方面，跨模态指代分割与热红外域泛化检测分别从多模态信息传播和辐射变化感知角度增强模型适应性。此外，高光谱卫星星座在轨定标工作关注多星协同辐射一致性，体现了遥感数据质量保障与智能解译并重的研究格局。

## ✨ 今日亮点

- 开放词汇分割研究活跃，两篇论文分别从配置自适应与短语校正切入提升泛化性。
- 热红外车辆检测引入辐射变化感知的域泛化方法，增强跨场景鲁棒性。
- 高光谱星座在轨定标关注多星辐射一致性，支撑协同观测数据质量。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261127] In-orbit Intra-calibration of a Hyperspectral Satellite Constellation | Alinejad Aria, Cameron L. Penne, Dennis D. Langer, Berg Simen, Marie B. Henriksen, P. S. Vishnu, Birkeland Roger, Tor Arne Johansen, Joseph L. Garrett | Department of Engineering Cybernetics, Norwegian University of Science and Technology (NTNU), Trondheim, Norway；Department of Marine Technology, Norwegian University of Science and Technology (NTNU), Trondheim, Norway；Department of Electronic Systems, Norwegian University of Science and Technology (NTNU), Trondheim, Norway | 面向高光谱卫星星座提出在轨内部定标方法，利用星间观测实现辐射一致性校正。 | [#1821](https://github.com/thinson/RS-PaperClaw/issues/1821) |
| [20261127] AdaSeg: Image-Adaptive Configuration for Open-Vocabulary Remote Sensing Semantic Segmentation | Meng Shijun, Zhang Shiwei, He Yuhang, Ke Wei | Xi'an Jiaotong University, School of Software Engineering；University of Electronic Science and Technology of China, Institute of Intelligent Computing；Xi'an Jiaotong University, College of Artificial Intelligence | 提出AdaSeg，通过图像自适应配置策略提升开放词汇遥感语义分割的泛化能力。 | [#1822](https://github.com/thinson/RS-PaperClaw/issues/1822) |
| [20261127] IRadiDINO: Radiometric Variation-Aware Domain Generalization for Aerial Thermal Infrared Vehicle Detection | Cao Mengjie, Hui Bingwei, Sun Zhongzhen, Shao Zhenfeng, Zhan Ronghui | the ATR Key Laboratory, College of Electronic Science and Technology, National University of Defense Technology, Changsha, China (；State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan University, Wuhan, China ( | 提出IRadiDINO，感知辐射变化实现域泛化，用于无人机热红外车辆检测。 | [#1823](https://github.com/thinson/RS-PaperClaw/issues/1823) |
| [20261127] CMPF:Cross-modal Progressive Filtering for Referring Remote Sensing Image Segmentation | Zhang Yan, Gao LiangKe, Luo RunFeng, Yuan Lin, Li Boyuan, Gao Xinbo | School of Computer Science and Technology, Chongqing University of Posts and Telecommunications, Chongqing, China；State Key Laboratory of Integrated Service Networks；the China North Vehicle Research Institute, Beijing, China；School of Artificial Intelligence, Xidian University, Xi'an, China, and the | 提出跨模态渐进过滤框架CMPF，用于指代遥感图像分割中的多模态信息传播。 | [#1824](https://github.com/thinson/RS-PaperClaw/issues/1824) |
| [20261127] PhraseSAM: Phrase Selection and Class Correction for Open-Vocabulary Remote Sensing Segmentation | Zhu Zining, Yang Shukai, Li Haoxuan, Sun Yi, Ba Junbo, Zhang Xiuwei | School of Computer Science and Engineering, Northwestern Polytechnical University, Xi'an, China ( | 提出PhraseSAM，通过短语选择与类别校正改进开放词汇遥感分割性能。 | [#1825](https://github.com/thinson/RS-PaperClaw/issues/1825) |

## 🔎 观察

- 开放词汇分割成为今日焦点，两篇工作均试图降低对闭集类别的依赖，反映遥感解译向开放场景迁移的趋势。
- 定标与检测研究均强调跨条件一致性，表明辐射/域变化下的鲁棒性正成为遥感模型落地的关键约束。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261127", "source": "api", "checked_at": "2026-11-30T05:20:26+00:00", "source_complete": true, "candidate_count": 7, "paper_count": 5} -->

---

# [20261126](./202611/20261126.md)
## 📌 今日概况

今日共检索候选论文 19 篇；关键词+LLM 智能匹配遥感交叉论文 11 篇；最终纳入日报 11 篇。

今日研究呈现多模态融合与基础模型并进态势。卫星观测因果校正、传感器无关基础模型、几何感知表征学习等方向受到关注；超高分遥感VQA与推理分割强调高效区域选择与token压缩；灾害理解、云去除等任务注重多模态语义对齐与证据可信度分析。整体趋势显示，遥感AI正从单一任务模型向可迁移、可解释的统一框架演进。

## ✨ 今日亮点

- 因果校正与传感器无关基础模型成为预报与表征学习新焦点
- 超高分遥感VQA与推理分割强调免训练区域选择与token压缩
- 多模态融合从语义对齐延伸至证据可信度与几何感知

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261126] AIFS--TCSAT: Causal Forecast Corrections from Intermittent Satellite Observations | Nath Pritthijit | Department of Applied Mathematics and Theoretical Physics, University of Cambridge | 提出AIFS-TCSAT，利用间歇卫星观测对热带气旋预报进行因果校正，提升强度预报能力。 | [#1809](https://github.com/thinson/RS-PaperClaw/issues/1809) |
| [20261126] MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series | Tim G. Zhou, Fuller Anthony, Ma Avery, Pleiss Geoff, Shelhamer Evan | University of British Columbia；Vector Institute | MiSTR通过自适应混合时空分辨率，实现卫星图像时间序列的高效Transformer计算。 | [#1810](https://github.com/thinson/RS-PaperClaw/issues/1810) |
| [20261126] FocusEarth: Where to Look and What to Preserve for Ultra-High-Resolution Remote Sensing VQA | Sun Wanghao, Liu Nanqing, Sun Yu, Hu Zhanxuan, Ming Qi, Li Heng-Chao | School of Information Science and Technology, Yunnan Normal University, Kunming, China (；College of Computer Science, Beijing University of Technology, Beijing, China (；School of Information Science and Technology, Southwest Jiaotong University, Chengdu, China ( | FocusEarth以免训练框架为超高分遥感VQA选择区域并压缩视觉token，兼顾效率与精度。 | [#1811](https://github.com/thinson/RS-PaperClaw/issues/1811) |
| [20261126] GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains | Cheng Shufan, Shang Huatao, Yin Liang, Fang Jiaxuan, Wang Zequan, Liu Yitong | School of Information and Communication Engineering, Beijing University of Posts and Telecommunications, Beijing, China (；Beijing Institute of Radio Measurement, Beijing, China ( | GeoDINO构建几何感知统一框架，实现跨域多模态遥感语义分割的域泛化。 | [#1812](https://github.com/thinson/RS-PaperClaw/issues/1812) |
| [20261126] Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model | Bruno Sánchez-Andrade Nuño, Soumya Ranjan Mohanty, Wiesmann Daniel, Grimshaw Mason, Hammer Dan, Barrett Samuel, Klemmer Konstantin, Cohn Avery, Chen Laura | Legend AI；Development Seed；Clay；Ode | Clay v1.5发布传感器无关地球观测基础模型，基于掩码自编码器支持多源数据。 | [#1813](https://github.com/thinson/RS-PaperClaw/issues/1813) |
| [20261126] GeomSat: Learning Geometric-Aware Representations for Very High Resolution Satellite Imagery | Bou Xavier, Facciolo Gabriele, Ehret Thibaud | Université Paris-Saclay, CNRS；ENS Paris-Saclay, Centre Borelli, France；Institut Universitaire de France, France | GeomSat学习几何感知表征，用于甚高分辨率卫星影像的自监督预训练与高度估计。 | [#1814](https://github.com/thinson/RS-PaperClaw/issues/1814) |
| [20261126] ScatSPADE: Scattering-Aware Spatially-Adaptive Normalization for Optical-to-SAR Image Translation | Zhang Zhenghao, Wang Xinjie, Hui Binwei, Liu Jiyuan, Wang Wei | College of Electronic Science and Technology；National University of Defense Technology | ScatSPADE引入散射感知空间自适应归一化，提升光学到SAR图像翻译的物理一致性。 | [#1815](https://github.com/thinson/RS-PaperClaw/issues/1815) |
| [20261126] Luniris: A Support-Conditioned Multimodal Foundation Model for Lunar Remote Sensing | Ren Adam, Li Yuxuan, Li Jinhan, Qiu Huanzhang, Chen Zhisheng, Zhao Jinqi, Lu Zhong | China University of Mining and Technology, Xuzhou；University of Science and Technology of China；South China University of Technology | Luniris提出支撑条件多模态基础模型，面向月球遥感处理缺失数据与跨模态预训练。 | [#1816](https://github.com/thinson/RS-PaperClaw/issues/1816) |
| [20261126] GeoScope: What to Mask and What to Merge in Remote Sensing Reasoning Segmentation | Luo Yichang, Liu Shixiong, Wei Kan, Zhao Yan, Yang Boxiang, Wang Lei | Aerospace Information Research Institute, Chinese Academy of Sciences；University of Chinese Academy of Sciences；Peking University | GeoScope研究遥感推理分割中的掩码与合并策略，并构建GeoScope-Bench评测基准。 | [#1817](https://github.com/thinson/RS-PaperClaw/issues/1817) |
| [20261126] DisasterNexus: Bridging Multimodal Semantics and High-Resolution Bitemporal Representations for Unified Disaster Understanding | Luo Zheng, Shao Zhenfeng, Shu Hong, Hui Bingwei, Liu Bo | State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan University, Wuhan, China (；the Key Laboratory of Automatic Target Recognition, School of Electronic Science, National University of Defense Technology,, China | DisasterNexus融合多模态语义与高分辨率双时相表征，统一灾害理解与分割任务。 | [#1818](https://github.com/thinson/RS-PaperClaw/issues/1818) |
| [20261126] Interventional Analysis of Evidence Faithfulness in Generative Cloud Removal | Lu Yuxi, Li Kunqi, Li Zhidong, Huang Chenya, Wu Biao, Lan Qizhen, Chen Ronghao, Liang Bin | University of Technology Sydney；University of Texas Health Science Center at Houston | 对生成式云去除中的证据忠实性进行干预分析，评估SAR-光学融合的可信度。 | [#1819](https://github.com/thinson/RS-PaperClaw/issues/1819) |

## 🔎 观察

- 基础模型与因果校正方法并行发展，显示遥感AI在通用表征与任务特定推理两端同时深化。
- 多模态研究从简单融合转向物理感知与证据可信度分析，强调模型决策的可解释性。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261126", "source": "api", "checked_at": "2026-11-30T04:30:33+00:00", "source_complete": true, "candidate_count": 19, "paper_count": 11} -->

---
