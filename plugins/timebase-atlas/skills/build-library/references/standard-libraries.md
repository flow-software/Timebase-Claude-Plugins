# Libraries that ship with Atlas

**Always confirm with `ListLibraries` and the `ListLibrary*` tools.** This file describes what
Atlas 2.0.x offers; a site may have edited its copies, imported only some, or run a different
version. The live library is the authority, not this table.

## Installed on every system

| Library | What it is |
|---|---|
| `atlas-core` | The framework vocabulary: the base classes every entity type and relationship descends from, and the markers behind data types, time axes and functions. Imported into every domain and library automatically. Read only: any write to it is refused (`Library.ReadOnly`) |

## Offered as examples, imported on request

None of these is installed until someone imports it in the Atlas web interface (**Libraries**,
then **Import**). Once imported, a library belongs to the site and can be edited.

| Library | Covers | Depends on |
|---|---|---|
| `atlas-common` | Everyday building blocks: `TVQ`, `Tag`, `Folder`, common properties, generic relationships | |
| `atlas-functions` | Scalar math, trigonometry, logarithmic, conditional and logical functions | |
| `isa95-equipment` | The ISA-95 role-based equipment hierarchy, Enterprise down to Work Cell, with typed containment per level | `atlas-common` |
| `isa95-material` | The ISA-95 material model | `isa95-equipment`, `atlas-common` |
| `isa95-personnel` | The ISA-95 personnel model | `atlas-common`, `isa95-equipment` |
| `isa88-physical` | The ISA-88 physical model for batch control: process cell, equipment module, control module | `isa95-equipment`, `atlas-common` |
| `isa88-procedural` | The ISA-88 procedural model with batch records and the state machine | `isa88-physical`, `isa95-equipment`, `atlas-common` |
| `control-modules` | Basic control types: analog and digital I/O, totalizers, motors, valves | `isa88-physical`, `atlas-common`, `isa95-equipment` |
| `packml` | PackML machine and unit states and the PackTags | `atlas-common`, `isa95-equipment` |

ISA-95 is three libraries on purpose. A domain that models only equipment imports
`isa95-equipment` alone.

## atlas-common

The library most models import first.

- **`TVQ`** - a data type: `Timestamp`, `Value`, `Quality`, with `Timestamp` as its time axis.
  `Value` is one of double, string or boolean and must be pinned where the property is used.
  Every historian-bound measurement ranges at `TVQ`.
- **`Tag`** - a data type for a measurement with its metadata: `Description`, `UOM`, `Format` and
  a `Data` field of type `TVQ`. It is a value, not a thing: give a property the `Tag` range and
  source its fields separately with the Composed strategy. Pin `Data.Value`.
- **`Folder`** - a grouping entity type with no meaning of its own.
- **Properties** - `Timestamp`, `Value`, `Quality`, `UOM`, `Description`, `Format`, `Data`.
- **Generic relationships** - `contains` (reverse name `containedIn`), `connectsTo`, `relatesTo`,
  `sameAs`. They accept any type at both ends. Derive a narrower relationship from one of them
  rather than declaring a parallel one.

Quality codes follow OPC UA: `192` Good, `64` Uncertain, `0` Bad. Connectors that supply no
quality leave it empty, which reads as `0`.

## isa95-equipment

Entity types for the equipment hierarchy levels under a root `Equipment`: `Enterprise`, `Site`,
`Area`, the work centers (`ProductionLine`, `ProductionUnit`, `StorageZone`) and the work units
(`Unit`, `StorageUnit`, `WorkCell`), with a containment relationship per level named for its
containing level (`enterpriseContains`, `siteContains`, `areaContains`, and so on), each a
narrowing of a general containment relationship.

Derive plant equipment from the level it sits at (a `Filler` from `WorkCell` or `Unit`) and reuse
the level's containment relationship. Do not hand-author this hierarchy.

## Names from older notes that no longer resolve

`opc10030-isa95-common` and `isa95-common` became `isa95-equipment`, with material and personnel
split out. `atlas-templates` was removed. In older models `TVQ` lived in `isa95-common`; it is
now in `atlas-common`.

## A typical layering for a company

```
atlas-core            framework (automatic, read only)
atlas-common          TVQ, Tag, Folder, generic relationships
isa95-equipment       standard equipment hierarchy
{company}-equipment   company-wide equipment kinds, derived from ISA-95 levels
{domain}              one site or line: its own types, all the instances
```

Each layer imports only layers above it in this list.
