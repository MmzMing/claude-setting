# Content Structure Rules: Dual Optimization

## Contents

- [Purpose-First Formatting](#purpose-first-formatting)
- [Title Optimization](#title-optimization)
- [Summary Box Requirement](#summary-box-requirement)
- [Heading Hierarchy](#heading-hierarchy)
- [Sentence Rules](#sentence-rules)
- [Paragraph Rules](#paragraph-rules)
- [Readability Targets](#readability-targets)
- [Visual Content Rules](#visual-content-rules)
- [Anti-Pattern Detection](#anti-pattern-detection)
- [Content Length Guidelines](#content-length-guidelines)
- [Citation Statistics Rules (AI Search SEO)](#citation-statistics-rules-ai-search-seo)
- [Information Gain: The Key Differentiator](#information-gain-the-key-differentiator)
- [Meta Description Formula](#meta-description-formula)
- [Citation Format](#citation-format)
- [Citation Tiers](#citation-tiers)
- [Self-Promotion Rules](#self-promotion-rules)
- [Internal Linking](#internal-linking)

## Purpose-First Formatting

Important sections should state their point early, using the length and heading
form that best fits the material. A section opener can:

1. Directly answers the heading's implicit question
2. Names the core entity, year, and practical implication
3. Lead into a self-contained explanation with verified support when the claim needs it

### Pattern
```markdown
## Impact of X on Y

[Clear conclusion naming the entity and practical implication.]
[Continue with enough source-backed context, dates, implications, and examples
to satisfy the reader. Do not pad to a target length.]
```

### Why It Works
Readers can identify the point faster when important answers appear early.
Some vendor samples observe more cited material near the start of pages, but
that pattern is non-causal and query-dependent. Use direct declarative
structures when they improve clarity, then provide the context and source
attribution the claim needs.

## Title Optimization

| Check | Editorial Guidance |
|-------|--------------------|
| Accuracy | Describe the visible page without exaggeration |
| Purpose fit | Make the reader task or subject clear |
| Distinctiveness | Avoid generic titles that could label unrelated pages |
| Truncation resilience | Keep critical meaning understandable in likely previews |
| Topic consistency | Use natural terminology consistent with the page |

### Title Formula
Pattern: `[Clear Topic]: [Specific Reader-Relevant Scope]`
Example: `[TOPIC]: [SUPPORTED SCOPE OR OUTCOME]`

Avoid: clickbait, ALL CAPS words, excessive punctuation, vague promises.

## Optional Summary Box

A summary box may follow the title or introduction when it helps the content
type and reader:

- **Length**: As short as the material allows while remaining useful
- **Purpose**: Reader orientation and a concise decision aid
- **Content**: 3-5 bullet points covering core findings; include a sourced key statistic only when central
- **Format**: Visually distinct block (callout, bordered box, or blockquote)
- **Rule**: If included, it must be comprehensible without reading the rest of the article

### Pattern
The default label is **Key Takeaways** (professional, universally understood).
Alternative labels configurable per persona: "The Bottom Line" (business/finance),
"What You'll Learn" (educational/tutorial), "At a Glance" (scan-optimized),
"In Brief" (journalistic).

Format: 3-5 bullet points (not a prose paragraph):
```markdown
> **Key Takeaways**
> - [Core finding with statistic] ([Source], year)
> - [Second key insight or recommendation]
> - [Third actionable takeaway]
```

For backward compatibility, the analyze workflow accepts "TL;DR", "Key Takeaways",
"Summary", and "Quick Answer".

## Heading Hierarchy

### Rules
- ONE H1 per page (the title only)
- H2s for the main subject divisions the reader needs
- Add headings where they clarify topic boundaries; no fixed spacing quota
- H3s only where a section needs a real subsection
- H3s for subsections - never skip levels (no H2 → H4)
- Use the primary topic terminology in headings only where it accurately labels
  the section. Do not insert a keyword to meet a heading count.

### Heading Form
Use questions only when they match how readers frame the task:
- "The Future of X" → "What Does X Look Like in 2026?"
- "Strategies for Y" → "How Do You Achieve Y in 2026?"
- Mix declarative, noun-phrase, and question headings naturally

### Why Questions Work
Heading form is not a ranking or citation quota. Clear hierarchy and accurate
labels matter more than punctuation.

## Sentence Rules

| Parameter | Optional Observation | Interpretation |
|-----------|----------------------|----------------|
| Average sentence length | Descriptive sample | Judge against audience and subject |
| Long sentences | Review in context | Split only when comprehension improves |
| Sentence-length distribution | Descriptive sample | No universal percentage |
| Sentence-length variance | Review for monotony | Internal style diagnostic only |

### Sentence Rhythm
Vary sentence structure when it improves rhythm, emphasis, or comprehension.
Sentence-length variance cannot determine authorship and never affects
readiness scoring. Do not enforce a fixed distribution.

## Paragraph Rules

| Parameter | Optional Observation | Interpretation |
|-----------|----------------------|----------------|
| Paragraph length | Descriptive sample | Judge against intent and comprehension |
| Sentences per paragraph | Descriptive sample | One or many can be appropriate |
| Mobile presentation | Visual density and line wrapping | Test the rendered page |

### Key Principle
Start each paragraph with the most important sentence. This enables both
readers and AI to grasp concepts by scanning. In Nielsen's 1997 web-reading
study, 79% of test users always scanned a new page and 16% read word by word
(NN/g, https://www.nngroup.com/articles/how-users-read-on-the-web/, checked
2026-10-11). In the NN/g 1997 writing test on one test site (Travel Nebraska,
51 participants), a version that was concise, scannable, and objective together
scored 124% higher on measured usability than the promotional-style control.
That is one dated study on one site, so treat it as support for scannable
structure, not a guaranteed uplift.

### Paragraph Review
Single-sentence and multi-sentence paragraphs can both be appropriate. Split a
paragraph when it contains competing ideas or becomes difficult to follow, not
because it crossed a fixed count.

One topic per paragraph - no topic drift within a paragraph.

## Readability Targets

| Metric | Target | Acceptable | Source |
|--------|--------|-----------|--------|
| Flesch Reading Ease | 60-70 | 55-75 | Optional internal clarity heuristic |
| Flesch-Kincaid Grade | 7-8 | 6-9 (B2B/technical: 8-10) | Siteimprove, First Page Sage |
| Gunning Fog | 7-8 | Max 12 | Springer 2023: highest correlation with engagement |
| SMOG | ≤8 | - | Healthcare gold standard |

Flesch 60-70 is an optional default clarity band. Adjust it for the audience,
subject, and publication voice. It is not a Google signal, authorship test,
ranking factor, readiness score, or citation predictor.

Fluent, specific, well-structured content helps readers. Do not claim that a
readability band causes AI citation; useful content also needs accurate
evidence, clear entities, and distinctive value.

### Readability Bands by Audience
| Audience | Flesch Grade | Flesch Ease | Max Sentence | Use When |
|----------|-------------|-------------|--------------|----------|
| Consumer | 6-8 | 60-80 | 20 words | General audience, lifestyle, health |
| Professional (B2B) | 8-10 | 50-60 | 25 words | Business, marketing, finance |
| Technical/Developer | 10-12 | 30-50 | 30 words | Engineering, API docs, data science |

Default target (no persona active): Grade 7-8, Flesch Ease 60-70.
When a persona is active, use the persona's readability band instead.
Readability is an internal editorial heuristic, not a calibrated citation
probability. Match the audience rather than forcing a universal grade level.

## Visual Content Rules

| Parameter | Target | Minimum | Source |
|-----------|--------|---------|--------|
| Image/visual frequency | Use when a visual explains, proves, or summarizes the subject better than prose | None | Editorial judgment |
| Bold/emphasis | Emphasize only text a scanning reader needs | None | Editorial judgment |
| Bold % of total text | <10% | - | Diminishing impact above 10% |

### Lists
Use bulleted or numbered lists when 3+ parallel items exist. Don't force lists
where prose works better - lists are for scannable parallel items, not for
every piece of information.

### Visual Impact
Older visual-content studies reported large engagement lifts, but those figures
are historical context rather than active 2026 targets. Use visuals when they
clarify, prove, or summarize information. NNGroup scanning research supports
using visuals to anchor key information for readers.

### Visual Selection
Use visuals when they explain the subject more clearly than prose alone. The
goal is reader understanding, not visual density. A concise post may need no
inline media. A data-heavy guide may need several charts close to the claims
they support. Do not insert an image, chart, video, or callout to satisfy a
word-count interval.
- Avoid consecutive visuals of the same type when variation improves comprehension
- Hero image: above the fold, 1920x1080 (16:9) or 1200x630 (OG-compatible)
- All images: explicit width/height attributes for CLS prevention (score <= 0.1)
- Below-fold images: loading="lazy"; hero image: fetchpriority="high"

## Project Style Diagnostics

### Configured Style-List Terms
The following terms may be flagged for manual voice review. Their presence does
not identify AI authorship, violate Google policy, or change the score:

delve, tapestry, multifaceted, testament, pivotal, robust, cutting-edge,
furthermore, indeed, moreover, utilize, leverage, comprehensive, landscape,
crucial, foster, illuminate, underscore, embark, endeavor, facilitate,
paramount, nuanced, intricate, meticulous, realm

### Em Dashes (Project Style)
NEVER use the em dash character, U+2014, in blog content. Replace it with
commas, hyphens, colons, or periods. Split sentences when a long dash was used
to join two independent clauses.

### Passive Voice (Optional Project Diagnostic)
Review passive-voice clusters when active voice would make a sentence clearer.
Passive voice can be correct, so there is no universal threshold. This
diagnostic is a project readability and voice preference, not an AI-authorship
test or Google signal.

### Transition Words
Review unusually repetitive connective phrasing for clarity. Do not infer
authorship or enforce a universal percentage.

### Topic Terminology
Use stable, natural terminology so the title, headings, and body describe the
same topic. Do not enforce exact-match placement or keyword-density bands.

### Filler Content Detection
QRG 2025 targets "artificially inflated content." Flag: entity drift,
topical dilution, needless repetition, intent mismatch.

## Content Length Planning Ranges

| Content Type | Optional Planning Range | Final-Length Rule |
|-------------|-------------------------|-------------------|
| Pillar guide | Often 3,000-4,000 words | Complete the reader task without padding |
| Standard blog post | Often 2,000-2,500 words | Complete the reader task without padding |
| Comparison post | Often 1,500-2,000 words | Cover the decision criteria that matter |
| FAQ/listicle | Often 1,500-2,000 words | Include only useful questions or items |
| News/update | Often 800-1,200 words | Match the significance and available facts |

These are planning ranges for template sizing, not Google preferences or score
thresholds. A shorter page can pass when it completely serves the intent; a
longer page must justify every section.

Reading time can be estimated from word count for reader convenience. Do not
optimize toward a universal duration; the appropriate depth depends on intent.

## Citation Statistics Rules (AI Search SEO)

### Preserve what the evidence says

Carry the source's actor, conditions, time window, population and certainty into
the article. Do not turn "can" into "will", an announcement into observed
behavior, or a capability into a general policy approval. An inference needs
its premises and a clear label; a missing product behavior stays unknown.

Validate worked examples against every supplied rule and the complete input.
A local check cannot establish a global property such as uniqueness. Compare
the final recommendations and conclusions with the evidence again, especially
when shortening a technical explanation or interpreting a policy update.

| Parameter | Target | AI Search SEO Optimized | Source |
|-----------|--------|--------------|--------|
| Statistic use | As evidence needs warrant | No density quota | Reader and source fidelity |
| External citations | As verification needs warrant | No density quota | Source traceability |
| Internal links | Where they help navigation | No density quota (scoring caliber 3-10, see `quality-scoring.md`) | Reader navigation |

Experimental and vendor studies have tested statistics, citations, and fluency
on defined query sets. Treat them as research context, not expected uplift.
Use statistics and citations only when they support reader understanding.

### Attribution Format
Attribute material statistics close enough to the claim that readers can trace
the support. Use a citation format appropriate to the publication.
Unattributed statistics damage E-E-A-T trust signals and are flagged as
fabrication risks in quality scoring.

**Useful source-record fields:**

- Date or study period when it changes the meaning of the claim.
- Publisher and document title when needed to identify the source.
- A stable URL, plus a retrieval date for changeable or undated material.
- Methodology and limitations when they affect interpretation.

Drop unverifiable stats. Replace contradicted stats with verified alternatives. See `flow-alignment.md`.

## Information Gain: The Key Differentiator

Google's Information Gain patent (US11354342B2, 2022) suggests a retrieval
concept for valuing novel information, but patents do not prove current ranking
use. Treat information gain as an editorial differentiation principle:

1. **Original research**: Surveys, proprietary data, experiments
2. **Personal perspective**: Opinions AI cannot replicate
3. **Expert interviews**: Practitioners with first-hand knowledge
4. **Case studies**: Real metrics and results
5. **Industry-segmented analysis**: Break down by vertical

## Meta Description Formula

Pattern: "[Specific value proposition]. Here's how [strategy] delivers [outcome] in 2026."

Rules:
- Accurately and specifically summarize the visible page
- Put the most useful information early so truncation does not obscure the point
- Include a specific statistic only when it is central and sourced
- No keyword stuffing
- Make the value clear without forcing a call to action

## Citation Format

Inline: `[Number]% [claim] ([Source](url), [Year])`. Always name the source.
Study: Name the paper, institution, and year. Quote: Use quotation marks with speaker name and date.

## Citation Tiers

| Tier | Examples | Trust |
|------|----------|-------|
| 1 - Primary Authority | Google Search Central, .gov, .edu, W3C | Highest |
| 2 - Primary Data | Ahrefs, SparkToro, Seer, BrightEdge, Princeton GEO Paper | High |
| 3 - Trusted Journalism | Search Engine Land, SEJ, The Verge, Wired, TechCrunch | Good |
| 4-5 - AVOID | SEO tool blogs (non-research), affiliate sites, content mills | Hurts E-E-A-T |

## Self-Promotion Rules

- Keep brand mentions intent-specific: strict for informational posts, more flexible for product reviews, case studies, and branded BOFU pages
- Remove "At [Company], we..." patterns and promotional links
- Author section should demonstrate E-E-A-T credentials, not sell

## Internal Linking

- 3-10 contextual internal links, descriptive anchor text (scoring caliber in `quality-scoring.md`, which also covers the N/A case of a first post with nothing to link; `internal-linking.md` has the length-scaled targets and the 12-link ceiling for pillar pages)
- Ensure bidirectional linking (pillar ↔ supporting pages)

---

## 语言规范（中文稿件，来自 tech-blog）

逐条自检见 `ai-slop-detection.md` 的 AI 腔清单（14 项：开场/结尾套话、客套话、对比/递进句式、硬凑三个、设问自答、宣传腔形容词、黑话、破折号、翻译腔、过度含糊、感叹号/emoji、过度格式化）。

### 数据原则

用数据替代形容词。没有数据时，用具体场景替代模糊描述。

- ✅ "接口平均响应时间从 480ms 降至 95ms，P99 从 2.1s 降至 320ms"
- ❌ "性能显著提升"
- ✅ "当前日活 80 万，预计 Q3 峰值达 150 万，现有架构在 120 万时出现队列堆积"
- ❌ "系统面临较大的并发压力"

数据需要有对比（优化前 vs 优化后）和来源（监控平台、压测报告、具体日期采样）。孤立的数字没有意义。

### 语态原则

主动语态，主语明确。被动语态会掩盖责任主体，技术文档不允许这种模糊。

- ✅ "网关层拦截所有未授权请求"
- ❌ "未授权请求将被拦截"
- ✅ "基础架构团队负责 K8s 集群扩容，计划在 M2 完成"
- ❌ "相关工作将被推进"

### 词汇替换表

| 口语 / 模糊表达 | 正式技术写法 | 说明 |
|---|---|---|
| 坦白说、说实话、老实说 | （删除，直接陈述结论） | 引导词不增加信息量 |
| 这不是小问题 | 此为关键瓶颈 / 此风险影响 P0 指标 | 量化或定级 |
| 这是大问题 | 此处存在 [具体影响] | 说清楚大在哪里 |
| 为什么不直接用 X？ | 未选 X 的原因：... | 反问句改陈述句 |
| 这事 / 这玩意 | 本项目 / 该方案 / 此设计 | 指代明确 |
| 搞定 / 弄好 | 完成 / 实现 / 交付 | — |
| 我们觉得 / 我们认为 | 数据表明 / 基准测试显示 / 评估结论为 | 用证据替代主观判断 |
| 快速 / 很快 | [具体时间]（如"在 30 秒内"） | 量化 |
| 接近 / 几乎 / 差不多 | 具体数字（如"约 97%"） | 避免模糊量词 |
| 很大 / 很高 / 非常重要 | [具体数量或影响范围] | 禁用无数据支撑的形容词 |
| 显著提升 / 大幅优化 | 从 X 提升至 Y（提升 Z%） | 数据说话 |
| 有一定风险 / 存在挑战 | 具体风险描述 + 影响 + 应对 | 见风险描述规范 |
| 从长远来看 | Q4 之后 / 2026 年下半年 | 给具体时间锚点 |
| 方案比较成熟 | 已在 [场景] 下验证，支持 [规模] | 具体验证背景 |
| 整体效果不错 | 在 [指标] 上达到 [数值]，未覆盖 [场景] | 正面和局限同时说 |
| 充分调研和分析 | 调研了 X 个方案，对比维度为... | 说清楚调研了什么 |
| 完善和优化 / 研究探索 | 选一个：完善 / 优化 / 研究 / 探索 | 删掉冗余的近义词堆叠 |
| 强大 / 灵活 / 无缝 / 全面 / 极致 / 优雅 / 轻松 / 一站式 | 具体事实（指标、场景、对比），没有事实就删 | 宣传腔形容词 |
| 赋能 / 抓手 / 闭环 / 沉淀 / 对齐 / 颗粒度 / 底层逻辑 / 范式 / 打通 | 白话等价表述；代码或业务正式名称（如"调用链路"）保留 | 黑话 |
| 进行优化 / 进行了验证 | 优化 / 验证了 | 翻译腔：直接用动词 |
| 通过……的方式 / 作为一个…… | 用…… / 删掉或改具体身份说明 | 翻译腔 |
| 希望对你有帮助 / 如有问题欢迎交流 | （删除） | 客套话不增加信息 |

### 句式原则

- **短句优先**：一句话一个意思。超过 35 字的句子，考虑拆分
- **并列结构对称**：三点并列，每点格式一致（同为动词开头或同为名词开头）
- **技术稿禁用反问句**：反问句是博客说服技巧，技术文档用陈述句
- **技术稿段落不超过 5 句**：工程师阅读密度高，段落过长影响查阅效率；博客段落按上文段落规则判断

### 数字和单位规范

- 数字一律用阿拉伯数字：3 个团队、6 周、2 名工程师
- 时间单位统一：ms（毫秒）、s（秒）、min（分钟），不混用中英文
- 百分比用 %，小数点后保留 1 位（97.2%，不是 97%）
- 数据需标注来源和采样时间：（来源：监控平台，2026-02-28 采样）
- 时间范围用具体月份或 Q 标记，不用"近期"、"不久后"

## 技术写作要点（tech-article / pitfall-record / tutorial 模板适用）

结构由项目性质和内容决定，但以下内容必须表达清楚：

- **开头核心摘要**：一段话说清三件事——核心思路是什么 / 读者应重点审查哪里 / 本次目标是什么。不是背景铺垫，是"读完这一段就知道注意力放哪"。
- **问题陈述有数据锚点**：不写抽象的"现状不好"，写"当前 X 是多少，目标是多少，差距在哪"。
- **目标必须可验证**：每个目标配衡量方法，并明确列出本次不覆盖的范围，防止 scope 分歧。
- **说清核心取舍**：选了什么方案、为什么没选另一个、放弃了什么。备选方案至少提一个，哪怕一句话说明为什么没选。取舍越诚实，可信度越高。
- **风险必须有重量**：不写走过场的"风险较低"，不写没有应对方案的风险列表。

### 风险描述规范

所有风险描述统一格式：

```
风险：[具体描述，不超过 25 字]
影响：[如果发生，导致具体后果，附量级估算]
应对：[方案] 或 当 [可测量的触发条件] 时，执行 [具体行动]
```

- ✅ 风险：AG SDK 接入被各 Agent 团队排期推迟。影响：Week 2 结束时指标覆盖率从预期 60% 跌至 30% 以下，Week 3 全量目标连带推迟。应对：SDK 在 Week 1 末发布并联调完成；Week 1 内需各团队确认接入排期，未确认的纳入升级处理。
- ❌ "技术层面存在一定不确定性，团队将持续跟进并积极应对。"
- ❌ "风险较低，影响可控。"（不写无内容的定性判断）

可选标注风险等级：**P0** = 可能导致项目取消或重大 SLA 违约；**P1** = 可能导致延期或降级交付；**P2** = 已知局限，当前可接受。（此处 P0-P2 是项目风险等级，与 `editorial-heuristics.md` 的 P0-P3 问题严重度是两套口径，不要混用。）

## 禁止清单（技术稿件）

### 开头禁区
- "本文档旨在探讨 / 介绍 / 阐述……"
- "随着 X 技术的发展……"
- "为了 X，我们……"（套话开头，核心摘要才是第一段）
- 用三段以上的历史发展交代背景（背景不超过两句，直接描述当前问题状态）

### 结尾禁区
- "综上所述，本方案具有较高的可行性。"
- "希望各位领导审阅指导。"
- "相信通过本次优化，系统性能将得到显著改善。"（不做效果预言，用目标指标替代）
- 鼓励式结尾（"期待大家的支持与配合"）

### 结构禁区
- 风险描述只有风险，没有影响和应对
- 目标只写方向，没有衡量方法
- 技术选型只说结论，不说为什么没选备选方案
- 只写优点，不写局限和已知问题

措辞禁区（弱化词、模糊词、堆砌词、口语遗留）见 `ai-slop-detection.md` 第一层。

## 格式与图示规范

### 允许的格式

- **层级标题（H2/H3）**：标题必须语义明确（"数据迁移方案"不是"方案"）
- **表格**：用于技术选型对比（选项 × 评估维度）、API 参数说明、风险汇总。禁止用表格表达叙述性内容
- **代码块**：API 签名、配置示例、伪代码、SQL、命令行。代码块必须标注语言
- **有序列表**：步骤类内容（发布步骤、回滚步骤）。非步骤内容优先用段落
- **无序列表**：并列条目不超过 6 条，超过则考虑用表格或拆分章节
- **加粗**：标记关键决策点、风险等级、截止日期。每段不超过 2 处

### 不允许的格式
- 用 emoji 做标记或装饰；用感叹号收尾（用句号）
- 过度格式化：每段都加粗、一两句话也拆成列表、小标题比段落还密（按上文段落与标题规则重排）
- 连续超过 6 句的无结构段落（强制拆分或列表化）
- 纯文字描述超过 3 个组件的架构关系；应在相关段落后直接嵌入 Mermaid 或 ASCII 图，不使用 `[架构图：描述]` 等占位符

### 图示与截图
- 需要表达组件关系、调用顺序、状态变化、处理流程或数据流时，在对应正文位置直接插入图示，不只写图片占位描述
- 架构图、流程图、时序图、状态图和数据流图优先使用 Mermaid；代码块必须标注为 `mermaid`
- 组件较少、需要兼容纯文本环境，或内容更适合终端展示时使用 ASCII art；代码块标注为 `text`
- 图示要紧跟相关说明，节点和边使用具体名称，确保图示与正文结论一致
- 真实监控面板、性能数据或 UI 证据可以使用 `[截图：描述]` 占位，并标注来源和采样时间；不要为概念图生成图片
- 不创建独立的图片说明、图片提示或其他附属文档；图示内容必须留在当前 Markdown 文件中
- 禁止截图代码或日志——用代码块

Mermaid 示例：

```mermaid
flowchart LR
    client[客户端] --> gateway[网关]
    gateway --> service[业务服务]
    service --> store[(数据存储)]
```

ASCII 示例：

```text
客户端 -> 网关 -> 业务服务 -> 数据存储
                         |
                         v
                       日志系统
```
