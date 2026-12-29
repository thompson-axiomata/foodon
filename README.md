## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> FoodOn · Independent study guide

[Explore FoodOn in WebVOWL](https://webvowl.thompsonaxiomata.com/#foodon-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/foodon/) · [Publisher resource](https://obofoundry.org/ontology/foodon.html)

2026-09-20 · FoodOn developers. Release OWL, including its merged imports. [Publisher download](https://raw.githubusercontent.com/FoodOntology/foodon/81363ed8de075aa125931fb05b0f8f999704bb37/foodon.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="FoodOn architecture: top level, reused ontologies, domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/foodon/"><img src="https://raw.githubusercontent.com/thompson-axiomata/foodon/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of FoodOn, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/foodon/) · 28,684 classes, 3 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/foodon.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/foodon> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/foodon/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/foodon.html) |

Follow a food from its source organism through processing to the product on a shelf.

```mermaid
flowchart LR
    A["Apple"] -->|"processed by"| B["Pressing"]
    B -->|"produces"| C["Apple juice"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [FoodOntology/foodon](https://github.com/FoodOntology/foodon) at [`81363ed8de`](https://github.com/FoodOntology/foodon/commit/81363ed8de075aa125931fb05b0f8f999704bb37). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/foodon/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=foodon">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=foodon">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=foodon">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=foodon">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=foodon">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=foodon">Book a call</a></p>
