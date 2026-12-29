# FoodOn at a glance

![FoodOn overview: Top level; Reused ontologies; Domain](overview.svg)

Drawn from FoodOn in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (6) |
| Reused ontologies | NCBI Taxonomy (5,284), ChEBI chemicals (1,734), Nutrition (CDNO) (1,139), Gazetteer (341), PATO qualities (235), Plant Ontology (215) |
| Domain | Food material (9,961), Organism material (15,572), Vegetable-producing plant (339), Fruit-producing plant (423), Food contact material (379), Plant by taxonomy (246), Food datum (280), Spice or flavor-producing plant (279) |

## Relationships on the map

- Organism material → `derives from` → NCBI Taxonomy
- Organism material → `has quality` → PATO qualities
- Organism material → `derives from` → Vegetable-producing plant
- Food material → `has part` → ChEBI chemicals
- Food material → `derives from` → NCBI Taxonomy
- Food material → `derives from` → Vegetable-producing plant
- Food contact material → `derives from` → ChEBI chemicals
- Food datum → `is about` → Food material
- Vegetable-producing plant → `derives from` → NCBI Taxonomy

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
