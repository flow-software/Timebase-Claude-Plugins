---
name: map-instances
description: Populate a Timebase Atlas domain with instances by authoring instance maps (.map.json definitions) - equipment, sites, tags and the relationships between them, with static values, live connector bindings, calculations and references. Use when the user wants to add, change or fix instances in an Atlas domain, bind properties to historian or connector data, create many numbered or named instances from one definition, or author relationship instances between existing instances.
---

# Map instances into an Atlas domain

Atlas has no "create node" call. Instances come from **instance map definitions**: declarative
templates stored in `.map.json` files in the domain, expanded into entities and relationships
when the domain is compiled. One definition produces a series of instances of one type; a
relationship is a definition of its own.

Atlas tools are MCP tools named as written here; the server prefix in this session is whatever
the user chose. Writing needs the Pulse Administrator role; if the write tools are missing, use
the `connect` skill. The types must already exist: if they do not, use `build-domain` first.

Field-by-field reference: [references/instance-map-format.md](references/instance-map-format.md).
A complete batch to copy from: [references/worked-example.md](references/worked-example.md).

Atlas ships an agent named `mapper` whose instructions describe instance maps for the release
you are connected to. If a definition is rejected for a reason this skill does not explain, call
`GetAgent` with the name `mapper` and follow it over the bundled reference.

## Map-first: the core rule

- **The single root is a plain definition**: a literal `instanceId` and `label`, and no `map`.
- **Every other definition is a map**, even for one instance: a `[placeholder]` in `instanceId`
  and `label`, backed by a `map` column with one value (`"data": "1"`). Growing it later is one
  edit (`"1"` to `"1-4"`).
- **Find the series before writing.** Same type, same parent, numbered, lettered or named
  siblings (Pump 1 to 10, Tank A to D) are one definition, not N. Siblings that differ in a value
  (capacity, tag suffix) are still one definition with a column per differing value.
- **The same children under every parent are one definition** with a row per parent and child.
- **Relationships follow the same rule**: one relationship definition on the same columns makes
  every edge in the series.
- **You never choose an expansion mode.** It is derived from the shape. `GetInstanceMapDefinition`
  may show a one-item map as `Singleton`; that is a derived label, not a fault.
- Write a no-map definition for anything other than the root only when the user calls the thing
  a one-off that will never repeat.

## Step 1: settle the branch

Ask the user which Atlas branch to work on before the first write, and pass that `branch` on
every call. A call without it acts on the repository's checked-out branch, and no MCP tool lists
branches. If they choose the checked-out branch, get its name from the `branch` field that
`GetWorldStatus` returns, and pass that.

## Step 2: check the prerequisites

1. `ListDomains` - the domain exists.
2. `ListOntologyNodes` and `ListOntologyRelationships` - every type you will instantiate exists
   and is not marked Abstract. An abstract type can never be the `type` of an instance
   (`InstanceMap.AbstractType`); use a concrete type derived from it. Note the full type address
   (`urn:atlas:ontology:{domain-or-library}:{Name}`): the `type` field takes the address.
3. `GetOntologyNode` for each type - the properties it carries, their full addresses, and how
   open `TVQ` leaves are pinned.
4. `ListInstanceMapFiles`, then `ListInstanceMapDefinitions` per file - what is there already.
   Definition ids and expanded instance ids must be unique across the whole domain.

## Step 3: get the facts you cannot invent

- **Counts and naming** of each series, and what sits under what.
- **Static values** per instance, if any.
- **Binding paths** for every live property. A binding path is slash-delimited segments, normally
  starting with the connector's instance id (`<connector-instance-id>/<dataset>/<tag>` for a
  Timebase Historian source). It is not a URI: never write `historian://`, `opc://` or `sql://`.

**Never guess a binding path.** A wrong path on a Bound property is accepted, compiles cleanly,
and then silently produces no value. Get the exact path from an existing working definition in
the domain (`GetInstanceMapDefinition` shows it as `bound path=...`), or from the user, who can
copy it from the Binding path picker in the Atlas interface or from the source system. If you do
not have it, leave the property unbound and say so.

For a Timebase Historian source, the `bind-historian-tags` skill finds the tags, builds the path
for a whole series and verifies the values. For a value Atlas should work out from other
properties, use the `calculate-properties` skill.

- **Links to another domain**, if any. A relationship definition can have one end in another
  domain (`targetDomain` or `sourceDomain`, never both, never on containment), and a Reference
  strategy can read another domain's instance. The far end is not checked when saved, so get
  the other domain's name and the exact instance ids from the user or by querying that domain.
  The reference has the fields; this needs an Atlas release that lists them on
  `AddInstanceMapDefinitions`.

## Step 4: plan the definitions and show the user

1. Collapse the entity list into series. One definition each.
2. For each series list its columns and each column's exact `data`.
3. For each parent-to-child series plan one relationship definition on the same columns. The
   relationship `type` must be a concrete relationship whose source and target types fit.
4. Choose files: group by area or functional unit (`packaging-line.map.json`).
5. For every multi-column definition, write out the first rows as pairs and check none repeats.

Present the plan as a table (definition id, type, `instanceId` template, columns, instance count,
file) plus the relationship definitions, and wait for the user's approval.

**Rowsets are for master data only.** A definition with a `sources` block creates one instance
per row fetched from a connector. Use it for things that change rarely (equipment, tags,
products). Never use it over readings, alarms, events or work orders: rows become entities only
at compile time, so the graph falls behind and each recompile adds more. Those records belong in
a data type property on their entity. If asked for one, explain this before doing it.

## Step 5: write

1. `CreateInstanceMapFiles` for any file that does not exist yet (names end in `.map.json`).
2. One `AddInstanceMapDefinitions` call with every definition in an array. Each entry names its
   own `fileName`, so one call can fill several files in one commit. Put entity definitions
   before the relationship definitions that name them.

The call is all-or-nothing:

- A result starting `ERROR: Batch rejected` means nothing landed. Fix the entry named by its
  array index and resend the whole array.
- A result carrying `WARNING: the write was SAVED` means the definitions did land. Do not resend;
  fix the named definitions with `UpdateInstanceMapDefinitions`.

To change existing definitions use `UpdateInstanceMapDefinitions` (read the current state with
`GetInstanceMapDefinition` first: `map`, `properties` and `sources` are replaced whole when
supplied, and a field is erased only by naming it in `clear`). `RemoveInstanceMapDefinitions` is
permanent; use it only when the user asked for that removal.

## Step 6: compile and verify

Definitions change nothing in the queryable model until the domain is compiled.

1. `CompileDomain`. On a validation failure nothing is built; fix every reported error and
   compile again. Common instance rules: `I-A8` (a `[Name]` with no column, or a column no
   template uses), `I-A7` (malformed column `data`), `I-B10` (a `sources` binding path no
   connector advertises), `I-B19` (a calculated argument naming an instance that does not
   exist), `I-B24` (a containment relationship with an end in another domain). A compile that
   succeeds can still list `functionErrors`: those functions did not compile and every property
   calculated by them reads null.
2. Compare `instanceCount` and `edgeCount` in the compile result with the plan. An off-by-one is
   a real finding. `entityCount` is larger: it also counts edges and one strategy node per
   property value.
3. Query with `ExecuteCypherQuery`:

```cypher
MATCH (n) RETURN DISTINCT labels(n) AS Type, count(n) AS N ORDER BY N DESC
```

   This also returns a row per relationship type (each relationship instance is a node too),
   `...StrategyNode` rows for property values, and one `urn:atlas:vocab:NullStrategyNode`.
   They are not stray instances.

```cypher
MATCH (p)-[r]->(c) RETURN DISTINCT type(r) AS Rel, count(r) AS N ORDER BY N DESC
```

```cypher
MATCH (n:Tank) RETURN n.Label AS Tank, n.Level.Value AS Level, n.Level.Quality AS Quality LIMIT 10
```

Use the domain's own type and property names in the third. A bound property reads null until
its first sample arrives; one that stays null usually has a binding path that matches nothing the
connector advertises, or an offline connector. A measurement that reads as a date or a huge
number is a scalar property bound to a timestamp-value-quality source: fix the range in the
ontology. Quality `192` is Good, `0` is Bad.

   If a relationship has an end in another domain, query it with the far end untyped and call
   `FollowProxyNode` on a returned `proxyRef` to confirm it reaches the intended instance.

4. Report: files, definitions, instances and edges created, every definition without a `map` and
   why, anything left unbound, and the compile result.

Compiled instances count toward the site's licensed instance limit. If a compile result reports
that limit, tell the user; `UnloadDomain` on another domain frees its instances without deleting
anything, but only run it if they ask.
