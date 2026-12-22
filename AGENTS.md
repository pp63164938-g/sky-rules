# Sky Rules AI 入口

本仓库是 AI 全局规则与工作流的源仓库。AI 进入本仓库后，应优先读取本文件，再按任务场景读取 `README.md`、`rules/README.md` 或 `workflows/README.md`。

## 核心红线

- 所有规则和工作流修改必须发生在本仓库源文件中，禁止直接修改 `~/.codex/`、`~/.gemini/`、`~/.codeium/` 等同步产物。
- 当前工作区不在本仓库时，优先读取 `~/.sky-rules/local.json` 的 `paths.skyRulesRepo` 定位源仓库；配置失效时询问用户，禁止扩大到磁盘扫描。
- 修改规则或工作流前必须先确认归属、查重、定位插入章节，禁止把新内容直接追加到文件末尾。
- 规则质量不得依赖用户在预览中发现问题；预览前必须完成不变量、约束对象、未来扩展、合法场景误伤、事实失效和触发可见性自审。
- 新增或调整规则前必须先给用户预览拟写内容和插入位置，用户确认后再写入。
- 未经用户明确要求，禁止执行 `git add`、`git commit`、`git push`。
- 示例必须抽象化，禁止复制真实业务代码、接口路径、权限标识、客户 / 供应商 / 金额等生产信息。

## 先读顺序

| 场景 | 优先读取 |
| --- | --- |
| 了解仓库用途、同步方式 | `README.md` |
| 定位项目需求 / 接口文档 | `project-catalog.json`、`workflows/base.project-context.md` |
| 新增 / 修改全局规则 | `rules/README.md`、`rules/rules-manifest.json`、目标规则文件 |
| 新增 / 修改工作流 | `workflows/README.md`、目标 `workflows/*.md` 及其 `workflows/references/` 引用 |
| 扩展同步目标 | `README.md`、`sync-targets.example.json`、`sync-workflows.py` |
| 规则结构自检 | `scripts/check-rules.py` |
| 提交规则仓库变更 | `workflows/base.git-commit-message.md` |

## 文件职责

| 文件 / 目录 | 职责 |
| --- | --- |
| `README.md` | 人类维护手册，说明仓库结构、同步命令、接入方式 |
| `project-catalog.json` | 项目文档目录数据，按独立条目记录本地、Git 或网页文档来源及专属要求 |
| `rules/README.md` | 全局规则维护索引，说明规则归属、章节策略、写法模板 |
| `rules/rules-manifest.json` | 全局规则拼接清单，决定各规则源文件的同步顺序 |
| `rules/global-rules.md` | 全局规则常驻入口，只承载核心理念、P0 红线、场景索引等高优先级内容 |
| `rules/common/` | 前后端通用规则，例如工作流、禁止发散、格式化、注释、接口联调、跨端测试发布、终端验证 |
| `rules/frontend/` | 前端专属规则，例如组件类型、样式、路由、i18n、Icon、Vue 文件头 |
| `rules/backend/` | 个人后端规则。sky 后端规范不放这里 |
| `rules/enterprise/` | 企业规范目录。一家企业一个子目录，新增企业先读 `rules/enterprise/README.md` |
| `rules/enterprise/sky/` | sky 企业规范。`lang/`、`backend/` 只放企业原文；`practice/` 放开发该企业项目时总结、企业文档未写的写法 |
| `rules/projects/` | 项目专属规则，只放特定项目需要遵守的补充规则 |
| `workflows/README.md` | 工作流维护索引，说明命名、归属、扩展标准 |
| `workflows/*.md` | 各场景工作流源文件，会同步为 Windsurf / Antigravity 工作流，以及 Codex、Claude Code、DeepSeek Harness Skills |
| `workflows/references/` | 长工作流按 `<skill-name>--<topic>.md` 拆分的场景引用，会同步到普通工作流或对应 Skill 的 `references/` |
| `scripts/check-rules.py` | 规则仓库自检脚本，检查 manifest、索引、拼接结果和同步产物 |
| `sync-workflows.py` | 同步脚本，负责把源规则和工作流同步到各 AI 工具 |

## 新增规则流程

1. 判断归属：前后端都适用的个人规则进 `rules/common/`；前端个人规则进 `rules/frontend/`；不归属企业的后端个人规则进 `rules/backend/`；企业规范进 `rules/enterprise/<企业标识>/`，sky 当前使用 `rules/enterprise/sky/`；P0 红线和场景索引才进 `rules/global-rules.md`；通用流程进 `workflows/base.*.md`；跨项目工具配置、接入和排障流程进 `workflows/tool.*.md`；Kunlun 专属流程进 `workflows/kl.*.md`；sky 企业专属流程（绑定 sky 企业平台、跨 sky 各项目）进 `workflows/sky.*.md`；项目专属 skill 留在对应项目。
2. 搜索查重：先搜索 `rules/` 和 `workflows/`，已有相近内容时优先补充旧规则。
3. 定位章节：按 `rules/README.md` 和 `rules/rules-manifest.json` 找目标文件，按主题插入，禁止追加到无关文件末尾；工作流接近 500 行、读取被截断或包含多个独立场景时，按 `workflows/README.md` 拆入按需引用。
4. 规则质量自审：提炼稳定不变量和约束对象，检查未来绕过、合法场景误伤、事实失效、规则冲突和触发可见性；未通过时先重写。
5. 预览确认：向用户展示拟新增内容、质量审计摘要、目标文件和目标章节，等待确认；用户预览不替代 AI 自审。
6. 写入源文件：只改本仓库源文件，不改同步产物；新增规则文件时必须同步更新 `rules/rules-manifest.json` 和 `rules/README.md`。
7. 同步验证：在仓库根目录执行 `python3 sync-workflows.py --no-git`；同步脚本默认会先执行 `python3 scripts/check-rules.py --source-only`，同步后再执行 `python3 scripts/check-rules.py`。
8. 输出回执：说明实际同步目标、拼接规则源、Codex 可见性、二次自检和提交状态。

## 新增规则写法

一条可长期维护的规则应尽量包含：

- 核心原则：一句话说明规则要解决的问题。
- 适用场景：说明什么时候必须执行。
- 约束对象与边界：说明规则约束什么、不约束什么，以及当前事实变化后的处理方式。
- 硬性红线：列出禁止行为。
- 正反例：只保留最小抽象示例。
- 判断标准：让后续 AI 和维护者能快速自检。

## 同步说明

常用命令：

```bash
python3 sync-workflows.py --no-git
python3 scripts/check-rules.py
```

可选自动同步：`git config core.hooksPath scripts` 启用 `scripts/post-merge`，之后 `git pull` 拉到更新会自动执行 `sync-workflows.py --no-git`；hook 失败只警告不阻断 pull。未启用时仍需在 `git pull` 后手动同步。

同步后需要说明：

- 全局规则是否同步到 Codex `~/.codex/AGENTS.md`、Antigravity `~/.gemini/GEMINI.md`、Windsurf `~/.codeium/windsurf/memories/global_rules.md`、DeepSeek Harness `~/.dsh/AGENTS.md`；这些文件只承载常驻入口和 P0 红线。
- `base-global-rules` 可调用技能是否生成到 Codex / Claude Code / DeepSeek Harness 的 Skills 目录，以及 Windsurf / Antigravity 的全局规则工作流；用户可显式调用，模型在命中场景索引时自动加载。
- 工作流是否同步到 Windsurf / Antigravity 工作流目录。
- `workflows/references/` 是否按归属同步到普通工作流目录和对应 Codex Skill。
- Codex Skills 是否生成到 `~/.codex/skills/`；Claude Code Skills 是否生成到 `~/.claude/skills/`；DeepSeek Harness Skills 是否生成到 `~/.dsh/skills/`。
- Codex `prompt-input` 是否能看到代表性 Skills。
- 同步脚本内置自检是否执行；`--skip-rules-check` 只能在排障时使用，正常规则变更禁止跳过。

最终回复必须输出闭环验收回执：

- 自检：`python3 scripts/check-rules.py` -> OK / WARN / FAIL
- 同步：`python3 sync-workflows.py --no-git` -> OK / WARN / FAIL
- Codex 验证：`AGENTS.md` 落盘、Skills 数量、`prompt-input` 代表性 Skills 可见性
- 二次自检：同步后再次执行 `python3 scripts/check-rules.py` -> OK / WARN / FAIL
- 提交状态：未提交 / 已提交 commit hash；如果未推送也要说明
