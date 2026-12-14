---
name: explain-model
description: Read a Timebase Atlas domain or library and explain its structure in plain language - the type hierarchy, what each type carries, how types relate, which libraries it builds on, and how it is populated. Use when the user asks what is in an Atlas domain or library, how a model is structured, what a type, property or relationship means, wants a model reviewed or documented, or is new to Atlas concepts (types and instances, data types, pins, containment, libraries).
---

# Explain an Atlas model

Read the model with the Atlas read tools and explain it so that someone who did not build it can
use it. This skill never writes: every tool it uses is available to any signed-in user.

Atlas tools are MCP tools named as written here; the server prefix in this session is whatever
the user chose. If none are available, use the `connect` skill.

Atlas is unlike most modeling tools, so explain the concept before the detail whenever a term
may be new to the reader. The vocabulary is in
[references/ontology-concepts.md](references/ontology-concepts.md).

## Step 1: scope

- Which domain or library? `ListDomains` and `ListLibraries` if the user did not say.
- Which branch? A call without `branch` reads the repository's checked-out branch. Pass the
  user's branch on every call if they are working on another one.
- How deep? A one-paragraph orientation, a structured walkthrough, or a review with findings.
  Default to the walkthrough.

## Step 2: read, in this order

For a domain:

1. `GetDomainImports`. This tells you what the domain builds on. Before Atlas 2.0.2 it is an
   administrator tool; if it is missing, infer the libraries from the prefixes on base types.
2. `ListOntologyNodes` - entity types with base type, property count and the Abstract marker.
3. `ListOntologyRelationships` - relationships with source, target and base.
4. `ListOntologyProperties`, `ListOntologyDataTypes`, `ListOntologyEnumTypes`,
   `ListOntologyFunctions`.
5. `GetOntologyNode` on the types that matter: it shows inherited and own properties and how
   each open value is pinned. `GetOntologyRelationship`, `GetOntologyDataType` and
   `GetOntologyEnumType` for detail where the explanation needs it.
6. `ListInstanceMapFiles` and `ListInstanceMapDefinitions` - how the model is populated.
   `GetInstanceMapDefinition` on one or two representative definitions.

For a library: `ListLibraryNodes`, `ListLibraryRelationships`, `ListLibraryProperties`,
`ListLibraryDataTypes`, `ListLibraryEnumTypes`, `ListLibraryFunctions`, then the matching `Get*`
tools on the types that matter. A library has no instances.

Do not fetch everything on a large model. List first, then get the central types: the roots, the
types with the most properties, and the ends of the main relationships. Say what you sampled.

If the domain is compiled, two queries with `ExecuteCypherQuery` ground the explanation in what
actually exists:

```cypher
MATCH (n) RETURN DISTINCT labels(n) AS Type, count(n) AS N ORDER BY N DESC
```

```cypher
MATCH (a)-[r]->(b)
RETURN DISTINCT labels(a) AS Source, type(r) AS Rel, labels(b) AS Target, count(*) AS N
```

## Step 3: explain

Use these sections, sized to the depth asked for:

1. **What this models** - two or three sentences in the reader's terms.
2. **What it builds on** - imported libraries and what each contributes.
3. **Type hierarchy** - an indented tree, base types above derived types, abstract types marked,
   library types shown with their library prefix.
4. **Key types** - for each: what it represents, its own properties, what it inherits, and
   whether its values are fixed, live from a source, or records over time.
5. **How things connect** - containment first (the tree a user sees), then the other
   relationships grouped by meaning (flow, monitoring, assignment). Give direction, the inverse
   name if there is one, and any properties the relationship itself carries.
6. **Values and data** - which properties are measurements (`TVQ`), where they are pinned, which
   data types and enumerations exist and what they are for, any calculation functions.
7. **How it is populated** - instance map files, the main definitions, how many instances each
   produces, where bound values come from.
8. **How to query it** - three or four example Cypher queries using this model's real names.

Give the local name and the readable label together (`ProcessCell`, "Process Cell"), and the
full address where the reader will need it for instance maps.

## Step 4: findings, only if asked for a review

Report; do not fix. Check for:

- A scalar property bound to a historian-style source (it will read a timestamp).
- A concrete type using a `TVQ` property with `Value` left open (it cannot compile, rule
  `O-B23`).
- Entity types that stand for readings, alarms, events or orders (they should be data types).
- A non-containment relationship derived from `contains` (it distorts the hierarchy views).
- Types named for a location (`PumpNorth`) or relationships named for their endpoints when they
  are meant to be reusable.
- A domain type that duplicates an imported library type under another name.
- A property redeclared on a derived type that its base already carries.
- A data type with no time axis that is meant to hold history.
- Concrete types with no instances that nothing derives from.
- Definitions that should be one series but were authored one instance at a time.

- A function no Calculated strategy uses, or a calculated property with an argument joined to
  no parameter of its function (it reads zero).
- A relationship end in another domain that `FollowProxyNode` cannot reach.

For a full audit of a large domain (every definition read, values sampled from the compiled
model), delegate to the `reviewer` agent in audit mode with the domain name and branch, and
present its report. It changes nothing.

For each finding give the element, why it matters, and the usual remedy. If the user then wants
changes made, hand over to `build-domain`, `map-instances`, `calculate-properties` or
`bind-historian-tags`.

## Rules

- Describe what is there. Do not invent types, counts or meanings; when a comment is missing and
  the purpose is unclear, say so.
- Names in a compiled model are case-sensitive: reproduce them exactly.
- Local names cannot be changed after creation, so treat a naming finding as a cost, not a quick
  fix.
