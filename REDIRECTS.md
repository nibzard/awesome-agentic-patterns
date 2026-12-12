# URL Mapping: MkDocs → Astro

This document maps the old MkDocs URLs to the new Astro routes.

## Pattern URL Mapping

All pattern URLs remain **identical** - no redirects needed for individual patterns:
- Old: `/patterns/{pattern-name}/`
- New: `/patterns/{pattern-name}/`

The pattern slug generation is consistent between both systems.

## New Page Routes (No Legacy Equivalent)

These pages are new in the Astro site and have no MkDocs equivalent:
- `/decision` - Decision tree page
- `/graph` - Pattern graph visualization
- `/compare` - Pattern comparison tool
- `/packs/` - Prompt packs index
- `/packs/{slug}/` - Individual prompt pack pages
- `/guides/` - Guides index
- `/guides/{slug}/` - Individual guide pages

## Static Assets

Static assets remain at the same paths:
- `/llms.txt` - LLMs txt file
- `/llms-full.txt` - Full LLMs txt file
- `/patterns.json` - Pattern data JSON
- `/rss.xml` - RSS feed

## Notes

- **Homepage**: `/` → `/` (identical)
- **Pattern pages**: URL structure preserved, no redirects needed
- **404 handling**: Astro has a custom 404 page at `/404` (Astro handles automatically)

## Implementation

This mapping will be used to:
1. Generate Vercel redirects file (Task 267)
2. Configure `vercel.json` redirects/rewrites (Task 290)

## Category Pages

MkDocs had category-based navigation (e.g., "Context & Memory", "Feedback Loops"), but these were navigation groups, not separate pages. The new Astro site uses:
- `/patterns/` - All patterns index with filtering by category

No category page redirects needed as these were never standalone URLs.

---

## How the redirects work

- Each redirect in `vercel.json` matches one exact path. A path with a trailing slash is a different path.
- The site serves five forms of the address of a pattern: `/patterns/<slug>`, `/patterns/<slug>/`, `/patterns/<slug>.md`, `/patterns/<slug>.json`, and `/data/patterns/<slug>.json`.
- A retired pattern has one redirect for each of the five forms. When the destination is on this site, each form goes to the same form of the destination. When the destination is on another site, the five forms go to the same address.
- Vercel answers with HTTP 308 for a redirect with `permanent: true` (measured on 2026-12-12).
- When you add a redirect for a retired pattern, add one entry for each of the five forms.

---

## Wave 2 Catalog Consolidation Redirects (November 2026)

Configured as permanent redirects in `vercel.json`. Each retired URL has one redirect for each of the five forms of its address.

### Merged Duplicate Patterns

| Retired URL | Canonical Destination |
|---|---|
| `/patterns/code-first-tool-interface-pattern` | `/patterns/code-over-api-pattern` |
| `/patterns/code-mode-mcp-tool-interface-improvement-pattern` | `/patterns/code-over-api-pattern` |
| `/patterns/tool-search-lazy-loading` | `/patterns/progressive-tool-discovery` |
| `/patterns/approval-bound-transactional-write` | `/patterns/exact-action-authorization-binding` |
| `/patterns/patch-steering-via-prompted-tool-selection` | `/patterns/tool-use-steering-via-prompting` |
| `/patterns/tool-selection-guide` | `/patterns/tool-use-steering-via-prompting` |
| `/patterns/cli-first-skill-design` | `/patterns/dual-use-tool-design` |
| `/patterns/spec-as-test-feedback-loop` | `/patterns/specification-driven-agent-development` |
| `/patterns/ai-web-search-agent-loop` | `/patterns/agent-driven-research` |
| `/patterns/cross-protocol-agent-discovery` | `/patterns/agent-first-tool-discovery` |
| `/patterns/disposable-scaffolding-over-durable-features` | `/patterns/progressive-autonomy-with-model-evolution` |

### Separated Principles (Moved to `principles/`)

Each form of the address of a retired `/patterns/<slug>` page redirects permanently to the file `principles/<slug>.md` of the repository on GitHub:

- `burn-the-boats`
- `latent-demand-product-discovery`
- `frontier-focused-development`
- `shipping-as-research`
- `dogfooding-with-rapid-iteration-for-agent-improvement`
- `democratization-of-tooling-via-agents`
- `ai-accelerated-learning-and-skill-development`
- `dev-tooling-assumptions-reset`
- `no-token-limit-magic`
- `shared-core-native-shells`

---

## Review Pass Redirect (December 2026)

Configured as permanent redirects in `vercel.json`. Vercel answers with HTTP 308 (measured on 2026-12-12).

### Pattern Retired After the Review Pass

| Retired URL | Canonical Destination |
|---|---|
| `/patterns/context-window-anxiety-management` | `/patterns/context-window-auto-compaction` |
| `/patterns/context-window-anxiety-management/` (trailing slash) | `/patterns/context-window-auto-compaction` |
| `/patterns/context-window-anxiety-management.md` | `/patterns/context-window-auto-compaction.md` |
| `/patterns/context-window-anxiety-management.json` | `/patterns/context-window-auto-compaction.json` |
| `/data/patterns/context-window-anxiety-management.json` | `/data/patterns/context-window-auto-compaction.json` |

The table shows the five entries of one retired pattern. Each retired pattern of the section above has the same five entries.

The review pass of December 2026 gave the pattern the verdict `superseded`: Anthropic reported in March 2026 that Claude Opus 4.5 largely removed the early wrap-up near the context limit. The paragraph `Show the real budget` moved to the pattern of the destination. The report of the pass is `research/pattern-review-pass-2026-12-report.md`.
