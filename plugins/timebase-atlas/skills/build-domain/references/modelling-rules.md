# Atlas modelling rules

These hold for a domain ontology and a shared library alike. The same rules are built into the
`architect` agent; this file is the reference for the main session when reviewing a plan
with the user.

## Contents

1. Entity type or data type
2. Entity types
3. Properties and ranges
4. Data types
5. Open values and pins
6. Enumerations
7. Relationships
8. Naming
9. Reuse before inventing
10. Anti-patterns

## 1. Entity type or data type

Decide this first for every candidate. Ask how it changes, not how many there are.

- **Master data is an entity type.** The things themselves: sites, lines, equipment, products,
  people. They change rarely, so each one is an entity in the compiled graph.
- **Transactional data is a data type.** What happens to those things: readings, alarms, events,
  work orders, downtime. New records keep arriving. Model one record as a data type whose fields
  are the columns of its source, and give the entity it belongs to a property ranged at that data
  type. The property is bound to the source and its records are fetched when a query asks for
  them. They are never compiled into entities.

Never model transactional records as entity types, even when the user calls them entities. A
rowset instance map creates entities only when the domain is compiled, so the graph falls behind
data that keeps arriving, and every recompile adds more entities. A record needs no relationship
to reach its entity: it lives in a property of that entity.

## 2. Entity types

- `parentName` gives a type its base type. A child inherits every property of its base; never
  redeclare an inherited property.
- A base from an imported library uses the prefixed form (`isa95-equipment:Unit`) and needs that
  library imported, or the write is rejected with `Library.MissingImport`.
- `isAbstract: true` marks a type derivation-only. It can never be the type of an instance; only
  a concrete type derived from it can. Use it for a base such as `Equipment` when real instances
  are always a `Pump` or a `Valve`.
- Prefer shallow hierarchies: two or three levels.
- Model the thing, not its position. One `Pump` type with instances placed under different areas,
  never `PumpNorth` and `PumpSouth`.
- Property attachment is many-to-many. Two unrelated types that share one attribute both attach
  the same property; do not invent a parent type only to carry it.

## 3. Properties and ranges

A property is declared once and attached to the types that carry it (`attachToTypes` on the
property, or `properties` on the type). Put it on the most specific type that needs it.

A range is a scalar or a data type. It is never an entity type.

- **Scalar:** an XSD CURIE - `xsd:string` (default), `xsd:boolean`, `xsd:integer`, `xsd:int`,
  `xsd:long`, `xsd:float`, `xsd:double`, `xsd:dateTime`. Always write the `xsd:` prefix; never the
  domain's own prefix. String for identifiers and free text, integer for counts, float or double
  for fixed measurements (a rated capacity), boolean for flags, dateTime for timestamps.
- **Data type:** for a value that arrives from a source over time. `TVQ` (timestamp, value,
  quality) from `atlas-common` for a single historian signal, or a data type the plan defines.
- **Union of scalars:** `rangeUnion` lists two or more XSD CURIEs. A type that uses the property
  must then pin which one applies.

**A property bound to a historian or other timestamp-value-quality source must range at `TVQ`.**
A scalar property bound to such a source takes the source's first column, which is the timestamp,
so the property reads a date instead of the measurement, with no error.

A property can carry a class-level default source (`defaultConfig`): `StaticStrategy`,
`BoundStrategy`, `CalculatedStrategy` or `NullStrategy`. It applies when an instance map authors
no strategy for that property.

## 4. Data types

A data type is the shape of one record: an ordered list of fields, each an existing property.

- Name it for one record, PascalCase (`Alarm`, not `Alarms`).
- Create the field properties first (scalar ranges, normally attached to no entity type), then the
  data type, then the properties ranged at it.
- **Always set `timeAxisField`** to the `xsd:dateTime` field that dates each record. A query's
  time window is pushed down to the source on that field. A data type without one is read as a
  single current value, never as history.
- Reuse `TVQ` for any single-value signal rather than defining a lookalike.
- A value whose fields come from different places (live data plus a static unit and description)
  is still one data type; its fields are sourced separately per instance with the Composed
  strategy (`CompositeStrategy`).

## 5. Open values and pins

`TVQ.Value` is a union: double, string or boolean. A property ranged at `TVQ` is open (Atlas
calls it a Defer property) until that leaf is pinned. A concrete type that uses a property with a
leaf still open fails rule `O-B23` and the domain cannot compile.

| The concept is | Pin it | How |
|---|---|---|
| One shape on every type that uses it | On the property | `fieldTypeOverrides: {"Value": "xsd:double"}` on the property |
| A different shape depending on the type | On the type | `propertyPins: {"Running": {"Value": "xsd:boolean"}}` on the entity type or relationship |

- The property pin is the default: the decision lives in one place and every type that attaches
  the property is resolved.
- A property pin is final. A type cannot override a leaf the property already fixed.
- A subtype pins only what its ancestors left open. Pin on a base type only when every subtype
  agrees.
- An abstract type never compiles, so it may leave a leaf open for its concrete subtypes to pin.
- A domain can pin a library property on its own type without editing the library.
- `GetOntologyNode` shows how each type resolves an open property (pinned here, inherited, or
  unresolved).

## 6. Enumerations

An enumeration type is a closed list of key and label pairs. The key is what arrives on the wire
(a PLC integer, a status string); the label is what a person reads.

- An enum declares one key type: `integer`, `long`, `float`, `double`, `boolean` or `string`.
- Each member has a `key` (always written as a string), a `name` (a code-safe identifier you
  choose) and an optional `label`.
- A property binds an enum with `enumType`. The property's range stays the plain XSD type and must
  equal the enum's key type: an enum annotates a range, it does not replace it.
- For a data type field, bind with `fieldEnumOverrides`, keyed the same way as
  `fieldTypeOverrides`; every key must also be pinned there to the enum's key type.
- Enums add no validation. A key with no matching member is ordinary data.

## 7. Relationships

A relationship is a type of its own with a source and a target. It can carry properties and have
its own base.

**Base (`baseType`).** What the relationship derives from:

| `baseType` | Use it for |
|---|---|
| `contains` | Hierarchical containment only: the target sits inside the source's tree |
| `relates` (default) | Everything else: flow, monitoring, control, assignment, association |
| any existing relationship | Specialising that relationship |

Containment is load-bearing. It drives the hierarchy views and instance-tree nesting. The test:
if the target would sensibly appear nested under the source in a tree, it is containment. A pump
feeding a header, a sensor monitoring a vessel and a technician operating a machine are not.

**Specialising.** Naming an existing relationship in `baseType` derives from it. The child may
narrow its source and target only to subtypes of the parent's; widening is rejected (rule
`O-B10`). A child that declares no endpoints or edge properties inherits the parent's. Prefer
narrowing an existing library relationship over declaring a parallel one: a query against the
parent then covers the child. A `baseType` that names nothing existing is rejected
(`Relationship.UnknownBaseType`), so create the parent first.

**Endpoints.** `sourceNodeName` and `targetNodeName` take one type or an array for a union
(`["Site", "Area"]` means a Site or an Area). A relationship declared on a base entity type is
open to the types derived from it.

**Edge properties.** Use `properties` to attach existing properties to the relationship when the
fact belongs to the connection, not to either end. The test: if moving the property onto one end
would force one copy per partner, it belongs on the edge. Example: `operates` (Technician to
Machine) carrying `IsCertified`, because certification is per pairing. Only for facts that change
rarely; an assignment that rotates every shift is transactional data.

**Inverse.** `inverseName` names the reverse walk (`contains` and `containedBy`, `feeds` and
`fedBy`). It must use only letters, digits, `_` and `-`, must not collide with any other name in
the scope (rule `O-B12`), and is not inherited. Omit it for a symmetric or directionless
relationship. Name it as a real term, never `inverseContains`.

**Never an end of a relationship:** a transactional record. It lives in a data type property.

## 8. Naming

Local names are locked after creation. Labels and comments stay editable.

| Element | Rule | Examples |
|---|---|---|
| Domain, library | lowercase with hyphens | `packaging-plant`, `site-standards` |
| Entity type | PascalCase, singular noun | `Pump`, `ProcessCell` |
| Property | PascalCase, noun phrase | `SerialNumber`, `FlowSetpoint` |
| Data type, enumeration | PascalCase noun | `TVQ`, `Alarm`, `StatusEnum` |
| Relationship | camelCase verb phrase, always lower-case first letter | `contains`, `feeds`, `monitors` |
| Inverse name | camelCase, a real term | `containedBy`, `assignedTo` |
| Function | PascalCase verb phrase | `ConvertFahrenheitToCelsius` |
| Label | Human-readable, spaces allowed | `"Flow Setpoint"` |
| Comment | A full sentence saying what it is | `"A pump serving a process tank."` |

Names use only letters, digits, `_` and `-`. Anything else is refused.

Relationship names:

- A general, reusable relationship is a bare verb: `contains`, `feeds`, `operates`. Do not put
  the endpoints in the name (`AreaContainsEquipment` is wrong): the relationship already declares
  them, and the name breaks as soon as an end becomes a union.
- Add a noun only to tell two relations apart: `madeUpOfEquipment`, `assignedAsset`.
- The exception: a specialisation with one fixed source is named for that source, as the levels
  of a containment hierarchy are - `siteContains`, `areaContains`. The target is still not named.

Full addresses have the form `urn:atlas:ontology:{domain-or-library}:{LocalName}`. Atlas
generates them; instance maps and query output use them.

## 9. Reuse before inventing

1. Does it already exist in an imported library? Use it.
2. Is the new type a more specific kind of a library type? Derive from it.
3. Will more than one domain need it? It belongs in a library (use `build-library`).
4. Otherwise define it in the domain.

Do not force a base type that drags in properties or relationships that would mislead.

## 10. Anti-patterns

| Avoid | Do instead |
|---|---|
| A scalar property bound to a historian tag | Range at `TVQ`, pin `Value`, read `.Value` |
| An entity type per alarm, event or reading | A data type property on the owning entity |
| A type per location (`PumpNorth`) | One type; place instances with containment |
| `contains` for flow or monitoring | `relates`, with the verb in the name |
| Endpoint-shaped names for a reusable relationship | The bare verb |
| A parent type invented to share one property | Attach the property to both types |
| An open `TVQ` leaf on a concrete type | Pin on the property or the type |
| Editing `atlas-core`, or putting site types in a shared library | Your own library or the domain |
| Redeclaring an inherited property on a child | Rely on inheritance |
