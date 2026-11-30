# Daily Reports

最近三天日报（最新在前）：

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

# [20261125](./202611/20261125.md)
## 📌 今日概况

今日共检索候选论文 18 篇；关键词+LLM 智能匹配遥感交叉论文 8 篇；最终纳入日报 8 篇。

今日研究围绕遥感基础模型与域适应展开，涵盖SAR海事感知、多模态大模型蒸馏、农业制图可解释性及地理空间模型评估工具。同时，SAR图像配准与去斑可解释性、建筑损毁跨事件迁移、大场景正射影像生成等方向亦有推进，整体呈现从模型能力构建向评估、解释与鲁棒应用延伸的趋势。

## ✨ 今日亮点

- SAR与基础模型结合用于海事感知，探索潜空间表征的域内应用。
- 提出地理空间基础模型评估工具，推动模型比较的标准化与可复现。
- 关注SAR斑噪的神经元级可解释性，为模型鲁棒性分析提供新视角。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261125] Enhancing Maritime Domain Awareness using Latent Space Representations | Vinge Rikard, Miguel A. Belenguer-Plomer, Wittmann Isabelle, Dumitru Octavian, Lazzarini Michele, Albani Sergio, Conrad M Albrecht | Earth Observation Center, German Aerospace Center (DLR), Germany；European Union Satellite Centre (SatCen)；Department of Physics, Oxford University, United Kingdom | 利用潜空间表征增强海事态势感知，结合Sentinel-1 SAR与TerraMind模型探索应用。 | [#1800](https://github.com/thinson/RS-PaperClaw/issues/1800) |
| [20261125] Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing | Luo Yichang, Zhu Hourun, Liu Shixiong, Wei Kan, Liang Shi, Zhang Yidan, Wang Lei | Aerospace Information Research Institute, Chinese Academy of Sciences；University of Chinese Academy of Sciences；Beijing Institute of Technology；Huazhong University of Science and Technology | 提出 grounded on-policy 蒸馏方法，提升遥感多模态大模型的空间上下文理解能力。 | [#1801](https://github.com/thinson/RS-PaperClaw/issues/1801) |
| [20261125] Assessing the Physical Interpretability of AlphaEarth Foundation Embeddings Through Multi-Sensor Satellite Time-Series Benchmarking for Agricultural Mapping | El Houcine El Moussaoui, Chouaib El Hachimi, Khabba Saïd, Belaqziz Salwa, Bouchra Ait Hssaine, Lahrouni Abderrahman, Er-Raki Salah, Chehbouni Abdelghani | LMFE, Department of Physics, Faculty of Sciences Semlalia, Cadi Ayyad University, Marrakesh, Morocco；JC STEM Lab of Earth Observations, Department of Land Surveying and Geospatial Science, The Hong Kong；Polytechnic University, Hung Hom, Kowloon, Hong Kong；Research Centre for Artificial Intelligence in Geomatics, The Hong Kong Polytechnic University, Hung Hom；Center for Remote Sensing Applications, Mohammed VI Polytechnic University, Benguerir, Morocco；LabSIV Laboratory, Faculty of Science, Department of Computer Science, Ibn Zohr University, Agadir, Morocco；Laboratory of Excellence in Agrobiotechnology and Bioengineering, Center of Agrobiotechnology and；Bioengineering, Faculty of Sciences and Techniques, Cadi Ayyad University, Marrakesh, Morocco | 通过多传感器时序基准评估AlphaEarth基础嵌入的物理可解释性，面向农业制图。 | [#1802](https://github.com/thinson/RS-PaperClaw/issues/1802) |
| [20261125] geo-eval-harness: An Evaluation Harness for Geospatial Foundation Models | Lehmann Nils, Robinson Caleb, Corley Isaac, Marcus Jennifer, Becker-Reshef Inbal, Juan M. Lavista Ferres, Kerner Hannah | Microsoft AI for Good Research Lab；Arizona State University | 发布geo-eval-harness评估工具，支持地理空间基础模型的标准化分割性能比较。 | [#1803](https://github.com/thinson/RS-PaperClaw/issues/1803) |
| [20261125] Tortho-Gaussian++: Suppressing Geometric Drift and Floaters for Robust Gravity-Aligned TDOM Generation in Large-Scale Aerial Scenes | Wang Xiang, Wang Xin, Zhan Zongqian | aSchool of Geodesy and Geomatics, Wuhan University, Wuhan, 430079, Hubei, China；LAB-whu/Tortho-Gaussian-PlusPlus/ | 改进Tortho-Gaussian++，抑制几何漂移与浮点伪影，实现大场景重力对齐TDOM生成。 | [#1804](https://github.com/thinson/RS-PaperClaw/issues/1804) |
| [20261125] Bridging Transferability and Discriminability via Positive-Unlabeled Domain Adaptation for Building Damage Mapping Across Disaster Events | Wang Qirui, Zhao Hengwei, Yang Xiaoshu, Li Jingtao, Li Bo, Popescu Sorin, Feagin Rusty, Jiao Wenzhe | Department of Ecology and Conservation Biology, Texas A\&M University；Department of Computer Science, Rice University；Department of Computer Science and Technology, University of Cambridge；Department of Civil \& Environmental Engineering, Texas A\&M University | 基于正-无标签域适应方法，跨灾害事件实现建筑损毁制图的迁移性与判别性平衡。 | [#1805](https://github.com/thinson/RS-PaperClaw/issues/1805) |
| [20261125] MOVR-SAR: A Multi-resolution SAR Registration Dataset under Orbit-crossing and View-variant Imaging Differences | Pu Yuchi, Qi Bosong, Shi Pengcheng, Li Jiayuan | School of Remote Sensing and Information Engineering, Wuhan University；Hubei Luojia Laboratory | 构建MOVR-SAR多分辨率SAR配准数据集，覆盖轨道交叉与视角变化成像差异。 | [#1806](https://github.com/thinson/RS-PaperClaw/issues/1806) |
| [20261125] Interpreting Speckle Effects Through Neuron Interventions | Shubham K. Singh, Krishna Hare | Tufts University; 2 University of Texas at Austin | 通过神经元干预解释SAR模型中的斑噪效应，揭示噪声对网络表征的影响机制。 | [#1807](https://github.com/thinson/RS-PaperClaw/issues/1807) |

## 🔎 观察

- 基础模型评估与可解释性成为今日焦点，反映社区从追求性能转向关注模型可信度与物理一致性。
- SAR相关研究覆盖感知、配准与去斑解释，显示SAR数据处理链条正被系统性地重新审视与增强。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261125", "source": "api", "checked_at": "2026-11-26T04:30:54+00:00", "source_complete": true, "candidate_count": 18, "paper_count": 8} -->

---

# [20261124](./202611/20261124.md)
## 📌 今日概况

今日共检索候选论文 18 篇；关键词+LLM 智能匹配遥感交叉论文 8 篇；最终纳入日报 8 篇。

今日研究聚焦视觉语言模型与遥感任务的深度结合，涵盖建筑损毁评估、灾害时序定位与开放词汇分割，强调实例自适应与多粒度监督。同时，全色锐化领域出现基础重构与测试时参数选择新思路，超分辨助力小目标检测。零样本云分割能力边界得到系统评估，遥感与机器学习结合拓展至浸出金属危害制图。整体呈现从静态语义向动态自适应、从封闭类别向开放词汇演进的趋势。

## ✨ 今日亮点

- 视觉语言对齐从静态语义转向实例自适应，提升建筑损毁评估精细化水平。
- 全色锐化研究反思基础设定，并探索测试时实例级参数选择策略。
- 零样本开放词汇云分割能力与局限获系统评估，推动可靠应用边界认知。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261124] Beyond Static Semantics: Instance-Adaptive Vision-Language Alignment for Building Damage Assessment | Yin Hang, Li Jiepan, Chen Hongruixuan, Yang Guangyi, He Wei | School of Electronic Information, Wuhan University；LIESMARS, Wuhan University；University of Tokyo | 提出实例自适应视觉语言对齐方法，突破静态语义限制，提升双时相建筑损毁评估精度。 | [#1791](https://github.com/thinson/RS-PaperClaw/issues/1791) |
| [20261124] Change the Base, Change the Game: Rethinking Pan-sharpening | Do Jeonghyeok, Youk Geunhyuk, Kim Munchurl | KAIST | 重新审视全色锐化的基础设定，提出改变基座以革新融合性能的研究视角。 | [#1792](https://github.com/thinson/RS-PaperClaw/issues/1792) |
| [20261124] Beyond Before-and-After Images: Evaluating Temporal Grounding in a Lightweight VLM for Disaster Assessment | Garg Shubh, Arora Pratham, Ghosh Debabrata | Thapar Institute of Engineering \& Technology | 评估轻量视觉语言模型在灾害评估中的时序定位能力，超越简单前后图像对比。 | [#1793](https://github.com/thinson/RS-PaperClaw/issues/1793) |
| [20261124] Adaptive and Detection-Aware Super-Resolution for Small Object Detection | Luncanu Cezica-Elena, Spînu Stelian | the Faculty of Information Systems and Cyber Security, Military Technical Academy “Ferdinand I”, Bucharest, Romania ( | 设计自适应且检测感知的超分辨率方法，针对小目标检测提升特征表达。 | [#1794](https://github.com/thinson/RS-PaperClaw/issues/1794) |
| [20261124] Which Parameters to Update? An Instance-Specific Adaptation Framework for Real-World Pansharpening | Xiao Jin-Liang, Deng Liang-Jian, Zhang Yu-Xuan, Meng Hua, Zhou Zhengchun | Southwest Jiaotong University, Chengdu, China；University of Electronic Science and Technology of China, Chengdu, China | 面向真实全色锐化提出实例特定参数选择框架，实现测试时自适应更新。 | [#1795](https://github.com/thinson/RS-PaperClaw/issues/1795) |
| [20261124] An Integrated Remote Sensing and Machine Learning Framework for Mapping Hazard Associated with Leached Metals | Karim Salman, Nojabaei Bahareh, Foroutan Hosein | Department of Mining & Minerals Engineering, Virginia Tech, Blacksburg, VA, USA；Department of Civil & Environmental Engineering, Virginia Tech, Blacksburg, VA, USA | 集成遥感与机器学习框架，用于浸出金属相关危害的制图与监测。 | [#1796](https://github.com/thinson/RS-PaperClaw/issues/1796) |
| [20261124] HS-OVSeg: Multi-Granularity Open-Vocabulary Semantic Segmentation in Remote Sensing via Heterogeneous Supervision | Huang Wei, Liu Chenying, Kang Xudong, Xiao Xiang Zhu | Technical University of Munich (TUM), Germany；Hunan University, China；School Playground | 利用异构监督实现遥感多粒度开放词汇语义分割，生成伪标签辅助学习。 | [#1797](https://github.com/thinson/RS-PaperClaw/issues/1797) |
| [20261124] On the Capabilities and Limitations of Zero-Shot Open-Vocabulary Cloud Segmentation | Sosa Jose, Gillet Thomas, Sleimi Rim, Abello Albert | Hydrosat | 系统评估零样本开放词汇云分割的能力与局限，揭示视觉语言模型适用边界。 | [#1798](https://github.com/thinson/RS-PaperClaw/issues/1798) |

## 🔎 观察

- 视觉语言模型在遥感中正从通用对齐走向实例级自适应，损毁评估与灾害定位成为验证新范式的重要场景。
- 全色锐化研究同时出现基础重构与测试时自适应两条路径，反映对真实场景泛化与部署灵活性的双重追求。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261124", "source": "oai", "checked_at": "2026-11-25T14:50:43+00:00", "source_complete": true, "candidate_count": 18, "paper_count": 8} -->

---
