# Skills 目录说明

本目录共收录 **20 个 skill**，按在工作流中的位置分为「需求计划 / 计划实施 / 复盘审核 / 其他」四类。

> **调用方式**：标注「手动」的 skill 设置了 `disable-model-invocation: true`，只能由用户显式 `/技能名` 调用；标注「自动」的由模型根据 description 中的场景自行判断触发，也可手动调用。

## 需求计划

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| grill-me | `grill-me/` | 追问式入口，本身不含逻辑，转发到 `grilling`。用于显式启动对计划或设计的压力测试。 | 手动 `/grill-me` |
| grilling | `grilling/` | 真正的追问引擎：把计划画成决策树，按「前沿」分批提问，每题附推荐答案；事实由子 agent 自查，决策留给用户；前沿清空且用户确认前不许动手。 | 自动 / 手动 |
| sharpen | `sharpen/` | 不追问，改为换视角：先答「高手会做什么 / 从多原始的材料起步 / 用什么方法工具 / 什么能证明结果对」四问，再重写 prompt；能用实验定夺的做原型后推荐，偏好类选择留给用户。 | 手动 `/sharpen` |
| in-your-own-words | `in-your-own-words/` | 用自己的话复述所理解的用户目标与要解决的问题，先对齐认知再开工。 | 手动 `/in-your-own-words` |
| to-tickets | `to-tickets/` | 把计划、spec 或对话拆成 tracer-bullet 垂直切片工单，每张声明阻塞边；宽重构走 expand–contract；先与用户确认粒度和依赖，再发布到配置的 tracker。 | 手动 `/to-tickets` |

## 计划实施

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| tdd | `tdd/` | 红→绿循环参考：测试只写在预先确认的 seam 上，规避实现耦合、同义反复、mock 漂移、水平切片四类反模式；附 `tests.md`（好坏测试对照）与 `mocking.md`（只在系统边界 mock）。 | 自动 / 手动 |
| frontend-patterns | `frontend-patterns/` | React、Next.js、状态管理、性能优化与 UI 最佳实践模式。 | 自动 |
| java-api-doc-writer | `api-doc-w/` | Java RESTful 接口文档标准化：Swagger / Knife4j / YApi / OpenAPI 场景下的生成、规范、审查与补全。 | 自动 |
| b-end-design-system | `b-end-design-system-skill/` | B 端设计系统：组件选型否定判据、弹窗抽屉模态解耦、六大业务页面骨架、0.5px 微边框与光学同心圆角。 | 自动 |
| mobile-design-system | `mobile-design-system-skill/` | 移动端 iOS HIG / Material 3 规范：全面屏安全区、44/48dp 触控热区、软键盘避让、抽屉三分屏、滚动穿透阻断。 | 自动 |

## 复盘审核

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| correct | `correct/` | 找出 agent 在本仓库反复犯的错，按架构 → 类型 → lint → 测试 → 文档的顺序逐条堵死，并用真实历史错误验证每个检查确实会失败。 | 手动 `/correct` |
| no-prose | `no-prose/` | 审查面向 agent 的无结构散文，把可执行规则改成代码 / 类型 / lint / 测试，再用盲测剪掉剩余文字。 | 手动 `/no-prose` |
| security-audit | `security-audit/` | 安全审计与合规检查：SAST、DAST、基础设施安全与企业级安全检查清单。 | 自动 |
| handoff | `handoff/` | 把当前对话压缩成交接文档写入系统临时目录（Windows 为 `%TEMP%`），含时间戳与失效提醒、suggested skills、敏感信息脱敏，已有产物只给路径不重复。 | 手动 `/handoff` |

## 其他

| 技能 | 目录 | 作用 | 调用方式 |
| --- | --- | --- | --- |
| bro | `bro/` | 把上一条回复用大白话重讲一遍，去术语、更短更清楚。 | 手动 `/bro` |
| blog | `blog/` | 全流程博客写作引擎：14 个中文模板、100 分质量评分、SEO 校验、AI 引用就绪审计、去 AI 味改写，以及品牌/风格档案与多平台分发。 | 自动 / 手动 |
| ai-animation | `ai-animation/` | 把科普文本生成 PPT 风格 HTML 动画演示：生成基础 HTML → 套用 PPT 模板 →（可选）流程图风格重构。 | 自动 |
| nai5-prompt-expert | `nai5-prompt-expert/` | NovelAI V5 提示词构建与优化，以及复杂构图的空间分配。 | 自动 |
| company-lookup | `company-lookup/` | 中国企业速查报告：工商基础、股东投资、主营业务、上市财务、经营风险、舆情投诉六个维度。 | 自动 |
| argument-arsenal | `argument-arsenal/` | 网络对线话术识别与克制 / 强硬 / 终结三档反击，按「争点—失手—漏洞—定锤句—回应—开场—禁区—复盘」拆解冲突。注意其入口文件名为小写 `skill.md`。 | 自动 |

## 依赖与注意事项

| 项目 | 说明 |
| --- | --- |
| grill-me → grilling | `grill-me` 是空壳，必须保留同级的 `grilling` 才能工作。 |
| tdd → codebase-design / code-review | `tdd` 在接口形状存疑时引用 `codebase-design`，在重构环节引用 `code-review`；两者目前未安装，走到对应步骤需先补装。 |
| to-tickets → setup-matt-pocock-skills | `to-tickets` 需要由 `/setup-matt-pocock-skills` 提供 issue tracker 与 triage label 词汇；未配置时会要求先运行 setup。 |
| 目录名 ≠ 技能名 | `api-doc-w/` 实际技能名为 `java-api-doc-writer`；`argument-arsenal/` 入口文件为小写 `skill.md`，与其余技能不同。 |
