# Daily Reports

最近三天日报（最新在前）：

# [20261231](./202612/20261231.md)
## 📌 今日概况

今日共检索候选论文 11 篇；关键词+LLM 智能匹配遥感交叉论文 6 篇；最终纳入日报 5 篇。

今日研究聚焦遥感图像分割与定位的鲁棒性提升。单极化SAR土地覆盖分割关注长尾分布下的稀有类别识别；低空无人机指代分割引入全局-局部证据融合与关系感知校正；GNSS拒止场景下，卫星图像辅助边缘视觉定位与分类引导层次化视觉位置识别成为热点；目标检测方面，浅层特征注入被用于密集小目标检测。整体呈现多模态融合、层次化推理与边缘部署的趋势。

## ✨ 今日亮点

- 单极化SAR长尾分割关注稀有类别，提升土地覆盖识别均衡性。
- 低空指代分割融合全局局部证据，关系感知残差校正增强定位。
- GNSS拒止定位结合卫星图像与层次化识别，边缘部署受关注。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261231] Long-Tailed Land-Cover Segmentation in Single-Polarization SAR Imagery | Caglayan Ali, Imamoglu Nevrez, Kataoka Hirokatsu, Kouyama Toru, Demir Begum | National Institute of Advanced Industrial Science and Technology (AIST), Tokyo, Japan；Technische Universität Berlin, Berlin, Germany；Visual Geometry Group (VGG), University of Oxford, Oxford, United Kingdom | 针对单极化SAR土地覆盖分割的长尾问题，提出稀有类别识别方法，提升类别均衡性。 | [#2056](https://github.com/thinson/RS-PaperClaw/issues/2056) |
| [20261231] FRAC: Global-Local Evidence Fusion With Relation-Aware Signed Residual Correction for Low-Altitude Referring Remote Sensing Image Segmentation | Peng Huaiyuan, Wang Bimei, Zhao Jingwen, Ma Wenjun | School of Information Science and Engineering, Lanzhou University, Lanzhou, China | 面向低空无人机指代分割，融合全局局部证据并引入关系感知符号残差校正。 | [#2057](https://github.com/thinson/RS-PaperClaw/issues/2057) |
| [20261231] EdgeVPS: A Satellite-Image-Aided Edge Visual Positioning System for GNSS-Denied Flight | Li Chunyu, Wang Haolong, Chen Chao, Liu Junhui, Jiang Jiaqi, Shan Jiayuan, Wang Jianan, Meng Ziyang | School of Aerospace Engineering, Beijing Institute of Technology, Beijing, China；State Key Laboratory of Precision Measurement Technology and Instruments, Department of Precision Instrument, Tsinghua University, Beijing, China | 构建卫星图像辅助的边缘视觉定位系统，用于GNSS拒止飞行，含鱼眼相机与蒸馏。 | [#2058](https://github.com/thinson/RS-PaperClaw/issues/2058) |
| [20261231] SFI-YOLO: Shallow Feature Injection for Detecting Closely Spaced Objects in Remote Sensing Imagery | Li Muyang | School of Remote Sensing and Information Engineering, Wuhan University, Wuhan, China ( | 提出SFI-YOLO，通过浅层特征注入增强遥感图像中密集小目标的检测能力。 | [#2059](https://github.com/thinson/RS-PaperClaw/issues/2059) |
| [20261231] Classification-Guided Hierarchical Visual Place Recognition for Large-Scale Aerial Localization | Shao Xingyu, Chen Chao, Sun Liangzheng, He Mengfan, Li Minglei, Li Chunyu, Meng Ziyang | 原文作者栏未列出单位 | 采用分类引导的层次化视觉位置识别，支持大规模航空定位与GNSS拒止环境。 | [#2060](https://github.com/thinson/RS-PaperClaw/issues/2060) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| Keypoint Matching on Multispectral Images with Rotation Equivariant Feature Representation | [2612.49667v1](https://arxiv.org/abs/2612.49667v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 分割与定位研究普遍强调长尾、拒止等受限场景，鲁棒性成为核心诉求。
- 多篇工作采用层次化索引与证据融合，反映遥感AI向结构化推理演进。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261231", "source": "api", "checked_at": "2027-01-01T04:35:17+00:00", "source_complete": true, "candidate_count": 11, "paper_count": 5, "partial": true, "skipped_arxiv_ids": ["2612.49667v1"]} -->

---

# [20261230](./202612/20261230.md)
## 📌 今日概况

今日共检索候选论文 12 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究呈现三条主线：一是InSAR时序处理中的网络设计优化，通过图方法改进SBAS配对选择；二是遥感基础模型与知识蒸馏，探索无专家标签下的卫星影像分类及月球表面通用模型构建；三是高光谱图像恢复，结合自监督变分扩散与张量建模提升重建质量。整体趋势显示，遥感AI正从单一任务模型向基础模型、自监督学习和跨域泛化方向演进，同时注重物理约束与数据效率。

## ✨ 今日亮点

- 图方法优化SBAS InSAR配对选择，提升时序干涉网络设计效率。
- 视觉语言模型蒸馏至卫星分类器，无需专家标签实现零样本迁移。
- Moonward构建月球表面通用基础模型，融合多源数据与撞击坑识别。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261230] Graph-Based Pair Selection for SBAS InSAR Time Series | Rouet-Leduc Bertrand, Hulbert Claudia | the Disaster Prevention Research Institute, Kyoto University, Kyoto, Japan | 提出基于图的配对选择方法，优化SBAS InSAR时序干涉网络设计，提升相干性与处理效率。 | [#2051](https://github.com/thinson/RS-PaperClaw/issues/2051) |
| [20261230] Distilling vision-language models into satellite classifiers without expert labels as training targets | Rouet-Leduc Bertrand, Hulbert Claudia | Kyoto University | 将视觉语言模型知识蒸馏至卫星影像分类器，无需专家标注即可实现零样本遥感分类。 | [#2052](https://github.com/thinson/RS-PaperClaw/issues/2052) |
| [20261230] Moonward: Toward a Versatile Foundation Model for Understanding the Moon's Surface | Xu Fang, Sun Ao, Xu Zhiang, Fu Huijin, Wang Ming, Xia Gui-Song | School of Artificial Intelligence, Wuhan University, Wuhan,, China ( | Moonward构建月球表面通用基础模型，整合多源遥感数据并支持撞击坑等任务理解。 | [#2053](https://github.com/thinson/RS-PaperClaw/issues/2053) |
| [20261230] Self-Supervised Variational Diffusion with Temporal Tucker Modeling for Hyperspectral Image Restoration | Pang Li, Liu Suyuan, Meng Deyu, Cao Xiangyong | Xi'an Jiaotong University, China | 结合自监督变分扩散与时间Tucker建模，实现高光谱图像恢复的概率化建模与质量提升。 | [#2054](https://github.com/thinson/RS-PaperClaw/issues/2054) |

## 🔎 观察

- InSAR与高光谱恢复均强调物理建模与数据驱动结合，显示遥感AI对可解释性与概率建模的重视上升。
- 基础模型与知识蒸馏并行推进，表明遥感领域正探索低标注成本下的跨任务泛化与领域适配路径。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261230", "source": "oai", "checked_at": "2026-12-31T04:31:57+00:00", "source_complete": true, "candidate_count": 12, "paper_count": 4} -->

---

# [20261229](./202612/20261229.md)
## 📌 今日概况

今日共检索候选论文 11 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 5 篇。

今日研究聚焦遥感深度学习中的泛化与标签效率问题。Landsat-LeJEPA探索自监督时序表征以支持历史土地覆盖制图；可逆解耦网络用于卫星变化检测的数据增强；热带气旋转向检测结合红外卫星时序与ResNet50；SlumMapVisionBR发布中分辨率贫民窟制图数据集；无人机单目高度估计评估跨飞行会话泛化。整体呈现从模型设计转向跨时相、跨场景鲁棒性验证的趋势，数据集与标签策略成为关键支撑。

## ✨ 今日亮点

- Landsat-LeJEPA以自监督时序表征提升历史土地覆盖制图的跨期泛化能力。
- 可逆解耦网络通过潜空间分解实现卫星变化检测的标签高效数据增强。
- SlumMapVisionBR提供中分辨率卫星影像贫民窟制图数据集，支撑深度学习基准。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261229] Landsat-LeJEPA: Temporal Generalization for Historical Land Cover Mapping with Contemporary Reference Data | Yang Tackang, Ryu Youngryel, Jeong Sungchan, Choi Changhyun, Choi Wonseok, Lee Jooseo, Jo Seongwoo, Kwon Ryoungseob | Interdisciplinary Program in Landscape Architecture, Seoul National University, Seoul, Republic of Korea；Integrated Major in Smart City Global Convergence, Seoul National University, Seoul, Republic of Korea；Department of Landscape Architecture and Rural Systems Engineering, Seoul National University, Seoul；Research Institute of Agriculture and Life Sciences, Seoul National University, Seoul, Republic of Korea；NASA Postdoctoral Program Fellow, NASA Ames Research Center, Moffett Field, CA, USA；Earth Science Division, NASA Ames Research Center, Moffett Field, CA, USA；Department of Landscape Architecture and Rural Systems Engineering, Seoul National；University, Seoul 08826, Republic of Korea | 提出Landsat-LeJEPA，利用自监督时序表征与当代参考数据实现历史土地覆盖制图的时序泛化。 | [#2045](https://github.com/thinson/RS-PaperClaw/issues/2045) |
| [20261229] Augmented Satellite Image Change Detection with Disentangled Invertible Networks | Sahbi Hichem | Sorbonne University, CNRS, LIP6, F-75005, Paris, France | 构建解耦可逆神经网络，在潜空间分解中增强卫星影像变化检测，面向标签高效学习。 | [#2046](https://github.com/thinson/RS-PaperClaw/issues/2046) |
| [20261229] Tropical Cyclone Recurving Detection Using Deep Learning | Niladri B. Puhan, Kumar Hemant, P. S. Raghava Reddy, Pattnaik Sandeep, Bansal Smarth | School of Electrical and Computer Sciences；School of Earth, Ocean and Climate Sciences；Indian Institute of Technology Bhubaneswar, Odisha, India；cyclone recurving events from cyclone-centred infrared satellite | 基于气旋中心红外卫星影像与ResNet50，检测热带气旋转向事件并处理时序异常。 | [#2047](https://github.com/thinson/RS-PaperClaw/issues/2047) |
| [20261229] SlumMapVisionBR: A Dataset for Mapping Slums with Medium-Resolution Satellite Imagery | Mattos Agatha, Bertolotto Michela, McArdle Gavin | School of Computer Science, University College Dublin, Dublin, Ireland | 发布SlumMapVisionBR数据集，面向中分辨率卫星影像的贫民窟制图与机器学习评估。 | [#2048](https://github.com/thinson/RS-PaperClaw/issues/2048) |
| [20261229] Generalisation of monocular altitude estimation from nadir UAV images across flight sessions: an evaluation with laser rangefinder labels | Ahmet Ertuğrul Arık | Department of Information Systems and Technologies, Cappadocia University, 50420 | 评估单目高度估计模型在无人机天底影像跨飞行会话的泛化性，采用激光测距标签。 | [#2049](https://github.com/thinson/RS-PaperClaw/issues/2049) |

## 🔎 观察

- 自监督与解耦表征成为提升遥感模型跨时相、跨会话泛化的主要技术路径，减少对密集标签依赖。
- 数据集建设与标签策略（当代参考、激光测距）正成为验证泛化能力的基础设施，推动可复现评估。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261229", "source": "oai", "checked_at": "2026-12-30T04:34:43+00:00", "source_complete": true, "candidate_count": 11, "paper_count": 5} -->

---
