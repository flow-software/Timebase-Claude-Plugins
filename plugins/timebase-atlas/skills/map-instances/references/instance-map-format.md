# Instance map definition reference

One entry of the `definitions` array passed to `AddInstanceMapDefinitions`.

## Fields

| Field | Required | Meaning |
|---|---|---|
| `fileName` | yes | The existing `.map.json` file the definition is written into. Per entry, so one call can fill several files |
| `id` | yes | Definition id: the stable key of the definition itself. Unique across every file in the domain |
| `name` | yes | Definition name: metadata about the definition. Instance views do not show it |
| `type` | yes | Full address of the entity type or relationship the instances are based on (`urn:atlas:ontology:{domain-or-library}:{Name}`). Must exist and must not be abstract |
| `instanceId` | yes | Per-instance identity template with `[placeholders]`. Expanded ids must be unique across the domain |
| `label` | no | Per-instance display name template, same placeholder syntax. Without it the display name falls back to the id's local name |
| `description` | no | Description of the definition |
| `map` | no | The columns the placeholders read. Absent only on the root or an explicit one-off |
| `properties` | no | Property strategies, keyed by full property address |
| `source`, `target` | relationship definitions only | Instance id templates naming the two ends. Set both, and only when `type` is a relationship |
| `sourceDomain`, `targetDomain` | no | Relationship definitions only: the other domain that holds that end. One end only. See "An end in another domain" |
| `sourceBranch`, `targetBranch` | no | Only together with that end's domain: the branch of the other domain to pin the end to |
| `sources` | no | Connector rowsets that feed the columns (master data only) |

## Placeholders

- **Square brackets only**: `Tank-[Num]`, `[Site].[Line]`. Never curly braces.
- A placeholder names a `map` column. It may be used in `instanceId`, `label`, a property `value`
  or `bindingPath`, `source` or `target`, a relationship end's domain, and a Reference
  strategy's `instanceUri` and `domain`. It is not filled in inside a Calculated strategy's
  `arguments`.
- A format after a comma pads numbers: `[Num, 00]` turns `1` into `01`.
- Every `[Name]` needs a column and every column must be used by at least one `[Name]` (rule
  `I-A8`; both directions are errors). Fix a violation by using the column or adding the missing
  one, never by deleting the `map` of a series.

## instanceId and label

- `instanceId`: keep a fully qualified, meaningful path (`Plant.Tank-[Num].[Kind]`). Other
  definitions reference it in `source` and `target`, so make it readable.
- `label`: the instance's own leaf name, human-readable, spaces allowed (`"Tank [Num]"`,
  `"[Kind]"`). Do not repeat the ancestor path; the instance tree shows ancestry by nesting.

## Column data

Each `map` entry is `{ "name": "<Column>", "data": "<values>", "wrap": false }`.

| Form | Example | Result |
|---|---|---|
| One value | `1`, `001`, `Packaging` | One row |
| Range | `1-10`, `0001-2000` | One row per number |
| List | `Valve,Pump,Probe` | One row per item |
| Repeats | `100*6,150*4` | 100 six times, then 150 four times |

- The longest column sets the row count. A shorter column repeats its last value;
  `"wrap": true` cycles it instead.
- Rows are linear, not a cross product. Columns are read row by row.
- No spaces before `*`: `Row1*8`, never `Row 1*8`. A space breaks the repeat and the value is
  taken literally.
- A single value must not contain a comma, `*` or `/`, and two numbers joined by a hyphen are a
  range (`10-20` is eleven values).
- Never mix list forms in one column: either every item has `*N` or none does (rule `I-A7`).
- A value identical for every instance goes straight into the property `value`, not a column.

### The same children under every parent

For P parents that each get the same C children, one definition with P x C rows:

- the parent column repeats each parent C times: `1*3,2*3,3*3,4*3`
- the child column lists the names once with `"wrap": true`: `Valve,Pump,Probe`

Rows come out (1,Valve) (1,Pump) (1,Probe) (2,Valve) ... with every pair exactly once. Exactly
one column repeats with `*N`; the other is a plain list that wraps. Never repeat both columns
(the groups misalign, giving duplicate ids and missing pairs), and never leave `wrap` off the
plain list (it would repeat its last value).

A row count does not prove alignment: a scrambled definition has the same count. Write out the
first rows as pairs and check.

## Relationships

A relationship instance is its own definition, never a field on an entity definition.

- `type`: the full address of a concrete relationship (one rooted in containment or in the
  general relationship root).
- `source` and `target`: instance id templates for the two ends, resolved from this definition's
  own `map`. Reuse the entity definitions' exact `instanceId` templates and column data.
- `instanceId`: an id for the edge itself, unique like any other (`contains-Tank-[Num]-[Kind]`).
- Edge properties go in `properties` like any other definition.
- Each row becomes one edge from its source instance to its target instance.

### An end in another domain

A relationship can join an instance of this domain to an instance of **another domain**, for
example a line in a plant domain to its cost center in a finance domain. This needs an Atlas
release with cross-domain relationships: the `AddInstanceMapDefinitions` tool description then
lists `sourceDomain` and `targetDomain`. If it does not, the connected Atlas cannot do this.

- Set `targetDomain` (or `sourceDomain`) to the other domain's name. `target` (or `source`) is
  then an instance id in **that** domain. The name may use a `[placeholder]`.
- **One end only.** Never set `sourceDomain` and `targetDomain` together: the other end always
  stays in this domain.
- **Not on containment.** A relationship rooted in `contains` cannot name a domain (rule
  `I-B24`). An instance is contained by something in its own domain.
- `targetBranch` (or `sourceBranch`) pins that end to a named branch of the other domain. It is
  valid only together with that end's domain. Left out, the end is read from the same branch
  name as this map. Pin only when the user asks for a fixed branch.
- **The far instance is not checked when you save.** A wrong id or domain is accepted and
  compiles. The end becomes a proxy node that leads nowhere. After compiling, query the edge and
  follow it with `FollowProxyNode` to confirm it reaches the instance you meant (see the
  `query-atlas` skill's reference, "Proxy nodes").
- The relationship type is one of this domain's own or imported relationships, as for any
  other relationship definition.
- To remove a domain or branch from an end, name the field in `clear`.

```json
{
  "fileName": "packaging.map.json",
  "id": "line-cost-center",
  "name": "Line to cost center",
  "type": "urn:atlas:ontology:packaging-plant:chargedTo",
  "instanceId": "chargedTo-Line-[Num]",
  "source": "Plant.Line-[Num]",
  "target": "CC-[CostCenter]",
  "targetDomain": "finance",
  "map": [
    { "name": "Num", "data": "1-4" },
    { "name": "CostCenter", "data": "4100,4100,4200,4300" }
  ]
}
```

## Property strategies

`properties` is an object keyed by the **full property address**; each value is a list of
strategy entries.

```json
"properties": {
  "urn:atlas:ontology:packaging-plant:Capacity": [
    { "type": "StaticStrategy", "value": "100" }
  ]
}
```

| `type` | Uses | Meaning |
|---|---|---|
| `StaticStrategy` | `value` | A fixed value. Pass it as a string, numbers included. May use `[Column]` |
| `BoundStrategy` | `bindingPath` | Live from a connector. May use `[Column]`, so one definition binds a whole series |
| `CalculatedStrategy` | `functionUri`, `arguments` | Computed by a function defined in the ontology or a library |
| `CompositeStrategy` | `members` | For a property ranged at a data type: each field sourced by its own strategy. `members` is keyed by the full field property address (see `GetOntologyDataType`) |
| `ReferenceStrategy` | `instanceUri`, `propertyUri`, optional `domain`, `branch` | This property is another instance's property, read live. The ranges must match. See "References" |
| `NullStrategy` | - | Explicitly unset |

An optional `validFrom` (ISO 8601) on an entry makes the strategy apply from that time, so a
property can change source over time.

A property with no strategy in the instance map falls back to the property's class-level default
if the ontology declares one.

### Static values on an enumeration-bound property

If the property is bound to an enumeration type (`GetOntologyProperty` shows an `Enum:` line),
the static `value` must be the member's raw key (`10` or `"10"`), never its label or code name.
Read the roster with `GetOntologyEnumType`.

### Binding paths

- Slash-delimited segments, normally starting with the connector's instance id. Segments may
  contain spaces and dots.
- Not a URI. No `scheme://` prefix.
- Common shapes: `<connector>/<dataset>/<tag>` (Timebase Historian), `<connector>/<browse path>`
  (OPC UA), `<connector>/<element id>` (i3X), `<connector>/<topic>` (SQL). A few connectors
  advertise paths without the instance id prefix; always copy what the connector advertises.
- After placeholders resolve, the concrete path must exactly match a path the connector
  advertises, or one of its templates.
- A `BoundStrategy` path is **not validated when saved**. A wrong one compiles and reads nothing.
- A `sources` binding path **is** validated (rule `I-B10`).
- A property bound to a timestamp-value-quality source must be ranged at `TVQ` (or another data
  type) in the ontology. If it is a scalar, fix the ontology first; do not bind it.

### References

A `ReferenceStrategy` makes this property show another instance's property, read live.

- `instanceUri`: the other instance's id. `propertyUri`: the full address of its property.
- `domain` (optional): the other domain's name when the instance is not in this domain. It may
  use a `[placeholder]`. Left out, the instance is in this domain.
- `branch` (optional, only together with `domain`): pins the read to that branch of the other
  domain. Left out, it reads the same branch name as this map. A pin is kept through a merge.
- A target in another domain is not checked when you save. One that cannot be found is reported
  when the value is read, so read the property after compiling.
- `domain` and `branch` need an Atlas release with cross-domain relationships.

### Calculated arguments

Both `functionUri` and `arguments` are required (rule `I-A6`). A function with no parameters
takes `"arguments": []`. Each entry of `arguments`:

| Field | Meaning |
|---|---|
| `type` | `propertyRef` to read a property, or `literal` for a fixed value |
| `parameter` | Which function parameter this fills: the parameter's address, `urn:atlas:ontology:{domain-or-library}:param/{name}`, or its bare name. This is what joins an argument to a parameter. Position is not used |
| `propertyUri` | For `propertyRef`: the full address of the property to read |
| `value` | For `literal`: the fixed value |
| `instanceUri` | Optional, on a `propertyRef`: read the property from that instance instead of this one. It cannot name another domain |

`[Column]` placeholders are not filled in inside `arguments`: a literal `value` and an
`instanceUri` are taken as written for every instance the definition makes. For a constant that
differs per instance, give the instance a static property and bind it with a `propertyRef`.
For an input from a different other instance per row, give the instance a property sourced by a
`ReferenceStrategy` with a templated `instanceUri`, and bind the argument to that property.

`order` is not needed. A `parameter` that matches none of the function's parameters is not an
error: that input reads as zero or empty (rule `I-B22`, a warning). The `calculate-properties`
skill covers functions and calculated properties end to end.

## Rowset definitions (`sources`)

`sources` is an object of `sourceName -> { bindingPath, transforms? }`. Each source is a rowset
fetched from a connector at compile time; `map[].data` then uses `[sourceName.columnName]`
instead of literal values, and one instance is created per row.

- `transforms`: `columnName -> { regex }`. Named capture groups become new columns; rows that do
  not match are dropped.
- Master data only. See the skill's warning about transactional data.
- New rows in the source appear in Atlas at the next compile, not before.

## Updating

`UpdateInstanceMapDefinitions` entries are addressed by `id`. Omitted fields are unchanged;
`sources`, `map` and `properties` are replaced whole when supplied. To erase a field, name it in
`clear` (any of `sources`, `map`, `properties`, `label`, `source`, `target`, `sourceDomain`,
`sourceBranch`, `targetDomain`, `targetBranch`).
