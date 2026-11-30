# Atlas concepts, in plain terms

Use these explanations when the reader is new to Atlas. For each: the idea, when it is used, and
the common mistake.

## Types and instances

A **type** describes a kind of thing (`Pump`). An **instance** is one real thing of that kind
(`Pump 3` on Line 1). Types live in the ontology (also called the T-Box); instances come from
instance maps (the A-Box). The common mistake is a type per individual thing or per location.

## Domain, library, branch, world

- A **domain** is one modelled world: its own types plus all of its instances.
- A **library** is shared vocabulary: types only, imported by any number of domains.
- A **branch** is a line of work in the Git repository Atlas stores models in. Each branch has
  its own content and its own compiled model.
- The **world** is the compiled, in-memory model of one domain on one branch. Queries read the
  world, not the files. Structural edits reach it only when the domain is compiled again; live
  values keep flowing without a recompile.

## Entity types and inheritance

An entity type can have a **base type** and inherits everything the base declares. "Is a kind
of" is inheritance (`CentrifugalPump` is a `Pump`). "Is part of" is containment, a relationship,
not inheritance. Mixing the two is the classic error.

An **abstract** type exists only to be derived from. It can never be instantiated.

## Properties

A property is declared once and **attached** to the types that carry it. Attachment is
many-to-many, so two unrelated types can share a property without a common base.

A property's **range** is the kind of value it holds: a scalar (`xsd:string`, `xsd:double`, ...)
or a data type. It is never another entity type; a link between two things is a relationship.

## Data types

A **data type** is a compound value: an ordered set of fields. `TVQ` (timestamp, value, quality)
is the standard one, used for every measurement that comes from a historian or device. A custom
data type models one record of an event log, an alarm journal or similar.

One field can be marked as the **time axis**. That is what lets a query ask for a time window of
the property's history.

Use a data type, not an entity type, for anything that keeps arriving: readings, alarms, events,
orders. The records are fetched from the source when a query asks; they are not stored in the
graph.

## Open values and pins

`TVQ.Value` can be a number, text or a boolean. A property ranged at `TVQ` is **open** until
that choice is made. Making it is called **pinning**. Pin on the property when the concept is
the same everywhere (`Temperature` is always a number). Pin on the type when it depends on the
type (`Running` is a boolean on a pump and a percentage on a tank). A concrete type with an open
value left unpinned cannot compile.

## Enumerations

An **enumeration type** is a code list: keys as they arrive from the source (0, 1, 2) with
readable labels (Stopped, Running, Faulted). It changes what is displayed, not what is stored,
and it does not reject unknown keys.

## Relationships

A relationship is a typed, directed connection between two types, and it is a type in its own
right: it can have a base, carry properties of its own, and be specialised.

- **Containment** relationships (derived from the containment root) build the tree seen in the
  interface. Only "sits inside" belongs here.
- **Other** relationships (flow, monitoring, control, assignment) derive from the general
  relationship root.
- A relationship can **specialise** another and narrow its ends (`siteContains` narrows a general
  containment to Site and Area). A query on the general one still finds the specialised ones.
- **Edge properties** hold facts about the pairing (a technician is certified on this machine).
- An **inverse name** gives the reverse direction a real name (`contains` and `containedBy`).

## Sourcing strategies

Each property on an instance gets its value from a strategy:

| Strategy | The value comes from |
|---|---|
| Static | A fixed value typed in |
| Bound | A live connector binding path |
| Calculated | A function over other properties |
| Composed | Each field of a data type sourced separately |
| Reference | Another instance's property, read live |
| Null | Nothing; explicitly unset |

A property type can also declare a default strategy that applies when an instance sets none.

## Instance maps

An **instance map definition** is a template that expands into a series of instances of one
type: an id pattern with placeholders (`Tank-[Num]`) and columns of values (`1-4`). A
relationship between instances is a definition too, with templates for its two ends. Definitions
live in `.map.json` files in the domain and take effect when the domain is compiled.

## Functions

A **function** is a named calculation with typed inputs, one typed output and a C# body. A
Calculated property binds a function and says which properties feed its inputs.

## Compile

Compiling validates the whole domain and, if there are no errors, builds the world. It is all or
nothing: one error means no new world, and the previous one keeps answering. Nothing compiles
automatically after an edit.

## Addresses

Every element has a full address of the form `urn:atlas:ontology:{domain-or-library}:{LocalName}`.
The local name is what you write in a Cypher pattern; the full address is what instance maps and
raw query output use. The tool names say "Nodes" where the interface says "entity types"; they
are the same thing.
