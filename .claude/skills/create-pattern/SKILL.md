---
name: create-pattern
description: Analyze sources (blog posts, PDFs, YouTube videos, codebases, pasted text) for agentic patterns, match against the existing patterns, create new patterns or update existing with new sources and insights.
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
  - Bash
  - mcp__web_reader__webReader
  - mcp__4_5v_mcp__analyze_image
---

# Pattern ingestion

Turn one source into a catalogue change that passes the repository checks: a new file in `patterns/`, or new content in an existing pattern.

A source can be a URL, a PDF, a video, a repository path, or pasted text. `mcp__web_reader__webReader` returns a web page as Markdown and a YouTube link as its transcript.

## What the repository accepts

Read these files for the rules. They change over time, so do not work from memory:

- `CONTRIBUTING.md`: the contribution rules, the status tiers, and the local checks.
- `SCHEMA.md`: each front-matter field with its allowed values.
- `TEMPLATE.md`: the structure of a pattern file.
- `CLAUDE.md`: the commands and the content rules of this repository.
- `AI_POLICY.md`: how an AI-assisted contribution is verified and disclosed.

Five rules decide most results:

1. One pattern per pull request.
2. A pattern is an agent-specific control loop: how an agent senses, reasons, remembers, uses tools, or stays safe. Product strategy and team culture are not patterns.
3. `status` follows the tier table in `CONTRIBUTING.md`. One paper, one contributor-owned repository, or one launch-stage product gives `proposed`.
4. A new pattern must be materially novel. Its pull request names the 1-3 closest patterns and explains why the idea cannot be a section in one of them.
5. An update adds content from the new source, such as a mechanism, a measurement, or a trade-off. A pull request that only appends a vendor or tool link to `## References` is closed.

## Read the source

Find what the source gives:

- The problem that it solves and the mechanism that it uses.
- The evidence behind it: measurements, examples, and the conditions where it failed.
- Who originated the pattern and where it was published.

Quote only what the source says. Open each link before you cite it, and leave out each claim that you cannot verify in public. Review removes a citation that cannot be verified.

## Compare with the catalogue

`PATTERN_INDEX.md` names the files that hold the current catalogue. Read the summaries, then read the patterns that come close.

`python3 scripts/pattern_similarity_checker.py <pattern-file>` lists the patterns with the highest text similarity to a draft. Use its output to find candidates, then judge the overlap by problem and by mechanism:

- The source describes the same problem and the same mechanism as an existing pattern. Update that pattern.
- The source describes a mechanism that no pattern covers, or a different mechanism for a known problem. Create a new pattern.
- The source is one more example of an existing pattern and adds no mechanism or evidence. Tell the user and change nothing.

When two patterns are equally close, or when the source overlaps only in part, show the user the closest matches with the overlap. The maintainer decides how the catalogue is divided.

## Write the change

For a new pattern, copy `TEMPLATE.md` to `patterns/<slug>.md` with a kebab-case slug. Fill in each field and keep the sections in the order of the template.

For an update, add what the new source gives to the section where it fits: `Solution`, `How to use it`, or `Trade-offs`. Name the source beside the added text. Do not rewrite text that the source does not change.

In both cases, set `updated_at` to the date of the change, and:

- Write for a reader who will build the pattern. Name the mechanism, the inputs, the control points, and the ways that it fails. Leave out promotional text.
- Add a blank line between a header and a list, because Astro renders the list inline without it.
- Use absolute paths for images, for example `/image.jpeg`, because relative paths fail on Vercel.
- Keep vendor and product links as examples. For an external contributor, links are usually `github.com`, `github.io`, or neutral references.

For a new pattern, also set `last_reviewed` to the date of the pull request. Leave `review_verdict` unset, because only a review pass sets it. For an update, leave both fields as they are. "Review Record" in `SCHEMA.md` defines the two fields.

## Check the result

Run these commands from the repository root, in this order:

```bash
bun run validate:patterns:content
bun run build:data
```

The validator must exit with 0 errors. It also warns about section order, duplicate headings, broken references, and length. `bun run build:data` regenerates `README.md`, `llms.txt`, and `apps/web/public/` from `patterns/*.md`. CI fails when these files differ from the output of the pipeline, so a pattern change and the regenerated files go in one commit.

To validate one file, run `bun scripts/validate-patterns.ts --check-content patterns/<slug>.md`.

## Report

Tell the user what you created or changed, which patterns are closest, the result of the validator, and what you did not verify. Leave the commit and the pull request to the user, unless the user asks for them. `AI_POLICY.md` does not permit an agent to open a pull request without human review.
