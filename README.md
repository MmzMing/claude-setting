# Skills 目录说明

本目录共收录 **32 个 skill**，按在工作流中的位置分为「需求计划 / 计划实施 / 复盘审核 / 其他」四类。

> **调用方式**：标注「手动」的 skill 设置了 `disable-model-invocation: true`，只能由用户显式 `/技能名` 调用；标注「自动」的由模型根据 description 中的场景自行判断触发，也可手动调用。

## 需求计划

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| grill-me | `grill-me/` | 追问式入口，本身不含逻辑，转发到 `grilling`。用于显式启动对计划或设计的压力测试。 | 手动 `/grill-me` |
| grilling | `grilling/` | 真正的追问引擎：把计划画成决策树，按「前沿」分批提问，每题附推荐答案；事实由子 agent 自查，决策留给用户；前沿清空且用户确认前不许动手。 | 自动 / 手动 |
| sharpen | `sharpen/` | 不追问，改为换视角：先答「高手会做什么 / 从多原始的材料起步 / 用什么方法工具 / 什么能证明结果对」四问，再重写 prompt；能用实验定夺的做原型后推荐，偏好类选择留给用户。 | 手动 `/sharpen` |
| in-your-own-words | `in-your-own-words/` | 用自己的话复述所理解的用户目标与要解决的问题，先对齐认知再开工。 | 手动 `/in-your-own-words` |
| to-tickets | `to-tickets/` | 把计划、spec 或对话拆成 tracer-bullet 垂直切片工单，每张声明阻塞边；宽重构走 expand–contract；先与用户确认粒度和依赖，再发布到配置的 tracker。 | 手动 `/to-tickets` |
| to-spec | `to-spec/` | 把当前对话直接综合成 spec 并发布到 tracker，不做采访；先确认测试 seam，再套用含 Problem / Solution / User Stories / Implementation Decisions / Testing Decisions 的模板，打 `ready-for-agent` 标签。 | 手动 `/to-spec` |
| grill-with-docs | `grill-with-docs/` | 追问式入口，同时转去 `grilling` 和 `domain-modeling`，边问边把术语写进 `GLOSSARY.md`、把决策写进 ADR。 | 手动 `/grill-with-docs` |
| domain-modeling | `domain-modeling/` | 主动打磨领域模型：挑战含糊术语、用具体场景压测概念边界、与代码交叉核对，当场更新 `GLOSSARY.md`；附 `GLOSSARY-FORMAT.md` 与 `ADR-FORMAT.md`。 | 自动 / 手动 |
| wayfinder | `wayfinder/` | 把一个超过单会话容量的大目标画成 tracker 上的共享地图，以「决策工单」逐张推进直到路径清晰；含 fog of war、四种工单类型、frontier / claim / resolve 流程。 | 手动 `/wayfinder` |

## 计划实施

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| codebase-design | `codebase-design/` | 深模块的共享词汇与设计原则：模块 / 接口 / seam / adapter / 深度 / leverage / locality；附 `DEEPENING.md`（按依赖类别安全地加深一簇模块）与 `DESIGN-IT-TWICE.md`（并行 3+ 子 agent 设计多个截然不同的接口再比较）。 | 自动 / 手动 |
| improve-codebase-architecture | `improve-codebase-architecture/` | 扫代码库找「加深机会」，先用 git 历史锁定热点，再派子 agent 找摩擦点，生成写到系统临时目录的自包含 HTML 报告（含前后对比图与推荐强度），选定后再进入 grilling；附 `HTML-REPORT.md`。 | 手动 `/improve-codebase-architecture` |
| research | `research/` | 派一个后台子 agent 用一手来源（官方文档、源码、spec、API）调研问题，把带引用的结论写成仓库内单个 Markdown 文件。 | 自动 / 手动 |
| prototype | `prototype/` | 写一次性代码回答设计问题：`LOGIC.md` 出单文件可点击的状态模型 demo，`UI.md` 出同路由 `?variant=` 切换的多版界面；验证后决策并入正式代码，原型本体存到废弃分支。 | 自动 / 手动 |
| pr | `pr/` | PR 描述模板：Summary 用最小的图 / 树 / diff 呈现，Evidence 给前后对比，Merge Danger 标注单向门还是双向门与 blast radius。 | 自动 / 手动 |
| tdd | `tdd/` | 红→绿循环参考：测试只写在预先确认的 seam 上，规避实现耦合、同义反复、mock 漂移、水平切片四类反模式；附 `tests.md`（好坏测试对照）与 `mocking.md`（只在系统边界 mock）。 | 自动 / 手动 |
| frontend-patterns | `frontend-patterns/` | React、Next.js、状态管理、性能优化与 UI 最佳实践模式。 | 自动 |
| java-api-doc-writer | `java-api-doc-writer/` | Java RESTful 接口文档标准化：Swagger / Knife4j / YApi / OpenAPI 场景下的生成、规范、审查与补全。 | 自动 |
| b-end-design-system | `b-end-design-system/` | B 端设计系统：组件选型否定判据、弹窗抽屉模态解耦、六大业务页面骨架、0.5px 微边框与光学同心圆角。 | 自动 |
| mobile-design-system | `mobile-design-system/` | 移动端 iOS HIG / Material 3 规范：全面屏安全区、44/48dp 触控热区、软键盘避让、抽屉三分屏、滚动穿透阻断。 | 自动 |

## 复盘审核

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| code-review | `code-review/` | 对指定基点（commit / 分支 / tag）之后的改动做双轴审查：Standards 对照仓库编码规范 + 12 条 Fowler 坏味道基线，Spec 对照原始 issue/spec；两轴各起全新上下文的子 agent 并行跑，分开报告，不合并排序。 | 自动 / 手动 |
| triage | `triage/` | 按状态机把 issue / 外部 PR 在 bug / enhancement 与五个 triage 角色间流转：先查重与 `.out-of-scope/`、验证主张、必要时 grilling，最后写 agent brief；附 `AGENT-BRIEF.md` 与 `OUT-OF-SCOPE.md`。 | 手动 `/triage` |
| correct | `correct/` | 找出 agent 在本仓库反复犯的错，按架构 → 类型 → lint → 测试 → 文档的顺序逐条堵死，并用真实历史错误验证每个检查确实会失败。 | 手动 `/correct` |
| no-prose | `no-prose/` | 审查面向 agent 的无结构散文，把可执行规则改成代码 / 类型 / lint / 测试，再用盲测剪掉剩余文字。 | 手动 `/no-prose` |
| security-audit | `security-audit/` | 安全审计与合规检查：SAST、DAST、基础设施安全与企业级安全检查清单。 | 自动 |
| handoff | `handoff/` | 把当前对话压缩成交接文档写入系统临时目录（Windows 为 `%TEMP%`），含时间戳与失效提醒、suggested skills、敏感信息脱敏，已有产物只给路径不重复。 | 手动 `/handoff` |

## 其他

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| setup-matt-pocock-skills | `setup-matt-pocock-skills/` | 每个仓库跑一次的前置配置：探查仓库现状后逐节确认 issue tracker（GitHub / GitLab / 本地 markdown）、triage 标签词汇、领域文档布局，再把 `## Agent skills` 块写入 `CLAUDE.md` 或 `AGENTS.md`，并生成 `docs/agents/*.md`；附四种 tracker 种子模板。 | 手动 `/setup-matt-pocock-skills` |
| bro | `bro/` | 把上一条回复用大白话重讲一遍，去术语、更短更清楚。 | 手动 `/bro` |
| blog | `blog/` | 全流程博客写作引擎：14 个中文模板、100 分质量评分、SEO 校验、AI 引用就绪审计、去 AI 味改写，以及品牌/风格档案与多平台分发。 | 自动 / 手动 |
| ai-animation | `ai-animation/` | 把科普文本生成 PPT 风格 HTML 动画演示：生成基础 HTML → 套用 PPT 模板 →（可选）流程图风格重构。 | 自动 |
| nai5-prompt-expert | `nai5-prompt-expert/` | NovelAI V5 提示词构建与优化，以及复杂构图的空间分配。 | 自动 |
| company-lookup | `company-lookup/` | 中国企业速查报告：工商基础、股东投资、主营业务、上市财务、经营风险、舆情投诉六个维度。 | 自动 |
| argument-arsenal | `argument-arsenal/` | 网络对线话术识别与克制 / 强硬 / 终结三档反击，按「争点—失手—漏洞—定锤句—回应—开场—禁区—复盘」拆解冲突。 | 自动 |

## 配套依赖（skill → 所依赖的 skill）

| 依赖链 | 强度 | 说明 |
| --- | --- | --- |
| `grill-me` → `grilling` | 必须 | `grill-me` 的 SKILL.md 只有一句「Call the Skill tool with grilling」，自身无逻辑；缺 `grilling` 时调用无效。 |
| `grill-with-docs` → `grilling`、`domain-modeling` | 必须 | 正文只有一句「Call the Skill tool twice, for grilling and domain-modeling」。 |
| `tdd` → `codebase-design` | 按需 | 当接口形状本身成为问题（模块深度、seam 位置、该暴露什么）时，`tdd` 转去 `codebase-design` 取词汇。 |
| `tdd` → `code-review` | 按需 | `tdd` 明确把重构排除在红→绿循环之外，归属于 review 阶段。 |
| `to-tickets` → `setup-matt-pocock-skills` | 必须（按仓库） | `to-tickets` 要求先由 setup 提供 issue tracker 与 triage label 词汇；未配置时会要求先运行 setup。 |
| `to-spec` → `setup-matt-pocock-skills` | 必须（按仓库） | 同样依赖 tracker 与 triage label 词汇，发布时打 `ready-for-agent`。 |
| `code-review` → `setup-matt-pocock-skills` | 必须（按仓库） | Spec 轴要从 tracker 定位原始 issue/spec，依赖 setup 写入的配置。 |
| `triage` → `setup-matt-pocock-skills` | 必须（按仓库） | 规范角色名到实际 label 字符串的映射由 setup 提供。 |
| `triage` → `grilling`、`domain-modeling` | 按需 | Step 4 需要把请求 fleshing out 时，同时调用这两个并当场更新文档。 |
| `wayfinder` → `setup-matt-pocock-skills` | 必须（按仓库） | map / 子工单 / blocking / frontier 查询的物理形态由 tracker 文档的 Wayfinding operations 定义。 |
| `wayfinder` → `grilling`、`domain-modeling` | 必须 | 定目的地、画 frontier、解题默认都调用这两个。 |
| `wayfinder` → `research`、`prototype` | 按工单类型 | Research 工单由 `research` 子 agent 解；Prototype 工单调 `prototype`。 |
| `improve-codebase-architecture` → `codebase-design` | 必须 | 架构词汇与原则（删除测试、接口即测试面、一个 adapter 是假 seam）都来自它。 |
| `improve-codebase-architecture` → `grilling`、`domain-modeling` | 必须（选定后） | 用户从 HTML 报告里挑中候选后进入这一步。 |
| `codebase-design` → `setup-matt-pocock-skills` | 间接 | 其 `GLOSSARY.md` / ADR 读取规则由 setup 写入 `docs/agents/domain.md`；文件不存在时静默跳过。 |
| `setup-matt-pocock-skills` → `triage` | 条件 | `triage` 现已安装，Section B（triage 标签词汇确认）会执行并写入五个标签。 |

注意：`setup-matt-pocock-skills` 会修改目标仓库的 `CLAUDE.md` 或 `AGENTS.md`，并生成 `docs/agents/*.md`；执行前会先给出草稿让你确认。

`pr` 的 `CREDITS.md` 提到 `show-me`，但那是内容署名来源，**不是 skill 依赖**（原文明确说明内容已复制进来，避免硬依赖破坏独立安装）。
