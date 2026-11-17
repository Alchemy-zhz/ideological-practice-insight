# P3：PR #19 ControlCap 来源复审

日期：2026-11-17。关联 Issue #8 / #16；审查头 `189fea4d89d7da5b05e1c202c8644f2b5199d896`。正式 Review 5931924954：**通过**（APPROVED，仅限P3来源范围）。核对后提交时头未改变。PR #19仍由维护者决定是否合并，本轮不合并、不撤销P1 Review 5930544331。

## 版本及范围

PR #19相对main `9b9f95545d5b888faa199638ad98e9ebb39b3d62`保留48条事实、30项文献；P4-C01—C13旧回链及新稿使用位置均在，其他35条事实逐字段一致，包括Huang C06/C09。查询时MERGEABLE/CLEAN与本来源结论分别登记。PR #20已合并，P1 Review 5931801316通过；[Huang副本局部核验](p3-source-followup-2026-11-17.md)继续有效。

审查正文为PR #19的`docs/05-manuscript/ch5-controlcap/draft-v0.2.md`，P4证据表为`records/audit/P4-controlcap-evidence-week2.md`。独立证据分支基于main，不复制尚未合并的章节；本轮`used_in`保持main原值，PR #19新增回链应由其合并保留。

## 来源身份与实际核验深度

| 来源键 | 核对结果和固定入口 | 本轮深度 |
|---|---|---|
| holtzman2020degeneration | Holtzman等，The Curious Case of Neural Text Degeneration；[v2](https://arxiv.org/html/1904.09751v2)，2020-02-14 | 指定预印本§3—3.3、式1—4局部原文 |
| brown2020fewshot | Brown等，Language Models are Few-Shot Learners；[v4](https://arxiv.org/html/2005.14165v4)，2020-07-22 | 指定预印本§1/§2及图2.1局部原文 |
| dathathri2020pplm | Dathathri等，Plug and Play Language Models: a Simple Approach to Controlled Text Generation；[v4](https://arxiv.org/html/1912.02164v4)，2020-03-03 | 指定预印本§3.1—3.4、§4.2局部原文 |
| hokamp-liu-2017-lexically | Hokamp与Liu，Lexically Constrained Decoding for Sequence Generation Using Grid Beam Search；[ACL正式论文](https://aclanthology.org/P17-1141.pdf)，2017，1535—1546，DOI 10.18653/v1/P17-1141 | 首页书目和1537—1539页§3、算法1局部原文；网页入口本轮超时，PDF可读 |
| zhao2024controlcapv3 | Zhao、Liu、Guo、Wu、Gong、Wan、Ye，ControlCap: Controllable Region-level Captioning；[固定v3及版本记录](https://arxiv.org/abs/2401.17910v3)，2024-03-09，首发2024-01-31 | [预印本原文](https://arxiv.org/html/2401.17910v3)§1、§3.1—3.5、§4相关方法及评价段落、表2—3；不称正式会议版或全文终核 |

五项作者、题名、年份和指定版本与[library.bib](../../references/library.bib)一致。不补未核正式版DOI或页码，不抄录性能分数，不宣称复现。

## 主张与来源对照

下表位置均属上述P4新稿。每条“通过”只覆盖当前使用方式，未取得的原件或未实施实验继续开放。

| 事实ID／正文小节 | 原文定位 | 支撑范围与意见 |
|---|---|---|
| P4-C01 / 5.1、5.3 | Holtzman §3—3.3，式1—4 | 自回归与采样机制，通过 |
| P4-C02 / 5.1、5.3 | Brown §1、§2 Few-Shot及图2.1 | 上下文条件与权重更新区分，通过 |
| P4-C03 / 5.3 | PPLM §3.1—3.4；§4.2式4 | 历史缓存扰动、属性目标和分布约束；非逐词必含，通过 |
| P4-C04 / 5.3 | GBS §3、算法1第22/25—28行；§3.1/3.2 | 覆盖约束且含EOS的保留候选；条件和有限搜索边界保留，通过 |
| P4-C05 / 5.4.1 | ControlCap §1、§3.1 | 区域图像描述任务，通过 |
| P4-C06 / 5.4.2 | 同版§3.2、图3 | 区域与上下文视觉表示，通过 |
| P4-C07 / 5.4.2 | 同版§3.3、图4、§3.5 | 控制词来源、训练/推理区分，通过 |
| P4-C08 / 5.4.2 | 同版§3.1/3.4、图5 | BiB信息交互，通过 |
| P4-C09 / 5.4.3 | 同版§3.3—3.5、§4 Implementation Details；GBS算法1 | 条件/表示引导归类为团队INFERENCE，通过；不宣称穷尽实现 |
| P4-C10 / 5.4.4 | 同版§4 Evaluation Metrics、表2注†；§4.1 Controllable Inference、表3及题注 | 参考名词模拟与包含率/GPT-4v偏好分别记录，通过；不是师生评价 |
| P4-C11 / 第三部分3.2 | [输入审计](../00-scope/input-audit-2026-10-15.md)I-03/G-09；[P3项目出处记录](p3-p5-source-review-2026-11-16.md) | 项目归属和待核边界通过；未重读原件，DOCX/PDF/硬强制实现对应仍待核验 |
| P4-C12 / 5.2、5.3、图5-1 | 仓库设计及[README](../../README.md)§10.3 | 仅设计，未实现未验证；P5/P6职责不代办 |
| P4-C13 / 5.1、5.3、5.4 | 上述方法任务边界、README§10.3 | 综合推断归属通过，保持INFERENCE及P5/P6待复核 |

来源主张无须P4改写。请P4依据正式Review更新正文第134行、证据表第41行和PR说明的历史“P3复核仍待完成”，保留局部核验及开放项。第16行“后半5.6—5.13”尚需按P1意见限定为P5 v0.2/PR #9待冻结提案，或完成接口冻结；本来源Review未关闭编号门槛。

## 独立证据登记

本轮更新P4-C01—C13的来源复核说明；C01—C10中的文献条目只升至局部原文核验，C09/C13仍为团队推断，C11仍保留原件和实现对应待核，C12仍为设计。保留其他事实、所有主张正文及原used_in。书目只补实际核验范围，不新增来源键。新证据PR需另请非作者复核，未获验收前不标为已验收。

## Issue #8：官方原文继续核验

### WHO：实际引用的原则已补书内定位

本轮从[WHO官方IRIS全文](https://iris.who.int/server/api/core/bitstreams/e9e62c65-6045-481e-bd04-20e206bc5039/content)成功下载英文指南。题名为 *Ethics and governance of artificial intelligence for health: guidance on large multi-modal models*；PDF第4页版权和建议引用均为2024，电子ISBN 978-92-4-008475-9。共98个PDF页面。文件长度1,219,926字节、MD5 `e822b4612aca773503f82cbd58a5c0e2`与[官方文件元数据](https://iris.who.int/server/api/core/bitstreams/e9e62c65-6045-481e-bd04-20e206bc5039)一致；不提交原件或页面图像。

P3-P1-C12对应第1章Introduction，印刷第5页（PDF第23页）Box 1。已读取完整框内文字并核对页面图像，定位如下：

| 现有主张要素 | Box 1条目 | 可支持的范围 |
|---|---|---|
| 安全 | 第2项 | 对明确用途的安全和质量控制要求 |
| 透明 | 第3项 | 可理解、公开必要信息和可解释性要求 |
| 监督 | 第4项 | 责任、问责及人的监督节点 |
| 公平 | 第5项 | 包容、公平可及及群体影响监测 |

这是指南重述的WHO健康AI伦理原则，不是项目已满足要求或教育/临床有效性的证据。实际引用的概括获得书内支持，C12提升为“官方指南局部原文已核验”，不声称全书逐段审查。本次确认所取得文件为2024版本；先前出版网页的2025-03-25日期含义仍待核验，不能据此宣布存在新版或改变2024发布事实。

### 仍开放的证据

| 对象 | 已核和本轮访问结果 | 继续保留的待核项 |
|---|---|---|
| Huang / P3-P1-C06、C09 | 沿用PR #20已验收的公开副本局部核验；本轮[勘误出版方入口](https://www.thelancet.com/journals/lanpsy/article/PIIS2215-0366(19)30074-4/fulltext)与[原论文出版方入口](https://www.sciencedirect.com/science/article/pii/S221503661830511X)均403，未读取勘误正文 | 最终版本一致性、勘误影响及全文终核。不得据未取得勘误断言表2已变或未变；C06/C09逐字段保留 |
| UNESCO / P3-P1-C11、S12 | 保留已核官方介绍；[官方PDF入口](https://unesdoc.unesco.org/ark:/48223/pf0000386693/PDF/386693eng.pdf.multi)及官方附件下载本轮403；阅读器未返回可读正文 | 书内原则逐段定位；搜索索引虽显示目录和片段，本轮不据此提升核验等级或填写页码 |
| WHO其余内容 | 官方文件可得，版权与Box 1已核 | 本轮未读的其他条款及2025网页日期含义；不再泛称“WHO全文无法取得” |

Issue #8保持开放；S6/S7/S9正式全文等既有未完成项未因本轮来源通过自动关闭。本轮独立证据PR另更新P3-P1-C12和WHO书目，其他34条非P4/C12事实及全部回链保持不变。数据、隐私及伦理边界检查：仅存书目、定位、短概括与核验状态，无个人账号、本机路径、外部私有路径、第三方全文或真实个体数据；未新增未经核实的性能、DOI或效果结论。

提交检查通过：48个唯一事实ID、30个唯一来源键；所有来源键或仓库来源文件可解析；原主张、证据类型、责任人和全部used_in逐字段保留，Huang两条记录未改；两份变更记录中的10个相对链接有效；章节及PDF差异为空；隐私扫描和`git diff --check`通过。外部访问失败已单独记录，不宣称所有外链可用。
