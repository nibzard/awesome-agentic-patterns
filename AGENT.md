# AGENT.md

`CLAUDE.md` at the repository root has the full guidance for agents. This file is a short copy of its commands and rules.

## Build/Test Commands
- `bun install` - Install dependencies
- `bun run dev` - Serve docs locally at http://localhost:4321
- `bun run build` - Build static site to apps/web/dist/
- `bun run validate:patterns:content` - Validate the pattern files; it must exit with 0 errors
- `bun run build:data` - Regenerate `README.md`, `llms.txt`, and `apps/web/public/` from `patterns/*.md`
- `vercel deploy` - Deploy to Vercel

## Code Style & Patterns
- Use YAML front-matter for all pattern files with: title, status, authors, category, source, tags, summary, signals, anti_signals, updated_at. Set `last_reviewed` on a new pattern to the date of the pull request. `based_on`, `review_verdict`, and the other optional fields are in `SCHEMA.md`.
- Follow TEMPLATE.md structure: Problem → Solution → How to use it → Trade-offs → References
- Use absolute paths for assets: `/image.jpeg` not `image.jpeg`. Relative paths can work locally but fail on Vercel.
- Pattern categories: "Orchestration & Control", "Context & Memory", "Feedback Loops", "Learning & Adaptation", "Reliability & Eval", "Security & Safety", "Tool Use & Environment", "UX & Collaboration", "Uncategorized"
- Support Mermaid diagrams in pattern markdown files

## Important Notes
- Pattern files are source of truth - all navigation and docs generated from these
- Pattern JSON files are generated in `apps/web/public/patterns/`. Commit the output of `bun run build:data` together with a pattern change, because CI fails when the generated files differ from `patterns/*.md`.
- The contribution rules are in `CONTRIBUTING.md`: one pattern per pull request, and four status tiers (`proposed`, `emerging`, `production`, `foundational`).
