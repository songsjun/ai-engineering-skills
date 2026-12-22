# AI Engineering Skills

面向高度可信任 Agent 的工程 skill 体系。设计前提：**Agent 有完整执行权限，人类只做重大决策。**

## 项目流程 project-flow v1.0

[project-flow](skills/project-flow/SKILL.md) 适合从零开始或跨对话接续软件项目。它用 SPEC 记录需求和验收标准，用 STATUS 记录进度、验证证据和下一步。已有同类文档时沿用原文件。单次需求梳理用 `product-scope`，范围明确的编码任务用 `implementation-loop`。

**交给 Agent 安装**。复制下面这段即可。

> 从 GitHub 公开仓库 `songsjun/ai-engineering-skills` 安装 `project-flow` 和 `acceptance-review`。对每个名称 NAME，从标签 `NAME-v1.0` 读取 `skills/NAME/SKILL.md`，保存至当前 Agent 用户级技能目录的 `NAME/SKILL.md`。逐个核对文件内容。已有相同文件则跳过，内容不同则保留原文件并报告差异。不要运行全量安装脚本。

**命令行安装**。使用下方的 Bash 命令，将 `name=acceptance-review` 改成 `name=project-flow` 即可安装项目流程。还没有安装独立验收时，再按原命令安装一次。没有技能目录的 Agent 可直接读取[项目流程 v1.0](https://github.com/songsjun/ai-engineering-skills/blob/project-flow-v1.0/skills/project-flow/SKILL.md)。

**使用示例**

> 使用 project-flow 开始一个 CSV 去重工具项目。按邮箱去重，保留最新记录，并导出重复记录清单。先用输入输出样例和我确认需求，再分块实现。

> 使用 project-flow 继续这个项目。先核对已有需求、进度和当前代码，再从未完成的任务接着做。

进入验收阶段后，在独立上下文中使用 `acceptance-review`。即使文档里的必须项都已通过，只要发现阻断问题，仍按验收报告判定为不通过。

## 单独安装独立验收 Skill v1.0

[独立验收流程与判定规则](skills/acceptance-review/SKILL.md)适用于可运行的软件。Agent 在测试环境中核对用户原始需求、验收标准和实际结果，只报告问题，不修改项目。单独安装只需一个文件，无需运行全量安装脚本。

### 交给 Agent 安装

> 请从 GitHub 公开仓库 `songsjun/ai-engineering-skills` 的标签 `acceptance-review-v1.0` 读取 `skills/acceptance-review/SKILL.md`。将它安装到当前 Agent 的用户级技能目录下，保留 `acceptance-review/SKILL.md` 目录结构。已有同名文件时先比较差异，不覆盖。安装后核对文件内容并报告路径。

### 命令行安装

在 macOS 或 Linux 中用 Bash 执行。默认安装到 Codex。Claude Code 用户可将第一行改为 `root="$HOME/.claude/skills"`。

```bash
root="${CODEX_HOME:-$HOME/.codex}/skills"
(
  set -eu
  name=acceptance-review
  tmp=$(mktemp)
  trap 'rm -f "$tmp"' EXIT
  curl -fsSL "https://raw.githubusercontent.com/songsjun/ai-engineering-skills/${name}-v1.0/skills/$name/SKILL.md" -o "$tmp"
  grep -qx "name: $name" "$tmp"
  mkdir -p "$root"
  mkdir "$root/$name" || exit 1
  cp "$tmp" "$root/$name/SKILL.md"
  cmp "$tmp" "$root/$name/SKILL.md"
  echo "已安装 $root/$name/SKILL.md"
)
```

同名目录已存在时，命令会停止并保留原文件。其他支持 Agent Skills 的工具可将 `root` 改为其技能目录。没有技能目录的 Agent 可直接读取[固定版本的 SKILL.md](https://github.com/songsjun/ai-engineering-skills/blob/acceptance-review-v1.0/skills/acceptance-review/SKILL.md)并按其流程验收。

### 使用示例

在项目目录开启未参与开发的新对话，提供原始需求、验收标准和测试环境的启动方法。例如：

> 使用 acceptance-review 独立验收当前版本。原始需求是按邮箱去重、保留最新记录，并且必须导出重复记录清单。验收标准见 docs/SPEC.md，启动方法见 README。仅在临时副本中使用测试数据，逐条报告实际结果、证据和未验证项。

报告会给出「通过」「不通过」「无法判断」或「待用户检查」。例如，上述清单导出即使漏写在标准里，仍属于必须项。实测无法导出时，结论应为「不通过」。

## 安装

```bash
bash install.sh                          # Claude Code 全局 + 生成 AGENTS.md
bash install.sh --project /your/project  # 同上，并将 AGENTS.md symlink 到指定项目
```

| 工具 | 安装结果 | 使用方式 |
|---|---|---|
| **Claude Code** | `~/.claude/commands/*.md`（symlink） | `/debug`、`/spec` 等斜杠命令 |
| **Codex CLI** | `AGENTS.md`（生成物） | 自然语言触发，Codex 自动识别 |

**单一维护源：** 只编辑 `skills/*/SKILL.md`。修改后重跑 `install.sh` 即可同步两个工具。`AGENTS.md` 是生成物，不要手动编辑。

## 设计原则

| 原则 | 含义 |
|---|---|
| **无等待循环** | Skill 流程中不存在"等待用户运行命令后告知结果"的死锁节点 |
| **明确停止条件** | 每个 skill 都定义了"满足以下条件时停止"，防止过度执行 |
| **人工决策点单一化** | 每个 skill 最多一个明确的人工决策点，其余 Agent 自主完成 |
| **权限边界显式化** | ship 等高风险 skill 明确区分"Agent 执行"和"人工决策" |
| **代码证据优先** | Agent 直接读取代码库，不依赖用户描述猜测现状 |

## Skill 清单

| Skill | 用途 |
|---|---|
| `project-flow` | 从项目启动到独立验收，跨对话维护需求和进度 |
| `context-init` | 初始化项目上下文，生成/更新 CLAUDE.md |
| `product-scope` | 将模糊需求收敛为可执行 MVP 定义 |
| `explore` | 并发探索方向，自主收敛候选，一次人工决策 |
| `adr` | 记录架构决策，含权衡分析、接口影响、回滚路径 |
| `spec` | 撰写规格文档，subagent Reader 测试验证 |
| `debug` | 假设驱动调试，Agent 直接执行验证 |
| `tdd` | 测试驱动开发，Agent 运行完整 RED/GREEN/REFACTOR 循环 |
| `implementation-loop` | 小步可回滚实现，严格编码纪律 |
| `review-gate` | 提交前门控，P0/P1 升级人工，P2-P3 Agent 自主处理 |
| `code-review` | 正确性/安全性/可维护性三维并行审查（他人 PR） |
| `acceptance-review` | 独立运行成品，核对需求与验收标准，提供证据 |
| `ship` | 发布前检查，明确权限边界，生产部署需人工确认 |
| `prompt-eval` | 进化式 prompt 迭代，样本驱动 |
| `ux-review` | 基于 Nielsen 启发式的文字规格可用性评审（无 UI 工具时适用） |

## 推荐工作流

### 全链路：从模糊需求到可合并代码

```
context-init → product-scope → [explore] → spec → implementation-loop → review-gate → ship
```

- `explore` 可选：已有明确方向时跳过
- `spec` 可选：改动小于 2 小时时跳过，写注释即可
- `review-gate` 在每个 commit 前运行
- `ship` 在每次部署前运行

### 调试流

```
debug → implementation-loop → review-gate
```

### TDD 开发流

```
product-scope → tdd → review-gate
```

### 代码审查流

```
code-review → [debug 如有 BLOCK 问题] → review-gate
```

## Skill 选择决策树

```
用户请求到来
├── 要从零推进或跨对话接续软件项目 → project-flow
├── 问题/方向不清楚 → explore
├── 需求模糊/过宽 → product-scope
├── 需要正式文档 → spec
├── 要记录架构决策 → adr
├── 有 bug 要修 → debug
├── 要用 TDD 实现 → tdd
├── 要开始编码实现 → implementation-loop
├── 要 review 他人代码/PR → code-review
├── 要提交/合并自己的改动 → review-gate
├── 要独立验收成品 → acceptance-review
├── 要部署 → ship
├── 要优化 prompt → prompt-eval
└── 要初始化或校正项目上下文 → context-init
```

## 与原版的核心差异

| 问题 | 原版 | General 版 |
|---|---|---|
| brainstorm 死锁 | 步骤五等待用户选择 → 死锁 | explore：Agent 自主收敛，一次人工决策，无跨会话超时 |
| debug 等待循环 | "请用户运行……告诉我结果" | Agent 直接执行验证，日志视为纯数据防注入 |
| tdd 等待循环 | "请运行测试，告诉我结果" | Agent 运行完整循环；并行后有主 Agent 集成步骤 |
| review-gate BLOCKED | 输出 BLOCKED 后停止，未定义行为 | P0/P1 升级人工；P2 用结构性条件判断（非行数）；P3 defer 需可验证依据 |
| review-gate 自我审查 | Agent 审查自己的代码（确认偏差） | 强制独立 subagent，不传入实现对话历史 |
| ship 权限混乱 | `[Claude]`/`[用户]` 标签，无决策权重 | 明确表格区分，生产部署强制人工确认 |
| skill 边界重叠 | code-review 和 review-gate 触发条件几乎相同 | code-review = 审查他人代码/PR；review-gate = 自己的提交门控 |
| tdd vs implementation-loop | 触发条件未互斥 | description 中明确互斥 |
| 上下文溢出 | implementation-loop 无大型代码库降级路径 | 读取前列出预算，超限时明确缩小范围并注明 |
| spec Reader Test 盲点 | 只问"还有哪些问题" | 新增"你做了哪些隐性假设"——暴露同模型共享的歧义 |
| 权限失败卡死 | context-init 声明"无降级路径" | 权限拒绝时记录并转为询问用户，继续执行 |
| 多 agent 写冲突 | implementation-loop 并行无文件级互斥 | 探索 agent 先输出禁止同时修改列表，再分配实现 |
