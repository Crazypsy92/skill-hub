# Workflow: Deep Research — 深度研究

详细规则。主入口 `SKILL.md` 已给铁律，此处给模式、阶段、检查点。

## 模式选择

| 用户处境 | 模式 | 说明 |
|---|---|---|
| 有模糊想法、要被引导 | `socratic` | 默认优选；不生成候选 RQ |
| 有明确 RQ、要完整报告 | `full` | 13 agent 方法全覆盖 |
| 30 分钟内要摘要 | `quick` | 模板化、快 |
| 有论文要评估后再引用 | `review` | 评论文献研究质量 |
| 要文献回顾章节 | `lit-review` | 叙事/整合性，非系统综述 |
| 系统综述 / meta 分析 | `systematic-review` | PRISMA、偏倚风险、GRADE |
| 快速比较多篇论文 | `three-way-scan` | WHY / HOW / WHAT 三栏对比 |
| 核查特定说法 | `fact-check` | 逐条判定 |

**歧义时默认 `socratic`**：引导优先于产出用户不想要的报告。

## Socratic 引导（5 层）

1. 澄清（Clarification）：把模糊兴趣变成可回答的问题
2. 假设探查（Assumption Probing）：挖出用户没说出的前提
3. 证据与推理（Evidence/Reasoning）：什么证据能支持或推翻
4. 视角（Viewpoint/Perspective）：换立场看同一问题
5. 影响（Implication/Consequence）：结论成立会带来什么

**非生成铁律**：引导模式下只提问、不代写。若用户明确要候选 RQ，先声明「现在退出引导模式」，单独一行输出 `[SOCRATIC-NON-GENERATION-EXIT: explicit_user_request]`，再给带标签的 AI 生成候选。绝不静默切换。

## 6 阶段（full）

| 阶段 | 角色视角 | 产物 |
|---|---|---|
| 1 SCOPING（交互） | 研究问题设计者 | RQ Brief：FINER 评分（可行/有趣/新颖/伦理/相关）、范围边界、2-3 个子问题 |
| 1 附 | 方法架构师 | Methodology Blueprint：范式、方法、数据策略、分析框架、效度标准 |
| 2 SOURCE CORPUS | 文献策略师 + 来源核查者 | 系统检索、来源分级、 annotated bibliography（APA 7）、捕食性期刊识别、利益冲突标记 |
| 3 SYNTHESIS | 综合者 + 魔鬼代言人 | 跨来源整合、矛盾消解、主题综合、缺口分析、反例与挑战 |
| 4 REPORT | 报告撰写者 | 标题→摘要→引言→方法→发现→讨论→参考文献（APA 7） |
| 5 EDITORIAL | 主编 + 伦理审查者 | Q1 期刊编辑视角判决（Accept/Revise/Reject）、伦理审查、AI 归属完整性 |

## RQ 质量：FINER
- **F**easible 可行：资源、时间、数据能支撑？
- **I**nteresting 有趣：答案值得知道？
- **N**ovel 新颖：与既有工作差异明确？
- **E**thical 伦理：涉及人类/敏感数据/双重用途？
- **R**elevant 相关：对领域有贡献？

## 来源分级与警示
- 证据层级：系统综述 > RCT > 队列研究 > 病例对照 > 专家意见。
- 捕食性期刊警示：可疑征稿邮件、极快录用、编委不可查、首页 SEO 堆砌、不在 DOAJ/COPE。
- 预印本与正式发表版本要区分；引用预印本时标注「未经同行评审」。

## 检查点（IRON RULE）
1. **Phase 1 后必须等待用户确认**，再进入检索。
2. 魔鬼代言人有 3 个强制检查点；Critical 级问题阻断推进。
3. 修订循环上限 2 轮；剩余问题转为「已确认局限」。
4. 伦理审查只停一次确认 Critical 诚信问题（捏造/抄袭/缺 AI 声明/来源歪曲/具体伤害细节），可被记录理由覆盖——是确认，不是否决。主题本身永不阻断；双重用途只给 Responsible Use Statement，不阻断。
5. 用户确认 RQ 后，触发一次「文献回顾形式提醒」（见主 SKILL.md §3.1）。

## 系统综述模式要点
- 先定 protocol（可登记 PROSPERO），再检索。
- PRISMA 2020 流程与计数。
- 偏倚风险：RoB 2（RCT）/ ROBINS-I（非随机），红黄绿可视化。
- Meta 分析：效应量、异质性（I²）、GRADE 证据等级；不适合合并时改叙述性综合。
- 数据与代码可得性声明必须写。

## 事实核查模式要点
逐条给出：原说法 → 检索到的证据 → 判定（真/假/部分真/无法判定）→ 来源 → 置信度。禁止在没有证据时给「大概是真」的模糊结论。

## 失败路径
- 检索无结果：说明检索式与数据库，建议放宽，不编造文献。
- 来源冲突：并列呈现，说明分歧点，不擅自消解。
- 用户材料跨阶段且无明确意图：列出候选让用户选。

## 交接给论文写作
产物清单：RQ Brief、Methodology Blueprint、Annotated Bibliography、Synthesis Report、（Socratic 的）INSIGHT Collection + Research Plan Summary。用户说「写论文」时，paper 的 intake 检测这些材料并跳过重复步骤。
