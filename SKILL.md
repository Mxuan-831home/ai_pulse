---
name: ai-news-pulse
description: >
  Deep research across social media platforms using Agent-Reach, then generate, deploy,
  and screenshot a polished visual news webpage. Four-phase workflow: (1) Multi-platform
  AI news research via Exa/Reddit/Twitter/YouTube/RSS/Jina/小红书/微博, (2) Generate a
  magazine-quality single-file HTML page with feature cards, timeline, heatmap, and
  animated stats, (3) Deploy to Vercel for public access, (4) Take per-module screenshots
  via xbrowser + PIL pixel-analysis cropping.
  Trigger keywords: "AI新闻", "AI news", "科技动态", "生成新闻网页", "AI脉搏",
  "AI pulse", "深度调研报告", "可视化新闻", "news page", "research and visualize",
  "调研并生成页面", "部署网站", "deploy", "上线", "发布网页".
  Use when user wants to research a topic across platforms AND produce+deploy a visual webpage.
---

# AI News Pulse

Four-phase skill: **research** → **visualize** → **deploy** → **screenshots**.

## Quick Start

1. Read `references/workflow.md` for the full step-by-step guide
2. Use `assets/template/index.html` as the webpage template
3. Deploy with Vercel CLI (`npx vercel --token <TOKEN> --yes`)
4. Take module screenshots with xbrowser + PIL cropping (see Phase 4)

## Phase 1: Multi-Platform Research

1. **Ensure tools**: Install agent-reach + mcporter + Exa (see `references/workflow.md`)
2. **Doctor check**: `agent-reach doctor` — identify available channels
3. **Parallel search**: Use Exa (primary), Reddit, YouTube, Jina Reader, RSS, etc.
4. **Compile**: Organize into categories — releases, controversies, regional, metrics, timeline

### Search priority (by reliability)

| Priority | Channel | Notes |
|----------|---------|-------|
| 1 | Exa | Best quality, supports CN queries |
| 2 | Jina Reader | Any web page → markdown |
| 3 | YouTube | Video metadata via yt-dlp |
| 4 | Reddit | May 403, fallback to Exa |
| 5 | RSS | Often blocked |
| 6 | Twitter/X | Needs xreach install |

### Freshness Filter (🔥 CRITICAL)

Search results sort by *post date*, NOT *event date*. A stale news item reposted today looks fresh.

**Fix — apply ALL three:**

**① Exa: force recency (MUST use `startPublishedDate`)**
```python
# For May 29 daily run:
mcporter call 'exa.web_search_exa(
    query: "AI news May 29 2026",
    numResults: 10,
    useAutoprompt: true,
    startPublishedDate: "2026-05-27T00:00:00Z"   # only last 48-72h
)'
# ⚠️  MUST set startPublishedDate to 48-72h before TODAY
# ⚠️  Timeline MUST only include events within 72h of TODAY
```

**② Deduplicate by EVENT, not URL**  
Same event (e.g. "DeepSeek V4") appears on 36kr + 知乎 + 微博 → keep ONLY the most authoritative source.

**③ Verify event date with Jina Reader**  
After getting a candidate, check if the article body mentions past dates (`5月24日`, `05.24`):
```python
import re
text = jina_read(url)
dates = re.findall(r'(?:5月\d{1,2}日|05\.\d{2}|2026-05-\d{2})', text)
# If any date is >2 days before today → likely stale, downgrade
```

**④ Prefer official sources**  
Priority: official blog > 36kr / The Paper > Weibo screenshots > Reddit reposts

### Chinese platform queries

```bash
mcporter call 'exa.web_search_exa(query: "AI 人工智能 最新进展 2026年5月29日", numResults: 8)'
```

---

## Phase 2: Visual Webpage

### ⚠️ Critical: Section Replacement Method

**Always use the comment-anchor method** to replace content in the template.  
**Never** use fragile `div`-counting logic — it causes stray `</div>` tags.

The template has HTML comment anchors at each section:

```
<!-- ═══ HERO ═══ -->     →  Hero section
<!-- ═══ TICKER ═══ -->   →  Scrolling ticker
<!-- ═══ QUOTE ═══ -->    →  Editorial quote (keep as-is)
<!-- ═══ FEATURE CARDS ═══ →  6 feature cards
<!-- ═══ TIMELINE ═══ -->  →  Timeline
<!-- ═══ PLATFORM TABLE ═══ →  Platform heatmap table
<!-- ═══ STATS ═══ -->    →  Key numbers grid
<!-- ═══ INVESTMENT ═══ →  Investment insights (A/US/HK stocks)
<!-- ═══ FOOTER ═══ -->   →  Footer
```

### 🔥🔥🔥 MANDATORY: Container Preservation Rule 🔥🔥🔥

**This is the #1 bug source. The replacement content MUST include ALL wrapper tags.**

When replacing sections, your `new_content` string must contain **the complete HTML structure** including:
- `<section class="section reveal">` outer wrapper
- `.section-label` + `.section-title` headers
- Grid container (`.features` / `.timeline` / `.stats-grid`)
- All child elements
- Closing `</div></section>` tags

**Feature Cards replacement MUST look like this:**
```html
<section class="section reveal">
  <div class="section-label">Major Releases</div>
  <h2 class="section-title">标题<em>强调</em></h2>
  <div class="features">
    <div class="feature-card openai" data-url="...">...</div>
    <div class="feature-card google" data-url="...">...</div>
    ... (6 cards total)
  </div>
</section>
```

**Timeline replacement MUST look like this:**
```html
<section class="section reveal">
  <div class="section-label">Timeline</div>
  <h2 class="section-title">标题<em>强调</em></h2>
  <div class="timeline">
    <div class="timeline-item" data-url="...">...</div>
    ... (6 items total)
  </div>
</section>
```

**Stats replacement MUST look like this:**
```html
<section class="section reveal">
  <div class="section-label">Key Numbers</div>
  <h2 class="section-title">数字<em>说话</em></h2>
  <div class="stats-grid">
    <div class="stat-block">...</div>
    ... (6 blocks total)
  </div>
</section>
```

**❌ WRONG** (missing containers — cards won't render as grid):
```html
<div class="feature-card openai">...</div>
<div class="feature-card google">...</div>
...
```

**✅ CORRECT** (full container structure preserved):
```html
<section class="section reveal">
  <div class="section-label">Major Releases</div>
  <h2 class="section-title">标题<em>强调</em></h2>
  <div class="features">
    <div class="feature-card openai">...</div>
    ...
  </div>
</section>
```

### Replacement Script Template

Use this Python pattern (also in `references/workflow.md`):

```python
with open('assets/template/index.html', 'r') as f:
    t = f.read()

# Replace HERO section (between HERO and TICKER anchors)
hero_new = '''  <section class="hero">...</section>'''
t = replace_section(t, '<!-- ═══ HERO ═══ -->', '<!-- ═══ TICKER ═══ -->', hero_new)

# ... same for other sections ...

def replace_section(html, start_marker, end_marker, new_content):
    s = html.find(start_marker)
    e = html.find(end_marker)
    if s == -1 or e == -1:
        raise ValueError(f"Missing marker: {start_marker} or {end_marker}")
    return html[:s + len(start_marker)] + new_content + html[e:]
```

### Content Guidelines

1. **Hero**: Update date, title, subtitle to current date
2. **Ticker**: 8–10 keywords, duplicated 3× for infinite scroll
3. **Feature Cards** (6 slots):
   - Add `data-url="SOURCE_URL"` to each `.feature-card` div
   - Add external link icon: `<a href="SOURCE_URL" class="ext-link" target="_blank" rel="noopener">&#x2197;</a>`
   - Fill: company name, title, description, stat number, stat label
4. **Timeline** (6 entries):
   - **🔥 CRITICAL: Only include events from last 72 hours**
   - **🔥 CRITICAL: Sort chronologically (oldest first)**
   - Add `data-url="SOURCE_URL"` to each `.timeline-item` div
   - Add external link icon next to title
   - Format: `MM.DD` date, title, 1–2 sentence description
   - **NO old news** (e.g., if today is 05.31, do NOT include 05.20 events)
5. **Platform Table** (8 rows, **4 columns**, each in its own `<td>`):
   - Columns: `平台 | 核心动态 | 热度 | 趋势`
   - **Do NOT merge** 平台 and 核心动态 into one `<td>` — causes header/data misalignment
   - Add `data-url="SOURCE_URL"` to each `<tr>`
   - Heat: 5=fire, 4=hot, 3=warm → renders as colored bar
   - Trend: `↑↑↑` / `↑↑` / `↑` / `→` (use inline `style="color:..."`)
6. **Stats Grid** (6 numbers):
   - Each `.stat-block` has `.stat-number` (large) + `.stat-desc` (small)
   - Numbers auto-color (red/green/gold cycling via `:nth-child` CSS)

7. **🔥 Investment Insights (Dynamic Generation)**:
   - **MUST be generated from TODAY's news, NOT template content**
   - **MUST match the 6 feature cards above** (same companies/events)
   - Section structure: `<section class="section reveal">` + `.invest-grid` (3-column CSS Grid, **FLAT structure**)
   - **FLAT structure** (NO nesting): `.invest-grid` directly contains 3× `.invest-label` + 6× `.invest-card`
   - **DO NOT use** `.invest-col` or `.invest-cards` wrappers (causes alignment issues)
   - Labels: `.invest-label.a-stock` / `.invest-label.us-stock` / `.invest-label.hk-stock`
   - Each `.invest-card` has: `.invest-card-title` + `.invest-card-body` + `.invest-tickers`
   - Content: Chinese, concise, specific stock names, **directly related to today's news**
   - Example mapping:
     - Today's news: OpenAI Rosalind → Investment: AI Biodefense / Healthcare AI
     - Today's news: Anthropic $965B → Investment: AI Safety / Enterprise AI
     - Today's news: SpaceX IPO → Investment: Aerospace / AI Infrastructure

### Source URLs (`data-url` pattern)

Every card, timeline item, and table row **must** have a `data-url` attribute  
pointing to the original news source. The template's JS will open it on click.

```html
<!-- Card example -->
<div class="feature-card google" data-url="https://example.com/article">
  <h3>Title <a href="https://example.com/article" class="ext-link" ...>&#x2197;</a></h3>
  ...
</div>

<!-- Timeline example -->
<div class="timeline-item" data-url="https://example.com/article">
  ...
</div>

<!-- Table row example -->
<tr data-url="https://example.com/article">
  ...
</tr>
```

### CSS Notes

- **No CSS variables** — all colors are inlined (avoids browser parsing issues)
- `.stat-number` colors: cycled via `.stats-grid .stat-block:nth-child(1–6)`
- Hover effects on `[data-url]` elements (see template CSS)
- Fonts: Playfair Display (headings) + DM Mono (numbers/code) + Noto Sans SC (CJK)

### 🔥 Investment Card Alignment Fix (CRITICAL)

**Problem**: Nested structure (`.invest-col > .invest-cards > .invest-card`) causes cards to be uneven heights across columns.

**Fix**: Use **FLAT structure** — `.invest-grid` directly contains 3 labels + 6 cards:

```html
<section class="section reveal">
  <div class="section-label">Investment Insights</div>
  <h2 class="section-title">投资<em>启示</em></h2>
  <div class="invest-grid">
    <div class="invest-label a-stock">A 股</div>
    <div class="invest-label us-stock">美股</div>
    <div class="invest-label hk-stock">港股</div>
    
    <div class="invest-card" data-url="...">...</div>
    <div class="invest-card" data-url="...">...</div>
    <div class="invest-card" data-url="...">...</div>
    <div class="invest-card" data-url="...">...</div>
    <div class="invest-card" data-url="...">...</div>
    <div class="invest-card" data-url="...">...</div>
  </div>
</section>
```

**CSS fix** (add to template if missing):
```css
.invest-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}
.invest-card {
  height: 100%;
  display: flex;
  flex-direction: column;
}
.invest-tickers {
  margin-top: auto;  /* Push to bottom */
}
```

### Testing

1. Write to `~/.qclaw/canvas/documents/ai-pulse/index.html`
2. Run `open ~/.qclaw/canvas/documents/ai-pulse/index.html`
3. **Verify**:
   - ✅ Date shows current date (not 2025.05.20)
   - ✅ No stray `</div>` visible on page
   - ✅ Stats numbers have colors (not all black)
   - ✅ Table has 4 columns (Platform / Dynamics / Heat / Trend)
   - ✅ Clicking card/timeline/table row opens source URL
   - ✅ **Investment cards are aligned** (same height across columns)
   - ✅ **Timeline is chronological** (oldest first)
   - ✅ **Timeline only has recent events** (last 72h)
   - ✅ **Investment insights match today's news** (not template content)

### 🔥 HTML Structure Validation (CRITICAL)

**Problem**: Missing `</head>` or `<body>` tags causes browser to not render page (blank screen).

**Fix**: After generating HTML, **ALWAYS verify**:
```python
with open(output_path, 'r') as f:
    content = f.read()

# Check critical tags
assert '</head>' in content, "Missing </head> tag!"
assert '<body>' in content, "Missing <body> tag!"
assert '</body>' in content, "Missing </body> tag!"
assert '</html>' in content, "Missing </html> tag!"

print(f"✅ HTML structure valid: {len(content)} bytes")
```

**If tags missing**: The template file may have syntax errors. Check `assets/template/index.html` for:
- Unclosed `<link>` tags (should be `<link ... />` or `<link ...></link>`)
- Malformed HTML comments
- Missing closing tags

---

## Phase 3: Deploy to Vercel

### Prerequisites

- Vercel Token: Get from https://vercel.com/account/tokens
- **Never print the token in chat or tool output**

### Deploy (first time — creates project)

```bash
mkdir -p /tmp/ai-pulse
cp ~/.qclaw/canvas/documents/ai-pulse/index.html /tmp/ai-pulse/index.html
cd /tmp/ai-pulse
npx vercel@latest --token <TOKEN> --yes 2>&1
```

Output includes:
- Production URL: `https://PROJECT-NAME.vercel.app`
- Inspect URL: `https://vercel.com/...`

Save and share the **production URL** with the user.

### Redeploy (after content updates)

```bash
cp ~/.qclaw/canvas/documents/ai-pulse/index.html /tmp/ai-pulse/index.html
cd /tmp/ai-pulse
npx vercel@latest --prod --token <TOKEN> --yes 2>&1
```

### Custom domain (optional)

User can configure at: `https://vercel.com/<team>/<project>/settings`

---

## Important Rules

1. **Always run Phase 1 before Phase 2** — content comes from real research
2. **Use `/tmp/` for temp deploy files**, `~/.qclaw/canvas/documents/` for final output
3. **Single-file HTML**: no external CSS/JS files, only Google Fonts CDN allowed
4. **Never print Vercel tokens** in chat or tool output
5. **Test by `open`-ing the file** in browser before deploying
6. If `vercel` command not found, use `npx vercel@latest` (no global install needed)
7. **Comment-anchor method only** for HTML section replacement — no `div` counting
8. **Always add `data-url`** to cards, timeline items, and table rows
9. **4-column table** — never generate 2- or 3-column tables
10. **Inline all CSS colors** — no `var()` references
11. **🔥 CONTAINER PRESERVATION** — Every section replacement MUST include `<section class="section reveal">` + header + grid wrapper + closing tags. Missing containers = broken layout (cards not in grid). See mandatory rule above.
12. **Investment section** — Structure: `<section class="section reveal">` + `.invest-grid` (3-column) + 3× `.invest-col`. Each column has 1–2 `.invest-card` with title/body/tickers. Labels use `a-stock` / `us-stock` / `hk-stock` CSS classes.
13. **Screenshots** — Always use full-page screenshot + PIL pixel-analysis cropping (Lesson #22). Never use viewport-scroll or display:none methods.
14. **Screenshot cropping** — Use `diff > 10` threshold with ±30-35 CSS px padding for module boundaries (Lesson #23).
15. **Right-side whitespace** — After vertical cropping, scan columns to find content right boundary and crop (typically to ~1509px for 1440 CSS width at DPR=2) (Lesson #22 Step 5).
16. **Screenshot quality check** — Every cropped image must pass 6-point checklist (Lesson #25).
17. **Screenshot output** — Save to `~/Desktop/ai_pulse_promo/` with naming `0_hero.png` through `5_invest.png` (Lesson #26).

---

## Template Features (single-file SPA, zero dependencies)

- Hero with animated title + gradient accent
- Scrolling news ticker (infinite scroll via CSS animation)
- Editorial quote section
- 6-slot feature cards with brand-color bars + `data-url` click
- Timeline with animated entries + `data-url` click
- Platform heatmap table (4 columns) with `data-url` click
- Stats grid with count-up animation (numbers auto-color)
- Scroll-triggered reveals (Intersection Observer)
- Fully responsive (mobile-friendly)
- Source URL click-through on all interactive elements

## Theme Switching

Edit the inline CSS in `<style>` block. Three presets:

1. **Light editorial** (default): ivory `#f8f6f1`, gold `#9a7d3c` — magazine feel
2. **Dark premium**: charcoal `#111110`, muted gold — luxury feel  
3. **Dark cyberpunk**: near-black `#0a0a0f`, neon red+green — tech feel

---

## File Structure

```
ai-news-pulse/
├── SKILL.md              # This file
├── assets/
│   └── template/
│       └── index.html    # HTML template (comment anchors, data-url ready)
└── references/
    └── workflow.md       # Detailed step-by-step workflow

# Output directories (not in skill, created at runtime)
~/Desktop/ai_pulse_promo/   # Screenshots + promo copy
  ├── 0_hero.png
  ├── 1_cards.png
  ├── 2_timeline.png
  ├── 3_heatmap.png
  ├── 4_stats.png
  ├── 5_invest.png
  ├── full_page_raw.png
  └── 宣传文案.txt
```

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Stray `</div>` on page | Fragile `div` counting in replacement script | Use comment-anchor method (see Phase 2) |
| Date shows 2025.05.20 | Forgot to update hero date | Global find-replace `2025.05.20` → current date |
| All text is black | CSS `var()` not parsed by browser | Already fixed: all colors inlined in template |
| Table only has 2–3 columns | Generated merged `<td>` (Platform + Description in one cell) | Use 4 separate `<td>` per row: Platform / Dynamics / Heat / Trend |
| Stats numbers not colored | `.stat-number` has no color rule | Already fixed: `:nth-child` rules in template CSS |
| Click doesn't open URL | Missing `data-url` or JS not loaded | Check `data-url` attrs exist + JS click delegation at bottom of template |
| Page is blank | Missing `</head>` or `<body>` tag | Verify HTML structure (see HTML Structure Validation below) |
| Investment cards misaligned | Nested structure (`.invest-col > .invest-cards > .invest-card`) | Use FLAT structure (see Investment Card Alignment Fix) |
| Timeline out of order | Forgot to sort by date | Sort timeline items chronologically (oldest first) |
| Timeline has old news | Didn't filter by date | Only include events from last 72 hours |
| Investment insights irrelevant | Used template content instead of dynamic generation | Generate from today's news (see Content Guidelines #7) |
| Module screenshot has other section's content | Viewport-scroll or display:none method | Use full-page screenshot + PIL pixel cropping (Lesson #22) |
| Hero screenshot includes ticker/SCROLL↓ | Cropped too far down | Crop above y≈1340 img px to exclude fixed ticker (Lesson #22) |
| Screenshot has large right-side whitespace | Page has max-width centered layout | Crop right side to content boundary + 70 img px padding (Lesson #22 Step 5) |
| Module top/bottom trimmed too tight | Used diff>30 threshold | Use diff>10 + add ±60-70 img px padding (Lesson #23) |

---

## 🔥 Lessons Learned (2026-05-31)

These critical improvements were discovered during real-world testing on 2026-05-31.

### 1. Freshness Filter (MOST CRITICAL)

**Problem**: Search results sort by *post date*, not *event date*. A stale news item reposted today looks fresh.

**Solution** (apply ALL three):

**① Exa: Force recency (MUST use `startPublishedDate`)**
```python
# For May 31 daily run:
mcporter call 'exa.web_search_exa(
    query: "AI news May 31 2026",
    numResults: 10,
    useAutoprompt: true,
    startPublishedDate: "2026-05-28T00:00:00Z"   # only last 72h
)'
# ⚠️  MUST set startPublishedDate to 48-72h before TODAY
# ⚠️  Timeline MUST only include events within 72h of TODAY
```

**② Deduplicate by EVENT, not URL**  
Same event (e.g., "DeepSeek V4") appears on 36kr + 知乎 + 微博 → keep ONLY the most authoritative source.

**③ Verify event date with Jina Reader**  
After getting a candidate, check if the article body mentions past dates (`5月24日`, `05.24`):
```python
import re
text = jina_read(url)
dates = re.findall(r'(?:5月\d{1,2}日|05\.\d{2}|2026-05-\d{2})', text)
# If any date is >2 days before today → likely stale, downgrade
```

**④ Prefer official sources**  
Priority: official blog > 36kr / The Paper > Weibo screenshots > Reddit reposts

---

### 2. Investment Insights MUST Be Dynamic

**Problem**: Template has placeholder content (irrelevant to today's news).

**Solution**:
- After Phase 1 (research), **generate investment insights FROM today's 6 feature cards**
- Each insight must reference a specific news item above
- Example mapping:
  - Today's news: OpenAI Rosalind → Investment: AI Biodefense / Healthcare AI
  - Today's news: Anthropic $965B → Investment: AI Safety / Enterprise AI
  - Today's news: SpaceX IPO → Investment: Aerospace / AI Infrastructure

**❌ WRONG** (template content):
```html
<div class="invest-card-title">华为昇腾产业链</div>
<!-- This is OLD news from template, NOT today's news -->
```

**✅ CORRECT** (dynamic from today's news):
```html
<div class="invest-card-title">SpaceX IPO 供应链</div>
<!-- This matches today's news: SpaceX IPO roadshow -->
```

---

### 3. Timeline MUST Be Chronological + Recent

**Problem**: Timeline was out of order and included 11-day-old news (05.20).

**Solution**:
```python
# After collecting timeline items
items = [
    {"date": "05.28", "title": "..."},
    {"date": "05.31", "title": "..."},
    ...
]

# ① Filter: only last 72h
cutoff = datetime.now() - timedelta(days=3)
items = [x for x in items if parse_date(x['date']) >= cutoff]

# ② Sort: oldest first
items.sort(key=lambda x: parse_date(x['date']))
```

---

### 4. Investment Card Alignment (CSS Grid Flat Structure)

**Problem**: Nested structure causes cards to be uneven heights across columns.

**❌ WRONG** (nested):
```html
<div class="invest-grid">
  <div class="invest-col">
    <div class="invest-market-label">A 股</div>
    <div class="invest-cards">
      <div class="invest-card">...</div>
      <div class="invest-card">...</div>
    </div>
  </div>
  <!-- Repeat for US/HK -->
</div>
```

**✅ CORRECT** (flat):
```html
<div class="invest-grid">
  <div class="invest-label a-stock">A 股</div>
  <div class="invest-label us-stock">美股</div>
  <div class="invest-label hk-stock">港股</div>
  
  <div class="invest-card" data-url="...">...</div>
  <div class="invest-card" data-url="...">...</div>
  <div class="invest-card" data-url="...">...</div>
  <div class="invest-card" data-url="...">...</div>
  <div class="invest-card" data-url="...">...</div>
  <div class="invest-card" data-url="...">...</div>
</div>
```

**CSS fix** (add to template if missing):
```css
.invest-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}
.invest-card {
  height: 100%;
  display: flex;
  flex-direction: column;
}
.invest-tickers {
  margin-top: auto;  /* Push to bottom */
}
```

---

### 5. HTML Structure Validation

**Problem**: Missing `</head>` or `<body>` tags causes browser to not render page (blank screen).

**Solution**: After generating HTML, **ALWAYS verify**:
```python
with open(output_path, 'r') as f:
    content = f.read()

# Check critical tags
assert '</head>' in content, "Missing </head> tag!"
assert '<body>' in content, "Missing <body> tag!"
assert '</body>' in content, "Missing </body> tag!"
assert '</html>' in content, "Missing </html> tag!"

print(f"✅ HTML structure valid: {len(content)} bytes")
```

**If tags missing**: The template file may have syntax errors. Check `assets/template/index.html` for:
- Unclosed `<link>` tags (should be `<link ... />` or `<link ...></link>`)
- Malformed HTML comments
- Missing closing tags

---

### 6. Chinese Content Support

**Problem**: Chinese characters may not display correctly if encoding is wrong.

**Solution**:
- Template already uses UTF-8 (check `<meta charset="UTF-8">`)
- When generating content with Python, ensure strings are proper UTF-8
- Test by opening file in browser (not just `cat`)

---

### 7. Vercel Deployment Token Security

**Problem**: Tokens might be exposed in chat or tool output.

**Solution**:
- **Never print the token in chat or tool output**
- Store token in environment variable or secure location
- Use `2>&1 | grep -v "token"` to sanitize output

---

### 8. Local Server Startup (macOS)

**Problem**: `python3 -m http.server` may fail due to zsh parsing errors (e.g., `<A HREF` interpreted as redirect).

**Solution**: Use `open` command to open HTML file directly in browser:
```bash
open "/Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html"
```

Or use Python script with proper escaping:
```python
import http.server
import socketserver

class QuietHandler(http.server.SimpleHTTPRequestHandler):
    def log_message(self, format, *args):
        pass

with socketserver.TCPServer(("127.0.0.1", 8000), QuietHandler) as httpd:
    print(f"Server at <ADDRESS_REDACTED>
    httpd.serve_forever()
```

---

### 9. Debugging Checklist

When page doesn't render correctly:

1. **Check HTML structure** (see #5 above)
2. **Validate CSS** (no `var()` references, all colors inlined)
3. **Check JavaScript** (no syntax errors in browser console)
4. **Verify content** (open file in browser, not just `cat`)
5. **Check network** (Vercel deployment may take 10-30s to propagate)
6. **Test locally first** (use `open` command before deploying)

---

### 10. Performance Optimization

**Problem**: Large HTML file (>50KB) may load slowly.

**Solution**:
- Minify CSS (remove comments, whitespace)
- Use CDN for Google Fonts (already in template)
- Optimize images (if any)
- Test with `curl -w "%{time_total}\n" <URL>`

---

---

### 11. 截图验证方案（浏览器自动化）

**问题**：需要截图验证页面渲染效果，但多种方案遇到障碍。

**方案对比**：

| 方案 | 结果 | 原因 |
|------|------|------|
| `screencapture` 命令 | ❌ 截到桌面壁纸 | Chrome 窗口不在前台 |
| AppleScript 控制 Chrome | ❌ 权限失败 (-1743) | 未授权辅助功能权限 |
| Python HTTP + screencapture | ⚠️ 可行但不稳定 | 端口占用、窗口焦点问题 |
| **xbrowser + Vercel 线上地址** | ✅ **推荐方案** | CDP 直连，稳定可靠 |

**xbrowser 截图流程**：
```bash
# 1. 打开线上页面
NODE="${QCLAW_CLI_NODE_BINARY:-node}"
"$NODE" ~/Library/Application\ Support/QClaw/openclaw/config/skills/xbrowser/scripts/xb.cjs run --browser default open 'https://ai-pulse-woad-one.vercel.app'

# 2. 等待加载完成
"$NODE" .../xb.cjs run --browser default wait --load networkidle

# 3. 等 CSS 动画完成（关键！）
sleep 3

# 4. 首屏截图
"$NODE" .../xb.cjs run --browser default screenshot
# → 输出: /Users/maxuan/.agent-browser/tmp/screenshots/screenshot-xxx.png

# 5. 全页长图
"$NODE" .../xb.cjs run --browser default screenshot --full
```

**⚠️ xbrowser 限制**：
- 不支持 `file://` 协议（shield 安全拦截）
- 不支持 `localhost` / 内网地址（同上）
- 不支持 `evaluate` 命令执行 JS（无法动态修改 DOM）
- **必须用线上 Vercel 地址**进行截图验证

> 📌 **对于逐模块截图**，见 Lesson #22（完整的全页截图 + PIL 像素裁剪流水线）

---

### 12. `.reveal` CSS 与自动化截图冲突

**问题**：模板使用 IntersectionObserver 实现滚动渐显动画：
```css
.reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.8s ease;
}
.reveal.visible {
    opacity: 1;
    transform: translateY(0);
}
```
当用 xbrowser/Playwright 自动化截图时，页面可能未滚动或 Observer 未触发 → **所有 `.reveal` 元素保持 `opacity: 0` → 页面全白**。

**解决方案（二选一）**：

**方案 A — 改默认可见（推荐，已采用）**：
```css
/* 部署前将 .reveal 默认改为可见 */
.reveal {
    opacity: 1;           /* 原: 0 */
    transform: translateY(0); /* 原: 30px */
    transition: all 0.8s ease;
}
/* .visible 类保留，不影响 */
```
优点：简单、兼容所有场景。缺点：失去滚动动画效果。

**方案 B — 截图前强制显示**：
如果需要保留动画效果，可以在截图前通过 JS 注入：
```javascript
// （但 xbrowser 不支持 evaluate，此方案需用其他工具）
document.querySelectorAll('.reveal').forEach(el => el.classList.add('visible'));
```

---

### 13. HTML 闭合标签粘合 Bug

**问题**：字符串拼接生成 HTML 时，两个 `</div>` 粘在一起变成裸露文本：
```html
<!-- ❌ 错误：第 1026 行 -->
  </div>/div>

<!-- ✅ 正确 -->
  </div>
```
这会导致页面上直接显示 `/div>` 文本。

**原因**：Python 字符串替换时，section 结尾的 `</div>` 和下一个 section 的开始标记之间缺少换行或间隔。

**预防措施**：
1. 替换 section 时，确保 new_content 以独立 `</div>` 结尾（不与其他标签粘连）
2. 生成后做正则检查：`re.search(r'</[a-z]+>[^<]*</[a-z]+>', html)` 检测粘连的闭合标签
3. 用浏览器打开文件后肉眼检查是否有裸露文本

---

### 14. Google Fonts `<link>` 标签属性顺序

**问题**：Google Fonts 的 `<link>` 标签如果属性顺序异常（如 `rel` 在 `href` 之后），部分浏览器可能不加载字体。

**正确格式**：
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=...&display=swap" rel="stylesheet">
```

**注意**：`rel` 属性必须在 `href` 之前，这是 HTML 规范要求。

---

### 15. Feature Card CSS 类选择

**问题**：6 张 Feature Card 使用不同的 CSS 类来区分品牌色和图标：

| CSS 类 | 品牌色 | 适用场景 |
|--------|--------|----------|
| `openai` | 黑色 | OpenAI、通用 AI 公司 |
| `google` | 蓝色 | Google、DeepMind |
| `microsoft` | 彩虹渐变 | Microsoft、Meta、通用科技 |
| `anthropic` | 橙棕色 | Anthropic、Claude 相关 |
| `deepmind` | 深蓝紫 | DeepMind |
| `meta` | 蓝紫色 | Meta |

**规则**：
- 如果不确定用哪个类 → **用 `microsoft`**（最通用，有完整样式定义）
- **不要用 `other` 或 `meta` 类**（可能缺少 `::after` 底部装饰条）
- 卡片内容和 CSS 类主题应尽量匹配（如 Anthropic 新闻不用 `google` 类）

---

### 16. 完整部署后检查清单

每次重新部署后，按以下顺序验证：

```
□ 1. 本地 HTML 文件无语法错误（open 打开不白屏）
□ 2. 无裸露文本（</div>、/div> 等）
□ 3. 日期是今天（不是模板默认日期）
□ 4. 时间线只有近 72h 事件，正序排列
□ 5. 投资启示与今日新闻匹配（非模板占位符）
□ 6. 表格 4 列对齐（平台|动态|热度|趋势）
□ 7. Stats 数字有颜色（非全黑）
□ 8. 所有卡片含 data-url 属性
□ 9. .reveal 默认 opacity: 1（截图可验证）
□ 10. cp 到 /tmp/ai-pulse/ 后 npx vercel --prod 部署
□ 11. xbrowser 打开线上地址截图验证
□ 12. 截图保存到桌面供用户查看
□ 13. 部署脱敏版 → 全页截图 → PIL 逐模块裁剪 → 裁右侧空白 → 质量检查
□ 14. 重新部署真实版（线上必须显示完整股票名）
```

---

### 17. 投资启示 Ticker 格式规范

**问题**：股票 ticker 粘在一起（`<span>NVDA</span><span>AMD</span>`），视觉上难以区分。

**规范**：ticker 之间必须加空格分隔：
```html
<!-- ❌ 错误：ticker 粘在一起 -->
<div class="invest-tickers"><span>NVDA</span><span>AMD</span><span>TSMC</span></div>

<!-- ✅ 正确：ticker 之间有空格 -->
<div class="invest-tickers"><span>NVDA</span> <span>AMD</span> <span>TSMC</span></div>
```

---

### 18. 投资启示 Ticker 必须是可交易股票代码

**问题**：某些卡片 ticker 写的是公司名或概念名而非实际可交易的股票代码：
```html
<!-- ❌ 错误：非股票代码 -->
<div class="invest-tickers"><span>ANTHROPIC</span><span>OpenAI</span><span>AI Safety</span></div>
```

**规则**：
- **每张卡片的 ticker 必须是具体可交易的上市公司名称或代码**
- A 股用中文名称（阿里巴巴、药明康德）
- 美股用代码（MSFT、GOOG、NVDA）
- 港股用中文名称（商汤科技、百度集团）
- **禁止使用**未上市公司的名字作为 ticker（如 ANTHROPIC、OpenAI、SpaceX）
- **禁止使用**抽象概念词（如 AI Safety、AI Infrastructure）

**映射原则**（新闻事件 → 可交易标的）：
| 新闻事件 | 投资主题 | A 股标的 | 美股标的 | 港股标的 |
|----------|----------|----------|----------|----------|
| Anthropic $965B 估值 | AI 安全赛道重估 | — | — | 商汤科技 / 百度集团 / 金蝶国际 |
| Meta $145B AI 投资 | 云计算基础设施 | 阿里巴巴 / 腾讯控股 / 华为 | — | — |
| OpenAI Rosalind 生物防御 | AI 生物医药 | 药明康德 / 华大基因 / 智飞生物 | — | — |
| SpaceX IPO 路演 | AI 算力链 | 航天电子 / 中际旭创 / 寒武纪 | NVDA / AMD / TSMC | — |
| Microsoft Build Agent 平台 | Windows 生态链 | — | MSFT / GOOG / AMZN | — |
| Codex Pro 促销 | 开发工具商业化 | — | — | 金山软件 / 万兴科技 / 福昕软件 |

---

### 19. 投资启示卡片去重原则

**问题**：6 张投资启示卡片可能重复覆盖同一新闻事件（如 SpaceX IPO 同时出现在 A 股和美股两张卡片中）。

**规则**：
- **6 张卡片 = 6 条 Feature Card 新闻，一一对应，不重复**
- 每条新闻只生成一张投资启示卡片
- 如果同一事件可映射到多个市场，选择最直接受益的市场
- 卡片分配建议：A 股 ×2 + 美股 ×2 + 港股 ×2

---

### 20. xbrowser 滚动到指定区域截图

**问题**：xbrowser 不支持 `evaluate` 命令执行 JS，无法用 `scrollIntoView()` 滚动到指定区域。

**解决方案**：
1. **用 `snapshot -i` 获取元素 ref 列表**，找到目标区域的 ref 编号
2. **用 `click @ref` 点击目标区域标题**（会自动滚动到该位置）
3. **用 `press PageDown` 多次**粗略滚动（每次约一屏）
4. **用 `screenshot [--full]` 截图**

```bash
# 示例：滚动到投资启示区域并截图
NODE="${QCLAW_CLI_NODE_BINARY:-node}"
# Step 1: snapshot 找 ref
"$NODE" ...xb.cjs run --browser default snapshot -i
# 输出: e11: 投资启示

# Step 2: click 滚动到目标
"$NODE" ...xb.cjs run --browser default click e11

# Step 3: 截图
"$NODE" ...xb.cjs run --browser default screenshot
```

---

### 21. 截图投资启示脱敏（MANDATORY）

**规则**：所有定时任务截图和对外宣传截图，投资启示区域的股票 ticker **必须脱敏**，只显示行业方向，不显示具体股票名。

**原因**：截图会通过飞书等渠道发送给其他人，不应暴露具体投资标的。

**脱敏方法**（Python 锚点替换法）：

1. **先部署真实版本到 Vercel**（正常访问可见完整股票名）
2. **再创建脱敏版本用于截图**：
```python
import re

with open('/Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html', 'r') as f:
    html = f.read()

# 将 .invest-tickers 中的所有 <span>xxx</span> 替换为行业方向
html_redacted = re.sub(
    r'<div class="invest-tickers">.+?</div>',
    '<div class="invest-tickers"><span>📊 相关概念股</span></div>',
    html,
    flags=re.DOTALL
)

# 部署脱敏版到临时路径
import os
os.makedirs('/tmp/ai-pulse-screenshot', exist_ok=True)
with open('/tmp/ai-pulse-screenshot/index.html', 'w') as f:
    f.write(html_redacted)
```

3. **用脱敏版部署到 Vercel 截图**（或直接本地 xbrowser 截图）
4. **截图完成后，重新部署真实版本**（确保线上页面显示真实股票名）

**脱敏效果**：
```html
<!-- 脱敏前（只有你正常访问网页能看到） -->
<div class="invest-tickers"><span>商汤科技</span> <span>百度集团</span> <span>金蝶国际</span></div>

<!-- 脱敏后（截图/宣传图显示） -->
<div class="invest-tickers"><span>📊 相关概念股</span></div>
```

**⚠️ 重要**：脱敏只用于截图和宣传图，**线上真实版本永远显示完整股票名**。截图完成后必须重新部署真实版本。

---

### 22. Phase 4: 模块截图流水线（MANDATORY）

**目标**：对部署的网页按模块裁剪生成 6 张独立截图，用于宣传。

**完整流程**：

**Step 1 — 部署脱敏版**

投资启示区域的股票 ticker 必须脱敏（见 Lesson #21），先部署脱敏版到独立 Vercel 项目：
```python
import re
with open('/Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html', 'r') as f:
    html = f.read()
html_redacted = re.sub(
    r'<div class="invest-tickers">.+?</div>',
    '<div class="invest-tickers"><span>📊 相关概念股</span></div>',
    html, flags=re.DOTALL
)
import os
os.makedirs('/tmp/ai-pulse-screenshot', exist_ok=True)
with open('/tmp/ai-pulse-screenshot/index.html', 'w') as f:
    f.write(html_redacted)
```
然后 `cd /tmp/ai-pulse-screenshot && npx vercel --prod --token <TOKEN> --yes`

**Step 2 — xbrowser 全页截图**

```bash
NODE="${QCLAW_CLI_NODE_BINARY:-node}"
XB="$HOME/Library/Application Support/QClaw/openclaw/config/skills/xbrowser/scripts/xb.cjs"

# 打开脱敏版页面
"$NODE" "$XB" run --browser default open 'https://ai-pulse-screenshot.vercel.app'

# 等待加载
"$NODE" "$XB" run --browser default wait --load networkidle
sleep 3

# 全页截图
"$NODE" "$XB" run --browser default screenshot --full
# → 输出: ~/.agent-browser/tmp/screenshots/screenshot-xxx.png
```

**Step 3 — NumPy 像素扫描定位模块边界**

```python
from PIL import Image
import numpy as np

img = Image.open(full_page_screenshot_path)
arr = np.array(img)

# 按行扫描内容分布
# diff > 30 表示该行有实际内容（文字/图形），而非纯背景
content_per_row = np.any(np.diff(arr, axis=1).astype(int) > 30, axis=(1, 2))

# 用滑窗聚合，区分"有内容的行簇"和"空白行"
# 找到 6 个内容簇 = 6 个模块
```

**⚠️ 关键注意**：
- `position:fixed` 的 ticker 元素在全页截图中会重复出现在每个视口底部（约每 1400px）
- Hero 区域的 ticker 出现在 img_y≈1430-1440，SCROLL↓ 提示在 img_y≈1341-1348
- 裁剪 Hero 时必须排除这些 fixed 元素

**Step 4 — PIL 精确裁剪**

```python
from PIL import Image

full = Image.open(full_page_screenshot_path)

# 各模块裁剪坐标（图像坐标，DPR=2）
crops = {
    '0_hero':      (0, y_hero_start,     full.width, y_hero_end),
    '1_cards':     (0, y_cards_start,    full.width, y_cards_end),
    '2_timeline':  (0, y_timeline_start, full.width, y_timeline_end),
    '3_heatmap':   (0, y_heatmap_start,  full.width, y_heatmap_end),
    '4_stats':     (0, y_stats_start,    full.width, y_stats_end),
    '5_invest':    (0, y_invest_start,   full.width, y_invest_end),
}

for name, box in crops.items():
    region = full.crop(box)
    region.save(f'~/Desktop/ai_pulse_promo/{name}.png')
```

**Step 5 — 右侧空白裁剪**

网页 max-width 容器居中导致内容只占左侧 ~50%，右侧大片纯背景：

```python
# 逐列扫描定位内容右边界
content_per_col = np.any(np.diff(arr, axis=0).astype(int) > 30, axis=(0, 2))
rightmost = np.max(np.where(content_per_col))

# 加合理 padding（约 35 CSS px = 70 img px）
crop_width = min(rightmost + 70, full.width)

# 对所有截图统一裁剪右侧
for name in crops:
    img = Image.open(f'~/Desktop/ai_pulse_promo/{name}.png')
    img.crop((0, 0, crop_width, img.height)).save(f'~/Desktop/ai_pulse_promo/{name}.png')
```

**Step 6 — 重新部署真实版**

```bash
cd /tmp/ai-pulse && npx vercel --prod --token <TOKEN> --yes
```

**最终产出**（示例尺寸，每次根据内容调整）：

| 模块 | 宽×高 | 说明 |
|------|--------|------|
| 0_hero | 1509×900 | 标题区 |
| 1_cards | 1509×1100 | Feature Cards |
| 2_timeline | 1509×1010 | 时间线 |
| 3_heatmap | 1509×780 | 热度表 |
| 4_stats | 1509×580 | 关键数字 |
| 5_invest | 1509×810 | 投资启示 |

---

### 23. 截图裁剪阈值选择

**问题**：`diff > 30` 的阈值会错误地将设计上的合理留白当作空白截掉。

**表现**：
- Hero 顶部导航栏/装饰线被截断
- 模块标题上方 padding 丢失
- 裁剪过紧，视觉上不舒服

**解决方案**：
- 用更宽松的阈值（`diff > 10`）扫描内容边界
- 然后手动在内容边界外加 ±30-35 CSS px（60-70 img px）padding
- 扫描暗像素簇（dark pixel cluster）辅助判断模块起止位置

```python
# 宽松阈值扫描
content_per_row = np.any(np.diff(arr, axis=1).astype(int) > 10, axis=(1, 2))

# 找暗像素簇（文字 = 深色像素密集区域）
dark_threshold = 80  # RGB 各通道 < 80 视为暗像素
dark_per_row = np.sum(np.all(arr < dark_threshold, axis=2), axis=1)
dark_clusters = []  # 找到连续的暗像素密集区域
```

---

### 24. 全页截图 + PIL 裁剪优于逐模块截图

**方案对比**：

| 方案 | 结果 | 原因 |
|------|------|------|
| 全页截图缩放后裁剪 | ❌ 坐标偏移 | devicePixelRatio 不一致 |
| 视口滚动逐模块截图 | ❌ 混入下一模块 | 固定 1400px 视口高度，矮模块截取到下一模块 |
| display:none 隐藏非目标 section | ❌ ticker/footer 遮挡 | `.ticker-wrap` 和 `.footer` 是 body 直接子元素，不属于 section |
| **全页截图 + PIL 精确裁剪** | ✅ **最佳方案** | 坐标准确、无元素遮挡、可反复调整 |

**结论**：始终用全页截图 + PIL 裁剪方案，不要尝试逐模块截图。

---

### 25. 截图后必须做质量检查

每张裁剪后的截图必须验证：

```
□ 无其他模块内容渗入
□ 无 ticker/footer 干扰（position:fixed 元素）
□ 无多余空白（顶部/底部/右侧）
□ 模块内容完整（标题 + 全部子元素可见）
□ 宽高比例合理（不会过窄或过矮）
□ Hero 区域不含 SCROLL↓ 提示和 ticker
```

**验证方法**：用 `read` 工具直接查看每张 PNG，肉眼检查。

---

### 26. 截图保存路径规范

```
~/Desktop/ai_pulse_promo/
├── 0_hero.png
├── 1_cards.png
├── 2_timeline.png
├── 3_heatmap.png
├── 4_stats.png
├── 5_invest.png
├── full_page_raw.png     # 全页截图原始文件（保留供调试）
└── 宣传文案.txt            # 配套宣传文案
```

---

**End of Lessons Learned (2026-06-01)**
