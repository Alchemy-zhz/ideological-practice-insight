# P2 来源与主张核验表 V0.2

日期：2026-11-16｜关联Issue #15 / PR #11

这是P2的增补证据包，交P3复核和去重后进入共享 `references/library.bib` 与 `claims.csv`。未直接改写P3维护的库。S编号只在本包有效，不覆盖其他章节的文献序号。只保存书目信息、链接和简短概括，不上传第三方全文。

与PR #12合并后35条主张/19项来源的去重关系见 [追加整合表第4节](integration-followup-2026-11-16.md)。S11/S12/S13分别复用 `wei2022cot`、`unesco2023genai`、`lewis2020rag`；S1—S10仍待P3核验和登记，原核验层级不变。

## 1. 核验层级

“已核对摘要”只支持摘要明确表达的范围，不等于读过全文；“原文局部”写出实际采用位置；概念工作定义及研究假设不能因旁引论文变成学界共识。网上页面可更新，以下记录的是本次实际采用版本。对共享库的正式收录状态均为“待P3复核”。

| ID | 书目信息与可追溯链接 | 本次采用位置/层级 | 允许支持的主张与限制 |
|---|---|---|---|
| S1 | ISMETA. *About the Profession / Pillars of the Profession*. 官方网页，页面年份不强行推定，访问2026-11-16。[链接](https://ismeta.org/about-the-profession) | 网页Introduction及Scope of Practice，专业机构自述 | 身心动作教育/治疗专业范围中的运动觉察与身心整合；不是本项目广义心身教育的公认学科定义，也不验证疗效 |
| S2 | Engel, G. L. (1977). *The need for a new medical model: a challenge for biomedicine*. Science, 196(4286), 129–136. DOI:10.1126/science.847460。[期刊链接](https://doi.org/10.1126/science.847460) | 期刊摘要层级 | 生物—心理—社会视角的相邻背景；不能给本项目教育定义或效果背书 |
| S3 | Feigenbaum, E. A. (1977). *The Art of Artificial Intelligence: I. Themes and Case Studies of Knowledge Engineering*. IJCAI-77, 1014–1029。[会议原文](https://ijcai.org/proceedings/1977/0231.pdf) | PDF第1页，印刷页1014，摘要和PUFF引例；原文局部 | 知识获取、表示、使用及解释推理的历史线索；不是“知识工程唯一创始年”的证据 |
| S4 | Rosenblatt, F. (1958). *The perceptron: A probabilistic model for information storage and organization in the brain*. Psychological Review, 65(6), 386–408. DOI:10.1037/h0042519。[原文扫描](https://www.cs.cmu.edu/~epxing/Class/10715-14f/reading/Rosenblatt.perceptron.pdf) | 原文首部，印刷页386开篇研究问题；原文局部 | 神经模型处理信息组织、学习和识别的早期实例；不代表完整模式识别学科史 |
| S5 | LeCun, Y., Bengio, Y., & Hinton, G. (2015). *Deep learning*. Nature, 521, 436–444. DOI:10.1038/nature14539。[期刊链接](https://www.nature.com/articles/nature14539) | 期刊摘要层级；页面直读存在重定向限制，采用已检索到的期刊摘要 | 多层表示学习的概括；不能把综述出版年写成技术诞生年；正式整合前P3复核定位 |
| S6 | Parisi, G. I., Kemker, R., Part, J. L., Kanan, C., & Wermter, S. (2019). *Continual lifelong learning with neural networks: A review*. Neural Networks, 113, 54–71. DOI:10.1016/j.neunet.2019.01.012。[作者预印本v4](https://arxiv.org/abs/1802.07569v4) | v4，2019-02-11；首发2018；摘要与版本元数据 | 非平稳增量信息、干扰/遗忘及相关学习方法的综述背景；不作为本项目实验结果 |
| S7 | Kirkpatrick, J., et al. (2017). *Overcoming catastrophic forgetting in neural networks*. PNAS, 114(13), 3521–3526. DOI:10.1073/pnas.1611835114。[作者预印本v2](https://arxiv.org/abs/1612.00796v2) | v2，2017-01-25；首发2016；摘要与版本元数据 | 通过减缓旧任务重要权重的学习来保持能力的方法例；摘要实验涉及MNIST/Atari，不外推到教育场景 |
| S8 | Zhao, W. X., et al. *A Survey of Large Language Models*. arXiv:2303.18223。[固定v16](https://arxiv.org/abs/2303.18223v16) | v16，2025-03-11；摘要及V0.1已采用的I/II节线索 | 语言建模、预训练、适配、使用和评价的综述框架；本轮固定版本，不声称覆盖到2026最新研究 |
| S9 | Liu, P., Yuan, W., Fu, J., Jiang, Z., Hayashi, H., & Neubig, G. (2021). *Pre-train, Prompt, and Predict: A Systematic Survey of Prompting Methods in Natural Language Processing*. arXiv:2107.13586。[固定v1](https://arxiv.org/abs/2107.13586v1) | v1，2021-07-28；摘要及V0.1采用的第1—3节线索 | 提示组织和调优策略的区分；不支持“所有提示方法都无需训练” |
| S10 | Liang, X., et al. (2024). *Controllable Text Generation for Large Language Models: A Survey*. arXiv:2408.12599。[固定v1](https://arxiv.org/abs/2408.12599v1) | v1，2024-08-22；摘要及V0.1第1/2节线索 | 内容/属性控制与文本质量的关系；“可信控制”扩展为本项目系统工作定义，不是该论文的原文定义 |
| S11 | Wei, J., et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. NeurIPS 35。[会议页](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract.html) | 会议摘要 | 中间推理步骤和示例提示的方法线索；不证明生成步骤必然真实或正确 |
| S12 | Miao, F., & Holmes, W. (2023). *Guidance for generative AI in education and research*. UNESCO。[官方介绍页](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) | 2023-09-07发布、页面更新2026-01-16；只核对官方介绍 | 以人为本、隐私、年龄适当性及伦理/教学审查的政策背景；未以此页替代全书逐页阅读 |
| S13 | Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS 33。[会议页](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html) | 会议摘要 | 参数与非参数记忆结合的生成方法；不能把检索或附引用当成事实正确保证 |

## 2. 主张—证据映射

| 本包主张ID | 正文位置与主张 | 类型 | 来源定位/复核范围 |
|---|---|---|---|
| P2-C01 | 2.1 四因素心身智能教育定义 | 项目工作定义 | P1第1章1.3，不以S1/S2伪装学科共识；待P1/P5/P6签认 |
| P2-C02 | 2.2 身心动作教育有特定专业范围 | 来源概括 | S1网页Introduction/Scope，跨传统译名由P3复核 |
| P2-C03 | 2.2 多层健康视角与项目的关系 | 来源事实+边界推断分开 | S2摘要只支持模型背景，项目关系是本章分析 |
| P2-C04 | 2.4 知识工程关注获取、表示、推理 | 来源事实 | S3印刷页1014摘要；PUFF仅为引例 |
| P2-C05 | 2.4 感知机是早期学习识别实例 | 来源事实 | S4印刷页386开篇，不作唯一学科起源论断 |
| P2-C06 | 2.4 多层表示学习 | 来源概括 | S5摘要，待P3补稳定的正文定位 |
| P2-C07 | 2.4 预训练、提示与适配的多路线 | 综述概括 | S8/S9指定版本；不当作原始方法实验 |
| P2-C08 | 3.3 检索、引用支持、推理正确性应分测 | 项目评价提议 | S13/S11仅作方法背景；分测是本文设计 |
| P2-C09 | 3.4 新旧能力与遗忘问题 | 综述事实 | S6摘要；具体分类需P3全文核对 |
| P2-C10 | 3.4 重要权重更新约束是原始方法例 | 原始方法摘要事实 | S7摘要；不外推为本项目表现 |
| P2-C11 | 2.3/3.5 可信控制系统定义 | 项目工作定义 | S10仅支持局部生成控制分类；扩展部分与P6对接 |
| P2-C12 | 3.1 六域映射与E横向约束 | 作者组织决策提议 | P1第1章SQ2+本包决策记录；不是外部论文结论 |
| P2-C13 | 3.7 H1—H5与评价设计 | 候选假设/建议 | 无实验结果；模型、材料、阈值等待确认 |

## 3. 交P3的最小复核单

- 核对S1/S2的译名与引用边界，判断是否仍需老师指定的中文心身教育学科原典。现有证据不足以宣布唯一公认定义。
- 核对S3/S4历史条目的书目、原文定位及“实例而非唯一源头”的限制；S5补可稳定定位的正文证据。
- 核对S6/S7版本与出版年份差异，补需要的全文定位；不将预印本首发年与期刊出版年混写。
- 对S8—S13与共享库去重，分配正式引用键；保留固定版本和摘要/原文层级。基础模型正式定义优先复用P3现有来源。
- 验证任何新增结论均未超出证据，明确给出“通过/需修改”和具体条目。请求审阅不等于已通过。
