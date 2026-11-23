# P6 发布候选索引与提交包清单

日期2026-11-16；状态：候选，未经最终批准，未创建Release。单一正文入口为draft-v0.2.md，P1和P5已对先前版分别通过章节/伦理范围，本轮新增定义、映射与合成标识；待新增文字回签、引用/接口确认后才可标为终稿。当前不导入其他成员分支正文，不覆盖共享台账。

## 文件入口

- `docs/05-manuscript/ch6-7-synthesis/draft-v0.2.md`
- `docs/05-manuscript/ch6-7-synthesis/evidence-and-review-v0.1.md`
- `docs/03-methods/P6-evaluation-interface-v0.2.md`
- `docs/02-literature/p6-claims-v0.1.csv`
- `records/risks/P6-risk-register-v0.2.md`
- `records/audit/P6-review-P1-2026-11-16.md`
- `records/audit/P6-gate-response-2026-11-16.md`
- `records/worklogs/P6/2026-11-09.md`
- `records/worklogs/P6/2026-11-09-week2.md`
- `records/worklogs/P6/2026-11-16.md`
- `docs/05-manuscript/ch6-7-synthesis/final-report-candidate-2026-11-16.md`
- `records/audit/P6-closeout-audit-2026-11-16.md`
- `records/audit/P6-worklog-index-2026-11-16.md`
- `records/risks/P6-cross-chapter-risk-index-2026-11-16.md`

- `records/worklogs/P6/2026-11-16-closeout.md`

- `records/audit/P6-followup-review-2026-11-16.md`

## 交付与更新方法

包内manifest.csv记录内容文件的仓库路径、字节数和SHA256；不包含其自身，以免循环校验。包内GitHub交付回执记录本轮提交与PR，snapshot.json记录读取的来源版本。汇报候选稿与核验记录随正文复制入包；不含密钥、原始第三方材料或他人未合并全文。

现有v0.1及旧工作汇报保留在仓库供历史追溯，本包以最新入口为主。新反馈到达后仅修改对应文件并重新生成校验清单。发布前由P1确认目标提交及批准记录，P6检查整合稿章节/图表/引用/风险编号与包内清单一致。包已生成不等于Release已批准。

## 当前验收入口

- `records/audit/P6-current-review-status-2026-11-16.md`

当前P1结论为待修改；本轮作者侧已修订。候选包不能沿用旧批准标为终稿。Issue #3保留引用终核和最终验收，不随本PR自动关闭。

## 11月17日候选包更新入口

本文件前段为历史交付清单；当前报告改用final-report-candidate-2026-11-17.md。新增P6-review-status.md、P6-current-review-status-2026-11-17.md、P6-worklog-index-2026-11-17.md及docs/02-literature/p6-p3-reference-review-request-2026-11-17.md。完整本轮内容以包内manifest.csv为准。P3 Review 5933389767已通过本章引用复核；P1最终批准待完成。

## 11月17日最终验收更新

P1 Review 5934227657已通过P6最终复审，PR #4已合并为0c1a186，Issue #3已验收关闭。P5 PR #9已合并为25303f6，第5章设计接口经P1 Review 5934872367最终冻结。以上更新此前待复审、待合并及待冻结状态。R2更正全文转Issue #8非阻断跟进，实际风险及评价执行条件继续维护。当前进度见records/audit/P6-review-status.md。

## 2026-11-23 第三周候选索引

| 项目 | 核查记录 |
|---|---|
| 整合稿 | PR #26@0a20494 的 `docs/05-manuscript/full-report-v1.0-integration.md` |
| 候选文件 SHA256 | `1ea5477184e986232d2c8196ab7eecf7140fee699b174d7eddbbe3aeea9ddea7` |
| 评价接口 | [P6 评价接口](../../docs/03-methods/P6-evaluation-interface-v0.2.md) |
| 风险登记 | [P6 风险清单](../risks/P6-risk-register-v0.2.md)，11项开放 |
| 引用状态 | PR #25已核实R2更正范围，Issue #8仍跟踪其他全文与定位 |
| 复核状态 | P6 Review 6023958426通过该版本专项复核，见[进度入口](P6-review-status.md) |

正式提交待其余专项复审、引用终核及最终批准。届时登记批准提交与各交付文件的路径及各自 SHA256，本表的校验值仅对应本次审阅候选。
