# Code Guarder 运行流程与核心指令设计说明书

## 1. 目的与范围

本文说明工具如何从 PR 生成检视报告，以及核心提示词如何引导问题发现与复核。以当前 Python 实现为准，覆盖本地上下文准备、Agent 检视、结果复核和报告输出。

用户反馈：工具对 openHiTLS PR 的检视问题准确率达到 50%+，能够发现密码算法和协议实现中的安全问题。当前仓库未包含对应评测数据；本文解释可能支撑该效果的设计机制，不将机制分析视为统计验证。

若统计口径为“人工确认有效的问题数 / 报告问题数”，应称为问题精确率。该指标不等于缺陷召回率，也不能直接推导安全问题子集的精确率。

## 2. 设计概览

核心设计是：限定变更范围，以完整仓库补充上下文，沿调用关系寻找问题，再通过第二轮代码复核过滤候选。

```mermaid
flowchart TD
    A[PR URL] --> B[获取元数据、克隆或复用仓库]
    B --> C[将 PR head 合入目标分支]
    C --> D{合并成功?}
    D -->|是| E[目标分支与合并结果比较]
    D -->|否| F[共同祖先与 PR head 比较]
    E --> G[review_context.json]
    F --> G
    G --> H[加载项目规则；可选初始化项目说明]
    H --> I[Codex 默认检视]
    H --> J[可选 Claude / Gemini / OpenCode 并行检视]
    I --> K[解析首轮报告]
    J --> K
    K --> L[第二轮逐条回查代码、合并和复核]
    L --> M{解析出复核问题?}
    M -->|是| N[生成最终报告]
    M -->|否| O[回退合并首轮问题]
    O --> N
    N --> P[可选发布 PR 行内评论]
```

图示为默认启用复核的路径。`--no-consolidate` 可跳过复核；当前多报告场景下的跳过行为存在限制，见第 8 节。

### 2.1 组件职责

| 组件 | 职责 |
| --- | --- |
| `scripts/fetch_pr.py` | 获取 PR、准备检视分支、确定比较基线、生成上下文 |
| `scripts/run_review.py` | 组装提示词、运行检视器、解析结果、复核和生成报告 |
| `scripts/gitcode_review.py` | 串联 GitCode PR 获取、已有 Markdown 复制、检视与评论发布 |
| `scripts/pr_comments.py` | 处理问题位置、评论筛选和平台发布 |
| `scripts/publish_comments.py` | 根据已有报告单独发布评论 |
| `references/prompt-templates.md` | 提示词参考材料；主流程未读取此文件作为运行模板 |

### 2.2 当前默认配置

| 项目 | 默认行为 |
| --- | --- |
| 首轮检视器 | Codex；其他检视器按参数开启 |
| 复核 | 开启；只有一个首轮报告也执行 |
| 复核模型 | `codex-spark`，映射到 `gpt-5.3-codex-spark` |
| Codex 推理强度 | `xhigh` |
| 初始化 | 通过 `--init` 开启 |
| 初始化 / 首轮检视超时 | 600 秒 / 1800 秒 |
| Codex 执行模式 | 默认绕过内部审批和沙箱；可用 `--codex-use-sandbox` 切换 |

首轮 Codex 未在工具中固定模型名，使用 CLI 配置。推理强度和模型选择是执行配置，不能单独证明效果提升。

## 3. 运行流程

### 3.1 获取 PR 与建立比较基线

`fetch_pr.py --clone` 解析平台和 PR 编号，获取元数据，克隆或复用仓库，拉取 PR head 和目标分支。

- 正常路径：从目标分支创建检视分支，一次性合入 PR head。比较目标分支与合并结果，观察变更在目标代码上的效果。
- 冲突路径：中止合并，检视 PR head 相对目标分支共同祖先的变化。此时未验证合入目标分支后的行为。
- 浅克隆历史不足时，会尝试加深历史；仍找不到共同祖先则可能失败。

输出 `review_context.json`，记录仓库目录、PR 元数据、`base_ref`、`head_ref`、`merge_status` 和变更文件列表；另输出 `changed_files.txt`。

实现：[`fetch_pr.py`](../scripts/fetch_pr.py) 中的 `_prepare_merge_review_branch()`、`get_changed_files()`。基线细节见 [PR 获取流程](fetch_pr_workflow.md)。

### 3.2 加载项目上下文

项目上下文有两类：

1. 项目说明：可选生成 `CLAUDE.md`、`GEMINI.md`、`AGENTS.md`，描述目录、技术栈、约定、构建测试命令和关键文件。Codex 与 OpenCode 共用 `AGENTS.md`，已有文件会被复用。
2. 检视规则：读取被检视仓库的 `.code-guarder/review-rules.md`、`--custom-rules-file` 和 `--custom-rules`，合并到首轮及复核提示词。

规则设计优先级为：命令行文本 > 外部规则文件 > 项目本地规则。实现通过文本拼接和提示词表达优先关系，没有程序化的规则冲突求解器。

GitCode 一键入口还会复制来源仓库根目录已有的 `*.md` 到检视目录。该机制可沿用项目说明，但不表示工具内置了 openHiTLS 专用知识。

实现：`load_custom_rules()`、`build_agents_md_init_prompt()`、`init_ai_tools()`、`copy_markdown_files()`。

### 3.3 首轮问题发现

`generate_review_prompt()` 将 PR 标题、基线、仓库位置、分类后的变更文件及项目规则组成任务。

Agent 按以下顺序工作：

1. 阅读 diff 统计，理解变更目的。
2. 逐文件读取 diff；按需读取完整文件和相关实现。
3. 检查变更函数的调用者、新 API 的使用方式。
4. 检查安全性、边界、错误路径、资源、兼容性及汇编实现。
5. 仅报告变更行上的问题，输出位置、问题代码和修复建议。

`run_parallel_reviews()` 通过线程池运行已启用的 CLI。各检视器接收同一份核心提示词；当前实现没有按模型分配“架构专家”“密码专家”等独立职责。

这是按需检索仓库的 Agent 工作方式。它减少一次性塞入全部代码的需求，但仍受模型上下文、执行时间和搜索覆盖范围限制。

### 3.4 解析与保存首轮结果

工具提取 `===ISSUE=== ... ===END===` 块，并生成每个检视器的 Markdown、HTML、JSON 报告。

没有解析到问题时，仍可保存原始输出和空报告。空报告表示“没有解析出结构化问题”，不等于代码已被证明没有缺陷。

### 3.5 第二轮复核

`generate_consolidation_prompt()` 将首轮报告和项目规则交给复核模型，要求：

1. 逐条回查代码和 diff，确认问题存在。
2. 删除误报，按实际影响调整严重度。
3. 检查修复建议，补充或纠正修复。
4. 合并重复问题，保留有效的独有发现。
5. 输出发现来源和置信度。

单个首轮报告同样要求独立重查。这是第二次模型检视，不是人工复核或自动化漏洞复现。

### 3.6 报告与评论

最终输出 `final_report.md/html/json`。发布阶段可按严重度、置信度和数量筛选问题，通过 `--publish-comments` 启用；`--publish-comments-dry-run` 生成评论计划。

GitCode 一键入口默认启用初始化、OpenCode 和评论发布；Codex 仍按主流程默认开启。

主要留存文件：

```text
review_prompt.md
<reviewer>_output.txt
<reviewer>_review.md/html/json
consolidation_prompt.md
consolidation_output.txt
final_report.md/html/json
```

留存提示词、原始输出和阶段报告，便于追溯误报来自首轮发现、复核判断还是解析回退。

## 4. 核心指令设计

以下英文为运行提示词摘录。实际定义位于 [`run_review.py`](../scripts/run_review.py) 的 `generate_review_prompt()` 和 `generate_consolidation_prompt()`。

| 设计目标 | 核心指令 | 作用 |
| --- | --- | --- |
| 锁定代码现场 | `Review ONLY the local repository checkout in the current working directory.` | 以本地检视版本作为判断对象 |
| 明确比较范围 | `git diff --stat {base_ref} {head_ref}`；`git diff {base_ref} {head_ref} -- <file>` | 从 PR 范围进入具体变更 |
| 补齐上下文 | `If you need more context, read the full file or search for related code` | 检查上游校验、类型、状态和清理逻辑 |
| 跟踪影响 | `When you find a changed function, check its callers` | 将局部修改与调用条件、返回值处理连接起来 |
| 检查 API 契约 | `When you see a new API, verify it's used correctly` | 检查实现和调用方假设是否一致 |
| 限制报告范围 | `Only flag issues in CHANGED lines (code or docs, not pre-existing issues)` | 减少历史问题与本次 PR 无关的噪声 |
| 要求具体修复 | `Provide working fixes, not just descriptions` | 促使问题说明落实到可审查的代码建议 |
| 注入领域规则 | `Treat these rules with HIGH PRIORITY` | 允许项目约束覆盖或补充通用关注点 |
| 单报告也复核 | `For a single report, independently recheck every finding against the repository.` | 避免单模型候选直接等同于最终结论 |
| 回查事实 | `For each issue, verify it's a real problem by checking the file (code or docs)` | 要求复核模型重新寻找代码证据 |
| 过滤误报 | `Remove false positives` | 明确允许否定首轮发现 |
| 保留独有发现 | `Keep unique valid issues` | 不以多数票作为问题有效性的必要条件 |
| 核实修复 | `Verify the proposed fix; supply a concrete fix if it is missing or incorrect` | 检查诊断与修复是否一致 |

### 4.1 首轮检查范围

通用关注点包含安全漏洞、空指针和边界、错误返回、兼容性、资源释放及并发问题。汇编额外覆盖：

- ABI 和调用约定。
- 寄存器、栈保存恢复及栈对齐。
- 内存寻址、边界和寄存器破坏。
- 指令特性及架构保护条件。

文档、配置和 CI 也纳入范围。因此统计整体精确率时，应区分安全问题、普通缺陷与文档问题。

### 4.2 首轮执行约束

首轮提示词要求只使用本地 Git 和文件检查，禁止联网搜索、访问 PR 页面、编译、构建和运行项目测试。Git 命令失败时改用其他本地命令或直接读文件。

这些约束控制检视方式，不构成动态验证。复核提示词没有完整重复首轮硬约束，不能据此宣称两个阶段都由相同约束强制执行。提示词约束也不同于进程权限隔离。

## 5. 输出契约

每个问题必须独立输出一个块，不附加总结或表格：

````text
===ISSUE===
FILE: <仓库相对路径>
LINE: <行号或范围>
SEVERITY: critical|high|medium|low
TITLE: <标题>
REVIEWERS: <发现该问题的检视器，仅复核阶段>
CONFIDENCE: trusted|likely|evaluate
PROBLEM: <问题及影响>
CODE:
```
<问题代码>
```
FIX:
```
<修复建议>
```
===END===
````

首轮不要求 `REVIEWERS` 和 `CONFIDENCE`。严重度表示影响，置信度表示判断确定性，二者分开：

| 置信度 | 复核提示词定义 |
| --- | --- |
| `trusted` | 多个检视器发现，且复核模型已检查代码 |
| `likely` | 单个检视器发现，且复核模型已检查代码 |
| `evaluate` | 仍需人工确认影响或修复 |

字段约束改善解析、定位和人工复查效率，不保证代码片段可编译、修复有效或安全结论成立。回退路径的置信度赋值也不满足上述全部条件，见第 8 节。

## 6. 对密码算法与协议检视的作用

以下为设计机制分析，示例用于解释检查方式，不代表仓库已验证的真实漏洞。

| 机制 | 适用场景示例 | 预期作用 |
| --- | --- | --- |
| 追踪调用关系 | 验签返回失败后，上层是否仍继续推进状态 | 识别跨函数安全条件断裂 |
| 读取完整上下文 | 长度来源、缓冲区分配与写入边界是否匹配 | 发现越界，也排除已有上游校验造成的误报 |
| 检查错误路径和状态 | 校验失败后是否保留错误状态或返回成功 | 识别失败处理与协议行为不一致 |
| 显式检查汇编 | 优化路径中的寄存器保存、寻址或架构条件 | 扩大对密码优化实现的覆盖 |
| 注入项目规则 | 项目明确规定的参数约束、错误码和安全接口用法 | 为通用检视补充领域条件 |
| 第二轮回查 | 首轮推测缺少校验，复核检查调用者与公共入口 | 减少局部阅读造成的误报 |

当前主提示词未内置完整的密码算法、TLS 或 X.509 规范清单。领域判断依赖模型已有知识、仓库代码和运行时提供的规则；不能视为形式化证明或标准符合性验证。

多模型可能扩大候选覆盖，但各模型可能产生相关错误。实际运行还需确认是否启用了多个模型，以及 OpenCode 使用的底层模型是否与其他检视器不同。

## 7. 使用示例

从 PR 创建上下文并执行默认检视与复核：

```bash
python3 scripts/fetch_pr.py "<PR_URL>" --clone -o ./workspace
python3 scripts/run_review.py \
  --context ./workspace/review_context.json \
  -o ./review-output
```

加入项目初始化、额外检视器与团队规则：

```bash
python3 scripts/run_review.py \
  --context ./workspace/review_context.json \
  --init --opencode \
  --custom-rules-file ./team-rules.md \
  -o ./review-output
```

规则文件由使用方提供。仓库当前未附带 openHiTLS 专用规则集。

## 8. 实现边界

| 边界 | 当前行为及影响 |
| --- | --- |
| 复核零结果与失败未区分 | 未解析出复核问题时，回退合并首轮结果；“全部候选被否定”也可能重新引入首轮问题 |
| 回退置信度偏强 | 回退将候选标为 `likely`，再按同文件、行号距离不超过 5、标题相似度大于 0.6 合并并标为 `trusted`；这不等于完成代码验证 |
| 跳过复核的多报告路径 | `--no-consolidate` 下，仅单报告分支生成最终报告；多报告场景没有相应汇总分支 |
| 静态证据有限 | 首轮禁止构建和测试；模型提出的修复不保证经过运行验证 |
| 提示词依从性有限 | 变更行限制、逐文件覆盖和调用追踪主要依赖模型遵循指令，不能据此证明全部执行到位 |
| 基线保存为引用 | 上下文保存 `base_ref/head_ref`，未统一固定为不可变提交；复用工作区时应注意引用变化 |
| 文档与实现有差异 | 参考模板的角色分工和 README 的能力描述，应以实际生成的提示词与执行日志核对 |

上述为当前实现行为记录，本文未修改代码。

## 9. 效果评估口径

建议按固定 PR 样本、提交版本、模型配置和规则版本记录：

- 首轮候选数、复核保留数及人工确认有效数。
- 安全问题、一般缺陷、文档问题各自的精确率。
- 单模型、多模型、有无复核、有无项目规则的对照结果。
- 复核正常完成、零有效问题和执行失败的独立状态。
- 已知缺陷的检出情况，以及人工复查成本。

问题精确率 = 人工确认有效的问题数 / 去重后的报告问题数。

缺陷召回率 = 检出的真实缺陷数 / 样本中全部真实缺陷数；只有建立完整缺陷标注后才能计算。

当前可从代码确认的是检视机制及其边界。50%+ 的统计结果及各机制的贡献，需要结合实际报告和人工标注验证。
