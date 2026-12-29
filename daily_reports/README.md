# Daily Reports

最近三天日报（最新在前）：

# [20261227](./202612/20261227.md)
## 📌 今日概况

今日共检索候选论文 3 篇；关键词+LLM 智能匹配遥感交叉论文 1 篇；最终纳入日报 1 篇。

今日候选仅一篇论文，聚焦遥感视觉语言理解的参数高效微调。该工作提出频率引导的低秩适配方法FreqRoute，将频域信息引入LoRA路由机制，以提升细粒度遥感场景下的视觉问答等任务表现。整体看，研究趋势指向在有限算力下增强遥感多模态模型的细粒度感知能力，频域先验与参数高效微调的融合成为值得关注的方向。

## ✨ 今日亮点

- 提出FreqRoute，将频率引导路由引入低秩适配，面向遥感视觉语言理解。
- 方法针对细粒度遥感场景，兼顾参数高效微调与频域先验利用。
- 由中科院空天信息创新研究院与航天工程大学合作完成。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261227] FreqRoute: Frequency-Guided Low-Rank Adaptation for Fine-Grained Remote Sensing Vision-Language Understanding | Li Jiahao, Li Xiaohe, Huang Jie, Zhang Kaixin, Fan Junhao, Wang Yiru, Fang Yuqiang, Wang Hong, Fan Zide | Aerospace Information Research Institute, Chinese Academy of Sciences, Beijing, China；Space Engineering University, Beijing, China | 提出频率引导的低秩适配FreqRoute，用于细粒度遥感视觉语言理解与视觉问答。 | [#2038](https://github.com/thinson/RS-PaperClaw/issues/2038) |

## 🔎 观察

- 频域先验与LoRA结合，或为遥感多模态微调提供轻量且细粒度的新路径。
- 候选仅一篇，尚难判断该方向热度，需更多实验对比与开源复现验证。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261227", "source": "oai", "checked_at": "2026-12-29T04:41:40+00:00", "source_complete": true, "candidate_count": 3, "paper_count": 1} -->

---

# [20261226](./202612/20261226.md)
## 📌 今日概况

今日共检索候选论文 7 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦于遥感数据生成与预测建模。一方面，利用地面激光雷达自动重建虚拟森林，服务于辐射传输模拟与合成数据生成；另一方面，提出月球神经高程模型，结合推扫式成像与严格传感器模型实现三维重建。此外，两篇工作围绕NDVI长期预测展开，分别采用时空Transformer与双尺度时序Transformer，强调自监督学习与季节动态建模，体现遥感时序预测向精细化、多尺度方向发展。

## ✨ 今日亮点

- 地面激光雷达自动重建虚拟森林，支撑辐射传输模拟与合成数据生成。
- 月球神经高程模型融合推扫成像与严格传感器模型，实现月面三维重建。
- 两篇NDVI预测工作分别采用时空Transformer与双尺度时序建模，强调季节动态。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261226] Automated virtual forest reconstruction from terrestrial lidar for radiative transfer simulation and synthetic data generation | Wouter A. J. Van den Broeck, Jennifer S. Adams, Castro Gabriel, Roberto O. Chávez, Cherlet Wout, Zane T. Cooper, Lopez Ignacio, Mönkkönen Pietari, Origo Niall, Calders Kim | Q-ForestLab, Department of Environment, Ghent University, Coupure Links 653；Remote Sensing Laboratories, Department of Geography, University of Zurich, Winterthurerstrasse 190, Zurich 8057, Switzerland；Laboratorio de Geo-Información y Percepción Remota, Instituto de Geografía, Pontificia Universidad Católica de Valparaíso；Instituto de Ecología y Biodiversidad, Santiago, Chile；Mathematics Research Centre, Faculty of Information Technology and Communication Sciences, Tampere University, Tampere | 基于地面激光雷达自动重建虚拟森林，用于辐射传输模拟与合成数据生成，涉及树木分割。 | [#2033](https://github.com/thinson/RS-PaperClaw/issues/2033) |
| [20261226] LNEM: Lunar Neural Elevation Model | Lee Suwan, Jo Ryeong Yim, Park Kibaek, Kim Dong-Gyu, Kim Eunhyeuk, Jeong Minsup, Chae Kyung Sim, Lee Seokju | KENTECH；KARI；KASI | 提出月球神经高程模型，结合推扫式成像与严格传感器模型，实现月面三维重建与神经渲染。 | [#2034](https://github.com/thinson/RS-PaperClaw/issues/2034) |
| [20261226] Spatio-Temporal Transformers For Long Term NDVI Prediction | Faran Ido, Nathan S. Netanyahu, Roitberg Elena, Shoshany Maxim, Kizel Fadi | Dept. of Computer Science and Artificial Intelligence, Bar-Ilan University, Ramat-Gan 5290002, Israel；Dept. of Computer Science, College of Law and Business, Ramat-Gan 5257346, Israel；Faculty of Civil and Environmental Engineering, Technion Israel Institute of Technology, Haifa 3200003, Israel | 利用时空Transformer与自监督学习，对卫星图像时间序列进行长期NDVI预测。 | [#2035](https://github.com/thinson/RS-PaperClaw/issues/2035) |
| [20261226] SeasonalViT: A Dual-Scale Temporal Transformer for NDVI Forecasting | Faran Ido, Nathan S. Netanyahu, Shoshany Maxim | Department of Computer Science and Artificial Intelligence, Bar-Ilan University, Ramat-Gan 5290002, Israel；Department of Computer Science, College of Law and Business, Ramat-Gan 5257346, Israel；Faculty of Civil and Environmental Engineering, Technion Israel Institute of Technology, Haifa 3200003, Israel | 提出SeasonalViT双尺度时序Transformer，面向植被动态进行NDVI预测，强调季节建模。 | [#2036](https://github.com/thinson/RS-PaperClaw/issues/2036) |

## 🔎 观察

- 合成数据生成与神经渲染正成为遥感三维重建的重要支撑，降低对真实标注的依赖。
- NDVI预测研究从单一时序模型转向多尺度与自监督结合，季节动态建模成为关键。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261226", "source": "oai", "checked_at": "2026-12-29T04:37:01+00:00", "source_complete": true, "candidate_count": 7, "paper_count": 4} -->

---

# [20261225](./202612/20261225.md)
## 📌 今日概况

今日共检索候选论文 12 篇；关键词+LLM 智能匹配遥感交叉论文 2 篇；最终纳入日报 2 篇。

今日两篇论文分别聚焦少样本遥感目标检测与地球观测视觉语言模型的自进化。前者提出PHIDet，通过剖面引导的注意力头干预提升GroundingDINO在少样本场景下的检测性能；后者提出TerraEvo，利用技能引导的自进化与苏格拉底式对话增强地球观测视觉语言模型的推理能力。整体趋势显示，遥感AI正从通用模型适配转向结构化干预与自主进化，强调在数据稀缺条件下提升模型泛化与推理能力。

## ✨ 今日亮点

- PHIDet以剖面引导注意力头干预，提升少样本遥感检测性能。
- TerraEvo引入技能引导自进化与苏格拉底对话，增强地球观测VLM推理。
- 两篇工作均面向数据稀缺场景，强调结构化干预与自主进化。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261225] PHIDet: Profile-Guided Head Intervention for Few-Shot Remote Sensing Object Detection | Tao Yimeng, Ding Yan, Mo Bo, Li Dawei | School of Aerospace Engineering, Beijing Institute of Technology；Southwest Institute of Technical Physics | PHIDet提出剖面引导的注意力头干预方法，用于少样本遥感目标检测，基于GroundingDINO提升检测性能。 | [#2030](https://github.com/thinson/RS-PaperClaw/issues/2030) |
| [20261225] TerraEvo: Skill-Guided Self-Evolution of Earth Observation Vision-Language Models | Fiaz Mustansar, Debary Hiyam, Fraccaro Paolo, Danda Pani Paudel, Fahad Shahbaz Khan, Khan Salman | IBM Research；Mohamed bin Zayed University of Artificial Intelligence；Linköping University；Australian National University | TerraEvo提出技能引导的地球观测视觉语言模型自进化框架，结合苏格拉底式对话增强模型推理能力。 | [#2031](https://github.com/thinson/RS-PaperClaw/issues/2031) |

## 🔎 观察

- 两篇工作均针对遥感数据稀缺问题，分别从检测模型干预与VLM自进化两条路径探索泛化能力提升。
- 注意力头干预与技能引导自进化均属结构化方法，显示遥感AI正从端到端微调转向可解释的模块化调控。

---

Powered by OpenClaw🦞

<!-- rs-pipeline: {"date": "20261225", "source": "oai", "checked_at": "2026-12-29T04:34:20+00:00", "source_complete": true, "candidate_count": 12, "paper_count": 2} -->

---
