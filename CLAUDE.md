# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a documentation website for "Awesome Agentic Patterns" - a curated catalogue of AI agent design patterns. It uses Astro (apps/web/) to generate a static documentation site that can be deployed to Vercel.

## Key Commands

> **NOTE:** This project uses **bun** as the package manager, not npm.

### Development Workflow
```bash
# Initial setup (run once)
bun install                            # Install dependencies

# Standard development cycle
bun run dev                            # Serve docs locally at http://localhost:4321

# Building and deployment
bun run build                          # Build static site to apps/web/dist/
vercel deploy                          # Deploy to Vercel (primary)
```

## Architecture

The project has a unique architecture where pattern documentation drives the entire site:

1. **Pattern Files** (`patterns/*.md`): Source of truth for all patterns
   - Must include YAML front-matter with: title, status, authors, category, source, tags, summary, signals, anti_signals, updated_at
   - Content sections: Problem, Solution, How to use it, Trade-offs, References

2. **Data Pipeline**: Pattern files are converted to JSON in `apps/web/public/patterns/`
   - Astro build reads JSON files to generate pages
   - Pattern metadata drives navigation and listings

3. **Build Process**:
   - Astro builds from apps/web/ to apps/web/dist/
   - Site can be served locally or deployed to Vercel

## Pattern Development Workflow

### Adding New Patterns
1. **Start with template**: Copy `TEMPLATE.md` (repository root) to create new pattern files in `patterns/`
2. **Required YAML front-matter**: Every pattern must include:
   ```yaml
   ---
   title: "Clear, Descriptive Title"
   status: "proposed | emerging | production | foundational"
   authors: ["Contributor Name (@username)"]
   based_on: ["Original Creator (Source)"]
   category: "Orchestration & Control | Context & Memory | Feedback Loops | Learning & Adaptation | Reliability & Eval | Security & Safety | Tool Use & Environment | UX & Collaboration | Uncategorized"
   source: "URL to primary source"
   tags: [relevant, keywords, here]
   summary: "One sentence that says what the pattern does (the solution)"  # Shown in the catalog list
   signals: ["When to use it"]          # 2-4 items, shown as "Use when"
   anti_signals: ["When not to use it"] # 2-3 items, shown as "Avoid when"
   updated_at: "YYYY-MM-DD"  # Required: last content change date — file mtimes differ per machine, so generated data needs an explicit date
   last_reviewed: "YYYY-MM-DD"  # The validator warns when it is missing: date of the last check of the claims against a current model; for a new pattern, the date of the pull request
   ---
   ```
3. **Required sections**: Problem, Solution, How to use it, Trade-offs, References
4. **Data sync**: Pattern files must be converted to JSON for the Astro site
   - Run `bun run build:data` to update the JSON files
   - JSON files are stored in `apps/web/public/patterns/` and `apps/web/public/data/patterns/`
   - CI fails if the committed JSON files differ from what the pipeline produces; run the pipeline and commit its output together with the pattern `.md` change

### Content Guidelines
- Use Mermaid diagrams in patterns for architectural visualization
- Pattern files support full Markdown with front-matter
- Community policy for pattern submissions:
  - Treat this as a community project, not a promotional channel
  - Reject promotional, sales, affiliate, or backlink-seeding content
  - For external contributors, prefer links to `github.com`, `github.io`, or non-vendor neutral references
  - Allow vendor/product links only when the contribution is truly novel and adds clear value
  - Require submissions to be materially novel and non-repetitive versus existing patterns
- Add a blank line after a header and before a bullet list
  - Incorrect: `**Header:**\n- Item 1` (renders inline)
  - Correct: `**Header:**\n\n- Item 1` (renders as proper list)
  - Astro converts Markdown lists to HTML `<ul><li>` elements only when the list starts after a blank line

### Asset Path Handling

**When you add images or other assets, make them work on both localhost and the deployed site:**

- **Use absolute paths starting with `/`** in all asset references
- **Image references**: Use `/image.jpeg` instead of `image.jpeg` in markdown files
- **Rationale**: Relative paths can work locally but fail on Vercel due to different path resolution behavior
- **Example fix**: Change `![Image](image.jpeg)` to `![Image](/image.jpeg)`

This ensures assets load correctly on both local development (`localhost:4321`) and production deployment (`agentic-patterns.com`).

## Technical Architecture

### Build System Components
- **Astro**: Modern static site generator in `apps/web/`
- **Pattern JSON files**: Generated data in `apps/web/public/patterns/`
- **Vercel config**: Build settings in `vercel.json`
- **TypeScript/Node.js**: Build toolchain

### File Structure
```
TEMPLATE.md           # Template for new patterns (repository root)

patterns/              # Source of truth - all pattern .md files
└── *.md              # Individual pattern files with YAML front-matter

apps/web/             # Astro web application
├── public/
│   └── patterns/    # JSON pattern data for site generation
├── src/             # Astro components and pages
└── dist/            # Build output (deployment artifact)
```

### Dependencies
- **Node.js**: Astro framework and build toolchain
- **Vercel**: Primary deployment platform

## Deployment

- Primary deployment: Vercel (`vercel deploy`)
- For detailed deployment instructions, see DEPLOYMENT.md
