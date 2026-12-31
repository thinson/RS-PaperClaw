# Daily Reports

最近三天日报（最新在前）：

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

# [20261228](./202612/20261228.md)
## 📌 今日概况

今日共检索候选论文 12 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究呈现三条主线：面向低轨卫星网络的遥感基础模型任务驱动协同推理，通过令牌合并降低星上计算与传输开销；跨域类增量分割中的双向知识巩固，强调无回放框架下的语义迁移；以及低轨观测的地表太阳辐照度估计与边缘端NDVI推理平台。整体看，研究从星上协同、持续学习到地面边缘部署，关注遥感智能在资源受限与跨域场景下的落地。

## ✨ 今日亮点

- 低轨卫星网络中的遥感基础模型协同推理，引入任务驱动与令牌合并。
- 跨域类增量分割提出双时间尺度知识巩固，采用无回放框架。
- GreenEdge构建模块化环境数据采集与NDVI边缘推理平台。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261228] Task-Driven Collaborative Inference for Remote Sensing Foundation Models in LEO Satellite Networks | Liang Wenyu, Fei Zesong, Wang Xinyi, Liu Peng, Zheng Zhong | School of Information and Electronics, Beijing Institute of Technology, Beijing, China ( | 面向低轨卫星网络，提出任务驱动的遥感基础模型协同推理框架，并以令牌合并降低开销。 | [#2040](https://github.com/thinson/RS-PaperClaw/issues/2040) |
| [20261228] Semantics Without Borders: Dual-Timescale Knowledge Consolidation for Bidirectional Cross-Domain Class-Incremental Segmentation | Shi Lulu, Shang Yaqi, Li Chunchao, Kang Xudong, Duan Puhong | Hunan University, China；Beijing Institute of Control Engineering, China | 针对双向跨域类增量分割，提出双时间尺度知识巩固的无回放框架。 | [#2041](https://github.com/thinson/RS-PaperClaw/issues/2041) |
| [20261228] HeLEOsat: Estimating Surface Solar Irradiance from Low-Earth Orbit Satellite Observations | Lot E. van Neerbos, Aragon Max, Gomez Jose, Paletta Quentin, Naylor Peter, Happich Johannes, Meyer Angela, Martin van Gijzen | Delft Institute of Applied Mathematics, Delft University of Technology, Delft, the Netherlands；Mines Paris, Université PSL, Centre Observation Impacts Energie (O.I.E.)；lab, ESRIN, European Space Agency, Frascati, Italy；Institute for Tropospheric Research, Leipzig, Germany；Department of Geoscience and Remote Sensing, Delft University of Technology, Delft, the Netherlands；School of Engineering and Computer Science, Bern University of Applied Sciences | 利用低轨卫星观测与Sentinel-2云检测，估计地表太阳辐照度并实现十米级制图。 | [#2042](https://github.com/thinson/RS-PaperClaw/issues/2042) |
| [20261228] GreenEdge: A Modular Platform for Environmental Data Collection and NDVI Edge Inferencing | Parikshit Singh Rathore, Mora Simone, Rathore Punit | Robert Bosch Centre for Cyber-Physical Systems (RBCCPS) \&；Centre for Infrastructure, Sustainable Transportation and Urban Planning (CiSTUP)；Indian Institute of Science, Bengaluru, India；Senseable City Lab, Massachusetts Institute of Technology, Cambridge, MA, USA；Dept. of Computer Science, Norwegian University of Science and Technology, Trondheim, Norway | GreenEdge是模块化平台，支持环境数据采集与NDVI边缘推理，面向物联网监测。 | [#2043](https://github.com/thinson/RS-PaperClaw/issues/2043) |

## 🔎 观察

- 星上协同推理与边缘NDVI平台并进，显示遥感智能正从云端向资源受限端侧迁移。
- 跨域增量分割强调无回放知识巩固，反映持续学习在遥感多源场景中的实用化需求。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261228", "source": "oai", "checked_at": "2026-12-29T12:58:04+00:00", "source_complete": true, "candidate_count": 12, "paper_count": 4} -->

---
