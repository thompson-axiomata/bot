## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Building Topology Ontology (BOT) · Independent study guide

[Explore Building Topology Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#bot-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#bot-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/bot/) · [Publisher resource](https://w3c-lbd-cg.github.io/bot/)

0.3.2 · 2020-09-18 · W3C Linked Building Data Community Group. BOT vocabulary from the community group. [Publisher source](https://w3c-lbd-cg.github.io/bot/bot.ttl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Building Topology Ontology (BOT) architecture: zones, elements"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/bot/"><img src="https://raw.githubusercontent.com/thompson-axiomata/bot/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Building Topology Ontology (BOT), vocabulary"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/bot/) · 7 classes, 15 properties |
| **Persistent IRI** | <https://w3id.org/bot#> ([W3ID](https://w3id.org/)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/bot> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/bot/> |
| **License** | [CC BY 1.0](https://raw.githubusercontent.com/w3c-lbd-cg/bot/master/bot.ttl) |

Locate a space on a storey and compare spatial containment with equipment connectivity.

```mermaid
flowchart LR
    A["Building"] -->|"contains"| B["Storey"]
    B -->|"contains"| C["Space"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [w3c-lbd-cg/bot](https://github.com/w3c-lbd-cg/bot) at [`43e6432dc4`](https://github.com/w3c-lbd-cg/bot/commit/43e6432dc4320274e2022b7d94d1cc7ecce8009f). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/bot/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=bot">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=bot">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=bot">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=bot">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=bot">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=bot">Book a call</a></p>

---

# BOT: Building Topology Ontology 
![](https://github.com/w3c-lbd-cg/bot/workflows/CI/badge.svg)

## BOT in the literature

### Reference publication

*Mads Holten Rasmussen, Maxime Lefrançois, Georg Ferdinand Schneider, Pieter Pauwels (2020). [BOT: the Building Topology Ontology of the W3C Linked Building Data Group](http://www.semantic-web-journal.net/content/bot-building-topology-ontology-w3c-linked-building-data-group-0), Semantic Web Journal, IOS Press*

### Previous publications

*Mads Holten Rasmussen, Pieter Pauwels, Christian Anker Hviid and Jan Karlshøj (2017) Proposing a Central AEC Ontology That Allows for Domain Specific Extensions, Lean and Computing in Construction Congress (LC3): Volume I – Proceedings of the Joint Conference on Computing in Construction (JC3), July 4-7, 2017, Heraklion, Greece, pp. 237-244 [http://itc.scix.net/cgi-bin/works/Show?lc3-2017-153](http://itc.scix.net/cgi-bin/works/Show?lc3-2017-153)*

*Mads Holten Rasmussen, Pieter Pauwels, Maxime Lefrançois, Georg Ferdinand Schneider, Christian Anker Hviid and Jan Karlshøj (2017) Recent changes in the Building Topology Ontology, 5th Linked Data in Architecture and Construction Workshop (LDAC2017), November 13-15, 2017, Dijon, France, [https://www.researchgate.net/publication/320631574_Recent_changes_in_the_Building_Topology_Ontology](https://www.researchgate.net/publication/320631574_Recent_changes_in_the_Building_Topology_Ontology)*

*Mads Holten Rasmussen, Christian Anker Hviid and Jan Karlshøj (2017) Web-based topology queries on a BIM model, 5th Linked Data in Architecture and Construction Workshop (LDAC2017), November 13-15, 2017, Dijon, France, [https://www.researchgate.net/publication/320757039_Web-based_topology_queries_on_a_BIM_model](https://www.researchgate.net/publication/320757039_Web-based_topology_queries_on_a_BIM_model)*

*Georg Ferdinand Schneider (2017) Towards Aligning Domain Ontologies with the Building Topology Ontology, 5th Linked Data in Architecture and Construction Workshop (LDAC2017), November 13-15, 2017, Dijon, France, [https://www.researchgate.net/publication/320878270_Towards_Aligning_Domain_Ontologies_with_the_Building_Topology_Ontology](https://www.researchgate.net/publication/320878270_Towards_Aligning_Domain_Ontologies_with_the_Building_Topology_Ontology)*

## HTML Documentation

Latest versions of BOT: 

- URI: [https://w3id.org/bot#](https://w3id.org/bot#).
- Canonical URI for the HTML Representation [https://w3id.org/bot](https://w3id.org/bot).
- Canonical URI for the Turtle Representation [https://w3id.org/bot/bot.ttl](https://w3id.org/bot/bot.ttl).


## Adding content to BOT

1. Fork this repository. 
2. Add contribution to bot or separate alignment file.
3. Validate that the turtle file is still valid using for example Protegé or http://ttl.summerofcode.be/
4. Commit your changes and submit a [pull request](https://github.com/w3c-lbd-cg/bot/pulls).
5. w3c-lbd administrators will review your pull request and merge it if everything looks correct. Once the pull request is merged, the changes go live immediately.


## Live demos using BOT

[Step by step introduction with visualizations](https://w3c-lbd-cg.github.io/bot/tutorial/)

[Queries on a 3D-model](https://forge-sparql.herokuapp.com/)


## BOT and reasoning
[Hylar](https://www.npmjs.com/package/hylar) is a simple js library for doing reasoning on a set of triples. To get it up and running, do the following:

1) Initialize a new project with ```npm init```
2) Add Hylar as dependency ```npm install --save hylar``` (first you need node and node-gyp: [https://github.com/nodejs/node-gyp](https://github.com/nodejs/node-gyp))
3) Adjust the following code sample to your needs and try it out
```javascript
var Hylar = require('hylar');
var fs = require('fs');
h = new Hylar();

//Files and settings
var mimeType = 'text/turtle';
var files = [];
files.push('triples.ttl');
files.push('bot.ttl');

var query = "PREFIX bot: <https://w3id.org/bot#>\
SELECT * WHERE {?subject a bot:Zone}";

//Get file content
triples = '';
for(var i in files){
    var string = fs.readFileSync(files[i], "utf8").toString();
    if(i == 0){
        triples = string;
    }else{
        triples+='\n'+string;
    }
}

//Do reasoning and run query
h.load(triples, mimeType)
    .then(response => {
        return h.query(query);
    })
    .then(results => {
        console.log(results) // log results to console
    });
```
