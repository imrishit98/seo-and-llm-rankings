# SEO & LLM audit context

Copy this file into the **audited project's** repo as either:

- `seo-llm-audit.context.md` at the repository root (recommended; checked first), or
- `.agents/seo-llm-audit.context.md` (fallback if you standardize agent files under `.agents/`)

Use the exact filename `seo-llm-audit.context.md`. Update the bullet lists when you fix an issue (remove from ignore), when **you** add notes for the next run, or when the **SEO skill agent** updates the file because you asked it to remember something, ignore certain suggestions, or tweak how recommendations should apply on future audits.

## Things to ignore

- Example: Single H1 rule relaxed on `/blog/*` by design (legacy template).
- Example: `noindex` on `*.preview.example.com` is intentional.
- Example: Third-party widget script flagged by Lighthouse; vendor constraint, not fixing in-house.

## Keep in mind before auditing

- Example: Production URL is `https://www.example.com`; apex redirects there.
- Example: Primary market is Canada; do not recommend US-only schema assumptions.
- Example: Sitemap is generated at build time; local `sitemap.xml` may differ from deploy until CI runs.
