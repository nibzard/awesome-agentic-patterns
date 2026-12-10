# Pattern index

The catalogue changes with each pull request, so this file holds no counts and no lists. `bun run build:data` regenerates these files from `patterns/*.md`:

- `llms.txt` at the repository root: the title and the summary of every pattern, in one list. Read it for an overview.
- `apps/web/public/data/patterns.json`: the status, category, summary, signals, anti-signals, and a short excerpt of every pattern.
- `apps/web/public/patterns/<slug>.json`: the same data for one pattern, with its full body.
- `README.md`: the catalogue grouped by category.
- `patterns/<slug>.md`: the source file of a pattern.

To compare a source with the catalogue, read the summaries, then read the closest patterns in full. `python3 scripts/pattern_similarity_checker.py <pattern-file>` lists the patterns with the highest text similarity to a draft. Treat that list as candidates, not as a decision. The decision depends on the problem and on the mechanism.
