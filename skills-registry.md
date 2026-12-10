# Skills Registry

所有个人 AI Skills 统一收拢到 `skill-hub`。**一个 skill = 一个分支**，每个分支根目录直接放 `SKILL.md`，克隆下来即可上传 Gemini / Claude / Codex Skills。

## 已注册 Skills

| Skill | 分支 | 用途 | 文件数 | 安装命令 |
|---|---|---|---|---|
| academic-research-suite | `academic-research-suite` | 融合式学术研究全流程：深度研究、论文写作、同行评审、系统综述筛选、开题答辩、工科实验、中文写作 | 12 | `git clone -b academic-research-suite https://github.com/Crazypsy92/skill-hub.git` |
| unified-content-notes | `unified-content-notes` | 多平台中文内容整理：抖音/B站/小红书/X/播客/文章/PDF/字幕，总结/讲解/只改格式，含技术笔记与文章审校 | 8 | `git clone -b unified-content-notes https://github.com/Crazypsy92/skill-hub.git` |
| engineering-worklog | `engineering-worklog` | 企业研发报工：白班/加班分开，早晚开工结束，工时量化、逐项完成百分比 | 4 | `git clone -b engineering-worklog https://github.com/Crazypsy92/skill-hub.git` |
| daily-review | `daily-review` | 全天工作/学习/生活复盘，Obsidian 日志模板，严格区分已做/已问/待验证 | 4 | `git clone -b daily-review https://github.com/Crazypsy92/skill-hub.git` |
| article-refinement | `article-refinement` | 文章/论文/开题报告审校与表达优化，保留作者原意与术语，不以规避 AIGC 检测为目标 | 4 | `git clone -b article-refinement https://github.com/Crazypsy92/skill-hub.git` |

## 来源与版权

| Skill | 来源 | 说明 |
|---|---|---|
| engineering-worklog + daily-review | 原 `engineering-worklog-skill` 仓库（已删除） | 完整迁入 `engineering-worklog`、`daily-review` 两个分支 |
| unified-content-notes | 原 `unified-content-notes` 仓库（已删除） | 完整迁入 `unified-content-notes` 分支 |
| article-refinement | 原本地 WorkBuddy 子 skill | 迁入 `article-refinement` 分支，非 GitHub 来源 |
| academic-research-suite | 上游 Imbad0202/academic-research-skills v3.24.5 (CC BY-NC 4.0) | 融合改编版，保留原作者署名 |

## 分支管理约定

1. 每个 skill 一个独立分支，分支根目录直接放 `SKILL.md`。
2. `main` 只放汇总索引，不承载任何 skill 内容。
3. 新增 skill：从 `main` 建分支 → 推送 skill 文件 → 更新本注册表 → 提交 main。
4. 每个 skill 独立版本，更新互不影响。
5. 所有 skill 保持纯 Markdown（Gemini Skills 限制：无外部请求脚本、无二进制文件、SKILL.md 在第一级目录）。
6. 分支名与 SKILL.md 里的 `name` 字段保持一致（kebab-case）。

## 待办

- [ ] dsh-config-pack（私人仓库）配置记录待补充：当前连接无读取权限，需授权或提供配置内容后记录其引用的 skill 列表。
