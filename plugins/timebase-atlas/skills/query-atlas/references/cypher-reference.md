# Atlas Cypher reference (2.0.x)

Atlas Cypher is a read-only subset. This is the working summary; the product documentation's
openCypher Query Reference is the authority, and behaviour differs on builds before 2.0.0 (see
the last section).

## Contents

1. Clauses
2. Patterns
3. Things that parse and return the wrong answer
4. Not supported, and what to write instead
5. Aggregation
6. Time functions and windows
7. History with UNWIND
8. What a returned node looks like
9. Recipes
10. Older builds

## 1. Clauses

| Clause | Supported | Notes |
|---|---|---|
| `MATCH`, `OPTIONAL MATCH` | yes | A `WHERE` binds to the preceding `MATCH`. A `WHERE` after `OPTIONAL MATCH` is folded inside the optional |
| `WHERE` | yes | Only after `MATCH` and `WITH`. Not after `UNWIND` or `RETURN` |
| `RETURN`, `WITH` | yes | `DISTINCT`, `AS`, `*`, aggregation. `WITH ... WHERE` is the only way to filter on an aggregate |
| `ORDER BY`, `SKIP`, `LIMIT` | yes | Attach to a `RETURN` or `WITH` |
| `UNWIND` | yes | Also the entry point for history |
| `UNION`, `UNION ALL` | yes | `ORDER BY` after a `UNION` sorts each branch, not the combined result |
| `CALL { ... }` | yes | Sub-query block form only |
| `CREATE`, `MERGE`, `SET`, `DELETE`, `REMOVE` | no | Atlas Cypher does not write |
| `CALL procedure()` | no | |

## 2. Patterns

- Node: `(n:Type)`. The type is the local name, or the full address in backticks:
  `` (n:`urn:atlas:ontology:packaging-plant:Pump`) ``. A type filters inheritance aware, on any
  node of the pattern.
- Relationship: `-[:feeds]->`, `<-[:contains]-`. A declared inverse name works too
  (`[:containedBy]` walks `contains` backwards).
- Edge properties: `MATCH (a)-[r:feeds]->(b) RETURN r.Medium`.
- Inline map: equality per key, `(n:Pump {Label: 'P-001'})`. Compound: `{Speed.Value: 42}`.
- A variable bound earlier and reused in a later pattern is joined, not re-matched:
  `MATCH (s:Store) WHERE s.Label = 'Store 7' WITH s MATCH (t:Technician)-[:basedAt]->(s)`.
- Variable-length: `-[:feeds*]->`, `-[:contains*1..3]->`. The ceiling is 100 hops; a larger
  bound is rejected. A type on the open end filters the final node only.
- A variable on a variable-length relationship is a **list** of edges. Use list predicates
  (`all`, `any`, `none`, `single`) and comprehensions on it; `r.Prop` directly is refused:

```cypher
MATCH (n)-[r:feeds*]->(x)
WHERE n.Label = 'MCC-1' AND all(e IN r WHERE e.Active.Value = true)
RETURN x.Label AS Affected, size(r) AS Hops
```

- Named paths and `shortestPath` exist. A minimum hop count above 1 in `shortestPath` is
  rejected.

## 3. Things that parse and return the wrong answer

Each of these returns a normal result. Know them before trusting an answer.

| You write | You get | Write instead |
|---|---|---|
| `WHERE n.Speed > 1500` on a bound property | No rows: the whole compound is compared | `n.Speed.Value > 1500` |
| `(n:Pump {Speed: 42})` | No rows, same reason | `{Speed.Value: 42}` |
| `n.name`, `n.label` | Null | `n.Label` |
| `n.speed` when the property is `Speed` | A null column | Exact case |
| `n.instanceId` | Null | `n.entityId` |
| `labels(n)[0]` | The whole list | Read the last segment of the address yourself |
| `collect(DISTINCT x)` | The full list, duplicates kept | Deduplicate the list yourself after it returns, or use `count(DISTINCT x)` when only the number matters |
| `... UNION ... ORDER BY x` | Each branch sorted, then stacked | Sort in the consumer |
| `WHERE n.Label =~ 'P-[0-9]+'` | Matches anywhere in the value | Anchor with `^` and `$` |
| `valueAt(n.Temp, $ts)` | The current value | `UNWIND` the property with a window |
| `OPTIONAL MATCH ... WHERE x IS NULL` to find unmatched rows | Not a supported form | Return the `OPTIONAL MATCH` rows and pick the empty ones yourself |

## 4. Not supported, and what to write instead

These are refused with a message naming the construct.

| Construct | Instead |
|---|---|
| `coalesce(a, b)` | `CASE WHEN a IS NULL THEN b ELSE a END` |
| `EXISTS { ... }`, or a pattern inside `WHERE` (`WHERE NOT (a)-[:feeds]->()`) | `OPTIONAL MATCH` and inspect the null rows |
| Pattern comprehension `[(a)-[:R]->(b) \| b]` | A `MATCH` plus `collect()` |
| Map literal `{a: 1}` in an expression | Separate RETURN columns |
| `XOR`, `^` (power) | `(a OR b) AND NOT (a AND b)`; multiply |
| `stDev`, `percentileCont`, `percentileDisc`, median | Compose from `count`, `sum`, `min`, `max`, `avg`, or compute in the consumer |
| An unknown function name | Check the product reference for the built-in list |

## 5. Aggregation

`count(*)`, `count(expr)`, `sum`, `avg`, `min`, `max`, `collect`. `round()` exists.

- Grouping is implicit: every non-aggregated RETURN or WITH term is a group key.
- `DISTINCT` is honoured only inside `count()`.
- `ORDER BY` after an aggregating RETURN sorts by the output alias:
  `RETURN t.Label AS Tank, count(f) AS Fittings ORDER BY Fittings DESC`.
- Filter on an aggregate with `WITH ... WHERE`:

```cypher
MATCH (l:Line)-[:contains]->(m)
WITH l, count(m) AS Machines WHERE Machines > 5
RETURN l.Label AS Line, Machines
```

## 6. Time functions and windows

| Function | Returns |
|---|---|
| `datetime()` | The query's single UTC "now" |
| `datetime('2026-08-01T00:00:00Z')` | That instant |
| `relative('<offset>')` | An offset from now |
| `relative(<timestamp>, '<offset>')` | An offset or truncation of that timestamp |

The offset string is an optional clamp, then an optional signed count and unit.

| Part | Values |
|---|---|
| Clamp (truncate to the start of) | `y` year, `M` month, `w` week (Sunday), `d` day, `h` hour, `m` minute |
| Offset unit | `y`, `M`, `d`, `h`, `m`, `s`. There is no week offset |

`M` is months and `m` is minutes: the letters are case-sensitive.

| Example | Meaning |
|---|---|
| `relative('-24h')` | 24 hours ago |
| `relative('-7d')` | 7 days ago |
| `relative('d')` | Midnight today, UTC |
| `relative('M')` | Start of this month |
| `relative('d+6h')` | 06:00 today |
| `relative(v.Timestamp, 'h')` | That sample's hour bucket |

Prefer `relative()` over typed-in dates for "today", "this week", "last N hours". All times are
UTC; convert when the user means local time and say that you did.

## 7. History with UNWIND

`UNWIND` over a bound or calculated data type property fetches its records from the source at
query time and emits one row per record. The window bound on the time axis is pushed down to the
source.

Whole-window statistics, one row per asset:

```cypher
MATCH (a:Agitator) UNWIND a.Vibration AS v
WITH a, v WHERE v.Timestamp >= relative('-24h')
RETURN a.Label AS Asset, min(v.Value) AS Min, max(v.Value) AS Max,
       avg(v.Value) AS Avg, count(v) AS N
```

A trend, one row per hour:

```cypher
MATCH (a:Agitator) UNWIND a.Vibration AS v
WITH a, v WHERE v.Timestamp >= relative('-7d')
RETURN relative(v.Timestamp, 'h') AS Hour, avg(v.Value) AS Avg,
       min(v.Value) AS Min, max(v.Value) AS Max
ORDER BY Hour
```

A bounded window between two instants:

```cypher
MATCH (a:Agitator) UNWIND a.Vibration AS v
WITH a, v
WHERE v.Timestamp >= datetime('2026-08-01T00:00:00Z') AND v.Timestamp < relative('d')
RETURN a.Label AS Asset, v.Timestamp AS Time, v.Value AS Vibration
ORDER BY Time LIMIT 1000
```

Records with business fields (an event or maintenance log property) unwind the same way and
expose each field:

```cypher
MATCH (r:Mixer) UNWIND r.MaintenanceLog AS e
WITH r, e WHERE e.EventDate >= relative('-90d')
RETURN e.EventType AS Type, count(*) AS N ORDER BY N DESC
```

Rules:

- No `WHERE` directly after `UNWIND`. Stage it through `WITH`.
- The time axis is whichever field the data type declares as its time axis: `Timestamp` for
  `TVQ`, the record's own date field otherwise. A data type with no time axis cannot be windowed
  at the source.
- With no window you get the source's default recent lookback.
- A sample slightly earlier than the window start can appear, so a value is defined at the start
  of the window. Trim it if an exact boundary matters.
- A plain reference without `UNWIND` (`a.Vibration.Value`) is the latest value.

## 8. What a returned node looks like

`RETURN n` gives a dictionary: `entityId` (the durable instance address), `typeId` (the full type
address), `entityLabel` (the display name), and each property by its local name. A bound property
comes back as one nested value:

```json
"Speed": { "Timestamp": "2026-08-07T19:35:45Z", "Value": 1480.2, "Quality": 192 }
```

Quality follows OPC UA: `192` Good, `64` Uncertain, `0` Bad. Before a first sample arrives, a
compound property is null as a whole.

`keys(n)` lists storage keys (`@entity:Label`, `@entity:Uri`, full property addresses). They are
for discovery only: address properties by short name (`.Label`, `.Speed.Value`).

Prefer returning named columns over whole nodes: the result is smaller and readable.

## 9. Recipes

Count instances by type:

```cypher
MATCH (n) RETURN DISTINCT labels(n) AS Type, count(n) AS N ORDER BY N DESC
```

Which type pairs each relationship joins:

```cypher
MATCH (a)-[r]->(b)
RETURN DISTINCT labels(a) AS Source, type(r) AS Rel, labels(b) AS Target, count(*) AS N
```

Everything under one asset, to any depth:

```cypher
MATCH (root)-[:contains*]->(x) WHERE root.Label = 'Line 1'
RETURN x.Label AS Item, labels(x) AS Type
```

Where an asset sits (walk containment upwards):

```cypher
MATCH (parent)-[:contains*]->(x) WHERE x.Label = 'Capper 2'
RETURN parent.Label AS Ancestor, labels(parent) AS Type
```

Current values with quality, bad first:

```cypher
MATCH (p:Pump)
RETURN p.Label AS Pump, p.Speed.Value AS Speed, p.Speed.Quality AS Quality, p.Speed.Timestamp AS At
ORDER BY Quality
```

Instances with no children on a relationship (inspect the rows where `Child` is null):

```cypher
MATCH (n:Tank) OPTIONAL MATCH (n)-[:contains]->(c)
RETURN n.Label AS Tank, c.Label AS Child
```

Parameterised lookup:

```cypher
MATCH (n:Pump) WHERE n.SerialNumber = $serial RETURN n.Label AS Pump
```

with `parameters: {"serial": "SN-1234"}`.

## 10. Older builds

On Atlas builds before 2.0.0, inline property maps and a type on any node other than the first
were parsed and then ignored, so those queries returned too many rows without an error. If a
user is on such a build, or a column that should vary is identical on every row, put every
filter in `WHERE` and treat the result with suspicion. This does not apply to 2.0.0 and later.
