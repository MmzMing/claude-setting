# Visual Media Integration: Images, Charts & Cover Images

## Contents

- [Cover Images & OG Images](#cover-images--og-images)
- [Image Sourcing](#image-sourcing)
- [Image Format Optimization](#image-format-optimization)
- [SVG Chart Integration (Built-In)](#svg-chart-integration-built-in)
- [YouTube Video Embeds](#youtube-video-embeds)

## Cover Images & OG Images

Every blog post should have a cover image for social sharing and blog listings.

### Option 1: Photo Cover (Pixabay/Unsplash/Pexels)

Search for a wide, high-quality image relevant to the topic through official
APIs when keys are available, or through Openverse for CC assets. Download the
chosen asset locally, store attribution/license metadata, and do not hotlink raw
CDN URLs.

**Sizing requirements:**
| Use Case | Dimensions | Aspect Ratio |
|----------|-----------|--------------|
| Blog hero/cover | 1200x630 or 1920x1080 | 1.91:1 or 16:9 |
| Open Graph (OG) | 1200x630 | 1.91:1 (required) |
| Twitter card | 1200x628 | ~1.91:1 |

Resize/crop locally to the target dimensions and keep `hero-credit.txt` or
equivalent attribution next to the downloaded asset.

### Option 2: Generated Chart Cover (inline SVG)

For branded or data-driven covers, generate an inline SVG chart cover:
- Text-on-gradient with title and key statistic
- Dark-mode compatible (use `currentColor` where possible)
- Include blog name/author subtle branding
- ViewBox: `0 0 1200 630` for OG compatibility
- Render the final social image to PNG or WebP at 1200x630. Do not use raw SVG
  as `og:image`; many social parsers do not reliably render SVG previews.

### Option 3: AI-Generated Cover

For custom, topic-specific covers when stock photos don't match:
1. 使用当前环境可用的 AI 图像生成能力；付费生成须先获用户费用同意
2. Uses 6-component Reasoning Brief for optimized prompts (Subject + Action + Context + Composition + Lighting + Style)
3. Supports multiple aspect ratios (16:9 for hero, 1.91:1 for OG)
4. 不在此硬编码模型 ID；记录工具实际报告的模型 ID
5. Post-processing: auto-resize to 1200x630, convert to WebP/AVIF

Best for: Abstract topics, branded imagery, niche subjects with poor stock results.

### Frontmatter Fields

```yaml
---
title: "..."
published: "YYYY-MM-DD"
description: "..."
tags: [tag1, tag2, tag3]
category: "..."
draft: false
og_image: "/images/blog/topic-og.jpg"
og_image_alt: "Descriptive sentence about the social preview image"
# Platform-specific cover fields are added on top when the platform uses them, e.g.:
# coverImage: "/images/blog/topic-cover.jpg"
# coverImageAlt: "Descriptive sentence about the cover image"
---
```

- The six unified metadata fields (`title`, `published`, `description`, `tags`, `category`, `draft`) are mandatory; `og_image` and `og_image_alt` are optional
- `og_image`: used for social sharing previews (Open Graph / Twitter Card, 1200x630)
- `og_image_alt`: descriptive alt text for `og_image`
- If the platform has its own cover fields, never drop the six unified fields; if there is only one image, use the same URL for the cover and `og_image`
- Alt text is required for the cover image

### When to Use Each Option

| Scenario | Recommendation |
|----------|---------------|
| General topic | Photo cover from Pixabay/Unsplash/Pexels |
| Data-heavy article | Generated SVG with key stat highlight |
| Brand-focused | Generated SVG with brand colors |
| Abstract/niche topic | AI-generated (available image capability, cost consent required) |
| Tutorial/how-to | Screenshot or relevant photo |

---

## Image Sourcing

### Pixabay (Preferred)
- **License**: Pixabay Content License - free for commercial use, no attribution required
- **URL**: https://pixabay.com
- **Hotlinking**: Not allowed by this skill's policy. Use the source URL only to download a local asset, then serve the local file.

**Finding images:**
1. Prefer the official API when a key is available; otherwise use Openverse for CC assets.
2. Download the selected image into the draft or site asset folder.
3. Store attribution/license metadata next to the downloaded file.
4. Verify the local file exists and renders before delivery.

**Sizing**: Download a source large enough for local optimization:
- Blog hero: source width at least 1200px, preferably 1920px+
- Inline images: source width at least 1280px when available

### Unsplash (Alternative)
- **License**: Unsplash License - free for commercial use, no attribution required
- **URL**: https://unsplash.com
- **Hotlinking**: Not allowed by this skill's policy. Use official API metadata to select an image, then download/cache it locally and keep source metadata.

**Finding images:**
1. Use the official API when `UNSPLASH_ACCESS_KEY` is present.
2. Select a relevant 1.91:1 or crop-friendly image with license/source metadata.
3. Download to the draft or site asset folder and write attribution/source notes.
4. Verify the local file exists and renders before delivery.

### Pexels (Fallback)
- **License**: Pexels License - free for commercial use, no attribution required
- **URL**: https://pexels.com
- **Finding**: use the official Pexels API when `PEXELS_API_KEY` is present; do not scrape pages or build CDN URLs

### Image Usage Rules

| Rule | Requirement |
|------|-------------|
| Alt text | Required on ALL images - full descriptive sentence |
| Placement | After H2 headings, before body text |
| Distribution | Spread evenly - never cluster images |
| Count | Intent-based density within the page-weight budget |
| Relevance | Must relate to adjacent content |
| Format | AVIF preferred, WebP fallback, JPEG last resort |

### Image Density by Content Type

Use one density model: add visuals where they clarify, prove, or summarize the
adjacent section, while keeping total image payload under the page budget.

| Content Type | Typical Density | Example (2,000-word post) |
|-------------|-----------------|---------------------------|
| Standard article | 1 visual per 400-600 words | 3-5 visuals |
| How-to or tutorial | 1 visual per major step | 5-8 visuals |
| Listicle or product roundup | 1 visual per item only when useful | 5-10 visuals |
| Case study or data post | charts/screenshots for proof points | 4-7 visuals |

Avoid mechanical image-every-75-100-word targets. Use optimized formats
(AVIF/WebP) and responsive sizes; if the post exceeds the page-weight budget,
reduce decorative media before cutting proof screenshots or charts.

### SVG Impact on Engagement

SVG benefits (a previously listed D.C. Thomson engagement case study was removed on 2026-10-11 because no primary source could be found):
- SVGs are resolution-independent, lightweight, and dark-mode compatible

### Alt Text Guidelines
- Full descriptive sentence including topic keywords naturally
- Describe what the image shows AND its relevance to the content
- 10-125 characters
- No keyword stuffing - natural language only

Good: `Marketing team analyzing AI search traffic data on a dashboard showing citation metrics`
Bad: `SEO AI marketing blog optimization image`

**AI Systems and Images**: Multimodal systems may process images, while crawler
and product capabilities vary. Alt text, captions, and visible surrounding
context remain important accessibility and semantic support. For charts,
describe the meaningful takeaway in accessible text. For screenshots, explain
what the screenshot demonstrates.

### Embedding Images

**Standard Markdown:**
```markdown
![Descriptive alt text sentence](/images/blog/topic-hero.jpg)
```

**MDX (Next.js):**
```mdx
![Descriptive alt text sentence](/images/blog/topic-hero.jpg)
```

For Next.js projects, generated or downloaded assets should live under
`public/images/blog/` or be imported from the local asset tree. Remote image
domains are not required for assets generated by this skill:
```typescript
const hero = "/images/blog/topic-hero.jpg"
```

**HTML:**
```html
<figure>
  <img src="/images/blog/topic-hero.jpg"
       alt="Descriptive alt text sentence"
       width="1200" height="630" loading="lazy">
  <figcaption>Photo via Pixabay</figcaption>
</figure>
```

---

## Image Format Optimization

### AVIF as Primary Format

AVIF is the recommended image format for 2026:
- Often noticeably smaller than JPEG or WebP at similar quality; savings vary by image and encoder, so measure your own files
- 96.35% global browser usage support (caniuse.com/avif, September 2026 StatCounter data, checked 2026-10-11)
- Supports HDR, wide color gamut, and transparency

### `<picture>` Element with Progressive Fallback

Always use the `<picture>` element for format negotiation:

```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Descriptive alt text" width="1200" height="630" loading="lazy">
</picture>
```

This pattern serves AVIF to supporting browsers, falls back to WebP, then JPEG.

### LCP Image Rules

**NEVER** use `loading="lazy"` on hero/LCP (Largest Contentful Paint) images.
Lazy loading the LCP image delays the largest element on the page and directly
harms Core Web Vitals scores.

For hero/above-the-fold images:
```html
<img src="hero.avif" alt="..." width="1200" height="630"
     fetchpriority="high" decoding="async">
```

For below-the-fold images:
```html
<img src="image.avif" alt="..." width="800" height="450"
     loading="lazy" decoding="async">
```

### Dark Mode Image Support

Use `<picture>` with `prefers-color-scheme` media query for theme-aware images:

```html
<picture>
  <source srcset="chart-dark.avif" media="(prefers-color-scheme: dark)" type="image/avif">
  <source srcset="chart-dark.webp" media="(prefers-color-scheme: dark)" type="image/webp">
  <source srcset="chart-light.avif" type="image/avif">
  <source srcset="chart-light.webp" type="image/webp">
  <img src="chart-light.jpg" alt="Descriptive alt text" width="800" height="450">
</picture>
```

CSS variable pattern for inline SVG dark mode:
```css
:root {
  --chart-bg: #ffffff;
  --chart-text: #111827;
  --chart-grid: rgba(0, 0, 0, 0.08);
}

@media (prefers-color-scheme: dark) {
  :root {
    --chart-bg: transparent;
    --chart-text: #f3f4f6;
    --chart-grid: rgba(255, 255, 255, 0.08);
  }
}
```

---

## SVG Chart Integration (Built-In)

Charts are generated as inline SVG during the writing workflow. The writer
identifies chart-worthy data and produces the SVG directly, following the
styling and verification rules below.

### Chart Type Selection Guide

| Data Pattern | Best Chart Type |
|-------------|-----------------|
| Before/after comparison | Grouped bar chart |
| Ranked factors / correlations | Lollipop chart |
| Parts of whole / market share | Donut chart |
| Trend over time | Line chart |
| Percentage improvement | Horizontal bar chart |
| Distribution / range | Area chart |
| Multi-dimensional scoring | Radar chart |

**Variety is a preference, comparability wins** - vary chart types when the data
differ, and repeat a type when the charts compare like with like. There is no
chart quota: use as many charts as the evidence needs, including none. Give every
chart on a page a unique `id`.

### Dark-Mode Compatible Styling

All charts must work on both dark and light backgrounds:

```
Text elements:     fill="currentColor"
Grid lines:        stroke="currentColor" opacity="0.08"
Axis lines:        stroke="currentColor" opacity="0.3"
Background:        transparent (no fill on root SVG)
Subtitle text:     fill="var(--chart-muted, currentColor)"
Source text:        fill="var(--chart-muted, currentColor)"
Label text:         fill="currentColor" opacity="0.8"
```

### Color Palette (works on dark and light)

| Color | Hex | Use Case |
|-------|-----|----------|
| Orange | `#f97316` | Primary / highest value |
| Sky Blue | `#38bdf8` | Secondary / comparison |
| Purple | `#a78bfa` | Tertiary / special category |
| Green | `#22c55e` | Quaternary / positive indicator |

For text inside colored elements: `fill="white"` with `fontWeight="800"`.

### Standard SVG Shell

```xml
<svg
  viewBox="0 0 560 380"
  style="max-width: 100%; height: auto; font-family: 'Inter', system-ui, sans-serif"
  role="img"
  aria-label="Chart description with key data point"
>
  <title>Chart Title</title>
  <desc>Description for screen readers with all key data points and source</desc>

  <!-- Chart content -->

  <text x="280" y="372" text-anchor="middle" font-size="10" fill="currentColor" opacity="0.35">
    Source: Source Name (Year)
  </text>
</svg>
```

### JSX/MDX Shell (camelCase attributes)

```jsx
<svg
  viewBox="0 0 560 380"
  style={{maxWidth: '100%', height: 'auto', fontFamily: "'Inter', system-ui, sans-serif"}}
  role="img"
  aria-label="Chart description"
>
  <title>Chart Title</title>
  <desc>Description for screen readers</desc>

  {/* Chart content */}

  <text x="280" y="372" textAnchor="middle" fontSize="10" fill="currentColor" opacity="0.35">
    Source: Source Name (Year)
  </text>
</svg>
```

### JSX Attribute Conversion (Required for MDX)

| HTML | JSX |
|------|-----|
| `stroke-width` | `strokeWidth` |
| `stroke-dasharray` | `strokeDasharray` |
| `stroke-linecap` | `strokeLinecap` |
| `text-anchor` | `textAnchor` |
| `font-size` | `fontSize` |
| `font-weight` | `fontWeight` |
| `font-family` | `fontFamily` |
| `class` | `className` |
| `style="..."` | `style={{...}}` |

### Embedding Charts

**Standard HTML:**
```html
<figure>
  <svg viewBox="0 0 560 380" ...>...</svg>
  <figcaption>Source: Source Name, Year</figcaption>
</figure>
```

**MDX:**
```mdx
<figure className="chart-container" style={{margin: '2.5rem 0', textAlign: 'center', padding: '1.5rem', borderRadius: '12px'}}>
  <svg viewBox="0 0 560 380" ...>...</svg>
</figure>
```

### Chart Generation Inputs

When generating a chart, prepare:
1. **Chart type** (prefer variety; repeat a type when comparability needs it)
2. **Title** for the chart
3. **Exact data values** with sources
4. **Source attribution** (name and year)
5. **Platform format**: html or mdx

Produce complete SVG wrapped in a `<figure>`. Verify before embedding:
1. `currentColor` usage (no hardcoded text colors)
2. No white/light backgrounds
3. If MDX: camelCase attributes
4. Source attribution present

### Common Pitfalls

| Mistake | Impact | Fix |
|---------|--------|-----|
| `fill="#111827"` on text | Invisible on dark mode | Use `fill="currentColor"` |
| `rect fill="white"` background | Bright flash on dark mode | Remove or use transparent |
| `stroke-width` in MDX | Compilation error | Use `strokeWidth` |
| `class` in MDX | Compilation error | Use `className` |
| Duplicate chart `id` values on one page | Screen readers read the wrong title | Give each chart a unique `id` |
| No `role="img"` | Accessibility failure | Always include |
| No source attribution | Trust issue | Always cite data source |

---

## YouTube Video Embeds

YouTube videos are part of the visual media mix alongside images, charts, and
AI-generated images. Vendor studies report a strong correlation with AI
visibility, but treat that as directional and use videos only when relevant.

See `video-embeds.md` for:
- Embed patterns (srcdoc lazy loading for MDX and HTML; thumbnail-link fallback for Standard Markdown; built-in shortcode for Hugo)
- Video quality criteria (relevance, accuracy, added value, accessibility, source transparency, user experience; no numeric score)
- Placement strategy (as many as the reader task warrants; spacing follows content and usability, not a word quota)
- VideoObject JSON-LD schema template
- Noscript fallback for AI crawlers
