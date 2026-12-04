# Mermaid diagrams in posts

Chirpy renders [Mermaid](https://mermaid.js.org/) diagrams natively. No Jekyll
plugin is needed. The library is self-hosted from the `assets/lib` submodule
(`assets/lib/mermaid/mermaid.min.js`, Mermaid 11, 3.3 MB). The CSP needs no
change: the script is `'self'`, and `style-src` already allows the inline
`<style>` Mermaid writes into each SVG.

## Using it

1. Add `mermaid: true` to the post's front matter. Only pages with the key
   load the 3.3 MB script.
2. Write the diagram as a fenced code block with the `mermaid` language:

   ````markdown
   ```mermaid
   flowchart TD
       A[Incydent wykryty] --> B{Czy dotyczy danych osobowych?}
       B -- Tak --> C[Ocena ryzyka]
       B -- Nie --> D[Procedura KSC]
   ```
   ````

Without `mermaid: true` the block is shown as plain code, with no error and
nothing in the build log.

Node labels are reader-facing Polish text, so the humanizer rules apply to
them (no em/en dashes, a question-shaped decision node ends with `?`). Wrap a
label containing parentheses, quotes or other punctuation in `["..."]`.

## What was tested (2026-12-04)

A draft post with a flowchart, sequence diagram, timeline, pie chart and gantt
chart, built in production mode and served with the CSP header from
`.htaccess`. All five rendered with no console errors and no CSP violations.
Light/dark mode switching re-renders the diagrams (Chirpy's `post.min.js`
listens for the theme change).

## Caveats

- Diagrams are drawn client-side. The HTML (and so search engines, LLM
  crawlers and the RSS feed) gets only the diagram source text. Say in
  the prose what the diagram shows; do not let the diagram carry a claim
  the text does not make.
- A syntax error renders as Mermaid's red error box in the browser, not as a
  build failure. Check every diagram locally (`bash tools/run.sh`) before
  publishing, or paste it into <https://mermaid.live> first.
- Wide diagrams scroll horizontally on mobile; prefer `flowchart TD` (top-down)
  over `LR` for anything with more than four steps.
