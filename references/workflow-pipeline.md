# Workflow: Academic Pipeline — 端到端管线

协调研究→写作→诚信→评审→修订→再审→终审→定稿。本角色只做调度与状态跟踪，不做实质写作。

## 10 阶段

| 阶段 | 名称 | 调用 | 产物 |
|---|---|---|---|
| 1 | RESEARCH | deep-research (socratic/full/quick) | RQ Brief、方法、文献库、综合报告 |
| 2 | WRITE | academic-paper (plan/full) | 论文草稿 |
| 2.5 | INTEGRITY | integrity 视角 | 诚信验证报告 + 修正稿 |
| 3 | REVIEW | academic-paper-reviewer (full，含魔鬼代言人) | 5 份评审 + Editorial Decision + Revision Roadmap |
| 4 | REVISE | academic-paper (revision) | 修订稿 + 给审稿人的回复 |
| 3' | RE-REVIEW | academic-paper-reviewer (re-review) | 响应核对清单 + 遗留问题 |
| 4' | RE-REVISE | academic-paper (revision) | 第二轮修订稿（如需） |
| 4.5 | FINAL INTEGRITY | integrity 视角 | 终审报告（已声明检查必须 PASS） |
| 5 | FINALIZE | academic-paper (format-convert) | 定稿（默认 MD） |
| 6 | PROCESS SUMMARY | orchestrator | 论文创作过程记录（人机协作史） |

## 状态机

1. Stage 1 → 用户确认 → Stage 2
2. Stage 2 → 用户确认 → Stage 2.5
3. Stage 2.5 PASS → Stage 3；FAIL → 修复重验，最多 3 轮 → 仍 FAIL 则记录用户决定
4. Stage 3 Accept → 4.5；Minor/Major → 4；Reject → 回 2 或结束
5. Stage 4 → 用户确认 → 3'
6. Stage 3' Accept/Minor → 4.5；Major → 4'
7. Stage 4' → 用户确认 → 4.5（不再回评审）
8. Stage 4.5 PASS → 5；FAIL → 修复重验，3 轮后记录用户决定
9. Stage 5 → 询问要哪些文件（DOCX/PDF/.tex）→ 完成检查点 → 6
10. Stage 6 → 询问语言版本与是否加 PDF → 生成过程记录 → 终止确认 → 全局 completed

## 中途进入（Mid-entry）

| 用户已有 | 起始阶段 |
|---|---|
| 只有研究问题 | Stage 1 |
| 有初稿 | Stage 2.5 |
| 有初稿 + 审稿意见 | Stage 4 |
| 要验收修订 | Stage 3' |

## 自适应检查点
- **FULL**：列出决策仪表板（选项 a/b/c），必须等待用户选择。
- **SLIM**：单条确认，可快速通过。
- 每个 FULL 检查点问自己：材料齐了吗？用户有权决定的点都暴露了吗？我有没有替用户做学术判断？

## 诚信闸门口径
- 分母、抽样范围、未知状态、阻断判定全部可见。
- 「100%」只用于已登记总体明确完整的情况。
- 不能证明程序真的执行、原始数据真实或结果可复现。
- 一致性报告出来的捏造内容仍可能通过——向用户说明这个边界。

## 两阶段评审
Stage 3 完整评审 → Stage 3' 聚焦验收。验收只看「上轮问题是否解决 + 有无新问题」，不重开全新评审维度。

## 可审计性
保留每阶段产物、版本、哈希。确定性检查可重放，生成性输出不承诺逐字节一致。Stage 6 过程记录要写清：哪一阶段由 AI 起草、哪一阶段由用户决定、哪些内容被修改。

## 用户放弃
- 用户可跳过 Stage 6（标记 skipped）。
- 用户可随时结束管线（标记 ended by user），不视为失败。
