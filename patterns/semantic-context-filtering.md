---
title: "Semantic Context Filtering Pattern"
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Hyperbrowser Team (@hyperbrowserai)"]
category: "Context & Memory"
source: "https://github.com/hyperbrowserai/HyperAgent"
tags: [context-filtering, token-optimization, semantic-extraction, noise-reduction]
summary: "Extracts only the semantic or interactive parts of raw data, such as accessibility trees or relevant fields, before sending it to the LLM"
signals: ["Raw HTML, API responses, or documents exceed context or cost budgets", "Boilerplate and noise confuse the model's reasoning", "Agent acts on elements that must map back to the original source"]
anti_signals: ["Source data is already compact and relevant", "Hidden or dynamic content that filters can remove is essential to the task"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-14"
review_verdict: "contested"
---

## Problem

Raw data sources are too verbose and noisy for effective LLM consumption. Full representations include invisible elements, implementation details, and irrelevant information that bloat context and confuse reasoning.

Research on boilerplate detection shows that a large fraction of web page content is navigation, templates, ads, and other boilerplate that carries no page-specific signal, which is why shallow text features suffice to strip it (Kohlschütter et al., WSDM 2010).

- **Token explosion**: raw data exceeds context limits or becomes prohibitively expensive
- **Poor signal-to-noise and confused reasoning**: the LLM wastes reasoning capacity on irrelevant details, which leads to hallucinations and wrong conclusions
- **Slower inference**: more tokens mean slower generation and higher costs

The issue appears in web scraping (full DOM with scripts, styles, and tracking iframes), API responses (nested metadata, internal fields, debug info), document processing (headers, footers, navigation), and code analysis (comments, whitespace, boilerplate code).

## Solution

Extract only the semantic, interactive, or relevant elements from raw data. Give the LLM a clean representation that holds what matters for reasoning.

**Core principle: do not send raw data to the LLM. Send semantic abstractions.**

Production systems use this approach: browser automation tools (Puppeteer and Playwright accessibility trees), RAG frameworks (LangChain and LlamaIndex semantic chunking), and code analysis tools (Aider's AST-based repo-map).

### Example 1: Browser accessibility tree instead of HTML

Raw HTML (10,000+ tokens), with scripts, styles, tracking pixels, and ad iframes:

```html
<html>
  <head><script src="analytics.js"></script></head>
  <body>
    <div class="tracking-pixel" style="display:none"></div>
    <iframe src="ad-server.com"></iframe>
    <nav aria-label="Navigation"><a href="/">Home</a></nav>
    <main><button id="login-button">Login</button><input type="email" name="email" placeholder="Email" /></main>
  </body>
</html>
```

The accessibility tree keeps the interactive elements and a locator for each (100-200 tokens):

```json
{
  "interactiveElements": [
    { "role": "link", "name": "Home", "xpath": "/html/body/nav/a[1]" },
    { "role": "button", "name": "Login", "id": "login-button", "xpath": "/html/body/main/button" },
    { "role": "textbox", "name": "Email", "id": "email", "xpath": "/html/body/main/input" }
  ]
}
```

The `page.accessibility.snapshot` call is in Puppeteer 26.1.0. Playwright removed `page.accessibility` from its API in version 1.57.

```typescript
// snapshot() already filters aria-hidden, display:none, ad and tracking iframes, and non-semantic divs
const tree = await page.accessibility.snapshot({ interestingOnly: true });
```

### Example 2: API response filtering

Raw API responses include internal metadata (2,000 tokens). Filter to the semantic fields only:

```json
{
  "data": { "users": [{ "id": "123", "name": "Alice", "email": "alice@example.com",
                        "internalFlags": ["vip", "beta_tester"],
                        "metadata": { "created_at": "2024-01-01", "version": 42 } }] },
  "_internal": { "requestId": "req-abc123", "latency": 45, "cache": "HIT", "debug": [] },
  "_links": { "self": "/users", "next": "/users?page=2" }
}
```

```typescript
function filterAPIResponse(response: any, relevantFields: string[]) {
  const users = response.data.users.map((user: Record<string, unknown>) =>
    Object.fromEntries(relevantFields.filter((field) => field in user).map((field) => [field, user[field]])));
  return { users };   // About 200 tokens instead of 2,000
}
```

### Example 3: Document section extraction

Full documents add a header on every page, a legal disclaimer, a navigation menu, and repeated contact information. Keep the named content sections and strip the boilerplate. In this example the result is about 20% of the original size:

```python
BOILERPLATE = ["COMPANY CONFIDENTIAL", "Copyright", "Table of Contents", "Legal disclaimer"]

def extract_semantic_content(document: str) -> dict:
    """Keep the named content sections; drop headers, footers, navigation, and disclaimers."""
    return {name: remove_boilerplate(extract_section(document, name), BOILERPLATE)
            for name in ("EXECUTIVE SUMMARY", "ANALYSIS", "CONCLUSIONS")}
```

### Architecture

```mermaid
graph LR
    A[Raw Data Source] --> B[Semantic Filter]
    B --> D[Interactive Elements]
    B --> E[Relevant Fields]
    B --> F[Semantic Sections]
    B --> C[Clean Context]
    C --> G[LLM Processing]
    style A fill:#f99,stroke:#333
    style C fill:#9f9,stroke:#333
```

### Key benefits

Illustrative comparison for the raw-HTML example above; actual ratios depend entirely on how verbose the source representation is:

| Aspect | Raw Data | Semantic Filter |
|--------|----------|-----------------|
| Token count | 10,000+ (full DOM) | 100-1,000 (accessibility tree) |
| LLM reasoning | Confused by noise | Focused on signal |
| Cost and latency | Scales with raw size; slower with bigger context | Scales with filtered size; faster with smaller context |
| Accuracy | Prone to errors | More reliable |

## How to use it

**Currency (December 2026):** A benchmark of October 2026 on claude-sonnet-5 supports two sides of this pattern: on medium pages, the accessibility tree used fewer tokens than raw HTML. In the benchmark, the tree gave a higher act accuracy than raw HTML, 83% against 79%, but raw HTML gave the higher read accuracy, 92% against 88%, and the tree lost iframes. Anthropic also writes that a HTML mockup of a design generally gives better results than a description or a screenshot on Claude 5 generation models. On Claude, the browser toolset that Anthropic defines has a `read_page` tool that returns the page's accessibility tree as text, with a reference on each element; your application runs each call. The pattern earns its cost when the task acts on interactive elements and needs nothing that the tree leaves out. Sources: [HTML vs Markdown vs accessibility tree for LLMs](https://www.stagehand.dev/blog/html-vs-markdown-vs-accessibility-tree-llm) (2026-10-06); [The new rules of context engineering for Claude 5 generation models](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) (2026-07-24); [Browser use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) (date not shown).

**1. Identify the semantic elements for your domain:** interactive ARIA roles for web pages (`button`, `link`, `textbox`, `checkbox`, `radio`, `combobox`, `slider`), business fields only for API responses (`name`, `email`, `status`, `amount`), and content sections only for documents (`executive_summary`, `analysis`, `conclusions`).

**2. Build the filter layer:**

```typescript
class SemanticFilter {
  filter(data: any, domain: 'web' | 'api' | 'document'): any {
    if (domain === 'web') return this.filterAccessibilityTree(data);
    return domain === 'api' ? this.filterAPIResponse(data) : this.filterDocumentSections(data);
  }

  private filterAccessibilityTree(dom: any[]): any[] {   // Only interactive, visible, non-ad elements
    return dom.filter((el) => el.interactive && !el.isHidden && !this.isAdIframe(el))
      .map((el) => ({ role: el.role, name: el.name, xpath: el.xpath }));
  }
}
```

**3. Apply the filter before the LLM call:**

```typescript
// Wrong: send raw data
await llm.generate({ prompt: `Analyze this page: ${rawHTML}` });

// Right: filter first
const filtered = semanticFilter.filter(rawHTML, 'web');
await llm.generate({ prompt: `Analyze this page: ${JSON.stringify(filtered)}` });
```

**4. Keep a reference mapping for execution:** the filtered context uses semantic IDs (`btn-1`, "Login", "button"). The execution layer maps each one back to its original reference (`frameIndex-backendNodeId`, or an XPath such as `/html/body/main/button`) before it acts.

## Trade-offs

**Pros:**

- **Token reduction that depends on the page**: in a benchmark published in October 2026 on claude-sonnet-5, the accessibility tree used fewer tokens than raw HTML. It used 134 tokens where raw HTML used 1,091 on a login page, and 6,527 where raw HTML used 15,118 on a listing page. On a table of 500 rows, the tree was larger than the HTML
- **Better LLM reasoning and higher reliability**: the model focuses on signal, with less confusion and hallucination
- **Lower costs and faster inference**: fewer tokens are cheaper and quicker to process

**Cons:**

- **Filter complexity**: you build and maintain filter logic that is tailored to each use case
- **Information loss**: the filter can remove elements or context that matter
- **Mapping overhead**: you track filtered-to-original references, and you version filters alongside the data schemas they read
- **Counter-evidence (October 2026):** a benchmark of 10 web pages on claude-sonnet-5 gives raw HTML a higher read accuracy than the accessibility tree, 92% against 88%. The tree gives a higher act accuracy, 83% against 79%. The tree does not show iframes or closed shadow roots. Raw HTML, Markdown, and the tree score 0 of 21 on the calls that need them.

**Failure modes / gotchas:**

- **Hidden but content-rich:** accordions, tab panels, and collapsed content can be excluded by the accessibility tree
- **Dynamic content:** AJAX-loaded content, infinite scroll, and lazy-loaded elements require wait and scroll strategies before the filter runs
- **Canvas and SVG:** charts and custom-rendered content may need OCR or a fallback to HTML
- **Over-aggressive filtering:** the filter removes an element that the task needs. Start conservative (filter obvious noise, include borderline cases), keep a filter bypass for debugging, and widen the filter if accuracy drops

**Security note:** semantic extraction can also provide security benefits. By removing untrusted content after the extraction of safe intermediate representations, agents gain resistance to prompt injection (see the Context-Minimization Pattern).

## References

- [HyperAgent GitHub Repository](https://github.com/hyperbrowserai/HyperAgent) - Accessibility-tree context with no screenshots and automatic ad-frame filtering
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - browser automation server that exposes the accessibility tree instead of raw DOM or screenshots
- Kohlschütter et al., ["Boilerplate Detection using Shallow Text Features"](https://doi.org/10.1145/1718487.1718542), WSDM 2010 - foundational research showing shallow text features detect boilerplate that carries no page-specific signal
- Beurer-Kellner et al., ["Design Patterns for Securing LLM Agents against Prompt Injections"](https://arxiv.org/abs/2506.08837), arXiv 2025 - Context-Minimization Pattern (security framework)
- [Core Accessibility API Mappings 1.1](https://www.w3.org/TR/core-aam-1.1/) - Browser accessibility API
- Related patterns: [Context Window Auto-Compaction](context-window-auto-compaction.md), [Curated Code Context Window](curated-code-context-window.md)
- Distinct from [Context-Minimization Pattern](context-minimization-pattern.md): that pattern decides how much total context the agent keeps as a security and budget discipline, while this one transforms a specific raw input into its semantic elements before it reaches the context at all
