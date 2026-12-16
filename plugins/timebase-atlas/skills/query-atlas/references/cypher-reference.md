# Atlas Cypher reference (2.0.x)

Atlas Cypher is a read-only subset. This is the working summary; the product documentation's
openCypher Query Reference is the authority, and behavior differs on builds before 2.0.0 (see
the last section).

## Contents

1. Clauses
2. Patterns
3. Things that parse and return the wrong answer
4. Not supported, and what to write instead
5. Operators and predicates
6. Aggregation
7. Built-in functions
8. Time functions and windows
9. History with UNWIND
10. What a returned node looks like
11. Querying types instead of instances
12. Proxy nodes: relationship ends in another domain
13. Recipes
14. Older builds

## 1. Clauses

| Clause | Supported | Notes |
|---|---|---|
| `MATCH`, `OPTIONAL MATCH` | yes | A `WHERE` binds to the preceding `MATCH`. A `WHERE` after `OPTIONAL MATCH` is folded inside the optional |
| `WHERE` | yes | Only after `MATCH` and `WITH`. Not after `UNWIND` or `RETURN` |
| `RETURN`, `WITH` | yes | `DISTINCT`, `AS`, `*`, aggregation. `WITH ... WHERE` is the only way to filter on an aggregate |
| `ORDER BY`, `SKIP`, `LIMIT` | yes | Attach to a `RETURN` or `WITH` |
| `UNWIND` | yes | Also the entry point for history |
| `UNION`, `UNION ALL` | yes | Both halves return the same number of columns. `ORDER BY`, `SKIP` and `LIMIT` after a `UNION` apply to each branch, not the combined result |
| `CALL { ... }` | yes | Sub-query block form only |
| `CREATE`, `MERGE`, `SET`, `DELETE`, `REMOVE` | no | Atlas Cypher does not write |
| `CALL procedure()` | no | |

## 2. Patterns

- Node: `(n:Type)`. The type is the local name, or the full address in backticks:
  `` (n:`urn:atlas:ontology:packaging-plant:Pump`) ``. A type filters inheritance aware, on any
  node of the pattern.
- Relationship: `-[:feeds]->`, `<-[:contains]-`. A declared inverse name works too
  (`[:containedBy]` walks `contains` backward).
- Edge properties: `MATCH (a)-[r:feeds]->(b) RETURN r.Medium`.
- Inline map: equality per key, `(n:Pump {Label: 'P-001'})`. Compound: `{Speed.Value: 42}`.
- A variable bound earlier and reused in a later pattern is joined, not re-matched:
  `MATCH (s:Store) WHERE s.Label = 'Store 7' WITH s MATCH (t:Technician)-[:basedAt]->(s)`.
- Variable-length: `-[:feeds*]->`, `-[:contains*1..3]->`. The ceiling is 100 hops; a bare `*`
  walks to that ceiling and a larger bound is rejected, not reduced. Write the depth you need.
  A type on the open end filters the final node only.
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
| `labels(n)[0]`, any `x[0]` | The whole list: the subscript is dropped | Read the last segment of the address yourself; `head(x)` for the first element of a list |
| `good / total` on two whole numbers | A truncated integer (`7/2` is `3`), so a ratio reads `0` on every row | Multiply by `100.0` (or `1.0`) before dividing |
| `a / b` when `b` is zero | Null, not an error, and the row then drops out of a numeric filter | Guard with `CASE WHEN b = 0 THEN ... END` |
| `n.Prop IS NOT NULL` to find instances that have data | Not a reliable "has data" test on a bound property | Read `n.Prop.Quality` and `n.Prop.Timestamp` |
| `collect(DISTINCT x)` | The full list, duplicates kept | Deduplicate the list yourself after it returns, or use `count(DISTINCT x)` when only the number matters |
| `... UNION ... ORDER BY x` | Each branch sorted, then stacked | Sort in the consumer |
| `WHERE n.Label =~ 'P-[0-9]+'` | Matches anywhere in the value | Anchor with `^` at the start and a dollar sign at the end |
| `valueAt(n.Temp, <time>)` | The current value | `UNWIND` the property with a window |
| `OPTIONAL MATCH ... WHERE x IS NULL` to find unmatched rows | Not a supported form | Return the `OPTIONAL MATCH` rows and pick the empty ones yourself |
| `WHERE n IS TYPE OR ...` | Always false: `IS TYPE` works only at the top level or under `AND` | See section 11 |
| A comparison with a null on either side (`<`, `>`, `<=`, `>=`, `=`) | False, never null. Only `null = null` is true | Test `IS NULL` explicitly |

## 4. Not supported, and what to write instead

These are refused with a message naming the construct.

| Construct | Instead |
|---|---|
| `coalesce(a, b)` | `CASE WHEN a IS NULL THEN b ELSE a END` |
| `EXISTS { ... }`, or a pattern inside `WHERE` (`WHERE NOT (a)-[:feeds]->()`) | `OPTIONAL MATCH` and inspect the null rows |
| Pattern comprehension `[(a)-[:R]->(b) \| b]` | A `MATCH` plus `collect()` |
| Map literal `{a: 1}` in an expression | Separate RETURN columns |
| `XOR`, `^` (power) | `(a OR b) AND NOT (a AND b)`; multiply |
| `IS TRUE`, `IS FALSE` | `= true`, `= false` |
| `sqrt`, `log`, `exp`, `pow`, trigonometry | Compute in the consumer |
| `reduce`, `extract`, `filter` | A list comprehension, or `UNWIND` plus an aggregate |
| `stDev`, `percentileCont`, `percentileDisc`, median | Compose from `count`, `sum`, `min`, `max`, `avg`, or compute in the consumer |
| Any other function name | `Function '<name>' is not supported`. Section 7 is the whole list |

## 5. Operators and predicates

| Kind | Supported |
|---|---|
| Comparison | `=`, `<>`, `<`, `>`, `<=`, `>=`, `=~` (regular expression, unanchored) |
| Boolean | `AND`, `OR`, `NOT` |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, unary `-` |
| Null | `IS NULL`, `IS NOT NULL` |
| Membership | `x IN [a, b]` |
| Text | `STARTS WITH`, `ENDS WITH`, `CONTAINS` |
| Label | `n:Pump` in a `WHERE`, inheritance aware; `n:A:B` needs every label |
| Kind | `n IS TYPE`, `n IS INSTANCE` (section 11) |
| Conditional | `CASE WHEN ... THEN ... ELSE ... END` and `CASE x WHEN ... THEN ... END`. A missing `ELSE` gives null |

Details that change an answer:

- **Text comparison is exact and case-sensitive.** `STARTS WITH`, `ENDS WITH`, `CONTAINS` and
  `=` on strings compare character by character. For a case-insensitive match, compare
  `toLower(n.Label)` with a lower-case value. A non-string operand makes a text predicate false.
- **Numbers compare across integer and float.** `= 42` matches `42.0`.
- **`+` joins text when either side is a string**: `n.Label + ' (' + n.Speed.Value + ')'`.
- **Whole numbers stay whole.** Integer with integer gives an integer, including division.
  Anything with a float gives a float.
- **Division or modulo by zero gives null.**

List comprehensions and list predicates work on any list (a literal, `nodes(p)`,
`relationships(p)`, a variable-length relationship variable, a `collect()` result):

```cypher
[x IN range(1, 10) WHERE x % 2 = 0 | x * x]
[n IN nodes(p) | n.Label]
all(x IN list WHERE predicate)     -- true for an empty list
any(x IN list WHERE predicate)     -- false for an empty list
none(x IN list WHERE predicate)    -- true for an empty list
single(x IN list WHERE predicate)  -- exactly one
```

The `WHERE` inside a list predicate is required.

## 6. Aggregation

`count(*)`, `count(expr)`, `sum`, `avg`, `min`, `max`, `collect`. These six are the only
aggregates.

- Grouping is implicit: every non-aggregated RETURN or WITH term is a group key.
- `DISTINCT` is honored only inside `count()`.
- `ORDER BY` after an aggregating RETURN sorts by the output alias:
  `RETURN t.Label AS Tank, count(f) AS Fittings ORDER BY Fittings DESC`.
- Filter on an aggregate with `WITH ... WHERE`:

```cypher
MATCH (l:Line)-[:contains]->(m)
WITH l, count(m) AS Machines WHERE Machines > 5
RETURN l.Label AS Line, Machines
```

## 7. Built-in functions

This is the complete list. Names are not case-sensitive. Every function returns null for a null
or unusable argument instead of failing, except `datetime(null)`, which returns year 1.

| Group | Functions | Notes |
|---|---|---|
| Identity | `entityUri(x)`, `id(x)`, `labels(n)`, `type(r)`, `keys(x)`, `properties(x)`, `startNode(r)`, `endNode(r)` | `entityUri` is the durable address of a node or a relationship instance, the same value as `n.entityId`. `id` changes on every compile: never store it. `labels` is always a one-item list holding the full type address. `keys` and `properties` are null for a relationship |
| Conversion | `toString(x)`, `toInteger(x)` / `toInt(x)`, `toFloat(x)`, `toBoolean(x)` / `toBool(x)` | `toInteger` truncates (`'3.7'` gives `3`). `toBoolean` accepts a boolean or the text `true` / `false` only |
| Text | `toUpper`, `toLower`, `trim`, `ltrim`, `rtrim`, `left(s, n)`, `right(s, n)`, `substring(s, start)`, `substring(s, start, len)`, `replace(s, search, repl)`, `split(s, delim)`, `reverse(s)`, `size(s)` | `substring` counts from 0. `replace` replaces every occurrence. `split` keeps empty entries. A non-string first argument is converted to text first |
| Math | `abs`, `ceil` / `ceiling`, `floor`, `round`, `sign`, `rand()` | `abs`, `ceil`, `floor` and `round` return a float. `round(x)` takes no precision argument and rounds halves away from zero: for two decimals write `round(x * 100) / 100.0`. `sign` returns an integer |
| List | `size(x)`, `head(x)`, `last(x)`, `tail(x)`, `range(start, end)`, `range(start, end, step)`, `reverse(list)` | `range` includes both ends. There is no index access |
| Path | `nodes(p)`, `relationships(p)`, `length(p)` | On a named path only (`MATCH p = (a)-[:feeds*]->(b)`). Project a field: `[n IN nodes(p) \| n.Label]`. `length` is the number of edges |
| Time | `datetime()`, `datetime(x)` / `toDateTime(x)`, `relative(offset)`, `relative(anchor, offset)`, `ticks(x)`, `fromTicks(x)`, `unix(x)`, `fromUnix(x)`, `unixms(x)`, `fromUnixms(x)` | Section 8. `unix` is seconds and `unixms` milliseconds since 1970 UTC; `ticks` is 100 nanosecond ticks since year 1 |

`valueAt(entity.property, timestamp)` exists as a special form and returns the current value,
not a past one (section 3).

## 8. Time functions and windows

| Function | Returns |
|---|---|
| `datetime()` | The query's single UTC "now". Every call in one query agrees |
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
| `relative('h-2h')` | The top of this hour, then back two hours |
| `relative(v.Timestamp, 'h')` | That sample's hour bucket |

Prefer `relative()` over typed-in dates for "today", "this week", "last N hours". All times are
UTC; convert when the user means local time and say that you did. A malformed offset gives null,
so a window built on it matches nothing: check the letters before suspecting the data.

## 9. History with UNWIND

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

Records with business fields (an event or maintenance log property, including one fed by a SQL
source) unwind the same way and expose each field:

```cypher
MATCH (r:Mixer) UNWIND r.MaintenanceLog AS e
WITH r, e WHERE e.EventDate >= relative('-90d')
RETURN e.EventType AS Type, count(*) AS N ORDER BY N DESC
```

Rules:

- No `WHERE` directly after `UNWIND`. Stage it through `WITH`.
- **Put the type that declares the property on the node in the `MATCH`**: `(a:Agitator)`, not
  an untyped `(a)` filtered by label, and not a parent type that does not carry the property.
  Without it the `UNWIND` can return only the latest record per instance instead of the series,
  with no error. If a window returns one row per instance, this is the first thing to check.
- `LIMIT` after an `UNWIND` can apply per instance, not to the whole result. To cap a raw pull,
  anchor on one instance.
- The time axis is whichever field the data type declares as its time axis: `Timestamp` for
  `TVQ`, the record's own date field otherwise. A data type with no time axis cannot be windowed
  at the source.
- With no window you get the source's default recent lookback, typically the last hour. That is
  a quick look at the latest trend, never "all history": state the window whenever the period
  matters.
- A sample slightly earlier than the window start can appear, so a value is defined at the start
  of the window. Trim it if an exact boundary matters.
- A window that spans a change of the property's source (a strategy with a `validFrom`) returns
  the segments from each source, with an added sample at the changeover instant.
- A plain reference without `UNWIND` (`a.Vibration.Value`) is the latest value.
- A calculated property unwinds like a bound one. Its values are never stored: they are computed
  from the inputs' history, so the range goes back as far as the inputs do. A calculation with
  two or more anchored inputs can read null on a plain reference; read it over a window.

## 10. What a returned node looks like

`RETURN n` gives a dictionary: `entityId` (the durable instance address), `typeId` (the full type
address), `entityLabel` (the display name), and each property by its local name. A bound property
comes back as one nested value:

```json
"Speed": { "Timestamp": "2026-08-07T19:35:45Z", "Value": 1480.2, "Quality": 192 }
```

Quality follows OPC UA: `192` Good, `64` Uncertain, `0` Bad. Before a first sample arrives a
bound value is null. A null right after a compile is therefore not proof of a wrong binding
path: look again after the source's next update before reporting a fault.

`keys(n)` lists storage keys (`@entity:Label`, `@entity:Uri`, full property addresses). They are
for discovery only: address properties by short name (`.Label`, `.Speed.Value`).

Prefer returning named columns over whole nodes: the result is smaller and readable.

## 11. Querying types instead of instances

A query normally walks instances. `IS TYPE` on a labeled node switches that node to the model's
types, so the query answers "which types can contain which" without any instances existing:

```cypher
MATCH (t:Equipment)-[:contains]->(child)
WHERE t IS TYPE
RETURN t.label AS Type, t.typeId AS Address, child.typeId AS Contains
```

- On a type, the short name is `t.label` (lower case) and the address is `t.typeId`. `t.entityId`
  and `t.Label` belong to instances.
- `IS TYPE` must sit at the top level of the `WHERE` or under `AND`. Behind an `OR` it is always
  false.
- `IS INSTANCE` is the default and changes nothing.

For most questions about the model, the `List*` and `Get*` ontology tools are simpler and also
give descriptions, ranges and pins.

## 12. Proxy nodes: relationship ends in another domain

A relationship instance can have one end in **another domain** (and optionally on a named branch
of it). The compiled model of this domain then holds a **proxy node** standing in for the far
instance. This needs an Atlas release with cross-domain relationships: if `FollowProxyNode` is
not in the tool list, the connected Atlas does not have them.

- A proxy is reached **only through a relationship pattern**. `MATCH (n)` and a type on the node
  never return it, so a type on the far end of a pattern hides the cross-domain edges. Leave the
  far end untyped when they matter.
- Recognize one by its fields: `isProxy` (true), `proxyDomain`, `proxyBranch`, `proxyRef`. Its
  `entityId` is the far instance's address. It carries none of the far instance's properties, so
  `.Label` and every value column are null on it.

```cypher
MATCH (t:Tank)-[r]->(p)
RETURN t.Label AS Tank, type(r) AS Rel, p.Label AS Target,
       p.isProxy AS Elsewhere, p.proxyDomain AS Domain, p.proxyBranch AS Branch,
       p.entityId AS TargetId, p.proxyRef AS Ref
```

- To read the far instance, call the tool `FollowProxyNode` with this `domain` and the row's
  `proxyRef`. It returns the far instance's domain and branch, address, type, label, property
  values and direct relationships, or the reason it cannot be reached (the far domain is not
  compiled on that branch, or the instance does not exist there: the far end is not checked when
  the definition is saved).
- A Cypher query never crosses into the other domain. To go further than the far instance's
  direct relationships, run a new query with `domain` set to `proxyDomain` (and `branch` to
  `proxyBranch` when it is given), anchored on the far instance's label.
- When an impact trace ends on a proxy, say so: the trace continues in the other domain.

## 13. Recipes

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
MATCH (root)-[:contains*1..10]->(x) WHERE root.Label = 'Line 1'
RETURN x.Label AS Item, labels(x) AS Type
```

Where an asset sits (walk containment upward):

```cypher
MATCH (parent)-[:contains*1..10]->(x) WHERE x.Label = 'Capper 2'
RETURN parent.Label AS Ancestor, labels(parent) AS Type
```

Current values with quality, bad first:

```cypher
MATCH (p:Pump)
RETURN p.Label AS Pump, p.Speed.Value AS Speed, p.Speed.Quality AS Quality, p.Speed.Timestamp AS At
ORDER BY Quality
```

A percentage from two counts (multiply first, or the division truncates):

```cypher
MATCH (l:Line)-[:contains]->(m:Machine)
WITH l, count(m) AS Total, sum(CASE WHEN m.Running.Value = true THEN 1 ELSE 0 END) AS Up
RETURN l.Label AS Line, Up, Total, round(Up * 100.0 / Total) AS UpPercent
```

Case-insensitive name search:

```cypher
MATCH (n:Pump) WHERE toLower(n.Label) CONTAINS 'feed' RETURN n.Label AS Pump
```

Instances with no children on a relationship (inspect the rows where `Child` is null):

```cypher
MATCH (n:Tank) OPTIONAL MATCH (n)-[:contains]->(c)
RETURN n.Label AS Tank, c.Label AS Child
```

The route between two assets:

```cypher
MATCH p = shortestPath((a)-[:feeds*]->(b))
WHERE a.Label = 'Tank 1' AND b.Label = 'Filler 3'
RETURN [n IN nodes(p) | n.Label] AS Route, length(p) AS Hops
```

Parameterized lookup, shown with the value written in:

```cypher
MATCH (n:Pump) WHERE n.SerialNumber = 'SN-1234' RETURN n.Label AS Pump
```

To bind it, use a placeholder (a leading dollar sign, then the name) and send `parameters: {"serial": "SN-1234"}`.

## 14. Older builds

On Atlas builds before 2.0.0, inline property maps and a type on any node other than the first
were parsed and then ignored, so those queries returned too many rows without an error. If a
user is on such a build, or a column that should vary is identical on every row, put every
filter in `WHERE` and treat the result with suspicion. This does not apply to 2.0.0 and later.
