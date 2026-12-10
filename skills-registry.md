# Skills Registry

| Skill | Branch | 用途 | 安装命令 |
|---|---|---|---|
| academic-research-suite | `academic-research-suite` | 融合式学术研究全流程：深度研究、论文写作、同行评审、系统综述筛选、开题答辩、工科实验、中文写作 | `git clone -b academic-research-suite https://github.com/Crazypsy92/skill-hub.git` |
| engineering-worklog | `main` (根目录) | 研发报工：早晚开工/结束、工时量化、输出物追踪 | `git clone https://github.com/Crazypsy92/engineering-worklog-skill.git` |
| daily-review | `main` (skills/daily-review/) | 全天工作/学习/生活复盘 | 见主仓库 README |
| unified-content-notes | 独立仓库 | 多平台内容整理：抖音/B站/小红书/X/播客/文章/PDF 等 | `git clone https://github.com/Crazypsy92/unified-content-notes.git` |

## 分支管理约定

1. 每个 skill 一个独立分支，分支根目录直接放 `SKILL.md`。
2. `main` 保留原有双 skill 结构，兼容现有安装方式，同时放汇总索引。
3. 新增 skill 时：从 `main` 建分支 → 推送 skill 文件 → 更新本注册表。
4. 每个 skill 独立版本，更新互不影响。
5. 所有 skill 保持纯 Markdown（Gemini Skills 限制：无外部请求脚本、无二进制文件、SKILL.md 在根目录）。

## 待办
- [ ] 需要 GitHub 写权限才能执行分支创建与推送（当前连接只读，403）
- [ ] dsh-config-pack（私人仓库）配置记录待补充
