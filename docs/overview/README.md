# Building Topology Ontology (BOT) at a glance

![Building Topology Ontology (BOT) overview: Zones; Elements](overview.svg)

Drawn from BOT, W3C Linked Building Data Community Group. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Zones | Zone (1), Site (1), Building (1), Storey (1), Space (1) |
| Elements | Element (1), Interface (1) |

## Relationships on the map

- Site → `has building` → Building
- Building → `has storey` → Storey
- Storey → `has space` → Space
- Site → `adjacent zone` → Storey
- Site → `adjacent zone` → Space
- Building → `adjacent zone` → Space
- Zone → `has element` → Element

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
