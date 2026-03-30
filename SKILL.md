# SEO & LLM Rankings

Audit websites for traditional SEO health and AI search visibility (GEO). Generate prioritized reports with actionable fixes and ready-to-use prompts for AI coding agents. Covers Google, Bing, ChatGPT, Perplexity, Claude, Gemini, Copilot, and Google AI Overviews.

## Before You Start

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists, read it before asking questions. Use that context and only ask for information not already covered.

**Gather missing context by asking the user:**

1. **Audit mode** -- Live URL scan or local codebase scan?
2. **Site URL** (if URL mode) -- What URL should be audited?
3. **Project path** (if codebase mode) -- Where is the project? (default: current workspace)
4. **Scope** -- Full site audit or specific pages/sections?
5. **Site type** -- SaaS, e-commerce, blog, local business, portfolio, etc.
6. **Primary keywords** -- What keywords/topics matter most?
7. **Business goal** -- Traffic, leads, signups, sales, brand awareness?
8. **Known issues** -- Any specific concerns or recent traffic drops?
9. **Tech stack** -- Next.js, WordPress, Shopify, static HTML, etc.

Only ask what you don't already know. If the user gives a URL, use URL mode. If the user says "audit my project" or "scan the codebase," use codebase mode. If ambiguous, ask.

---

## Audit Mode Selection

This skill supports two audit modes:

| Mode | When to Use | How It Works |
|------|-------------|-------------|
| **URL mode** | Site is live / deployed | Fetches pages via HTTP, checks robots.txt, sitemap, llms.txt, load time |
| **Codebase mode** | Site is local / pre-deployment | Scans project files using Glob, Read, Grep -- checks HTML, layout files, config |

**Codebase mode** is especially useful for:
- Catching SEO issues before deployment
- Projects not yet live
- When the user wants to scan source code directly
- Auditing meta tags set in framework layout/page files (Next.js, Astro, etc.)

---

## Audit Workflow

### Phase 1: Technical SEO Scan

**Choose your mode:**

#### URL Mode

Run the audit script and manual checks:

```bash
python3 scripts/seo_audit.py "https://example.com"
python3 scripts/seo_audit.py "https://example.com" --full   # detailed output
```

**Manual checks using WebFetch / Shell:**

```bash
# Check robots.txt
curl -s "https://example.com/robots.txt"

# Check sitemap
curl -s "https://example.com/sitemap.xml" | head -50

# Check llms.txt (AI discovery file)
curl -s "https://example.com/llms.txt"

# Check meta tags
curl -sL "https://example.com" | grep -E "<title>|<meta name=\"description\"|<meta property=\"og:|application/ld\+json"

# Check HTTP headers and redirect chain
curl -sIL "https://example.com" | grep -E "HTTP|Location|content-type"

# Check page speed (PageSpeed Insights API, no key needed for basic)
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://example.com&strategy=mobile"
```

**What to check (both modes):**
- Title tag exists, 50-60 chars, contains primary keyword
- Meta description exists, 150-160 chars, compelling
- Single H1 per page, contains primary keyword
- Heading hierarchy: H1 > H2 > H3 (no skips)
- HTTPS enabled with valid certificate
- robots.txt exists and allows important pages
- XML sitemap exists and is accessible
- Page loads in < 3 seconds (URL mode only)
- Core Web Vitals: LCP < 2.5s, INP < 200ms, CLS < 0.1 (URL mode only)
- Open Graph and Twitter Card tags present
- Images have alt text
- No broken internal links

#### Codebase Mode

Scan the project files directly using Glob, Read, and Grep. No live server needed.

**Step 1: Discover project structure and framework**

```
Glob: **/*.{html,jsx,tsx,astro,vue,svelte,php}
Glob: **/layout.{tsx,jsx,js,ts}
Glob: **/app/layout.{tsx,jsx}
Glob: **/_app.{tsx,jsx}
Glob: **/index.{html,tsx,jsx}
Glob: **/head.{tsx,jsx}
Glob: **/_document.{tsx,jsx}
```

**Step 2: Check meta tags in layout/page files**

For Next.js (App Router):
```
Grep: "metadata|generateMetadata|title|description" in app/layout.tsx, app/page.tsx
Grep: "openGraph|twitter|metadataBase" in app/layout.tsx
```

For Next.js (Pages Router):
```
Grep: "<Head>|<title>|meta name=.description" in pages/_app.tsx, pages/_document.tsx
```

For static HTML:
```
Grep: "<title>|<meta name=.description|<meta property=.og:" in **/*.html
```

For Astro/Vue/Svelte:
```
Grep: "<title>|<meta|defineMetadata|useHead" in **/*.{astro,vue,svelte}
```

**Step 3: Check for robots.txt and sitemap**

```
Glob: **/robots.txt
Glob: **/public/robots.txt
Glob: **/static/robots.txt
Glob: **/sitemap*.xml
Glob: **/public/sitemap*.xml
```

For Next.js dynamic generation:
```
Glob: **/app/robots.{ts,js}
Glob: **/app/sitemap.{ts,js}
```

**Step 4: Check for llms.txt**

```
Glob: **/llms.txt
Glob: **/public/llms.txt
Glob: **/static/llms.txt
```

**Step 5: Check schema markup in source**

```
Grep: "application/ld\+json|@type|schema.org|jsonLd|JsonLd" in **/*.{tsx,jsx,html,astro,vue}
```

**Step 6: Check headings structure**

```
Grep: "<h1|<h2|<h3|<H1|<H2|<H3" in page/layout files
```

For React/JSX components:
```
Grep: "className=.*h1|<h1|<H1|heading" in **/*.{tsx,jsx}
```

**Step 7: Check images for alt text**

```
Grep: "<img[^>]*(?!alt=)" in **/*.{html,tsx,jsx,astro,vue}
Grep: "<Image[^>]*(?!alt=)" in **/*.{tsx,jsx}
```

**Step 8: Check Open Graph and social tags**

```
Grep: "og:title|og:description|og:image|twitter:card|openGraph" in layout/page files
```

**Codebase mode limitations:**
- Cannot check page load time or Core Web Vitals (needs live server)
- Cannot test HTTP redirect chains or SSL
- Cannot detect runtime-only issues (client-side rendering, JS errors)
- Schema injected purely at runtime by plugins won't be visible

**Codebase mode advantages:**
- Catches issues before deployment
- Can see the actual source code and suggest exact file/line fixes
- Works offline
- Can scan all pages at once instead of one URL at a time
- Fix prompts can reference exact file paths

### Phase 2: GEO / AI Visibility Scan

**AI Crawler Access -- check robots.txt for these bots (in URL mode, fetch directly; in codebase mode, read the robots.txt file from public/ or project root):**

| Bot | Platform | Purpose |
|-----|----------|---------|
| GPTBot | OpenAI | ChatGPT training/knowledge |
| ChatGPT-User | OpenAI | ChatGPT web browsing |
| ClaudeBot | Anthropic | Claude training |
| Claude-Web | Anthropic | Claude web search |
| anthropic-ai | Anthropic | Claude training data |
| PerplexityBot | Perplexity | Real-time search answers |
| Google-Extended | Google | Gemini / AI Overviews |
| Applebot-Extended | Apple | Apple Intelligence |
| Bingbot | Microsoft | Copilot (uses Bing index) |

**llms.txt File:**
Check if `https://example.com/llms.txt` exists. This AI discovery file (introduced 2024, widely adopted 2026) provides structured context to LLMs. Sites with llms.txt saw ~35% increase in AI visibility within 60 days. If missing, recommend creating one -- see [references/fix-prompt-templates.md](references/fix-prompt-templates.md) for a ready-to-use prompt.

**Schema Markup:**
> `web_fetch` and `curl` cannot reliably detect JS-injected schema (Yoast, RankMath, AIOSEO). Use browser tools or Google Rich Results Test for accurate detection.

Check for: FAQPage (+40% AI visibility), Article, Organization, WebPage, BreadcrumbList, SpeakableSpecification. See [references/schema-templates.md](references/schema-templates.md).

**AI Citation Scoring:**
Score the page across 5 dimensions (see [references/ai-citation-scoring.md](references/ai-citation-scoring.md)):
1. **Extractability** -- Can AI pull a useful answer?
2. **Quotability** -- Are there statements worth citing?
3. **Authority** -- Does it signal expertise?
4. **Freshness** -- Is content current?
5. **Entity Clarity** -- Can AI identify the entity?

**Veto rule:** If AI crawlers are blocked in robots.txt, AI visibility score = 0 regardless of content quality.

### Phase 3: Content Quality Assessment

**GEO Methods Check** (see [references/geo-methods.md](references/geo-methods.md)):
- Citations with sources present? (+27-40% visibility)
- Statistics with named sources? (+33-37%)
- Expert quotes with attribution? (+30-43%)
- Answer-first format? (40-60 word answer capsule after H2s)
- No keyword stuffing? (causes -9 to -10%)

**E-E-A-T Signals:**
- Author bios with credentials visible?
- About page with company information?
- Contact information accessible?
- First-hand experience demonstrated?
- Content dated and recently updated?

**Content Structure for AI Extraction:**
- Clear H2/H3 headings that match questions people ask
- Answer in first sentence after each heading
- Tables for comparisons, ordered lists for processes
- Short paragraphs (2-3 sentences)
- FAQ sections with direct answers

**AI Writing Detection:**
Check content for AI writing patterns that reduce credibility. See [references/ai-writing-detection.md](references/ai-writing-detection.md).

---

## Report Format

Generate this report after completing all three phases:

```markdown
# SEO & GEO Audit Report: [domain or project name]
**Audit mode:** URL / Codebase

## Executive Summary
- **SEO Health:** X/10
- **AI Visibility Score:** X/10
- **Critical Issues (P0):** [count]
- **Important Issues (P1):** [count]
- **Quick Wins:** [count]

## SEO Findings

| Priority | Issue | Impact | Fix |
|----------|-------|--------|-----|
| P0 | [issue] | [impact] | [specific fix] |
| P1 | [issue] | [impact] | [specific fix] |
| P2 | [issue] | [impact] | [specific fix] |

## GEO / AI Visibility Findings

### AI Citation Score: X/10

| Dimension | Score | Assessment |
|-----------|-------|-----------|
| Extractability | X/10 | [details] |
| Quotability | X/10 | [details] |
| Authority | X/10 | [details] |
| Freshness | X/10 | [details] |
| Entity Clarity | X/10 | [details] |

### AI Crawler Access

| Bot | Status |
|-----|--------|
| GPTBot | Allowed / Blocked / Not configured |
| ClaudeBot | Allowed / Blocked / Not configured |
| PerplexityBot | Allowed / Blocked / Not configured |
| Google-Extended | Allowed / Blocked / Not configured |
| Bingbot | Allowed / Blocked / Not configured |

### llms.txt: Present / Missing

### Platform Readiness

| Platform | Ready | Key Gap |
|----------|-------|---------|
| Google (traditional) | Yes/No | [gap] |
| Google AI Overviews | Yes/No | [gap] |
| ChatGPT | Yes/No | [gap] |
| Perplexity | Yes/No | [gap] |
| Claude | Yes/No | [gap] |
| Copilot | Yes/No | [gap] |

## GEO Methods Applied

| Method | Present | Expected Boost |
|--------|---------|----------------|
| Citations with sources | Yes/No | +27-40% |
| Statistics with data | Yes/No | +33-37% |
| Expert quotes | Yes/No | +30-43% |
| Answer capsules | Yes/No | High |
| FAQ schema | Yes/No | +40% |
| Authoritative tone | Yes/No | +25% |

## Prioritized Action Plan

### Critical (do first)
1. [action with specific instructions]

### High Impact
1. [action with specific instructions]

### Quick Wins
1. [action with specific instructions]

### Long-term
1. [action with specific instructions]
```

---

## Fix Prompt Generation

When the audit finds a small number of fixable issues, generate a ready-to-use prompt that the user can paste directly into their AI coding agent (Cursor, Claude Code, Codex, etc.).

**When to generate a fix prompt:**
- Fewer than ~10 distinct issues found
- Issues are code-level fixes (meta tags, schema, robots.txt, content structure)
- User asks for a prompt to fix things
- Codebase mode: always generate fix prompts with exact file paths and line numbers

**How to build the prompt:**

1. Read the fix prompt templates from [references/fix-prompt-templates.md](references/fix-prompt-templates.md)
2. Select the relevant template(s) based on audit findings
3. Fill in the specific issues, file paths, and current values from the audit
4. Combine into a single `.prompt.md` formatted prompt with:
   - Clear persona (SEO/GEO expert)
   - Specific task listing each issue found
   - Step-by-step fix instructions
   - Validation criteria

**Example output (URL mode):**

```markdown
---
description: "Fix SEO and AI visibility issues found in audit of example.com"
agent: "agent"
tools: ["editFiles", "codebase", "fetch"]
---

# Fix SEO & AI Visibility Issues

You are an SEO and GEO optimization expert. Fix the following issues found
during an audit of example.com.

## Issues to Fix

1. **Missing meta description** on /about page
   - Add: `<meta name="description" content="...">`
   - Must be 150-160 characters, include primary keyword

2. **AI crawlers blocked** in robots.txt
   - Add Allow rules for GPTBot, ClaudeBot, PerplexityBot

3. **No FAQPage schema** on /pricing
   - Add JSON-LD FAQPage schema with existing Q&A content

## Validation
- Run: `python3 scripts/seo_audit.py "https://example.com"`
- Verify all issues resolved
```

**Example output (codebase mode):**

```markdown
---
description: "Fix SEO issues found in codebase audit of my-project"
agent: "agent"
tools: ["editFiles", "codebase", "search"]
---

# Fix SEO & AI Visibility Issues

You are an SEO and GEO optimization expert. Fix the following issues found
during a codebase audit.

## Issues to Fix

1. **Missing meta description** in `app/layout.tsx` (line 12)
   - The `metadata` export has `title` but no `description`
   - Add: `description: "Your compelling description, 150-160 chars"`

2. **No AI crawler rules** in `public/robots.txt` (line 1)
   - Only has Googlebot rules. Add Allow rules for GPTBot, ClaudeBot,
     PerplexityBot, Google-Extended, Applebot-Extended

3. **No llms.txt** -- file missing entirely
   - Create `public/llms.txt` with company summary, contact, and services

4. **Missing OG image** in `app/layout.tsx` (line 15)
   - `openGraph` object has title and description but no `images` array
   - Add: `images: [{ url: "/og-image.png", width: 1200, height: 630 }]`

5. **No FAQPage schema** on `app/pricing/page.tsx`
   - FAQ section exists at line 85 but has no JSON-LD markup
   - Add FAQPage schema using the existing Q&A content

## Validation
- Check each file for the fixes above
- Run `npm run build` to verify no build errors
```

---

## Programmatic SEO Opportunities

For sites that could benefit from pages at scale, suggest opportunities from these playbooks:

| If the site has... | Suggest... |
|--------------------|-----------|
| Product with integrations | Integration pages (`/integrations/[tool]/`) |
| Multi-segment audience | Persona pages (`/for/[audience]/`) |
| Local presence | Location pages (`/[service]/[city]/`) |
| Competitor landscape | Comparison pages (`/compare/[x]-vs-[y]/`) |
| Industry expertise | Glossary pages (`/glossary/[term]/`) |
| Design/creative product | Template pages (`/templates/[type]/`) |

Only suggest if there's genuine search demand and the site has (or can create) unique data for each page. Use subfolders, not subdomains.

---

## Platform-Specific Optimization

For detailed ranking factors per platform, see [references/platform-ranking-factors.md](references/platform-ranking-factors.md).

**Quick reference:**

| Platform | Primary Index | Key Factor | Unique Requirement |
|----------|--------------|------------|-------------------|
| Google | Google | Backlinks + E-E-A-T | Core Web Vitals |
| Google AI Overviews | Google | E-E-A-T + Schema | Knowledge Graph |
| ChatGPT | Bing-based | Domain Authority | Content-Answer Fit |
| Perplexity | Own + Google | Semantic Relevance | FAQ Schema, freshness |
| Claude | Brave | Factual Density | Brave Search indexing |
| Copilot | Bing | Bing Index | MS Ecosystem presence |

---

## Validation Tools

| Tool | URL | Purpose |
|------|-----|---------|
| Google Rich Results Test | search.google.com/test/rich-results | Schema validation (renders JS) |
| Schema.org Validator | validator.schema.org | Schema syntax check |
| PageSpeed Insights | pagespeed.web.dev | Core Web Vitals |
| Google Search Console | search.google.com/search-console | Indexing, errors, performance |
| Bing Webmaster Tools | bing.com/webmasters | Bing indexing |

---

## References

- [references/ai-citation-scoring.md](references/ai-citation-scoring.md) -- 5-dimension AI citation scoring framework
- [references/platform-ranking-factors.md](references/platform-ranking-factors.md) -- Per-engine ranking factors (2026)
- [references/geo-methods.md](references/geo-methods.md) -- Princeton GEO 9 methods with updated data
- [references/schema-templates.md](references/schema-templates.md) -- JSON-LD structured data templates
- [references/seo-checklist.md](references/seo-checklist.md) -- Prioritized P0/P1/P2 audit checklist
- [references/ai-writing-detection.md](references/ai-writing-detection.md) -- AI writing patterns to avoid
- [references/fix-prompt-templates.md](references/fix-prompt-templates.md) -- Fix prompt templates for AI coding agents

## Scripts

- `scripts/seo_audit.py` -- Full SEO + GEO audit (no API required). Checks meta tags, headings, robots.txt, sitemap, llms.txt, AI crawlers, schema, performance.

```bash
python3 scripts/seo_audit.py "https://example.com"          # summary
python3 scripts/seo_audit.py "https://example.com" --full    # detailed
```
