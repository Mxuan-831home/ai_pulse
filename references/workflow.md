# AI News Pulse — Detailed Workflow

Complete step-by-step guide for the three-phase skill.

---

## Phase 1: Multi-Platform Research

### Step 1 — Check Tools

```bash
# Check agent-reach
agent-reach doctor 2>&1 | head -20

# Check mcporter (for Exa)
which mcporter && mcporter list 2>&1 | head -10
```

If tools missing, install via `skillhub_install`.

### Step 2 — Run Parallel Searches

**Priority order** (stop when you have 15–20 high-quality items):

```python
# Exa — best for English queries
mcporter call 'exa.web_search_exa(query: "AI news May 2026 latest", numResults: 8)'

# Exa — Chinese queries
mcporter call 'exa.web_search_exa(query: "AI 人工智能 最新进展 2026年5月", numResults: 8)'

# Jina Reader — any URL → markdown
# Use this for specific articles found via Exa
```

**Reddit** (often 403, fallback to Exa):
```bash
agent-reach search_reddit 'AI news May 2026' 2>&1 | head -50
```

**YouTube** (metadata only):
```bash
yt-dlp --skip-download --write-info-json 'https://www.youtube.com/watch?v=VIDEO_ID'
```

### Step 3 — Compile Results

Organize into 4 categories:

1. **Major Releases** (6 items → feature cards)
   - Model launches, major updates (**must be within last 48h**)
   - Each needs: company, title, description, stat, source URL, **event_date**

2. **Timeline** (6 items → timeline section)
   - Dated events, launches, announcements (**must be within last 72h**)
   - Each needs: date (MM.DD), title, description, source URL
   - **🔥 MANDATORY: verify event date ≠ post date**

3. **Platform Heatmap** (8 items → table)
   - Platform + core dynamic + heat (1–5) + trend arrow
   - Each needs: platform name, description, heat (1–5), trend (↑↑↑/↑↑/↑/→), source URL
   - **Deduplicate**: same event across platforms → keep 1 row only

4. **Key Numbers** (6 items → stats grid)
   - Impressive numbers with context
   - Each needs: number (string), description
   - **Must be from events within last 48h**

---

## Phase 2: Visual Webpage Generation

### ⚠️ Critical Rule

**Always use the comment-anchor method** for HTML section replacement.  
**Never** use `div` counting logic — it causes stray `</div>` tags.

### 🔥🔥🔥 MANDATORY: Container Preservation Rule 🔥🔥🔥

**This is the #1 bug source. The replacement content MUST include ALL wrapper tags.**

When replacing sections, your `new_content` string must contain **the complete HTML structure** including:
- `<section class="section reveal">` outer wrapper
- `.section-label` + `.section-title` headers  
- Grid container (`.features` / `.timeline` / `.stats-grid`)
- All child elements
- Closing `</div></section>` tags

**Feature Cards — CORRECT structure:**
```html
<section class="section reveal">
  <div class="section-label">Major Releases</div>
  <h2 class="section-title">标题<em>强调</em></h2>
  <div class="features">
    <div class="feature-card openai" data-url="...">...</div>
    ... (6 cards)
  </div>
</section>
```

**Timeline — CORRECT structure:**
```html
<section class="section reveal">
  <div class="section-label">Timeline</div>
  <h2 class="section-title">标题<em>强调</em></h2>
  <div class="timeline">
    <div class="timeline-item" data-url="...">...</div>
    ... (6 items)
  </div>
</section>
```

**Stats — CORRECT structure:**
```html
<section class="section reveal">
  <div class="section-label">Key Numbers</div>
  <h2 class="section-title">数字<em>说话</em></h2>
  <div class="stats-grid">
    <div class="stat-block">...</div>
    ... (6 blocks)
  </div>
</section>
```

**❌ WRONG** (causes flat layout, no grid):
```html
<div class="feature-card openai">...</div>
<div class="feature-card google">...</div>
```

The `replace_section()` function replaces everything BETWEEN two markers. If your new content doesn't include the `<section>` and grid wrappers, they get lost and CSS Grid won't activate.

### Step 1 — Read Template

```python
with open('assets/template/index.html', 'r') as f:
    t = f.read()

# Verify comment anchors exist
assert '<!-- ═══ HERO ═══ -->' in t
assert '<!-- ═══ FEATURE CARDS ═══ -->' in t
# ... etc.
```

### Step 2 — Run the Replacement Script

**Use this exact Python script** (also shown in SKILL.md Phase 2):

```python
import re

def replace_section(html, start_marker, end_marker, new_content):
    """Replace content between two HTML comment anchors.
    Keeps both markers, replaces everything in between.
    """
    s = html.find(start_marker)
    e = html.find(end_marker)
    if s == -1 or e == -1:
        raise ValueError(f"Missing marker: {start_marker} or {end_marker}")
    return html[:s + len(start_marker)] + new_content + html[e:]

# Read template
with open('assets/template/index.html', 'r') as f:
    t = f.read()

# ── GLOBAL: Update dates ──
t = t.replace('2025.05.20', '2026.05.27')  # ← CHANGE to current date
t = t.replace('2025年5月 全球AI动态', '2026年5月27日 全球AI动态')

# ── 1. HERO ──
hero_new = '''
  <section class="hero">
    <div class="hero-pattern"></div>
    <div class="hero-content">
      <div class="hero-tag">Multi-Platform Intelligence Report</div>
      <h1>AI <em>Pulse</em></h1>
      <p class="hero-sub">横跨全球信息源，捕捉 2026 年 5 月 27 日 AI 领域最重磅的脉动</p>
      <p class="hero-date">2026.05.27</p>
      <div class="hero-line"></div>
    </div>
  </section>
'''
t = replace_section(t, '<!-- ═══ HERO ═══ -->', '<!-- ═══ TICKER ═══ -->', hero_new)

# ── 2. TICKER ──
ticker_kw = 'Gemini 3.5 Flash · AlphaProof Nexus · Claude Mythos · Qwen 3.7 · Command A+ · GPT-5.6 泄露 · TPU v8'
ticker_new = f'''
  <div class="ticker">
    <div class="ticker-inner">
      <b>{ticker_kw}</b> &nbsp;·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>{ticker_kw}</b> &nbsp;·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>{ticker_kw}</b>
    </div>
  </div>
'''
t = replace_section(t, '<!-- ═══ TICKER ═══ -->', '<!-- ═══ QUOTE ═══ -->', ticker_new)

# ── 3. FEATURE CARDS ──
# ... (see full script in SKILL.md or ai-news-pulse skill)
# Key: each card MUST have data-url="SOURCE_URL" and ext-link icon

# ── 4. TIMELINE ──
# ... each item MUST have data-url="SOURCE_URL"

# ── 5. PLATFORM TABLE (4 columns!) ──
# Columns: 平台 | 核心动态 | 热度 | 趋势
# ... each row MUST have data-url="SOURCE_URL"

# ── 6. STATS GRID ──
# ... 6 stat blocks with .stat-number and .stat-desc

# ── Validate ──
opens = len(re.findall(r'<div[\s>]', t))
closes = t.count('</div>')
assert opens == closes, f"Unbalanced divs: {opens} opens, {closes} closes"

# ── Write output ──
with open('/Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html', 'w') as f:
    f.write(t)

print(f"✅ Written {len(t)} bytes, data-url count: {t.count('data-url')}")
```

### Step 3 — Feature Card Template (with `data-url`)

```html
<div class="feature-card google" data-url="https://SOURCE_URL">
  <div class="feature-icon">◆</div>
  <div class="company">Company Name</div>
  <h3>Title Here <a href="https://SOURCE_URL" class="ext-link" target="_blank" rel="noopener">&#x2197;</a></h3>
  <p>Description text here...</p>
  <div class="stat-row">
    <span class="stat">83.6%</span>
    <span class="stat-label">MCP Atlas</span>
  </div>
</div>
```

**Class names for color bars**: `google` (red), `openai` (green), `microsoft` (blue), `deepmind` (purple), `xai` (dark), `china` (gold)

### Step 4 — Table Row Template (4 columns!)

```html
<tr data-url="https://SOURCE_URL">
  <td><strong>Platform</strong></td>
  <td>Core dynamic description here</td>
  <td><div class="heat-bar"><div class="heat-bar-fill heat-3" style="width:100%"></div></div></td>
  <td style="color:#b8472e;font-family:'DM Mono';font-size:0.85rem;">↑↑↑</td>
</tr>
```

**⚠️ 4 个 `<td>`，不要合并！** 表头是「平台 | 核心动态 | 热度 | 趋势」，数据行必须对应 4 个单元格。不要把「平台」和「核心动态」写进同一个 `<td>`。

**Heat classes**: `heat-3` (100% width, fire), `heat-2` (80%, hot), `heat-1` (60%, warm)

**Trend arrows + colors**:
- `↑↑↑` → `#b8472e` (red, very hot)
- `↑↑` → `#3a7d5c` (green, hot)
- `↑` → `#9a7d3c` (gold, warm)
- `→` → `#8a857d` (muted, stable)

### Step 5 — Test Locally

```bash
open /Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html
```

**Checklist**:
- [ ] Date shows current date (not 2025.05.20)
- [ ] No stray `</div>` visible on page
- [ ] Stats numbers have colors (not all black)
- [ ] Table has 4 columns (Platform / Dynamics / Heat / Trend)
- [ ] Clicking card/timeline/table row opens source URL in new tab

---

## Phase 3: Deploy to Vercel

### Step 1 — Get Vercel Token

1. Go to https://vercel.com/account/tokens
2. Create new token (name: `ai-pulse`, scope: `preview and production deployments`)
3. Copy token → save to `~/.qclaw/vercel_token.txt`
4. **Never print token in chat or tool output**

### Step 2 — First Deploy (Creates Project)

```bash
# Copy file to temp dir
mkdir -p /tmp/ai-pulse
cp /Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html /tmp/ai-pulse/index.html

# Deploy
cd /tmp/ai-pulse
npx vercel@latest --token $(cat ~/.qclaw/vercel_token.txt) --yes 2>&1
```

**Output includes**:
- `Production URL: https://PROJECT-NAME.vercel.app`
- `Inspect URL: https://vercel.com/...`

Save the **Production URL** and share with user.

### Step 3 — Redeploy (After Content Updates)

```bash
# Copy updated file
cp /Users/maxuan/.qclaw/canvas/documents/ai-pulse/index.html /tmp/ai-pulse/index.html

# Redeploy
cd /tmp/ai-pulse
npx vercel@latest --prod --token $(cat ~/.qclaw/vercel_token.txt) --yes 2>&1
```

### Step 4 — Custom Domain (Optional)

User can configure at: `https://vercel.com/<team>/<project>/settings/domains`

---

## Complete Python Script (Phase 2)

See `SKILL.md` Phase 2 for the complete script template.  
Key points:

1. **Use `replace_section()` function** (comment-anchor method)
2. **Global date replacement** (change all `2025.05.20` → current date)
3. **Add `data-url="SOURCE_URL"`** to all cards, timeline items, table rows
4. **4-column table** (never 2 or 3 columns)
5. **Inline CSS colors** (no `var()` references)
6. **Validate `div` balance** before writing
7. **Count `data-url` occurrences** (should be 29: 6 cards + 6 timeline + 8 table + 9 from template)

---

## Troubleshooting

### Problem: Cards Not Rendering as Grid (Flat Layout)

**Cause**: Replacement content missing `<section>` + grid wrapper containers.

**Fix**: Ensure replacement string includes FULL container structure (see Container Preservation Rule above). Verify:
```bash
grep -c 'class="features"' output/index.html   # Should be 1
grep -c 'class="timeline"' output/index.html   # Should be 1  
grep -c 'class="stats-grid"' output/index.html # Should be 1
```

### Problem: Stray `</div>` Visible on Page

**Cause**: Fragile `div` counting logic in replacement script.

**Fix**: Use `replace_section()` function with comment anchors (see Phase 2 script).

---

### Problem: Date Shows `2025.05.20`

**Cause**: Forgot to do global date replacement.

**Fix**:
```python
t = t.replace('2025.05.20', '2026.05.27')  # ← change to current date
t = t.replace('2025年5月 全球AI动态', '2026年5月27日 全球AI动态')
```

---

### Problem: All Text is Black

**Cause**: CSS `var()` references not parsed by browser.

**Fix**: Already fixed in template (all colors inlined). If still happening, check:
```bash
grep -c 'var(' assets/template/index.html
# Should output: 0
```

---

### Problem: Table Only Has 2 Columns

**Cause**: Generated 3-column HTML instead of 4-column.

**Fix**: Use correct 4-column structure (4 separate `<td>`):
```html
<tr data-url="...">
  <td><strong>Platform</strong></td>
  <td>Description here</td>
  <td><div class="heat-bar">...</div></td>
  <td style="color:...font-family:'DM Mono'...">↑↑↑</td>
</tr>
```
**Do NOT merge** Platform + Description into one `<td>` — that causes header/data misalignment.

---

### Problem: Stats Numbers Not Colored

**Cause**: `.stat-number` has no color rule, or `:nth-child` CSS not loading.

**Fix**: Already fixed in template (`:nth-child` rules in `<style>` block). Verify:
```bash
grep 'nth-child.*stat-number' assets/template/index.html
```

---

### Problem: Click Doesn't Open Source URL

**Cause**: Missing `data-url` attribute or JS click delegation not loaded.

**Fix**:
1. Check `data-url` attributes exist: `grep -c 'data-url' index.html`
2. Check JS at bottom of template:
```html
<script>
document.addEventListener('click', (e) => {
  const el = e.target.closest('[data-url]');
  if (el && el.dataset.url) window.open(el.dataset.url, '_blank', 'noopener,noreferrer');
});
</script>
```

---

## File Reference

```
ai-news-pulse/
├── SKILL.md                    # Main skill file (summary)
├── assets/
│   └── template/
│       └── index.html          # HTML template (comment anchors, data-url ready)
└── references/
    └── workflow.md            # This file (detailed steps)
```

---

## Quick Reference: Color Values (Inlined in Template)

| Variable | Value | Usage |
|----------|-------|-------|
| `--accent` | `#b8472e` | Red (Google, accent) |
| `--accent2` | `#3a7d5c` | Green (Anthropic, secondary) |
| `--gold` | `#9a7d3c` | Gold (highlights, stats) |
| `--muted` | `#8a857d` | Muted brown (secondary text) |
| `--fg` | `#2c2a27` | Dark brown (body text) |
| `--bg` | `#f8f6f1` | Ivory (page background) |
| `--bg-card` | `#ffffff` | White (card background) |

---

## Cron Job Setup (Optional)

To auto-run daily at 09:05 (Beijing time):

```json
{
  "name": "AI Pulse Daily",
  "schedule": { "kind": "cron", "expr": "5 9 * * *", "tz": "Asia/Shanghai" },
  "payload": {
    "kind": "agentTurn",
    "message": "Run ai-news-pulse skill: research AI news from past 24h, generate updated webpage, deploy to Vercel, take screenshots, generate promo copy."
  },
  "sessionTarget": "isolated",
  "delivery": { "mode": "announce", "channel": "feishu", "to": "USER_OPEN_ID" }
}
```

See `ai-pulse-promo` skill for screenshot + promo copy automation.
