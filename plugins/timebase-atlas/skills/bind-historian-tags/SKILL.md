---
name: bind-historian-tags
description: Bind Timebase Atlas properties to Timebase Historian tags - find the tags, match them to instances and properties, work out the binding paths for a whole series, check the property ranges and pins, write the Bound strategies and verify that values arrive. Use when the user wants live or historical Historian data on Atlas instances, has a tag list or a dataset to connect to a model, asks which tags belong to which equipment, or has Atlas properties bound to the Historian that read null, the wrong value, a date or a huge number.
---

# Bind Atlas properties to Historian tags

An Atlas property becomes live by a `BoundStrategy` in an instance map definition whose
`bindingPath` names the tag. For a Timebase Historian source the path is:

```
<connector-instance-id>/<dataset>/<tag>
```

All three segments are matched **exactly and case-sensitively**, and a wrong path is not an
error anywhere: it saves, compiles and reads nothing. So this skill is mostly about not
guessing.

It uses two sets of MCP tools, each under whatever server prefix this session shows:

- **Atlas** tools (`GetOntologyNode`, `GetInstanceMapDefinition`, `UpdateInstanceMapDefinitions`,
  `CompileDomain`, `ExecuteCypherQuery`). Writing needs the Pulse Administrator role.
- **Historian** tools (`GetAllDatasets`, `GetTags`), from the `timebase-historian` plugin or a
  Historian connection the user added. Any signed-in user can read.

If the Historian tools are not available you can still bind, but only from a tag list the user
gives you. Say that you could not check the names against the Historian.

Instance maps themselves are the `map-instances` skill's subject; read it for anything about
definitions, columns and placeholders. This skill adds the Historian side.

## Step 1: the three segments

### The connector instance id

This is the id of the connector that links Atlas to that Historian, as configured in Timebase
Connect. It is a generated id, not the Historian's name or address, and **no MCP tool lists
it**. Get it from one of:

1. **A working definition in the domain.** `ListInstanceMapDefinitions`, then
   `GetInstanceMapDefinition` on one that has live values: it shows each bound property as
   `bound path=...`. The first segment is the id. Confirm that property really reads a value
   (step 5's query) before trusting it.
2. **The user**, who can copy a full path from the Binding path picker in the Atlas interface,
   or read the connector's id in Connect.

Never make one up, never reuse an id from another site or another domain's examples, and do
not assume one connector: a site can have several Historian connectors, one per Historian.

### The dataset

`GetAllDatasets`. Use the exact name, with its capitals. If the same tag name exists in several
datasets, ask which dataset the model should read.

### The tags

`GetTags` with the dataset and a `contains` fragment (plain text, not a pattern). Collect the
exact names, each tag's data type, description and units, and its `last` value. Ignore the
System group. For names that are instrument codes or equipment paths, the Historian plugin's
`tag-naming` skill decodes them.

## Step 2: match tags to instances and properties

Build a table before writing anything, and show it to the user:

| Instance | Property | Tag | Tag type | Unit | Last value |
|---|---|---|---|---|---|

- Match on what the tag **is** (its description, its decoded name, its unit), not only on a name
  that looks similar. Where the match rests on the name alone, say so.
- **List what did not match**, in both directions: tags with no property, and properties with no
  tag. Do not fill a gap with the nearest name. A property with no tag stays unbound.
- A tag whose `last` is old or null still binds, but tell the user: the property will read that.

## Step 3: check the properties can take the data

For each property, `GetOntologyProperty` (and `GetOntologyNode` for pins on the type).

| The Historian tag is | The Atlas property must be | With `Value` pinned to |
|---|---|---|
| A number (`System.Double`, `System.Single`, any integer type) | Ranged at `TVQ` | `xsd:double` |
| A boolean | Ranged at `TVQ` | `xsd:boolean` |
| Text | Ranged at `TVQ` | `xsd:string` |

- **A scalar property cannot be bound to the Historian.** A tag is a timestamp, a value and a
  quality. A property ranged at `xsd:double` bound to one reads the timestamp, which shows as a
  date or a huge number. Fix the range in the ontology first (`build-domain`); do not bind it.
- **Every `TVQ` leaf needs a pin**, on the property or on the type, or the domain does not
  compile (rule `O-B23`).
- A state tag that arrives as a number with meanings (0 Stopped, 1 Running) is still a `TVQ`
  pinned to `xsd:double`. Do not put an enumeration on a `TVQ`-ranged property.
- `TVQ` comes from the `atlas-common` library. If the domain does not import it, stop and tell
  the user; it is imported in the Atlas interface.

Report every property that fails this check and bind the rest only with the user's agreement.

## Step 4: turn the tag names into one path per series

One definition makes a series of instances, so its binding path is a **template** over the
definition's columns. Read the definition (`GetInstanceMapDefinition`) and compare its columns
with how the tag names vary.

| Tags | Definition columns | `bindingPath` |
|---|---|---|
| `Filler1.Speed` ... `Filler6.Speed` | `Num`: `1-6` | `con_xxxx/Packaging/Filler[Num].Speed` |
| `L1.FIL-101.SPD`, `L1.FIL-102.SPD`, `L2.FIL-201.SPD` | `Line`: `1*2,2`; `Tag`: `101,102,201` | `con_xxxx/Packaging/L[Line].FIL-[Tag].SPD` |
| `TK01_LVL` ... `TK12_LVL` | `Num`: `1-12` | `con_xxxx/Tanks/TK[Num, 00]_LVL` |
| Names with no pattern | Add a column that holds the tag name per row | `con_xxxx/Utilities/[LevelTag]` |

(`con_xxxx` stands for the real connector instance id.)

- `[Num, 00]` pads a number: `1` becomes `01`. Match the tag's padding exactly.
- When the tag names follow no pattern, **add a column** with one tag name per instance, in the
  same row order as the other columns. That keeps one definition. Do not split a series into
  single definitions to bind it.
- A column value must not contain a comma, `*` or `/`, and two numbers joined by a hyphen are
  read as a range. A tag name with one of those cannot go in a column: tell the user, and bind
  those instances in a definition of their own.
- **Expand the template yourself for every row and compare each result with the tag list.**
  Every expanded path must be a tag that exists. One that is not is a property that will read
  nothing: fix the template or the column before writing.

## Step 5: write, compile, verify

Show the user the final table (definition, property, path template, expanded count, anything
left unbound) and wait for approval. Then:

1. `UpdateInstanceMapDefinitions`, one call for all definitions. `properties` and `map` are
   **replaced whole** when supplied: send every property strategy and every column the
   definition already has, plus the new ones. Properties are keyed by full address.

```json
{
  "id": "fillers",
  "properties": {
    "urn:atlas:ontology:packaging-plant:Speed": [
      { "type": "BoundStrategy", "bindingPath": "con_xxxx/Packaging/Filler[Num].Speed" }
    ]
  }
}
```

2. `CompileDomain`. The compile does not check Bound paths.
3. Read every bound property on every instance of the series:

```cypher
MATCH (f:Filler)
RETURN f.Label AS Filler, f.Speed.Value AS Value, f.Speed.Quality AS Quality, f.Speed.Timestamp AS At
ORDER BY Filler
```

4. **Compare with the Historian.** For a sample of instances, the value and timestamp should
   agree with that tag's `last` from `GetTags`. Agreement on one instance of a series is not
   proof for the others: check the first, the last and one where the name pattern changes.
5. Read a short window too, to prove history comes through:

```cypher
MATCH (f:Filler) UNWIND f.Speed AS v
WITH f, v WHERE v.Timestamp >= relative('-1h')
RETURN f.Label AS Filler, count(v) AS Points, min(v.Value) AS Min, max(v.Value) AS Max
```

6. Report: properties bound, instances reading a value, instances reading nothing and why,
   properties left unbound, and tags left unused.

## When a bound property is wrong

| Symptom | Likely cause | Check |
|---|---|---|
| Null on every instance of the series | Wrong connector instance id or dataset, or the connector is not running | Compare the first two segments with a working definition; ask the user whether the connector is running in Connect |
| Null on some instances | The template expands to a name that is not a tag: padding, case, a separator, a gap in the numbering | Expand that row by hand and search the Historian for it |
| Null right after a compile, a value later | No sample has arrived yet | Read again after the tag's next update |
| A date or a huge number | The property is a scalar, not a `TVQ` | Step 3; fix the ontology |
| The value of a different tag | Column rows are misaligned: the tag column is in a different order than the id column | Write the rows out as pairs |
| A value, but quality 0 or 64 | The Historian stored it with that quality | Report it; it is the data, not the binding |
| The latest value is right but a window returns nothing | The window is outside the tag's history, or the dataset's retention has purged it | `GetDatasetByName` shows the retention |
| One point per instance over a window that should hold many | The node has no type in the pattern, or a parent type that does not declare the property | Put the type that declares the property on the node: `MATCH (f:Filler) UNWIND f.Speed AS v` |

## Rules

- Never guess a connector instance id, a dataset or a tag name. Exact, or unbound.
- Never bind a scalar property to a tag.
- Never change the Historian from this skill. Creating tags is the Historian plugin's
  `manage-tags` skill, and only when the user asks.
- Keep series as series. Binding is not a reason to split a definition.
- Say plainly which bindings you verified against a live value and which you did not.
