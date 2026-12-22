# Sky Rules - AI 编码规范与工作流

统一管理多个 AI 编辑器（Windsurf、Antigravity/Gemini、Cursor 等）的全局规则和工作流。

## 目录结构

```
sky-rules/
├── AGENTS.md              # AI 入口说明：修改边界、先读顺序、新增规则流程
├── project-catalog.json   # 项目需求与接口文档来源目录
├── rules/                  # 全局规则
│   ├── README.md          # 全局规则维护索引
│   ├── rules-manifest.json # 全局规则拼接清单
│   ├── global-rules.md    # 常驻入口：P0 红线、场景索引、读取策略
│   ├── common/            # 前后端通用规则
│   ├── frontend/          # 前端专属规则
│   ├── backend/           # 个人后端规则
│   ├── enterprise/        # 企业规范，一家企业一个目录
│   └── projects/          # 项目专属规则
├── workflows/              # 工作流文件（所有编辑器共享）
│   ├── README.md          # 工作流维护索引
│   ├── references/        # 长工作流按场景读取的引用资源
│   ├── base.*.md           # 基础工作流
│   ├── kl.*.md             # Kunlun 项目专用工作流
│   └── tool.*.md           # 跨项目复用的工具配置、接入和排障工作流
├── scripts/                # 仓库维护脚本
│   └── check-rules.py      # 规则结构、索引和同步产物自检
├── sync-workflows.py       # 同步脚本（核心逻辑）
├── sync-targets.example.json # 新增编辑器同步目标配置示例
├── sync-to-editors-only.bat            # 双击：仅同步到编辑器，不执行 Git 操作
├── commit-push-and-sync-to-editors.bat # 双击：Git 提交、推送并同步到编辑器
└── README.md
```

## 前置依赖

同步脚本 `sync-workflows.py` 和 `scripts/check-rules.py` 仅使用 **Python 标准库**，无需 `pip install` 任何第三方包。唯一要求是本机装有 **Python 3.8+**（脚本用到 `X | Y` 类型注解语法）。

- **安装 Python（Windows）**：`winget install Python.Python.3.12`
  - 安装后请**新开一个终端**，PATH 才会生效。
  - Windows 自带一个商店占位别名 `C:\Users\<你>\AppData\Local\Microsoft\WindowsApps\python.exe`，运行它只会弹出应用商店。winget 安装会把真 Python 加到 PATH 更靠前的位置，新终端里裸 `python` 即指向真解释器；若仍命中占位别名，到「设置 → 应用 → 高级应用设置 → 应用执行别名」关掉 `python.exe`。
  - 验证：`python --version` 应输出 `Python 3.x.x` 而非无输出或弹窗。
- **macOS / Linux**：一般已自带 `python3`，命令里把 `python` 换成 `python3` 即可。

## 新电脑 / 新成员接入（4 步）

1. **克隆仓库**：`git clone https://github.com/pp63164938-g/sky-rules.git`，放到任意本地目录。
2. **装 Python**：见上方「前置依赖」，确认 `python --version` 正常。
3. **体检**：进入仓库目录跑 `python sync-workflows.py --doctor`。它会逐项报告源文件、各编辑器目标路径、是否可写；未安装的编辑器会自动 SKIP，不影响。看到「OK 当前电脑可以执行同步」即可继续。
4. **同步**：`python sync-workflows.py --no-git`。完成后重启对应编辑器/插件生效。
5. **（可选）启用自动同步**：`git config core.hooksPath scripts`。之后每次 `git pull` 拉到更新会自动跑一次同步，省去手动执行；hook 失败只警告不阻断 pull。不启用则每次 `git pull` 后手动跑第 4 步。

> 说明：`~/.sky-rules/local.json`（记录本机仓库路径）由脚本**首次运行时自动创建并回写**，无需手动填写；它和 `sync-targets.local.json`（本机私有同步目标）都不纳入 Git，属于每台机器的本地配置。公共规则与工作流随 Git 同步，`git pull` 即可获取他人更新，再跑一次同步落到本机编辑器。

## 维护入口

| 入口 | 面向对象 | 作用 |
|------|----------|------|
| `AGENTS.md` | AI | 进入本仓库后的优先读取入口，说明红线、先读顺序、文件职责和新增规则流程 |
| `project-catalog.json` | AI | 按独立条目记录本地、Git 或网页文档来源及项目专属读取要求 |
| `README.md` | 人 / AI | 仓库维护手册，说明目录结构、同步方式、接入方式和同步目标 |
| `rules/README.md` | 人 / AI | 全局规则维护索引，说明规则归属、章节策略、写法模板和维护自检 |
| `workflows/README.md` | 人 / AI | 工作流维护索引，说明工作流命名、归属、结构和扩展标准 |
| `scripts/check-rules.py` | 人 / AI | 规则仓库自检入口，检查 manifest、README 索引、拼接结果和同步产物 |

新增规则或工作流时，优先读取 `AGENTS.md`，再按场景读取 `rules/README.md` 或 `workflows/README.md`。个人规则按适用对象拆在 `rules/common/`、`rules/lang/`、`rules/frontend/`、`rules/backend/`、`rules/projects/` 中；企业规范放在 `rules/enterprise/<企业标识>/`。所有实际拼接文件由 `rules/rules-manifest.json` 统一登记；入口文件只做索引和流程说明。

### 全局规则拼接说明

`rules/rules-manifest.json` 是**所有编辑器共用的全局规则拼接清单**。同步脚本会按清单顺序读取 `rules/global-rules.md` 和清单中的个人规则、企业规范，生成各编辑器实际读取的完整全局规则。企业规范的维护入口是 `rules/enterprise/README.md`。

`rules/global-rules.md` 只保留常驻入口内容，例如 P0 红线、场景索引和读取策略。具体规则细节放到对应拆分文件中，便于 AI 和人按主题查找。

同步脚本会将它**自动映射**为各编辑器要求的文件名：

| 编辑器 | 同步后的文件路径 | 说明 |
|--------|-----------------|------|
| Antigravity | `~/.gemini/GEMINI.md` | 常驻入口：核心理念、P0 红线、场景索引 |
| Windsurf | `~/.codeium/windsurf/memories/global_rules.md` | 常驻入口：核心理念、P0 红线、场景索引 |
| Codex | `~/.codex/AGENTS.md` | 常驻入口：核心理念、P0 红线、场景索引 |
| Claude Code | `~/.claude/CLAUDE.md` | 常驻入口：核心理念、P0 红线、场景索引（经 `sync-targets.json` 接入） |
| DeepSeek Harness | `~/.dsh/AGENTS.md` | 常驻入口：核心理念、P0 红线、场景索引（经 `sync-targets.json` 接入） |

完整规则不直接拼接进常驻文件，而是生成为可单独调用的 `base-global-rules` 技能：

| 编辑器 | 规则调用方式 | 主动调用 | 被动调用 |
|--------|-------------|---------|---------|
| Codex | `~/.codex/skills/base-global-rules/SKILL.md` | 用户点名或输入 `/base-global-rules` | 命中场景索引时模型自动加载 |
| Claude Code | `~/.claude/skills/base-global-rules/SKILL.md` | 同上 | 同上 |
| DeepSeek Harness | `~/.dsh/skills/base-global-rules/SKILL.md` | 同上 | 同上 |
| Windsurf | `~/.codeium/windsurf/global_workflows/base-global-rules.md` | 用户显式要求按全局规则执行 | 命中场景索引时模型加载工作流 |
| Antigravity | `~/.gemini/antigravity/global_workflows/base-global-rules.md` | 同上 | 同上 |

> 常驻文件只保证 P0 红线始终可见，篇幅约 7 KB；完整细则、场景执行要求和维护约定通过 `base-global-rules` 技能按需加载，避免每个会话都注入完整拼接结果。

> 修改规则时应先通过 `rules/README.md` 和 `rules/rules-manifest.json` 找到目标源文件；新增规则文件后必须更新 manifest，运行同步脚本后各编辑器自动生效。

### 新增规则的维护流程

新增规则或工作流时遵循以下顺序：

1. 判断归属：前后端都适用的规则放 `rules/common/`；前端专属规则放 `rules/frontend/`；后端专属规则放 `rules/backend/`；P0 红线和场景索引才放 `rules/global-rules.md`；通用流程放 `workflows/base.*.md`；跨项目工具配置、接入和排障流程放 `workflows/tool.*.md`；Kunlun 专属流程放 `workflows/kl.*.md`；项目专属 skill 留在对应项目。
2. 搜索查重：先搜索 `rules/` 和 `workflows/`，已有相近内容时优先补充旧规则。
3. 定位章节：按 `rules/README.md` 和 `rules/rules-manifest.json` 找到目标文件，禁止追加到无关文件末尾；新增规则文件或新工作流时更新对应 README 索引。
4. 规则质量自审：AI 在预览前提炼不变量和约束对象，检查未来绕过、合法场景误伤、事实失效、规则冲突和触发可见性；未通过时先重写。
5. 预览确认：AI 展示拟新增内容、质量审计摘要和插入位置，用户确认后再修改源文件；用户预览不替代 AI 自审。
6. 自检验证：执行 `python3 scripts/check-rules.py`，确认 manifest、索引和拼接规则结构正确。
7. 同步验证：执行 `python3 sync-workflows.py --no-git`，确认拼接规则和 Skills 已同步到目标工具。

## 使用方式

### 同步脚本（推荐）

| 操作 | 双击 | 终端命令 |
|------|------|---------|
| **仅同步到编辑器，不执行 Git 操作（推荐）** | `sync-to-editors-only.bat` | `python sync-workflows.py --no-git` |
| **Git 提交、推送并同步到编辑器** | `commit-push-and-sync-to-editors.bat` | `python sync-workflows.py` |
| **只查看当前电脑会同步到哪里** | - | `python sync-workflows.py --print-targets` |
| **新电脑接入体检（推荐首次执行）** | - | `python sync-workflows.py --doctor` |
| **只验证多平台工作流伴随资源一致性** | - | `python sync-workflows.py --verify` |
| **规则仓库自检（推荐每次规则变更后执行）** | - | `python scripts/check-rules.py` |
| **强制预创建全部默认目标** | - | `python sync-workflows.py --no-git --include-missing-targets` |
| **跳过同步脚本内置自检（仅排障时使用）** | - | `python sync-workflows.py --no-git --skip-rules-check` |
| **启用 git pull 后自动同步（可选）** | - | `git config core.hooksPath scripts` |

**同步内容：**

| 源文件 | 目标路径 | 说明 |
|--------|----------|------|
| `workflows/*.md` | `~/.codeium/windsurf/global_workflows/` | Windsurf 工作流 |
| `workflows/*.md` | `~/.gemini/antigravity/global_workflows/` | Antigravity 工作流 |
| `workflows/*.md` | `~/.codex/skills/` | Codex Skills |
| `workflows/*.md` | `~/.claude/skills/` | Claude Code Skills（经 `sync-targets.json` 接入） |
| `workflows/*.md` | `~/.dsh/skills/` | DeepSeek Harness Skills（经 `sync-targets.json` 接入） |
| `workflows/references/*.md` | 普通工作流目录或对应 Codex Skill 的 `references/` | 按 `<skill-name>--<topic>.md` 归属并按需读取的引用资源 |
| `project-catalog.json` | 所有启用平台的 `base-project-context` 工作流或 Skill 同目录 | 项目上下文工作流伴随资源；内容必须与唯一源文件一致 |
| `rules/rules-manifest.json` | `~/.gemini/GEMINI.md` | Antigravity 全局规则（按 manifest 拼接） |
| `rules/rules-manifest.json` | `~/.codeium/windsurf/memories/global_rules.md` | Windsurf 全局规则（按 manifest 拼接） |
| `rules/rules-manifest.json` | `~/.codex/AGENTS.md` | Codex 全局规则（按 manifest 拼接并去除 frontmatter） |

### 规则仓库自检

`scripts/check-rules.py` 用于在同步前检查规则仓库是否还能闭环。它不会修改任何文件，只做结构和产物检查。

自检范围：

- `rules/rules-manifest.json` 是否结构正确、路径不重复、规则源文件存在
- `rules/common/`、`rules/frontend/`、`rules/backend/`、`rules/projects/` 下的规则文件是否都进入 manifest
- `README.md`、`AGENTS.md`、`rules/README.md`、`workflows/base.update-rules.md` 是否能指向 manifest、自检入口和规则质量自审门禁
- 按 manifest 拼接后的全局规则是否仍包含关键红线、联调、前端样式、跨接口字段、后端规则和同步验证规则
- `sync-workflows.py` 是否仍支持 `assembled_rules`、`codex_rules` 和 `workflows/README.md` 排除
- `workflows/references/` 中的引用是否有唯一归属、被主工作流链接且不存在断链
- 所有启用平台的 `project-catalog.json` 和工作流引用资源是否存在，并与源文件完全一致
- 已生成的 Codex `base-update-rules` Skill 是否能看到规则拆分定位和自检入口
- 已生成的 Codex `kl-gen-page` 是否使用精简主入口，并包含 5 个按需引用资源

同步脚本默认自动执行闭环：

1. 同步前执行 `python scripts/check-rules.py --source-only`，只检查源规则、索引和同步脚本能力。
2. 同步规则、工作流和 Codex Skills。
3. 验证所有启用平台的工作流伴随资源一致性。
4. 执行 Codex 落盘和 `prompt-input` 可见性验证。
5. 同步后执行 `python scripts/check-rules.py`，检查同步产物也已更新。

手动验收时可直接运行：

```powershell
python sync-workflows.py --no-git
python scripts/check-rules.py
```

`--skip-rules-check` 只用于排查自检脚本本身或同步脚本接入问题，正常规则变更禁止跳过闭环自检。

闭环验收回执应至少包含：

```text
自检：python3 scripts/check-rules.py -> OK
同步：python3 sync-workflows.py --no-git -> OK
Codex 验证：AGENTS.md 已落盘，Skills 20 个，prompt-input 可见 base-debugging/base-docs/kl-gen-page
二次自检：python3 scripts/check-rules.py -> OK
提交状态：未提交 / 已提交 <commit>
```

如果出现 `WARN` 或 `FAIL`，必须摘出关键原因和影响范围，禁止只回复“已完成”。

**同步特性：**
- 使用 Python `shutil` 处理文件复制，兼容中文路径
- 仓库路径自适应：脚本根据自身所在目录定位源文件，可克隆到任意目录
- 用户目录自适应：同步目标基于当前电脑的用户目录（`~` / `Path.home()`）
- 本机源仓库定位：普通同步自动将仓库路径写入 `~/.sky-rules/local.json`，供后续规则维护直接定位且不提交到 Git
- 目标目录可配置：其他电脑的 Gemini / Windsurf / Codex 目录不一致时，可通过环境变量覆盖同步目标
- 未使用工具自动跳过：未检测到 Windsurf / Antigravity / Codex / Agents 目录且未配置环境变量时，不会自动创建对应目录
- 编辑器可扩展：新增其他编辑器时优先通过 `sync-targets.json` / `sync-targets.local.json` 配置目标，不改 Python 同步逻辑
- 工作流资源包：`base-project-context` 与 `project-catalog.json` 不可拆分；`workflows/references/` 按 Skill 归属同步；所有启用目标自动校验缺失、过期和内容不一致
- 全局规则拼接：通过 `rules/rules-manifest.json` 维护规则源文件顺序，拆分源文件后仍生成完整全局规则
- 同步排除：目录同步支持 `exclude` 排除说明文件，内置工作流同步会排除 `workflows/README.md`
- 内置自检：正常同步默认执行同步前 `--source-only` 自检和同步后全量自检，避免只靠 AI 手动记忆闭环步骤
- Codex 加载验证：同步后自动检查 `~/.codex/AGENTS.md`、`~/.codex/skills/` 落盘，并通过 `codex-cli debug prompt-input` 验证 Skills 是否进入模型可见上下文
- 增量同步：比较修改时间，跳过未变更文件
- 镜像模式：自动删除目标目录中源不存在的文件
- `sync-to-editors-only.bat` 仅同步文件，不执行任何 Git 操作
- `commit-push-and-sync-to-editors.bat` 会自动执行 git commit + push，再同步文件

### 自定义同步目标

新电脑接入成本很低：先体检，再同步。

```powershell
python sync-workflows.py --doctor
python sync-workflows.py --no-git
```

`--doctor` 不会同步文件，只会检查：

- 仓库源文件是否存在
- 当前电脑解析到的 Codex / Antigravity / Windsurf / Agents 目标路径
- 每个目标路径来自默认约定、工具环境变量，还是 `SKY_RULES_*` 覆盖
- 目标或最近父目录是否可写

如果体检输出 `OK 当前电脑可以执行同步`，直接运行 `python sync-workflows.py --no-git`。

如果电脑没有使用某个工具，例如没有 Windsurf 或 Antigravity，`--doctor` 会显示 `SKIP`，普通同步会自动跳过，不会创建无用目录。只有以下情况才会同步到该工具：

- 已检测到该工具目录存在
- 已配置对应 `SKY_RULES_*` 环境变量
- 显式传入 `--include-missing-targets` 要求预创建默认目录

默认情况下，脚本使用当前用户目录下的常见路径：

| 目标 | 默认路径 |
|------|----------|
| Windsurf 工作流 | `~/.codeium/windsurf/global_workflows/` |
| Windsurf 全局规则 | `~/.codeium/windsurf/memories/global_rules.md` |
| Antigravity 工作流 | `~/.gemini/antigravity/global_workflows/` |
| Antigravity/Gemini 全局规则 | `~/.gemini/GEMINI.md` |
| Codex 全局规则 | `~/.codex/AGENTS.md` |
| Codex Skills | `~/.codex/skills/` |
| Claude Code 全局规则 | `~/.claude/CLAUDE.md`（经 `sync-targets.json` 接入，可用 `SKY_RULES_CLAUDE_RULES_FILE` 覆盖） |
| Claude Code Skills | `~/.claude/skills/`（经 `sync-targets.json` 接入，可用 `SKY_RULES_CLAUDE_SKILLS_DIR` 覆盖） |
| DeepSeek Harness 全局规则 | `~/.dsh/AGENTS.md`（经 `sync-targets.json` 接入，可用 `SKY_RULES_DSH_RULES_FILE` 覆盖；`$DSH_HOME` 非默认时设为 `$DSH_HOME/AGENTS.md`） |
| DeepSeek Harness Skills | `~/.dsh/skills/`（经 `sync-targets.json` 接入，可用 `SKY_RULES_DSH_SKILLS_DIR` 覆盖；`$DSH_HOME` 非默认时同步跟随该目录下的 `skills/`） |

如果某台电脑的目录不同，不要修改 `sync-workflows.py`，优先配置环境变量：

| 环境变量 | 作用 |
|----------|------|
| `SKY_RULES_WINDSURF_HOME` | 覆盖 Windsurf 根目录，默认派生 `global_workflows/` 与 `memories/global_rules.md` |
| `SKY_RULES_GEMINI_HOME` | 覆盖 Gemini 根目录，默认派生 `antigravity/global_workflows/` 与 `GEMINI.md` |
| `SKY_RULES_CODEX_HOME` | 覆盖 Codex 根目录，默认派生 `AGENTS.md` 与 `skills/` |
| `SKY_RULES_AGENTS_HOME` | 兼容早期 Agents 根目录，默认派生 `skills/` |
| `SKY_RULES_WINDSURF_WORKFLOWS_DIR` | 精确覆盖 Windsurf 工作流目录 |
| `SKY_RULES_WINDSURF_RULES_FILE` | 精确覆盖 Windsurf 全局规则文件 |
| `SKY_RULES_GEMINI_WORKFLOWS_DIR` | 精确覆盖 Antigravity 工作流目录 |
| `SKY_RULES_GEMINI_RULES_FILE` | 精确覆盖 Antigravity/Gemini 全局规则文件 |
| `SKY_RULES_CODEX_AGENTS_FILE` | 精确覆盖 Codex `AGENTS.md` 文件 |
| `SKY_RULES_CODEX_SKILLS_DIR` | 精确覆盖 Codex Skills 目录 |
| `SKY_RULES_AGENTS_SKILLS_DIR` | 兼容早期 Agents/Codex Skills 目录覆盖 |
| `SKY_RULES_DSH_RULES_FILE` | 精确覆盖 DeepSeek Harness 全局规则文件；`$DSH_HOME` 非 `~/.dsh` 时设为 `$DSH_HOME/AGENTS.md` |
| `SKY_RULES_DSH_SKILLS_DIR` | 精确覆盖 DeepSeek Harness Skills 目录；`$DSH_HOME` 非 `~/.dsh` 时设为 `$DSH_HOME/skills` |

兼容优先级：

1. 精确目标变量优先，例如 `SKY_RULES_GEMINI_RULES_FILE`
2. Sky Rules 根目录变量其次，例如 `SKY_RULES_GEMINI_HOME`
3. 工具自身环境变量，例如 Codex 的 `CODEX_HOME`
4. 默认用户目录约定，例如 `~/.gemini/GEMINI.md`

新电脑首次配置建议先执行：

```powershell
python sync-workflows.py --doctor
```

确认输出路径和可写状态符合当前电脑的 Codex / Antigravity / Windsurf 配置后，再执行同步。

PowerShell 临时配置示例：

```powershell
$env:SKY_RULES_WINDSURF_HOME = "$env:USERPROFILE\.windsurf"
$env:SKY_RULES_GEMINI_HOME = "D:\Tools\gemini"
python sync-workflows.py --no-git
```

PowerShell 持久配置示例：

```powershell
[Environment]::SetEnvironmentVariable("SKY_RULES_WINDSURF_HOME", "$env:USERPROFILE\.windsurf", "User")
[Environment]::SetEnvironmentVariable("SKY_RULES_GEMINI_HOME", "D:\Tools\gemini", "User")
```

重新打开终端后执行：

```powershell
python sync-workflows.py --doctor
python sync-workflows.py --no-git
```

### 扩展其他编辑器

新增其他编辑器时，优先使用配置文件，不直接改 `sync-workflows.py`：

当同步目标的 `source` 为 `workflows` 时，`mirror` 和 `agents_skills` 模式会自动同步 `base-project-context` 的 `project-catalog.json`，并按 `<skill-name>--<topic>.md` 归属同步 `workflows/references/`。新平台不需要额外维护伴随资源目标；如果新增的工作流同步模式尚未实现资源布局，体检、同步和 `--verify` 必须失败，禁止产生缺少引用或目录文件的平台产物。

| 文件 | 用途 | 是否建议提交 |
|------|------|--------------|
| `sync-targets.json` | 团队共享的新编辑器同步目标 | 是 |
| `sync-targets.local.json` | 某台电脑自己的同步目标或临时路径 | 否，已被 `.gitignore` 忽略 |
| `sync-targets.example.json` | 配置示例 | 是 |

配置示例：

```json
{
  "targets": [
    {
      "name": "示例编辑器全局规则",
      "mode": "codex_rules",
      "source": "rules/rules-manifest.json",
      "target": "${HOME}/.example-ai/AGENTS.md",
      "target_env": "SKY_RULES_EXAMPLE_RULES_FILE",
      "detect": "${HOME}/.example-ai"
    },
    {
      "name": "示例编辑器工作流",
      "mode": "mirror",
      "source": "workflows",
      "target": "${HOME}/.example-ai/workflows",
      "target_env": "SKY_RULES_EXAMPLE_WORKFLOWS_DIR",
      "detect": "${HOME}/.example-ai",
      "pattern": "*.md",
      "exclude": ["README.md"]
    }
  ]
}
```

字段说明：

| 字段 | 说明 |
|------|------|
| `name` | 体检和同步输出中展示的目标名称 |
| `mode` | 同步模式：`mirror` 镜像目录、`file` 直接复制文件、`assembled_rules` 按 manifest 拼接规则文件、`codex_rules` 按 manifest 拼接并去除 frontmatter、`rules_stub` 只生成常驻入口和调用指引、`rules_skill` 生成可调用的 `base-global-rules` 技能、`rules_workflow` 给无技能目录的编辑器生成规则工作流、`agents_skills` 由工作流生成 Skill |
| `source` | 源文件或源目录，默认相对 `sky-rules` 仓库根目录 |
| `target` | 默认目标路径，支持 `${ROOT}`、`${HOME}`、`~` 和系统环境变量 |
| `target_env` | 精确覆盖目标路径的环境变量名 |
| `detect` | 工具检测目录；不存在且未配置环境变量时，默认同步会跳过该目标 |
| `pattern` | `mirror` / `agents_skills` 使用的文件匹配规则，默认 `*.md` |
| `exclude` | 可选，按文件名排除不参与目录同步或 Skill 生成的说明文件，例如 `["README.md"]` |

新增后先运行：

```powershell
python sync-workflows.py --doctor
```

确认新增目标显示正常，再执行同步。

## 维护说明

> ⚠️ **核心原则：所有规则和工作流的修改，必须在 `sky-rules/` 仓库中进行，严禁直接修改编辑器目录下的文件。**
> 编辑器目录中的文件是**同步产物**，直接修改会在下次同步时被覆盖丢失。

- **修改规则** → 先读 `rules/README.md` 和 `rules/rules-manifest.json` → 编辑目标规则源文件 → 执行 `python3 sync-workflows.py --no-git`（内置前后自检）或双击 `sync-to-editors-only.bat`
- **新增规则文件** → 更新 `rules/rules-manifest.json` 和 `rules/README.md` → 执行 `python3 sync-workflows.py --no-git`（内置前后自检）
- **修改工作流** → 编辑 `workflows/*.md` → 执行 `python3 sync-workflows.py --no-git`（内置前后自检）或双击 `sync-to-editors-only.bat`
- **新增大章节或新工作流** → 同步更新 `rules/README.md` 或 `workflows/README.md`
- **版本控制**：通过 Git 管理变更历史，可追溯、可回滚
- **多设备同步**：其他设备克隆仓库后运行同步脚本即可
- **AI 优化规则**：让 AI 在 sky-rules 仓库中直接修改，修改后运行同步脚本
