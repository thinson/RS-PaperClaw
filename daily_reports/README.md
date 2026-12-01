# Daily Reports

最近三天日报（最新在前）：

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
