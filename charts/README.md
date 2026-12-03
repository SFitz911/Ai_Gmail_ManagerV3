# Ai_Gmail_ManagerV3 charts

Versioned Mermaid diagrams (`.mmd`) with rendered dark-theme PNGs for this repo. They render in GitHub, VS Code (Mermaid preview), or any Mermaid-compatible viewer.

Style: the Fitz Labs house style (dark fills, vivid strokes, numbered layer subgraphs, arrows colored by the origin layer, and a legend panel). The full guide lives in [SFitz911/fitz-labs-trading `charts/README.md`](https://github.com/SFitz911/fitz-labs-trading/blob/main/charts/README.md).

## Naming

`{topic}-v{N}.mmd`. Bump `N` when the structure changes and leave older versions in place. Keep the charts current when the system changes (new service, new data source, new step).

## Charts

| Chart | What it shows | PNG |
| --- | --- | --- |
| `system-overview-v1.mmd` | Gmail AI Manager V3: the Tkinter GUI and Flask mobile API share core ML, analytics, BI and automation modules, read Gmail over IMAP, and store data locally in SQLite and files. | `system-overview-v1.png` |

Each chart carries its own legend naming the colors it uses.

## Regenerate PNGs

```bash
npx -y @mermaid-js/mermaid-cli@11 -t dark -b '#111827' -s 2 -w 2400 -i charts/NAME.mmd -o charts/NAME.png
```
