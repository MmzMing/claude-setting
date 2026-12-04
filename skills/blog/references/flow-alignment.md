# FLOW Alignment in claude-blog

This reference explains how claude-blog adopts the FLOW framework. Load it on demand when a user asks about FLOW, evidence standards, surface coverage, or how the blog skills route to FLOW stages.

## 1. What FLOW is and why claude-blog adopted it

FLOW is an evidence-led 2026-search operating model published at `github.com/AgriciDaniel/flow` (CC BY 4.0 prompt content, MIT code), authored by Daniel Agrici. It treats modern discovery as a multi-surface system rather than a single SERP, and it encourages traceable support for material public claims. claude-blog v2.1.0 includes FLOW through the `blog-flow` sub-skill (originally integrated in v1.7.0) plus this alignment doc, which informs how every other blog skill in the suite plans, writes, optimizes, and audits content. FLOW provides the principles and prompts; claude-blog provides the production tooling that applies them at scale.

## 2. Evidence records in claude-blog

Material public statistics need enough provenance for readers and editors to
verify and interpret them. Useful fields include:

1. **Relevant date or study period** when it changes the claim's meaning.
2. **Identifiable source** with publisher and document title where needed.
3. **Retrievable support** through a stable URL, plus retrieval notes for
   changeable or undated sources.
4. **Methodology and limitations** when they affect interpretation.

The publication's citation style controls presentation. No fixed sentence form
or complete field set is required for every source. Unverifiable statistics get
dropped, and contradicted statistics get replaced with a verified alternative.

## 3. The FLOW 5-surface model

In 2026 a query reaches a buyer through 5 parallel surfaces, often without a site visit. Coverage on each surface is planned independently.

| Surface | What it is | Where claude-blog handles it |
|---|---|---|
| 1. Owned site | Direct organic ranking on the publisher's domain | write / rewrite 工作流（页面级）、seo-check |
| 2. SERP + AI Overviews | Google SERP including AIO panels | geo 审计、schema、seo-check |
| 3. AI assistant citations | ChatGPT, Perplexity, Claude, Gemini, Copilot, You.com | geo 审计（引用就绪度） |
| 4. Local pack | Map listings, Google Business Profile | 博客内容范围之外；本地 SEO 用专门的本地优化工具。 |
| 5. Communities + video | Reddit, YouTube, LinkedIn, Quora, niche forums | repurpose 工作流（多平台）、`distribution-playbook.md`、主题集群内链 |

claude-blog operationalizes surfaces 1, 2, 3, and 5 directly. Surface 4 is delegated to claude-seo. When a blog post targets a query that also surfaces in a community (Reddit thread, YouTube comment), the writer should consider dual-surface thinking: optimize the post for extraction AND consider whether the same answer should also live in the community where the query is asked.

## 4. FLOW stages mapped to existing claude-blog skills

| FLOW stage | 对应工作流 | 直接使用的场景 |
|---|---|---|
| Find | brief、outline、strategy、主题集群规划 | 关键词发现、受众画像、内容优先级 |
| Optimize | rewrite、seo-check、geo、schema、audit、factcheck | CTR 审计、证据质量跟进、AI 可见性、schema、PAA 改写、技术审计 |
| Win | audit、repurpose、analyze | BOFU 页面简报、转化审计、双表面记分卡 |

Leverage（站外权威）与 Local（本地商家）阶段不在本技能范围内：站外分发见 `distribution-playbook.md`，本地 SEO 交给专门工具。上游 FLOW 仓库（github.com/AgriciDaniel/flow，CC BY 4.0）提供原始提示词，需要时按来源核实后使用。

## 5. What claude-blog adds beyond FLOW

- Visual media pipeline: AI 图像生成（经用户同意费用）、内嵌 SVG 图表、Pixabay/Unsplash/Pexels 集成。FLOW does not prescribe asset generation.
- 写作风格档案：项目根目录 VOICE.md 或用户提供的风格说明。FLOW is voice-agnostic.
- 5-category 100-point scoring（analyze 工作流）。FLOW provides quality bars but no numeric scoring.
- 主题集群规划：枢纽-辐射结构与内链架构（见 `internal-linking.md`）。FLOW prescribes content planning; this skill adds the linking architecture.
- 多语言发布：翻译与本地化保留 Markdown、frontmatter 与 schema；每个语言版本独立过交付五关。FLOW is single-locale by default.
- 测量数据：PSI、CrUX、GSC 等需用户提供数据或访问授权；不虚构测量值。FLOW references measurement; this skill consumes user-supplied data.

These additions implement the FLOW principles in production tooling; they do not modify the principles.

## 6. When to consult this doc vs. the synced FLOW source

- 本文件（`flow-alignment.md`）：用户问"本技能对 AI 引用/证据/表面做什么"时加载，给出工作流层面的回答。
- 上游 FLOW 源（github.com/AgriciDaniel/flow）：应用具体 FLOW 提示词或逐字引用框架时抓取核实。任何引用须遵守 CC BY 4.0 归属。本技能不附带同步副本。

Last updated 2026-07-23 for claude-blog v2.1.0.
