<!-- Thompson Axiomata LLC — Brent Alexander Thompson -->
# Building Topology Ontology (BOT): map and starter kit

![Architecture map](ontology-map.svg)

Arrows come from the ontology's own axioms, so the map shows what the files say. Source: BOT, W3C Linked Building Data Community Group. Counts include terms imported from other ontologies.

## Load it

[Oxigraph](https://github.com/oxigraph/oxigraph) is a small, fast graph database. Run these from the repository root.

```bash
pip install pyoxigraph
python axiomata/explore.py bot.ttl
```

`branches.rq` lists the largest class families. `relations.rq` lists the relations used most to connect classes. Edit them or write your own.

Made by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). The ontology belongs to its authors and keeps its own license.
