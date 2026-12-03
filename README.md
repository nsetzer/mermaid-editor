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
- **Subgraphs**: `subgraph … end` blocks are drawn as boxes that fit their members. Drag a box to
  move it with everything inside, drag its handles to make it larger, double-click its title to
  rename it, or double-click inside it to add a node there. Delete removes the box but keeps the
  nodes. Fill and text colors work like they do for nodes (`style <id> fill:…`).
- **Selection toolbar**: change node shape, fill and text color, edge line style and arrow heads,
  and a subgraph's title alignment (left, center, right; top, middle, bottom) and bold.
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

`@node` lines hold node positions. `@edge from to {…}` lines are written only for edges whose grips
or arrow heads were changed by hand, with just the changed fields: `"g":[fromGrip,toGrip]` (`null`
for an automatic end), `"a":[startMarker,endMarker]` (0 none, 1 arrow, 2 dot, 3 cross) and `"s":1`
for a smooth curve. The k-th `@edge` line for a pair belongs to the k-th edge of that pair. `@subgraph id {"x":…,"y":…,"w":…,"h":…}` lines hold subgraph boxes that
were resized by hand; a box is never drawn smaller than what it needs to fit its members. The same
line holds a subgraph's title placement when it is not the default (centered, top, regular), since
Mermaid has no syntax for it: `"ha":"left"|"right"`, `"va":"middle"|"bottom"`, `"b":1` for bold.
Mermaid itself always draws the title centered at the top.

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
to `index.html` and deploys it along with `favicon.png` and `icon.png`.

One-time setup: in the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
