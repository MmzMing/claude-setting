# Cognitive Load Assessment for Long-Form Content

A reader has finite working memory. A blog post that introduces too many new concepts, named entities, or numeric claims in too short a span will lose them. Most readability scores (Flesch, Gunning Fog) measure surface-level prose difficulty; this reference adds the dimension they miss: **how much the reader must actively hold to follow a section**.

对长篇 B2B 文章（1,500 字以上）做认知负荷评估，按小节产出负荷热力图。本技能不含脚本，按下方指标逐节手动估算。

Adapted from the impeccable plugin's UI cognitive-load reference (Paul Bakaus, Apache 2.0).

---

## Three types of cognitive load (Sweller 1988)

### Intrinsic load: the topic itself
Some topics are inherently complex. A post on "OAuth 2.1 refresh-token rotation" has higher intrinsic load than "10 ways to declutter your home." You cannot eliminate this; you can scaffold it.

Manage by:
- Breaking dense topics into ordered sub-sections
- Providing scaffolding (templates, callouts, examples)
- Progressive disclosure: introduce one concept fully before introducing the next
- Grouping related decisions together

### Extraneous load: bad writing
Mental effort caused by poor structure. **Eliminate ruthlessly.** Pure waste.

Common sources:
- Unexplained jargon
- Pronouns with unclear referents (the bare "This is why..." with no antecedent)
- Sentence-shape monotony forcing the reader to re-parse
- Visual clutter (over-formatted bullets, broken table layouts)
- Forward references ("as we will see later")

### Germane load: the learning the reader wants
Mental effort spent building understanding. This is *good* load; it earns the reader something. Support it; do not strip it out.

Support by:
- Building mental models the reader can reuse
- Tying new concepts to anchors the reader already has
- Concrete examples after abstract definitions
- Repetition of high-leverage terms (not paraphrases)

---

## The working memory rule

Humans hold roughly four items in working memory at once (Cowan, 2001, a revision of Miller's "7 plus or minus 2").

When reading prose, the reader is holding:
- The topic of the current paragraph
- Open references not yet resolved (pronouns, deferred terms)
- New named entities introduced in this section
- Numeric claims they need to compare or evaluate

If a section forces the reader to hold more than four things at once to make sense of the next sentence, the section is overloaded.

### Practical thresholds for long-form

| Signal | Healthy | Borderline | Overloaded |
|---|---|---|---|
| New named entities per 100 words | 1 to 3 | 4 to 6 | 7+ |
| Numeric claims per 100 words | 1 to 3 | 4 to 5 | 6+ |
| New jargon terms per 100 words | 0 to 1 | 2 to 3 | 4+ |
| Forward references per section | 0 | 1 | 2+ |
| Nested clauses per sentence average | < 1.5 | 1.5 to 2.5 | > 2.5 |

A section that triggers two or more "overloaded" rows is a P1 per
`editorial-heuristics.md`; break it up before publishing.

---

## 逐节测量指标（手动估算）

按 H2 切分文章，对每个小节估算：

1. **新实体密度**：此前小节未出现过的专有名词/命名实体，按每 100 字归一。数值高说明一次引入太多专名。
2. **数值主张密度**：每 100 字的数字（百分比、计数、金额、日期）个数。
3. **新术语引入数**：属于领域术语且在本节或之前未被定义的词。默认覆盖 SEO/GEO/web-vitals 术语；其他领域自行补充术语清单。
4. **前向引用数**："后文将看到""下面讨论""本文后面"之类短语。
5. **平均从句深度**：每句从句标记（逗号、分号、"which""that"、插入语）的平均个数。
6. **负荷分**：0-100 综合分，越高越负荷。

综合分用上方阈值表：每个"过载"信号计 25 分，每个"临界"计 10 分，上限 100。

---

## Reporting format

```
## Cognitive Load Heatmap: [Title]

Overall load: 38 / 100 (Moderate)

| Section (H2) | Words | Load | Entities/100 | Numerics/100 | Jargon | Forward refs | Avg clauses |
|---|---|---|---|---|---|---|---|
| Why this matters | 230 | 22 | 2.6 | 1.7 | 0 | 0 | 1.4 |
| Methodology overview | 410 | 67 | 6.8 | 1.0 | 4 | 1 | 2.1 |
| Results | 380 | 41 | 3.2 | 5.5 | 1 | 0 | 1.8 |
| Limitations and caveats | 290 | 18 | 1.0 | 2.8 | 0 | 0 | 1.5 |
| Recommendations | 320 | 33 | 3.4 | 1.6 | 2 | 1 | 1.7 |

### Overloaded sections (P1)
- **Methodology overview**: 4 new jargon terms in 410 words, 6.8 entities/100, 1 forward reference. Split into two sections or define jargon inline.

### Borderline sections (P2)
- (none)

### Healthy sections
- Why this matters, Results, Limitations and caveats, Recommendations
```

---

## How to fix overloaded sections

1. **Split.** If a single H2 has too much, split into two H2s along a natural seam.
2. **Define inline.** First introduction of jargon should include a one-line definition in parentheses or a dedicated sentence.
3. **Re-order.** Move forward references inline. If the reader needs context to follow, deliver it now, not "later."
4. **Add a visual.** Tables, comparison charts, and inline SVG diagrams reduce textual load.
5. **Use a callout.** A "Quick refresher: term X = definition" callout costs the reader nothing if they already know, and prevents drop-off if they do not.
6. **Cut numeric clutter.** Round, group, or omit. A reader cannot retain "23.4%, 87.1%, 41.9%, 12.0%" in one paragraph.

---

## When to skip cognitive-load assessment

- Posts under 1,000 words (intrinsic load is bounded by length)
- News-analysis content (event-driven, density expected)
- Consumer / lifestyle content with low intrinsic load
- FAQ pages (each Q is self-contained by construction)

Run it on:
- Pillar pages and authority guides
- Technical tutorials and how-to content
- Data-research posts with multiple findings
- B2B comparison and case-study content over 2,000 words

---

## Attribution

The three-load model (intrinsic, extraneous, germane) and the four-item working-memory ceiling come from cognitive-load theory (Sweller; Cowan 2001). The application of this model to design quality comes from the impeccable plugin v3.1.1 (Paul Bakaus, Apache 2.0, https://github.com/pbakaus/impeccable). This reference adapts the framework from UI ergonomics to editorial ergonomics: where impeccable measures items-per-screen, this measures concepts-per-section.
