# typedoc-plugin-mermaid-28

A [TypeDoc](https://typedoc.org/) plugin that renders [Mermaid.js](https://mermaid.js.org/) diagrams in your generated documentation, with interactive **pan & zoom** support.

Built for **TypeDoc 0.28+**, which introduced breaking changes to the plugin API that made the original [`typedoc-plugin-mermaid`](https://github.com/kamiazya/typedoc-plugin-mermaid) incompatible.

## Features

- Renders ` ```mermaid ` fenced code blocks in JSDoc comments and project documents
- Interactive **pan & zoom** via [svg-pan-zoom](https://github.com/bumbu/svg-pan-zoom) (scroll to zoom, click-drag to pan)
- **Zoom controls** (+, −, Reset) on each diagram
- **Dark mode** support (respects TypeDoc's theme toggle)
- Configurable mermaid version, container height, and zoom behavior
- **Zero npm dependencies** — mermaid and svg-pan-zoom are loaded from CDN at runtime
- Works with `projectDocuments` markdown files and inline JSDoc comments

## Why This Exists

The original `typedoc-plugin-mermaid` (v1.12.0) only supports TypeDoc up to v0.26. TypeDoc 0.28 changed the `EventDispatcher` API — higher priority listeners now run first, and markdown-it processes content inside HTML blocks differently.

This plugin uses a **placeholder strategy**: it extracts mermaid code blocks before markdown-it sees them, replaces them with HTML comments, then swaps the actual mermaid content back into the final HTML output. This completely bypasses markdown-it's processing.

## Installation

### As a git submodule (recommended for private projects)

```bash
git submodule add https://github.com/jhyland87/typedoc-plugin-mermaid-28.git plugins/typedoc-plugin-mermaid-28
```

### As an npm package

```bash
npm install typedoc-plugin-mermaid-28 --save-dev
```

## Setup

### 1. Add the plugin to your `typedoc.json`

```json
{
  "plugin": [
    "./plugins/typedoc-plugin-mermaid-28"
  ]
}
```

Or if installed via npm:

```json
{
  "plugin": [
    "typedoc-plugin-mermaid-28"
  ]
}
```

### 2. Add `mermaid` to ignored highlight languages

TypeDoc's built-in Shiki highlighter doesn't recognize `mermaid` as a language. Add this to your `typedoc.json` to prevent errors:

```json
{
  "ignoredHighlightLanguages": ["mermaid"]
}
```

### 3. Write mermaid diagrams

#### In project documents (markdown files)

Add markdown files via `projectDocuments` in `typedoc.json`:

```json
{
  "projectDocuments": [
    "./docs/architecture.md"
  ]
}
```

Then use fenced mermaid code blocks in the markdown:

````markdown
# Architecture

```mermaid
graph TD
A[User Input] --> B[Search Form]
B --> C[Supplier Factory]
C --> D[Results Table]
```
````

#### In JSDoc comments

````typescript
/**
 * Manages the search pipeline.
 *
 * ```mermaid
 * graph LR
 *   A[Query] --> B[Factory]
 *   B --> C[Supplier 1]
 *   B --> D[Supplier 2]
 *   C --> E[Results]
 *   D --> E
 * ```
 */
export class SearchManager {}
````

## Configuration

All options are set in `typedoc.json`:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `mermaidVersion` | `string` | `"11"` | Mermaid.js major version to load from CDN |
| `mermaidContainerHeight` | `string` | `"600"` | Height of the diagram container in pixels |
| `mermaidPanZoom` | `boolean` | `true` | Enable pan & zoom on diagrams |
| `mermaidMinZoom` | `string` | `"0.3"` | Minimum zoom level |
| `mermaidMaxZoom` | `string` | `"10"` | Maximum zoom level |

### Example with all options

```json
{
  "plugin": ["typedoc-plugin-mermaid-28"],
  "ignoredHighlightLanguages": ["mermaid"],
  "mermaidVersion": "11",
  "mermaidContainerHeight": "800",
  "mermaidPanZoom": true,
  "mermaidMinZoom": "0.5",
  "mermaidMaxZoom": "5"
}
```

## Interaction

Once rendered, each diagram supports:

| Action | Effect |
|--------|--------|
| **Scroll wheel** | Zoom in/out |
| **Click + drag** | Pan the diagram |
| **+ button** | Zoom in |
| **− button** | Zoom out |
| **Reset button** | Reset to original view |

## Mermaid Syntax Tips

When writing mermaid diagrams for use with TypeDoc, keep these in mind:

- **No indentation** inside the fenced block — TypeDoc's markdown parser can misinterpret 4-space indents as code blocks
- **Use `\n` for newlines** in node labels instead of `<br/>` — avoids HTML escaping issues
- **Avoid `>` and `<` inside node labels** — use words like "greater than" or restructure
- **Use `and` instead of `&`** — the ampersand gets HTML-escaped

### Good

```
SP["SearchPage\nWeb App"]
EVICT["if entries over 100\ndelete oldest"]
```

### Avoid

```
SP["SearchPage<br/><i>(Web App)</i>"]
EVICT["if entries >= 100"]
```

## Compatibility

| TypeDoc Version | Supported |
|----------------|-----------|
| 0.28.x | Yes |
| 0.29.x+ | Should work (uses stable APIs) |
| 0.27.x and below | No (use [typedoc-plugin-mermaid](https://github.com/kamiazya/typedoc-plugin-mermaid) instead) |

## How It Works

1. **`parseMarkdown` event (priority 100)** — Runs before TypeDoc's markdown-it renderer (priority 0). Extracts mermaid fenced code blocks and replaces them with HTML comment placeholders (`<!--__MERMAID_PLACEHOLDER_0__-->`)
2. **markdown-it processing** — TypeDoc's default handler converts the rest of the markdown to HTML, passing the HTML comments through untouched
3. **`endPage` event** — After the full HTML page is assembled, swaps each placeholder with a `<div class="mermaid">` block containing the original mermaid source, and injects the mermaid.js + svg-pan-zoom runtime scripts

## License

MIT
