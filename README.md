# Mermaid Flowchart Editor

**[Try it live](https://nsetzer.github.io/mermaid-editor/mermaid.html)**

A visual editor for [Mermaid](https://mermaid.js.org/) flowcharts in a single HTML file. Edit the
Mermaid text on the left and the diagram on the right, and each one updates the other. Node
positions, edge routing and colors are kept in the exported text, so a chart reopens with the
layout you left it in.

It has no dependencies, no build step and no server. Everything runs in the browser.

## Usage

Open `mermaid.html` in a browser, or use the hosted copy on GitHub Pages.

- **Text editor**: write `flowchart TD` / `graph LR` source. The canvas re-renders as you type.
- **Canvas**: drag nodes, drag from a node's grip to another node to create an edge, double-click
  empty space to add a node, double-click a node or edge to edit its label.
- **Selection toolbar**: change node shape, fill and text color, edge line style and arrow heads.
- **Projects**: the tab bar keeps several charts. They are saved in the browser's `localStorage`.
- **Open / Export**: load a `.mmd` file, or export Mermaid text with layout comments. Export PNG
  renders the chart as an image.
- **Canvas toolbar**: fit to view, dark mode, grid, snap to grid, slide frame.

### Layout comments

Exported text stores layout as Mermaid comments, which Mermaid ignores:

```
flowchart TD
    A[Start] --> B{Ok?}
    B -->|yes| C[Done]
    style A fill:#cde,color:#123

%% ---- layout ----
%% @view {"zoom":1,"x":0,"y":0}
%% @node A {"x":100,"y":40}
%% @node B {"x":100,"y":160}
%% @node C {"x":100,"y":280}
%% ---- end layout ----
```

`@node` lines hold node positions. `@edge` lines are written only for edges whose grips or arrow
heads were changed by hand.

Colors use standard Mermaid `style` lines, so they render the same in any Mermaid viewer.

### Keyboard and mouse

| Input                                | Action                                  |
|--------------------------------------|-----------------------------------------|
| Click / Shift+click / drag on empty  | Select / add to selection / marquee     |
| Middle-drag, or Space+drag           | Pan                                     |
| Mouse wheel                          | Zoom                                    |
| Arrow keys (Shift for larger steps)  | Nudge selected nodes                    |
| Delete / Backspace                   | Delete selection                        |
| Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y      | Undo / redo                             |
| Ctrl+C / Ctrl+X / Ctrl+V             | Copy / cut / paste nodes                |
| Ctrl+D                               | Duplicate selection                     |
| Ctrl+A                               | Select all                              |
| Escape                               | Clear selection                         |

On macOS, Cmd works in place of Ctrl.

## Deployment

`.github/workflows/pages.yml` publishes the editor to GitHub Pages on every push to `main` or
`master`, and it can also be run by hand from the Actions tab. The workflow copies `mermaid.html`
to `index.html` and deploys it.

One-time setup: in the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
