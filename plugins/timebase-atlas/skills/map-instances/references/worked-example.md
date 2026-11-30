# Worked example: a site, its tanks, and fittings on every tank

Domain `packaging-plant` has entity types `Site`, `Tank` and `Fitting`, a `contains`
relationship, a static `Capacity` property and a `Level` property ranged at `TVQ` with `Value`
pinned to `xsd:double`. All names are examples: use the domain's own.

Five definitions produce 17 instances (1 site, 4 tanks, 12 fittings) and 16 edges.

```json
[
  {
    "fileName": "plant.map.json",
    "id": "site",
    "name": "Site",
    "type": "urn:atlas:ontology:packaging-plant:Site",
    "instanceId": "Plant",
    "label": "Plant"
  },
  {
    "fileName": "plant.map.json",
    "id": "tanks",
    "name": "Tanks",
    "type": "urn:atlas:ontology:packaging-plant:Tank",
    "instanceId": "Plant.Tank-[Num]",
    "label": "Tank [Num]",
    "map": [ { "name": "Num", "data": "1-4" } ],
    "properties": {
      "urn:atlas:ontology:packaging-plant:Capacity": [
        { "type": "StaticStrategy", "value": "100" }
      ],
      "urn:atlas:ontology:packaging-plant:Level": [
        { "type": "BoundStrategy", "bindingPath": "<connector-instance-id>/<dataset>/TK-[Num, 00]-LT.PV" }
      ]
    }
  },
  {
    "fileName": "plant.map.json",
    "id": "site-contains-tanks",
    "name": "Site contains Tanks",
    "type": "urn:atlas:ontology:packaging-plant:contains",
    "instanceId": "contains-Site-Tank-[Num]",
    "source": "Plant",
    "target": "Plant.Tank-[Num]",
    "map": [ { "name": "Num", "data": "1-4" } ]
  },
  {
    "fileName": "plant.map.json",
    "id": "tank-fittings",
    "name": "Tank fittings",
    "type": "urn:atlas:ontology:packaging-plant:Fitting",
    "instanceId": "Plant.Tank-[Num].[Kind]",
    "label": "[Kind]",
    "map": [
      { "name": "Num", "data": "1*3,2*3,3*3,4*3" },
      { "name": "Kind", "data": "Valve,Pump,Probe", "wrap": true }
    ]
  },
  {
    "fileName": "plant.map.json",
    "id": "tank-contains-fittings",
    "name": "Tank contains Fittings",
    "type": "urn:atlas:ontology:packaging-plant:contains",
    "instanceId": "contains-Tank-[Num]-[Kind]",
    "source": "Plant.Tank-[Num]",
    "target": "Plant.Tank-[Num].[Kind]",
    "map": [
      { "name": "Num", "data": "1*3,2*3,3*3,4*3" },
      { "name": "Kind", "data": "Valve,Pump,Probe", "wrap": true }
    ]
  }
]
```

What to notice:

- `site` is the root: literal id and label, no `map`.
- `tanks` is one definition for four tanks. One tank would be `"data": "1"`; nothing else moves.
- The `Level` binding uses the column, so each tank binds its own tag. The path shown is a
  placeholder shape: the real one comes from the connector, never from a guess.
- `tank-fittings` has 4 x 3 = 12 rows: the parent column repeats, the child column wraps.
  First rows as pairs: (1,Valve) (1,Pump) (1,Probe) (2,Valve). No pair repeats.
- Each relationship definition reuses the entity definitions' templates and column data exactly,
  so every edge finds both ends.
- Entity definitions come before the relationship definitions that name them.
- If `contains` comes from an imported library, its address carries that library's name instead
  of the domain's. Read the address from `ListOntologyRelationships`.

## The call sequence

1. `CreateInstanceMapFiles` with `fileNames: ["plant.map.json"]`.
2. `AddInstanceMapDefinitions` with the array above as `definitions`.
3. `CompileDomain`. Expect 17 instances.
4. Verify:

```cypher
MATCH (s:Site)-[:contains]->(t:Tank) RETURN s.Label AS Site, count(t) AS Tanks
```

```cypher
MATCH (t:Tank)-[:contains]->(f:Fitting) RETURN t.Label AS Tank, count(f) AS Fittings ORDER BY Tank
```

Every tank should report 3 fittings.

## The build report

```markdown
# Instance Build Report: packaging-plant (branch {branch})

## Definitions
| Definition id | Type | Instance id template | Columns (values) | Instances | File |
|---|---|---|---|---|---|
| site | Site | Plant | none | 1 | plant.map.json |
| tanks | Tank | Plant.Tank-[Num] | Num (4) | 4 | plant.map.json |
| tank-fittings | Fitting | Plant.Tank-[Num].[Kind] | Num (12), Kind (3, wrap) | 12 | plant.map.json |

## Relationships
| Definition id | Relationship | Source template | Target template | Edges |
|---|---|---|---|---|
| site-contains-tanks | contains | Plant | Plant.Tank-[Num] | 4 |
| tank-contains-fittings | contains | Plant.Tank-[Num] | Plant.Tank-[Num].[Kind] | 12 |

## No-map definitions
- site: the root

## Left unbound
- None

## Compile
- 17 instances, 16 relationships
```
