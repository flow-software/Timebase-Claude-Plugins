# Plan and summary formats

## Domain summary (output of the interview)

```markdown
# Domain Summary: {domain-name}

## Overview
{one to three sentences on what is being modelled}

## Entity types (master data)
### {TypeName} {derived from BaseType, if any}
{what it is}
- {PropertyName}: {scalar, or "live from <source>", or "records from <source>"} - {note}

## Records that arrive over time (transactional data)
- {RecordName}: fields {Field: type, ...}, dated by {field}, belongs to {EntityType}

## Relationships
- {Source} --{verb}--> {Target} ({containment | other}) {facts that belong to the pairing}

## Library reuse candidates
- {library or library type, and why}

## Instance patterns
- {EntityType}: {count}, named {pattern}, under {parent}; data source {connector or static}

## Open questions
- {anything the user must decide, or "None"}
```

## Ontology plan (output of architect, input to builder)

The plan must be executable top to bottom with no forward references.

```markdown
# Ontology Plan: {domain-name}

Branch: {branch}

## Library imports
| Library | Reason |
|---------|--------|

## 1. Domain setup
- Create domain: `{domain-name}` (or "exists")
- Import libraries: {list}

## 2. Entity types (creation order, parents first)
| # | Name | Base type | Abstract | Description |
|---|------|-----------|----------|-------------|
| 1 | Equipment | - | yes | Base for all equipment |
| 2 | Pump | Equipment | no | A fluid pump |

## 3. Data types (create each field as a property first)
| Name | Fields (property: range, in order) | Time axis | Description |
|------|------------------------------------|-----------|-------------|
| Alarm | ActivatedAt: xsd:dateTime, ClearedAt: xsd:dateTime, Priority: xsd:integer, Message: xsd:string | ActivatedAt | One alarm activation |

## 4. Properties
| Attach to | Property | Range | Pin | Description |
|-----------|----------|-------|-----|-------------|
| Equipment | SerialNumber | xsd:string | - | Unique serial identifier |
| Pump | Capacity | xsd:float | - | Rated flow capacity |
| Pump | DischargePressure | atlas-common:TVQ | property: Value=xsd:double | Discharge pressure, from the historian |
| Pump, Tank | Running | atlas-common:TVQ | type: Pump Value=xsd:boolean, Tank Value=xsd:double | Running state or duty |
| Pump | Alarms | Alarm | - | This pump's alarm history |

## 5. Relationships (a parent before the relationships that specialise it)
| Name | Source | Target | Base type | Edge properties | Inverse name | Description |
|------|--------|--------|-----------|-----------------|--------------|-------------|
| contains | Area | Equipment | contains | - | containedBy | An area is made up of equipment |
| operates | Technician | Machine | relates | IsCertified | operatedBy | A technician qualified to run a machine |

## Conflicts with existing state (Enrich mode)
| Proposed | Existing | Kind | Recommendation |
|----------|----------|------|----------------|
{DUPLICATE: skip, already exists. OVERLAP: similar meaning, ask. CONTRADICTION: same name,
different range or base, ask. REDUNDANT: covered by inheritance, skip.}

## Warnings for the builder
{ordering traps, or "None"}

## Open questions
{anything the user must decide, or "None"}
```

A library plan has the same sections with "Library" in place of "Domain setup" (name and
dependencies) and no instance content.
