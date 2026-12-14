# Atlas functions and Calculated strategies: reference

Written from Atlas 2.0.x. The tool descriptions of the connected Atlas are the authority where
they differ.

## Contents

1. Function fields
2. Types
3. The C# body
4. Working with TVQ
5. Anchored functions
6. Changing and removing functions
7. The Calculated strategy
8. Class-level defaults
9. Save rules
10. Known limits
11. Worked example

## 1. Function fields

One item of the array passed to `DefineOntologyFunctions` (domain) or `DefineLibraryFunctions`
(library).

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Local name, PascalCase (`DeviationFromSetpoint`). Permanent. Unique among **all** elements of the domain or library: types, properties, relationships, data types and functions share one namespace |
| `outputName` | yes | Local name of the single output (`deviation`). Letters, digits, `_`, `-` |
| `outputType` | yes | The output's type (section 2) |
| `implementationBody` | yes | C# statements (section 3) |
| `parameters` | no | A list of `{ name, type, required?, label?, comment? }`. `required` defaults to true. A function with no parameters is legal and returns a constant |
| `label`, `comment` | no | Display name and description |
| `anchor` | no | Section 5. Leave it out unless you need a row per input timestamp |

A function's address is `urn:atlas:ontology:{domain-or-library}:{name}`. Each parameter's
address is `urn:atlas:ontology:{domain-or-library}:param/{name}`.

A parameter is a shared element. Two functions in one domain or library that both declare a
parameter named `reading` share it, and must give it the same type (rule `O-F3`). Name
parameters for what they mean (`reading`, `setpoint`, `good`, `total`) and keep one type per
name, or use a more specific name.

## 2. Types

A parameter or output type is an XSD primitive or a data type.

| Type | In the body |
|---|---|
| `xsd:double` | `double` |
| `xsd:float` | `float` |
| `xsd:integer`, `xsd:int` | `int` |
| `xsd:long` | `long` |
| `xsd:boolean` | `bool` |
| `xsd:string` | `string` |
| `xsd:dateTime` | `System.DateTime` |

- `xsd:decimal` is accepted on save and then fails at compile. Use `xsd:double`.
- A data type is given by its **full address**: `urn:atlas:ontology:atlas-common:TVQ`. A bare
  local name (`Alarm`) resolves only in the function's own domain or library. The prefixed form
  (`atlas-common:TVQ`) is refused with rule `O-F2`.
- The domain or library must import the library that owns the data type.

## 3. The C# body

Atlas wraps the body in a generated method:

```
public static object? DeviationFromSetpoint(TVQ reading, double setpoint)
{
    <implementationBody>
}
```

- Write only the inside: statements, ending in `return`. No signature and no outer braces.
- In scope: the parameters by name, the fields of a data type parameter (`reading.Value`), and
  `anchor` on an anchored function.
- Available: the .NET base class library (`System.Math`, `System.Convert`, `System.DateTime`,
  `System.Collections.Generic`, `System.Linq`) and the Atlas value types such as `TVQ`. Write
  full names (`System.Math.Abs`) to be safe.
- A function may call another function of the **same** domain or library by its bare name.
- The return value must fit the declared output type.
- In a tool call the body is one JSON string: separate statements with `\n` and escape quotes.

## 4. Working with TVQ

`TVQ` (from `atlas-common`) has `Timestamp`, `Value` and `Quality`.

- Build one with `new TVQ(timestamp, value, quality)`.
- `Value` is untyped: it may hold a double, a string or a boolean, and is null before a first
  sample. Check for null, then convert: `System.Convert.ToDouble(x.Value)`.
- `Quality` follows OPC UA: 192 good, 64 uncertain, 0 bad.
- Carry the input's `Timestamp` into the result, so the result is dated like the reading.

The shape nearly every numeric calculation takes:

```csharp
if (reading.Value == null) return new TVQ(reading.Timestamp, null, 0);
double v = System.Convert.ToDouble(reading.Value);
double result = (v - 32.0) * 5.0 / 9.0;
return new TVQ(reading.Timestamp, result, reading.Quality);
```

Reacting to quality, and guarding a division:

```csharp
if (good.Value == null || total.Value == null) return new TVQ(total.Timestamp, null, 0);
double t = System.Convert.ToDouble(total.Value);
if (t == 0 || good.Quality < 192 || total.Quality < 192) return new TVQ(total.Timestamp, null, 0);
return new TVQ(total.Timestamp, System.Convert.ToDouble(good.Value) * 100.0 / t, 192);
```

A flag: return a boolean in `Value` and pin the result property's `Value` to `xsd:boolean`.

The result property ranges at `TVQ` with its `Value` leaf pinned to the type the body returns
(`xsd:double`, `xsd:boolean`, `xsd:string`). A concrete type with the leaf left open fails rule
`O-B23` and the domain cannot compile.

## 5. Anchored functions

Ordinary functions are single-row: one call, each input at its current value (or, over a time
range, one call per row of the inputs' history). That is right for almost everything.

An **anchored** function is for a calculation that must produce a row per timestamp of one
input over a range. Set `anchor` to the name of the parameter whose time field drives the
output.

- The anchor parameter must be a data type with a date-and-time field (rule `O-F5`), so `TVQ`
  works and `xsd:double` does not.
- In the body the anchor parameter is **one** value, and `anchor` is in scope. Every other
  data type parameter arrives as a **list** (`IReadOnlyList<TVQ>`), not one value, so the body
  must index or aggregate it.
- Over a range Atlas builds the rows from the inputs' timestamps and calls the function once
  per row. On a plain read the rows collapse to one.
- An anchored calculation with more than one data type input can read null on a plain read.
  Read it over a window with `UNWIND`, and see section 10.

Leave `anchor` out unless the user needs this. To remove it later, update with `"anchor": ""`.

## 6. Changing and removing functions

`UpdateOntologyFunctions` / `UpdateLibraryFunctions`, an array addressed by `name`:

- A field left out is unchanged.
- `parameters`, when supplied, **replaces the whole list**. Send every parameter, not only the
  changed one.
- `outputName` and `outputType` are supplied together or not at all.
- `anchor: ""` clears the anchor.
- The name cannot be changed. To rename, create the new function, rewire every Calculated
  strategy to it, then remove the old one.
- Removing or renaming a parameter breaks every strategy that binds it, with no error: the
  input then reads as zero. List the definitions that use the function first
  (`ListInstanceMapDefinitions`, `GetInstanceMapDefinition`) and update them in the same piece
  of work.

`RemoveOntologyFunctions` / `RemoveLibraryFunctions` is refused while any instance map's
Calculated strategy still names the function; the error lists the definitions. Unwire each,
then remove. Removal is permanent and Claude Code asks the user to confirm it. A parameter no
other function uses is removed with its function.

A library function is used by every domain that imports the library. Before changing one,
tell the user which domains import it (`ListDomains`, `GetDomainImports`), and recompile each
affected domain afterward.

## 7. The Calculated strategy

An entry under a property's full address in a definition's `properties`:

```json
{
  "type": "CalculatedStrategy",
  "functionUri": "urn:atlas:ontology:packaging-plant:DeviationFromSetpoint",
  "arguments": [
    { "type": "propertyRef", "parameter": "urn:atlas:ontology:packaging-plant:param/reading",
      "propertyUri": "urn:atlas:ontology:packaging-plant:FillWeight" },
    { "type": "literal", "parameter": "urn:atlas:ontology:packaging-plant:param/setpoint",
      "value": "500" }
  ]
}
```

| Field | Meaning |
|---|---|
| `functionUri` | Required. The function's full address |
| `arguments` | Required, even when empty (`[]`). Rule `I-A6` |
| `arguments[].type` | `propertyRef` or `literal` |
| `arguments[].parameter` | The parameter's address, or its bare name. This is the join; position is not used |
| `arguments[].propertyUri` | `propertyRef`: the full address of the input property |
| `arguments[].value` | `literal`: the fixed value, the same for every instance the definition makes. `[Column]` placeholders are not filled in here |
| `arguments[].instanceUri` | Optional on a `propertyRef`: the instance to read from, as that instance's exact id after expansion (rule `I-B19`). `[Column]` placeholders are not filled in here, and a templated id is not checked on save: it reads nothing. Cannot name another domain |
| `validFrom` | Optional ISO 8601 time from which this strategy applies |

For a function in a library, both `functionUri` and each `parameter` address carry the
**library's** name, not the domain's.

### A different input per instance of a series

Placeholders are not filled in inside `arguments`, so put the per-instance part on the instance
as a property and bind the argument to that property with a `propertyRef` and no `instanceUri`.

| You want | The property on the instance |
|---|---|
| A constant that differs per instance (a target, a limit) | A scalar property with `{ "type": "StaticStrategy", "value": "[Target]" }` |
| Each instance to read its own other instance (each filler its own line's speed) | A property with the same range as the one being read, with `{ "type": "ReferenceStrategy", "instanceUri": "Plant.Line-[Line]", "propertyUri": "urn:atlas:ontology:packaging-plant:LineSpeed" }` |

A Reference strategy's `instanceUri` does take placeholders, and a calculation can read a
property sourced that way. The Reference property's range must match the property it reads, so
for a `TVQ` it is ranged at `TVQ` with the same pin.

## 8. Class-level defaults

A property can declare a default strategy in the ontology (`defaultConfig` on
`DefineOntologyProperties`), so every instance without its own strategy for that property gets
the calculation. Use it when the same wiring holds for every instance of the type, with the
inputs on the same instance and constants as literals.

Do not put a `propertyRef` with an `instanceUri` in a class-level default on 2.0.1: that
reference does not resolve there and the input reads as zero. Wire cross-instance inputs in the
instance map definition. This was corrected after 2.0.1.

## 9. Save rules

| Rule | Catches |
|---|---|
| `O-F1` | An empty name, or a name already taken in the domain or library |
| `O-F2` | A parameter or output type that is not a primitive or a data type in scope |
| `O-F3` | A shared parameter reused with a different type |
| `O-F4` | No output, or an empty body |
| `O-F5` | An anchor on a field that is not a date-and-time field |
| `O-F6` | A parameter name that is not a C# identifier, is a keyword, or is `anchor`; an output name with an illegal character |
| `I-A6` | A Calculated strategy without `functionUri` or `arguments` |
| `I-B9` | A `functionUri` that is not registered |
| `I-B19` | An `instanceUri` matching no expanded instance |
| `I-B22` | A `parameter` matching none of the function's parameters (warning only) |

A C# error in the body is none of these. It is reported by `CompileDomain` under
`functionErrors`, and the rest of the model still compiles.

## 10. Known limits

Seen on Atlas 2.0.1. Check the behavior before relying on a workaround on a later release.

- In an **anchored** function, a data type input that is not the anchor arrives as a list. On
  2.0.1 that list is empty on a plain or live read, and over a range it holds the input's whole
  series, not the query window, so every row sees the same list. A measurement compared with a
  second live signal (`reading` against a live `setpoint`) is therefore unreliable as an
  anchored function on 2.0.1. Prefer a function without an anchor, and where the second input is
  really a constant, pass it as a literal or a static property. This was corrected after 2.0.1:
  on a later release follow the `DefineOntologyFunctions` tool description.
- A cross-instance `propertyRef` in a class-level default does not resolve (section 8).
- A cross-instance input can need more than one compile before it reads. If it is null straight
  after the first compile, compile once more before looking for a fault.
- Calculated values are not stored anywhere, so there is nothing to backfill or to purge.

## 11. Worked example

"Show each filler's fill weight as a percentage deviation from its target weight. Fillers 1 to
4 target 500 g, fillers 5 and 6 target 750 g."

Existing: type `Filler` with `FillWeight` (ranged at `TVQ`, `Value` pinned to `xsd:double`,
bound to the historian) in the domain `packaging-plant`, and one definition `fillers` that
makes six fillers from a column `Num` with data `1-6`.

1. Two properties (`DefineOntologyProperties`): the target, a static figure per filler, and
   the result.

```json
[
  { "name": "TargetWeight", "label": "Target weight", "comment": "Target fill weight, grams.",
    "attachToTypes": ["Filler"], "range": "xsd:double" },
  { "name": "FillWeightDeviation", "label": "Fill weight deviation",
    "comment": "Fill weight against target, percent.",
    "attachToTypes": ["Filler"], "range": "TVQ",
    "fieldTypeOverrides": { "Value": "xsd:double" } }
]
```

2. The function (`DefineOntologyFunctions`): `DeviationFromSetpoint`, as in the skill's step 3.

3. The wiring (`UpdateInstanceMapDefinitions` on `fillers`). The target differs per filler, and
   placeholders are not filled in inside `arguments`, so the target is a static property fed by
   a column and the function reads it with a `propertyRef`. `map` and `properties` are replaced
   whole, so both are sent complete:

```json
{
  "id": "fillers",
  "map": [
    { "name": "Num", "data": "1-6" },
    { "name": "Target", "data": "500*4,750*2" }
  ],
  "properties": {
    "urn:atlas:ontology:packaging-plant:FillWeight": [
      { "type": "BoundStrategy", "bindingPath": "<existing path, unchanged>" }
    ],
    "urn:atlas:ontology:packaging-plant:TargetWeight": [
      { "type": "StaticStrategy", "value": "[Target]" }
    ],
    "urn:atlas:ontology:packaging-plant:FillWeightDeviation": [
      { "type": "CalculatedStrategy",
        "functionUri": "urn:atlas:ontology:packaging-plant:DeviationFromSetpoint",
        "arguments": [
          { "type": "propertyRef",
            "parameter": "urn:atlas:ontology:packaging-plant:param/reading",
            "propertyUri": "urn:atlas:ontology:packaging-plant:FillWeight" },
          { "type": "propertyRef",
            "parameter": "urn:atlas:ontology:packaging-plant:param/setpoint",
            "propertyUri": "urn:atlas:ontology:packaging-plant:TargetWeight" }
        ] }
    ]
  }
}
```

4. `CompileDomain`, check `functionErrors` is absent, then:

```cypher
MATCH (f:Filler)
RETURN f.Label AS Filler, f.FillWeight.Value AS Weight, f.FillWeightDeviation.Value AS DeviationPct
ORDER BY Filler
```

   A filler at 505 g with a 500 g target must read 1.0. Check one row by hand.
