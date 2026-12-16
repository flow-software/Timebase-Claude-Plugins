---
name: build-domain
description: Design and build a Timebase Atlas domain ontology end to end - interview the user, plan entity types, properties, data types and relationships, get approval, write them with the Atlas MCP tools, compile and verify. Use when the user wants to model a plant, site, line, process or any other domain in Atlas, create a new Atlas domain, or add types, properties or relationships to an existing domain. For a shared library use build-library; for instances use map-instances.
---

# Build an Atlas domain

Take a domain from a conversation to a compiled, queryable model. You run the conversation and the
approval gates here in the main session, and hand the two heavy steps to this plugin's agents:
`architect` plans (read only) and `builder` writes.

Atlas tools are MCP tools. Refer to them by their own names (`ListDomains`, `DefineOntologyNodes`);
in this session each carries whatever server prefix the user chose when adding the Atlas server.
If no Atlas tools are available, or the write tools are missing, use the `connect` skill first.
Writing needs a user who holds the Pulse Administrator role.

## Pick the mode

| Mode | When | Steps |
|---|---|---|
| Build | New domain | 1 to 8 |
| Enrich | Add to an existing domain | 1 to 8, with the conflict check in step 4 |
| Schema only | Types now, instances later | 1 to 5, then 7 and 8 |
| Populate only | Types exist, add instances | Use the `map-instances` skill |
| Library | Shared vocabulary, not one domain | Use the `build-library` skill |

Ask if it is not clear which one the user wants.

## Step 1: settle the branch

Every Atlas tool takes an optional `branch`. A call without it acts on the branch the Atlas
repository has checked out, which is usually the live one, and no MCP tool lists branches.

Before the first write, ask the user which Atlas branch to work on. Then pass that `branch` on
every call, reads included, so what you read is what you are changing. If they say to use the
checked-out branch, do this:

If they say to use the checked-out branch, find its name first: `GetWorldStatus` and
`CompileDomain` both return it in a `branch` field, even for a domain that does not exist yet.
Say once that the writes land there directly, then pass that name like any other.

## Step 2: look before designing

1. `ListDomains` - does the target exist, and what else is there.
2. `ListLibraries` - which libraries exist on this branch. Only `atlas-core` is installed on a
   fresh system; `atlas-common` and the standards libraries are imported per site, so never
   assume one is present.
3. Enrich mode: `ListOntologyNodes`, `ListOntologyProperties`, `ListOntologyRelationships`,
   `ListOntologyDataTypes` and `GetDomainImports` on the target.

## Step 3: interview (you, not an agent)

A subagent cannot hold a conversation with the user, so the questioning happens here. Work in
rounds and skip a round the user has already answered:

1. **Core things.** What are the main things in this domain, and what makes each distinct?
2. **Structure.** What contains what? What feeds, monitors, controls or is assigned to what?
3. **Attributes.** What identifies each thing? Which values are fixed, and which arrive from a
   system over time (historian tags, alarms, events, work orders)?
4. **Kinds.** Are there specializations that share attributes (a centrifugal pump is a pump)?
5. **Instances.** How many of each, how are they numbered or named, where does the data come from?
6. **Calculated values.** Is there anything Atlas should work out from other values (a KPI, a
   deviation from target, a rate, an in-limits flag)? Get the formula, its inputs, its constants
   and what it should read when an input is missing. Never supply a formula yourself.

Surface gaps rather than assuming. If the user supplied documents, tag lists or exports, hand
them to the `domain-analyst` agent to digest into a draft summary, then confirm the draft with
the user.

Write up a **domain summary**: entity types with properties, records that arrive over time,
relationships with direction, calculated values, library reuse candidates, instance patterns,
open questions.

**Gate:** show the summary and ask whether it captures the domain. Fold in corrections.

## Step 4: plan

Delegate to the `architect` agent. It has no memory of this conversation, so the prompt
must carry the confirmed summary, the domain name, the branch, and for Enrich mode the instruction
to check the plan against the existing state.

The rules the plan must follow are in [references/modeling-rules.md](references/modeling-rules.md)
and the plan layout is in [references/plan-format.md](references/plan-format.md). The four that
matter most:

- **Master data is an entity type; transactional data is a data type.** Equipment, tags, products
  and people are entities. Readings, alarms, events and work orders are records in a property
  ranged at a data type on the entity they belong to.
- **A value bound to a historian is a `TVQ`, never a scalar.** A scalar bound to a
  timestamp-value-quality source reads the timestamp, not the measurement.
- **Resolve every open leaf.** `TVQ.Value` must be pinned to `xsd:double`, `xsd:string` or
  `xsd:boolean` on the property or on the type, or the type cannot compile (rule `O-B23`).
- **Only real containment derives from `contains`.** Flow, monitoring and assignment are `relates`.

In Enrich mode, or whenever the plan touches a domain other people already use, hand the plan
to the `reviewer` agent in pre-change mode (plan, domain name, branch) and fold its conflict
report into what you show the user.

**Gate:** present the plan in readable form: library imports, entity types with base types, data
types with fields and time axis, properties with ranges and pins, relationships with endpoints,
base and inverse, and functions with their bodies and the properties they calculate. In Enrich
mode list every duplicate, overlap or contradiction with what exists.
**Nothing is written until the user approves the plan.**

## Step 5: build

Delegate to the `builder` agent with the approved plan, the domain name and the branch.
It creates the domain if needed, adds imports, then writes in dependency order:

entity types (parents first) -> properties with scalar or existing data type ranges, including
the fields of new data types -> data types -> properties ranged at the new data types ->
relationships (a parent before the relationships that specialize it) -> functions.

The builder creates functions and the properties that hold their results. It does not wire
them: a calculated property starts calculating when its instance map definition names the
function, which is step 6.

Every `Define*`, `Update*` and `Remove*` tool takes an array and is all-or-nothing: one rejected
item means nothing in that call was written, and the error names the item by array index.

**Gate:** show the build report. Discuss any error with the user before retrying.

## Step 6: instances

If the mode includes instances, use the `map-instances` skill. Types alone compile to an empty
graph. Then, as the plan requires:

- `bind-historian-tags` to bind live properties to Timebase Historian tags;
- `calculate-properties` to wire each planned calculated property to its function.

## Step 7: compile

Nothing recompiles when you write. Call `CompileDomain` after the edits are done.

- **Success:** it returns instance, relationship, property, entity, edge and archetype counts.
- **Validation failure:** nothing was built, and the previously compiled model keeps answering
  queries. The result reports the problems, identified by rule ids such as `O-B23`. Fix every
  error and compile again; fixing one does not make part of the model appear.
- **Success with function errors:** the model is live, but calculated properties that use the
  listed functions do not calculate.

Use `GetWorldStatus` to check whether a compiled model exists without recompiling. Compiled
instances count toward the site's licensed instance limit; `UnloadDomain` frees them without
deleting anything.

## Step 8: verify and report

Check the schema against the plan. The `List*` tools give names, base types and counts; inverse
names, comments and the abstract flag need `GetOntologyNode` and `GetOntologyRelationship`.
`ListOntologyProperties` also lists a few `urn:atlas:vocab:` properties from `atlas-core`
(`Source`, `Target`, `body`), so its count is higher than what you created. Ranges read back as
full addresses (`string` becomes the W3C `XMLSchema#string`), and a relationship written with
base `contains` reads back as `ContainsBase`. Then query the compiled model with
`ExecuteCypherQuery`:

```cypher
MATCH (n) RETURN DISTINCT labels(n) AS Type, count(n) AS N ORDER BY N DESC
```

```cypher
MATCH ()-[r]->() RETURN DISTINCT type(r) AS Rel, count(r) AS N ORDER BY N DESC
```

Compare the instance and relationship counts with the plan, using `instanceCount` and
`edgeCount` from the compile result (`entityCount` also counts edges and strategy nodes); an
off-by-one there is a real finding.

The count query returns more than the instances you defined. Expect these rows too, and do
not report them as stray instances:

- one row per relationship type (`siteContains` and so on), because each relationship
  instance is also a node;
- `StaticStrategyNode` and similar `...StrategyNode` rows, one per property value;
- one `urn:atlas:vocab:NullStrategyNode`, present even in a domain with no instances.

Labels come back as a list of full addresses (`[urn:atlas:ontology:<domain>:Filler]`).

For anything larger than a handful of types, hand the approved plan to the `reviewer` agent in
post-change mode (plan, domain name, branch, and that the domain has just been compiled) and
include its validation report. It checks every element, reads values, and changes nothing.

Then report: domain and
branch, counts of entity types, properties, data types and relationships created, instance
definitions and instances, compile result, and anything that failed or was left open.

## Rules that hold throughout

- Never remove or delete anything the user did not explicitly ask to remove. `Remove*`,
  `DeleteDomain`, `DeleteLibrary` and `RemoveDomainImport` are permanent.
- Never edit `atlas-core`; Atlas refuses it. Do not add site types to a shared library.
- Local names are permanent. A rename is a create plus a delete, so settle names at the plan gate.
- Imported library types count toward the site's licensed type limit. Import the narrowest
  library that has what the plan needs.
- State which step you are on. Do not skip a gate.
