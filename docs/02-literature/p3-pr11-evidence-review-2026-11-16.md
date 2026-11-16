# P3：PR #11来源审查与第8章回链补录

日期：2026-11-16。关联Issue #8、PR #11、已合并PR #10。证据分支基线为main `2f3cfe2f96110dd66bc793c0ab812654b25b7b4c`，原35条事实、19项来源完整保留。本轮新增P2-C01—P2-C13及11项来源，形成48条事实、30项来源。PR #5/#12的合并不是原文终核。

## 审查版本与结论

结论：**通过**，仅覆盖以下来源用法及已注明的核验层级，不表示所有全文已读、项目定义已获团队签认或实验已验证。

- 指定审查：PR #11 `5a406a9860a84bd3a018c4ac15e33b49a2f3b155`。
- 发布Review覆盖：`0e0fec2f2943f23e1e2a146f2f9dbb6cb4a2972c`。来源表和正文与指定提交忽略行尾格式后无内容差异。
- [正式Review 5922770811](https://github.com/Alchemy-zhz/ideological-practice-insight/pull/11#pullrequestreview-5922770811)已提交，平台返回APPROVED及上述commit_id；本证据PR的非作者验收另行请求。
- [来源表固定版本](https://github.com/Alchemy-zhz/ideological-practice-insight/blob/0e0fec2f2943f23e1e2a146f2f9dbb6cb4a2972c/docs/05-manuscript/ch2-3-theory/source-evidence-v0.2.md)下称“来源表”，[正文固定版本](https://github.com/Alchemy-zhz/ideological-practice-insight/blob/0e0fec2f2943f23e1e2a146f2f9dbb6cb4a2972c/docs/05-manuscript/ch2-3-theory/draft-v0.2.md)下称“P2正文”。PR #11尚未合并，台账明确保留PR归属。
- 未直接修改P2正文。需要P2纠正的来源ID：无；S5可采用本次补足的第436页定位。来源中仍待全文核验的部分维持限制，不以本轮摘要核验升级。

## S1—S13逐项记录

书目信息及统一键见[library.bib](../../references/library.bib)。以下“通过”均指当前主张在限定核验深度内成立。

| 来源/来源表行 | 类型及统一键 | 已核书目与直接定位 | 主张、使用处与审查意见 |
|---|---|---|---|
| S1 / 15 | 专业机构页面；ismetaProfession | [ISMETA原页](https://ismeta.org/about-the-profession)，Introduction与Scope of Practice；机构署名确认，未推定年份 | P2-C02，§2.2；网页局部原文核验。运动觉察与身心整合是其专业自述。中文“身心动作教育”为本项目释译，不宣称唯一中文学科译名；不能替代§2.1项目定义或证明疗效。通过 |
| S2 / 16 | 原始理论论文；engel1977medical | [原始摘要及书目](https://pubmed.ncbi.nlm.nih.gov/847460/)，Engel，1977，Science 196(4286):129–136，DOI 10.1126/science.847460 | P2-C03，§2.2；摘要核验。医学模型作为相邻背景，项目关系是作者分析，未冒充教育定义。通过 |
| S3 / 17 | 原始会议论文；feigenbaum1977knowledge | [IJCAI原文](https://ijcai.org/proceedings/1977/0231.pdf)，Feigenbaum，1977，PDF第1页/印刷1014，Abstract与PUFF引例 | P2-C04，§2.4/3.3；局部原文核验，支持知识获取、表示、推理组织。不作唯一创始年份判断。通过 |
| S4 / 18 | 原始理论论文；rosenblatt1958perceptron | [原文扫描](https://www.cs.cmu.edu/~epxing/Class/10715-14f/reading/Rosenblatt.perceptron.pdf)，PDF1—2/印刷386—387；[出版注册元数据](https://api.crossref.org/works/10.1037/h0042519)确认1958、65(6)、386–408及DOI | P2-C05，§2.4；局部原文核验。开篇信息问题及次页感知机模型段支持“早期实例”，不支持全部模式识别起源。通过 |
| S5 / 19 | 同行评审综述；lecun2015deep | [作者公开的Nature版本](https://www.cs.toronto.edu/~hinton/absps/NatureDeepReview.pdf)，LeCun/Bengio/Hinton，2015，Nature 521，PDF1/印刷436第三段及摘要；页内DOI 10.1038/nature14539 | P2-C06，§2.4；补足局部原文核验，支持多层表示从数据学习特征；2015仅为综述年。期刊入口跳转失败不影响此作者版本定位。通过 |
| S6 / 20 | 综述；parisi2019continualv4 | [v4摘要与版本记录](https://arxiv.org/abs/1802.07569v4)，2019-02-11，首发2018；[正式书目](https://api.crossref.org/works/10.1016/j.neunet.2019.01.012)确认2019、Neural Networks 113:54–71、作者及DOI | P2-C09，§3.4；摘要核验。非平稳信息、干扰和遗忘得到支持；具体分类及正式全文仍待核验。通过 |
| S7 / 21 | 原始方法；kirkpatrick2017ewcv2 | [v2摘要与版本记录](https://arxiv.org/abs/1612.00796v2)，2017-01-25，首发2016；[正式书目](https://api.crossref.org/works/10.1073/pnas.1611835114)确认PNAS 114(13):3521–3526、2017及DOI | P2-C10，§3.4；摘要核验。重要权重的选择性减缓支持机制概括；没有把论文任务表现当作教育效果。正式全文仍待核验。通过 |
| S8 / 22 | 综述预印本；zhao2025llmsurveyv16 | [固定v16](https://arxiv.org/abs/2303.18223v16)，Zhao等，2025-03-11，首发2023；Abstract的pre-training/adaptation/utilization/evaluation | P2-C07，§2.4；摘要与版本核验，仅支持路线概括；I/II节全文细节未在本轮升级。通过 |
| S9 / 23 | 综述预印本；liu2021promptv1 | [固定v1](https://arxiv.org/abs/2107.13586v1)，六位作者、题名及2021-07-28确认，Abstract涉及prompts与tuning strategies；[后续正式出版元数据](https://api.crossref.org/works/10.1145/3560815)为2023 ACM Computing Surveys 55(9) | P2-C07，§2.4；摘要核验，提示与调优区分可保留。正文采用2021预印本，不偷换成2023正式全文；后者正文待核验。通过 |
| S10 / 24 | 综述预印本；liang2024ctgv1 | [固定v1](https://arxiv.org/abs/2408.12599v1)，Liang等，2024-08-22，Abstract第2段的content/attribute control分类 | P2-C11，§2.3/3.5；摘要核验，论文只支持生成控制背景，系统可信控制为项目定义。通过 |
| S11 / 25 | 原始会议论文；复用wei2022cot | [NeurIPS官方页](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract.html)，Wei等、题名、2022及NeurIPS 35确认；Abstract | P2-C08，§3.3；会议摘要核验。中间步骤/示例提示为方法背景，分测是项目提议，非论文实验结论。通过 |
| S12 / 26 | 机构指南介绍；复用unesco2023genai | [UNESCO官方介绍](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research)，Miao/Holmes，2023，网页2026-01-16更新；Towards a human-centered approach两段及The Guidance第3项 | P2正文§2.2补充政策背景，对应统一台账P3-P1-C11；原13项主张未为S12单列ID，不强造一一对应。介绍局部原文核验，不能称指南全书核验。通过 |
| S13 / 27 | 原始会议论文；复用lewis2020rag | [NeurIPS官方页](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)，Lewis等、题名、2020及NeurIPS 33确认；Abstract第2—3段 | P2-C08，§2.4/3.3；摘要核验。参数/非参数记忆支持机制背景；分测与正确性保证边界按项目分析保留。通过 |

## P2-C01—C13归属与使用核对

| 主张 / 来源表行 | P2正文使用处 | 来源对应及状态 |
|---|---|---|
| P2-C01 / 33 | §2.1 | 项目P1第1章§1.3及P2正文；工作定义归属已核，不借S1/S2冒充共识；签认未代办 |
| P2-C02 / 34 | §2.2 | S1局部原文；限定其专业范围 |
| P2-C03 / 35 | §2.2 | S2摘要；项目关联为作者分析 |
| P2-C04 / 36 | §2.4/3.3 | S3局部原文；历史方法线索 |
| P2-C05 / 37 | §2.4 | S4局部原文；早期实例 |
| P2-C06 / 38 | §2.4 | S5局部原文；本轮补稳定定位 |
| P2-C07 / 39 | §2.4 | S8/S9固定版本摘要；路线综述，不是原始实验 |
| P2-C08 / 40 | §3.3 | 项目评价设计；S13/S11仅为背景 |
| P2-C09 / 41 | §3.4 | S6摘要；遗忘问题得到支持，分类全文待核验 |
| P2-C10 / 42 | §3.4 | S7摘要；重要权重约束方法，不外推场景 |
| P2-C11 / 43 | §2.3/3.5 | 项目系统定义；S10摘要提供局部方法背景 |
| P2-C12 / 44 | §3.1 | P1 SQ2和P2组织提议；未称外部理论定论 |
| P2-C13 / 45 | §3.7 | H1—H5候选设计；无实验结果，验证参数待确定 |

上述项目性主张统一登记为p2project2026v02，保留原ID而不重编号。当前来源用法可通过，并不要求所有来源都提升为全文核验。

## PR #10第8章回链

读取的最新头：`206098ae8c0849940eba835d494fdd91259c5141`，已合并。与当前main第8章文件内容一致。

| 事实ID | 新增或细化used_in | 保留的边界 |
|---|---|---|
| P3-P1-C01/C03/C04/C05/C13/C14/C15 | docs/05-manuscript/ch8-conclusion/draft-v0.2.md §8.1，第5行 | C01为直接Transformer回指；其余为经第4章对应小节引用的方法背景，不称第8章直接列出算法细节。保留第1章原回链及旧证据登记时点；补位置本身不提升核验等级 |
| P3-P1-C16 | 同文件§8.2，第13—15行 | 保留既有ControlCap范围和教育迁移未验证限定 |

原建议中的P3-P1-C02描述少样本上下文提示，但第8章第5行只概括规模化预训练，且回指的第4章4.2并未使用该Brown条目，因此本轮不新增这条used_in，保留其原记录。第8章§8.1第9行持续学习与§8.2第17行Human Simulacra是跨章概括，不能精确等同现有P5特定数据/评价主张；不把P2-C09或P5-C04—C06强行映射成相同事实。第8章§8.3—8.6含团队综合建议、价值判断和未来设计，不能把WHO/UNESCO旁引当作全部句子的直接证据。本轮未新增这些宽泛主张的确定性记录，相关一一映射仍待核验。

## 高风险来源与正式版本继续核验

| 对象 | 本轮已核范围 | 尚未取得/待核验 |
|---|---|---|
| Huang 2019，P3-P1-C06/C09 | [PubMed原始摘要与正式书目](https://pubmed.ncbi.nlm.nih.gov/30792114/)、[出版注册元数据](https://api.crossref.org/works/10.1016/S2215-0366(18)30511-X)；2019，6(3):211–224，DOI及题名/作者已核。Methods/Findings摘要支持抽样/加权和调查日期概括 | DOI出版方全文返回403，本轮未独立取得表2；6.8%/p215仍为P1定位。摘要未足以独立核对18岁界限。PubMed还列有2019勘误记录，勘误正文及对表2的影响待核验。不据摘要新增数字 |
| UNESCO，P3-P1-C11 / S12 | 官方介绍的human-centered小节两段及The Guidance第3项支持人本、隐私、年龄适当性、教学审查和公平背景；作者Miao/Holmes、2023确认 | [UNESDOC](https://unesdoc.unesco.org/ark:/48223/pf0000386693)和PDF入口本轮无法取得可读全文/403；指南书内章节、段落和页码待核验，不能说已完成全书原则终核 |
| WHO，P3-P1-C12 | [2024-01-18官方发布说明](https://www.who.int/news/item/18-01-2024-who-releases-ai-ethics-and-governance-guidance-for-large-multi-modal-models)，Potential benefits and risks最后一段、Key recommendations政府第2—4项及开发者第1—2项，支持风险治理、透明设计、权利和监督背景 | [ISBN正式入口](https://www.who.int/publications/i/item/9789240084759)显示2025-03-25，与2024发布事件分记；IRIS全文下载超时。书内版权版本及原则条款待核验，既不删除已核2024发布事实，也不把2025网页日期冒充已核的新版本 |
| S4/S6/S7/S9正式版本 | 出版方注册的Crossref元数据已对照；S4原文扫描局部已读；S6/S7仍使用各自指定预印本摘要；S9正式书目为2023、所用预印本为2021 | S6/S7/S9正式出版全文终核继续开放；元数据核验不等于全文核验 |
| S11/S13正式会议版本 | 已核官方会议页面元数据与摘要，书目note已补实际范围 | 实验设置、全部正文及与其他版本的逐项比较未做，不冒充复现或整篇终核 |

完整来源只保留外部链接、书目与必要短概括，不上传第三方全文、页面图像、个人路径或账号映射。旧P4及P5原记录保留；新证据不倒改历史审查结论。

## 本次交付与验收状态

证据变更见[claims.csv](../../references/claims.csv)和[library.bib](../../references/library.bib)。正文及PDF均未修改。PR #11正式来源Review与本证据PR的非作者验收是两件事；本证据PR尚待非作者复核，不能由P3自验标成验收通过。权限或全文访问限制不阻止本轮已取得证据的登记，仍开放的条目如上列明。

提交前检查：48个唯一claim_id、30个唯一文献键、全部source关联及记录中的相对链接通过；原35条事实和19项文献键无丢失，原used_in回链保留，P4/P5事实未变化；章节正文差异为空，修改文本未检出本机路径标识，git diff --check通过。
