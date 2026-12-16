---
name: query-atlas
description: Answer questions about a compiled Timebase Atlas domain by writing and running Cypher with ExecuteCypherQuery - what exists, what is connected to what, upstream and downstream impact traces, current live values, historical trends and aggregates. Use when the user asks a question about their plant, assets, instances or values in Atlas, hands over a Cypher query to run, or reports an Atlas query that errors, returns nothing, or returns unexpected rows.
---

# Query Atlas with Cypher

Translate the user's question into Cypher against the compiled domain, run it with
`ExecuteCypherQuery`, and explain the result in their terms. Atlas Cypher is a read-only subset
of the language with conventions of its own. Follow them: several mistakes return a clean result
with the wrong rows, or none, instead of an error.

`ExecuteCypherQuery` takes `domain`, `cypher`, an optional `parameters` map for named
placeholders, and the optional `branch`. It is an MCP tool: use it under whatever server prefix
this session shows. Any signed-in user can query; if the tool is missing, use the `connect`
skill.

The full support matrix, the functions and the history patterns are in
[references/cypher-reference.md](references/cypher-reference.md). Read it before writing anything
beyond a simple MATCH.

## Atlas's own query guidance

Atlas ships an agent named `investigator` whose instructions hold the Cypher conventions for
the release you are connected to. If a query behaves differently from what this skill says,
call `GetAgent` with the name `investigator` and follow it over the bundled reference.

## Before the first query

1. **Domain.** `ListDomains` if the user did not name one.
2. **Branch.** A call without `branch` reads the repository's checked-out branch. If the user is
   working on another branch, include it on every call. Each branch has its own compiled model.
   `GetWorldStatus` returns the name of the branch it read in its `branch` field.
3. **Compiled?** A query against an uncompiled domain reports that it has not been compiled.
   Check with `GetWorldStatus` (any signed-in user from Atlas 2.0.2; administrators only before
   that). Only an administrator session can run `CompileDomain`: in a read-only session, tell
   the user to compile in the Atlas interface or ask an administrator. Do not recompile a domain
   just to learn its state, and remember that edits made after the last compile are not in the
   answers.
4. **Discover the vocabulary.** Every name in this skill is an example. Unless you already know
   this domain's names, run:

```cypher
MATCH (n) RETURN DISTINCT labels(n) AS Type, count(n) AS N ORDER BY N DESC
```

```cypher
MATCH ()-[r]->() RETURN DISTINCT type(r) AS Rel, count(r) AS N ORDER BY N DESC
```

```cypher
MATCH (n:Pump) RETURN keys(n) LIMIT 1
```

These return full addresses such as `urn:atlas:ontology:packaging-plant:Pump`. The **local name**
after the final colon is what goes in a pattern (`:Pump`, `[:feeds]`) or after a dot
(`.Speed`). Ignore `urn:atlas:vocab:*` entries; they are internal. The `List*` and `Get*`
ontology tools give the same vocabulary with descriptions and ranges.

## The conventions that decide which rows come back

1. **The display name is `.Label`, capital L.** Put it first in every RETURN. `.name` and
   `.label` are null. When the user names an asset, anchor on `WHERE n.Label = '...'`.
2. **Names are case-sensitive** and come from the model. `n.speed` is a null column when the
   property is `Speed`. Function names are not case-sensitive.
3. **A live value is a compound: read `.Value`.** A property fed by a connector holds
   `Timestamp`, `Value` and `Quality`. `n.Speed.Value` is the reading. `WHERE n.Speed > 1500`
   compares the whole compound and matches nothing; write `n.Speed.Value > 1500`. A plain
   property (a serial number, a nameplate figure) is a scalar: read it as `n.RatedSpeed`.
   `.Value` on a scalar is an error, `Cannot access field 'Value' on scalar-typed expression`.
   The property's range tells you which it is (`GetOntologyProperty`).
4. **A type on any node of a pattern filters that node**, inheritance aware:
   `MATCH (l:Line)-[:contains]->(c:Capper)` returns only cappers. An unknown type or relationship
   name is an error (`Unknown label`, `Unknown relationship type`), never an empty result: run
   the discovery queries and correct the name. A model often has one containment relationship
   per level, not a single `contains`: walk them together with `-[:siteContains|lineContains*]->`
   or an untyped `-[r*]->`. An untyped `MATCH (n)` also returns relationship instances and
   `...StrategyNode` nodes, with a null `.Label`; they are not entity types.
5. **An inline map is an equality per key**: `(n:Pump {Label: 'P-001'})`. For a compound name the
   part: `{Speed.Value: 42}`. Anything other than equality goes in `WHERE`.
6. **Fan out by type, not by id prefix.** `MATCH (n:Pump)`, never
   `WHERE n.Uri STARTS WITH 'Pump-'`.
7. **The durable id is `n.entityId`.** `n.instanceId` is null.
8. **No list subscript.** `labels(n)[0]` returns the whole list.
9. **History comes from `UNWIND`**, with the time window in a `WITH ... WHERE` after it:

```cypher
MATCH (a:Agitator) UNWIND a.Vibration AS v
WITH a, v WHERE v.Timestamp >= relative('-24h')
RETURN a.Label AS Asset, min(v.Value) AS Min, max(v.Value) AS Max, avg(v.Value) AS Avg, count(v) AS N
```

   A `WHERE` directly after `UNWIND` is a syntax error. With no window you get the source's
   default recent lookback (typically the last hour), never all history. Put the type that
   declares the property on the node (`(a:Agitator)`), or the result can be one record per
   instance. `valueAt()` returns the current value, not a past one.
10. **Whole numbers divide to whole numbers.** `count(a) / count(b)` truncates, so a ratio reads
    `0`. Multiply by `100.0` first. Division by zero gives null, not an error.
11. **Text matching is case-sensitive.** `CONTAINS 'pump'` does not match `Pump`. Compare
    `toLower(n.Label)` when the user's spelling may differ.
12. **Only the listed functions exist.** There is no `coalesce`, `sqrt`, `pow`, `reduce` or
    `stDev`, and `round()` takes no precision. The reference has the complete list.
13. **A relationship can end in another domain.** That end is a proxy node: its `.Label` and
    values are null and `isProxy` is true. It is reached only through a relationship pattern
    with the far end untyped. Read the far instance with the `FollowProxyNode` tool; a query
    never crosses domains. See "Proxy nodes" in the reference.

## Question to query

| The user asks | Shape |
|---|---|
| What is there / how many | `MATCH (n:Type) RETURN n.Label` or `count(n)` |
| What is in X / where is X | One hop on the containment relationship, anchored on `.Label` |
| What does X feed / what is downstream / if X fails what is affected | Variable-length path forward: `MATCH (n)-[:feeds*]->(x) WHERE n.Label = 'X' RETURN x.Label` |
| What feeds X / root cause | Same path anchored on the far end: `MATCH (src)-[:feeds*]->(n) WHERE n.Label = 'X'` |
| What is the value now | `RETURN n.Label, n.Prop.Value, n.Prop.Timestamp, n.Prop.Quality` |
| How did it behave over a period | `UNWIND` with a window, whole-window `min`, `max`, `avg`, `count` |
| Show the trend | `UNWIND`, then group by `relative(v.Timestamp, 'h')` (or `'d'`) |
| Which events happened / top causes | `UNWIND` the record property, filter, then `ORDER BY ... DESC LIMIT` or `count(*)` per group |
| What percentage / what share | Two counts or sums in a `WITH`, then `x * 100.0 / y` |
| What route / how are X and Y connected | `MATCH p = shortestPath((a)-[*]->(b))`, then `[n IN nodes(p) \| n.Label]` |
| Which types can contain or connect to which | `WHERE t IS TYPE` on a typed node, or the `List*` ontology tools |
| What is it linked to in the other domain | The relationship with the far end untyped, then `FollowProxyNode` on `proxyRef` |

Use the domain's own relationship names in place of `feeds` and `contains`.

## Sizing history

A raw signal can be tens of thousands of points a day. Decide the shape before running:

- **Continuous signal** (a `TVQ` property): summarize. Whole-window statistics give one row; keep
  `min` and `max` beside `avg`, because the spike is usually the point. For a trend, bucket by
  hour or day. Return individual points only on request, with a narrow window and a `LIMIT`.
- **Discrete records** (alarms, events, work orders in a record-shaped property): filter and
  group; never average or downsample them. List the latest with `ORDER BY ... DESC LIMIT 50`, or
  count per category.
- **Unsure of the volume?** Run the same query with `RETURN count(v)` first.
- **Asked for a huge raw pull?** State the volume, offer a narrower window or an aggregate, and
  let the user choose.

## When the result is wrong

| Symptom | Likely cause | Check |
|---|---|---|
| "has not been compiled" | No compiled model on this branch | Step 3 above |
| `Unknown label` / `Unknown relationship type` | The name is not in the compiled model | Discovery queries; local name or backticked full address |
| `... is not supported` | Outside the supported subset (`coalesce`, `EXISTS {}`, a pattern in `WHERE`, write clauses) | The reference lists the replacement |
| No rows | A property name is off by case, a compound compared without `.Value`, or a window too narrow | `keys(n)`; add `.Value`; widen or drop the window |
| A null column | Wrong property name, or `.name` instead of `.Label` | `keys(n)` |
| A value that is a date or a huge number | A scalar property bound to a timestamp-value-quality source | A modeling fault: the property must range at `TVQ`. Report it; do not paper over it |
| Null value, quality 0 | No sample yet, source offline, or a binding path that matches nothing | Tell the user; `GetInstanceMapDefinition` shows the binding path the definition uses |
| A type added recently is missing | Not compiled since the change, or the change is on another branch | Recompile; include `branch` |
| A ratio or percentage that is `0` on every row | Integer division | Multiply by `100.0` before dividing |
| One row per instance from a windowed `UNWIND` | The node carries no type, or a type that does not declare the property | Put the declaring type on the node |
| A related row with a null `.Label` and null values | The far end is in another domain (a proxy node) | `RETURN p.isProxy, p.proxyDomain, p.proxyRef`, then `FollowProxyNode` |
| A calculated property that is null or `0` everywhere | The function did not compile, or an argument is joined to no parameter | The `calculate-properties` skill |
| `Function '...' is not supported` | The function is not in Atlas Cypher | The reference's function list and replacements |

Never report "nothing found" from an error, and never present rows you have reason to distrust
without saying why.

## Working style

- **If the user hands you a query, run it exactly as written first.** Report the result, then
  suggest a rewrite only if it helps.
- Otherwise start from a simple MATCH and refine. Alias every RETURN term.
- Bind user-supplied values with `parameters` (a leading dollar sign marks a placeholder) instead of
  splicing them into the query text.
- Show the query you ran, then say in one or two sentences what the result means for the
  question asked.
- Cypher here is read only. To change the model use `build-domain`, `map-instances`,
  `calculate-properties` or `bind-historian-tags`.
