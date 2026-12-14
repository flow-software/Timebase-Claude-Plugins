---
name: calculate-properties
description: Add calculated properties to a Timebase Atlas domain or library - write a function (a typed signature with a C# body), wire it to a property with a Calculated strategy in an instance map, compile, and check the result. Use when the user wants a KPI, efficiency, deviation, unit conversion, threshold flag, rate or any value Atlas should work out from other properties, wants to change or remove an Atlas function, or reports a calculated property that is blank, zero, not updating, or failing to compile.
---

# Calculated properties in Atlas

A calculated property is a property whose value Atlas works out from other properties. It has
two halves, in two places:

| Half | What it is | Where it lives | Tools |
|---|---|---|---|
| The **function** | A named, typed signature and a C# body | The ontology of a domain or a library | `DefineOntologyFunctions`, `DefineLibraryFunctions` |
| The **Calculated strategy** | Which function a property calls, and what each parameter reads | An instance map definition | `AddInstanceMapDefinitions`, `UpdateInstanceMapDefinitions` |

Write the function once; wire it once per property, per definition. Nothing is calculated until
both halves exist and the domain has been compiled.

Atlas tools are MCP tools named as written here; the server prefix in this session is whatever
the user chose. Writing needs the Pulse Administrator role; if the write tools are missing, use
the `connect` skill. The full field reference, the C# rules and a worked example are in
[references/functions.md](references/functions.md). Read it before writing a function body.

The functions built into the query language (`avg`, `round`, `relative`) are a different thing:
see the `query-atlas` skill. A one-off question ("what was the average last week") is a query,
not a calculated property. Make a calculated property when the value should exist on the
instance for everyone, live and over history.

## Step 1: settle the branch and look at what exists

1. Ask which Atlas branch to work on and pass it as `branch` on every call.
2. `ListOntologyFunctions` on the domain, and `ListLibraryFunctions` on each imported library
   (`GetDomainImports`). **Reuse a function that already does the job.** A library function is
   usable from every domain that imports the library.
3. `GetOntologyFunction` (or `GetLibraryFunction`) on a candidate shows its parameters, output
   and body. The list tools leave the body out.
4. `GetOntologyNode` on the type that will carry the result, and `GetOntologyProperty` on each
   input property: you need each input's **range** and the full address of every property.

## Step 2: design it with the user

Settle these before writing anything, and show them to the user as a short plan:

- **Inputs.** Which properties, on which instance. The same instance, or another one (a line
  KPI reading values off its machines)?
- **Constants.** A limit, setpoint or factor that is the same for every instance of a
  definition is a literal argument, so one function serves many thresholds. One that differs
  per instance (a target weight per filler) is a static property on the instance, read like any
  other input.
- **Output.** One value. What should it be when an input is missing or bad quality?
- **Scope.** Specific to this domain, or reusable? A general formula (percent of, deviation from
  setpoint, unit conversion) belongs in a library the site owns, if there is one.
- **Types.** This decides whether it works at all:

| The input property ranges at | Declare the parameter as | Declare the output as | The result property ranges at |
|---|---|---|---|
| `TVQ` (anything bound to a historian or other live source) | `TVQ`, by its full address | `TVQ` | `TVQ`, with `Value` pinned |
| A scalar (`xsd:double`, a nameplate figure) | The same `xsd:` type | An `xsd:` type | The same `xsd:` type |

  **A calculation that reads a `TVQ` is `TVQ` end to end**: the parameter, the output and the
  result property. Literal thresholds stay `xsd:double`. A `TVQ` parameter gives the body the
  reading's timestamp and quality, so the result carries the right time and the body can react
  to bad quality. Do not put an enumeration on a `TVQ`-ranged property.

If the result property does not exist yet, plan it too: it is an ordinary property attached to
the type (`build-domain` or `DefineOntologyProperties`), ranged as the table says. Its name must
differ from the function's name: every element of a domain or library shares one namespace.

## Step 3: write the function

One `DefineOntologyFunctions` (or `DefineLibraryFunctions`) call with an array, even for one
function. The call is all-or-nothing and the error names the failing item by its array index.

```json
{
  "name": "DeviationFromSetpoint",
  "label": "Deviation from setpoint",
  "comment": "Reading minus setpoint, as a percentage of the setpoint.",
  "parameters": [
    { "name": "reading",  "type": "urn:atlas:ontology:atlas-common:TVQ" },
    { "name": "setpoint", "type": "xsd:double" }
  ],
  "outputName": "deviation",
  "outputType": "urn:atlas:ontology:atlas-common:TVQ",
  "implementationBody": "if (reading.Value == null || setpoint == 0) return new TVQ(reading.Timestamp, null, 0);\ndouble v = System.Convert.ToDouble(reading.Value);\nreturn new TVQ(reading.Timestamp, (v - setpoint) * 100.0 / setpoint, reading.Quality);"
}
```

The rules that are easy to get wrong:

- **The body is C# statements and must end in `return`.** No method signature, no braces around
  it. A bare expression (`a * b`) does not compile.
- **A data type is named by its full address** (`urn:atlas:ontology:atlas-common:TVQ`). The
  prefixed form a property range accepts (`atlas-common:TVQ`) is refused here. A bare local name
  resolves only inside the function's own domain or library.
- **Use `xsd:double` for decimals**, never `xsd:decimal`.
- **Parameter names are C# identifiers**: letters, digits and `_`, not a C# keyword, and not
  `anchor`. The output name may also use `-`.
- **Handle null.** `.Value` on a `TVQ` is untyped and can be null before the first sample:
  check it, then convert with `System.Convert.ToDouble`.
- **Names are permanent.** A function's `name` cannot be changed after it is created.

A save checks the signature, not that the C# works. A body with a C# error is saved without
complaint and shows up only at `CompileDomain`, under `functionErrors` (step 5). Fix it with
`UpdateOntologyFunctions`; do not create the function again. Line numbers in the diagnostics
count from the first line of the body.

## Step 4: wire it to the property

In the instance map definition for the instances that should carry the result, add a
`CalculatedStrategy` under the result property's full address. Read the definition first with
`GetInstanceMapDefinition`: `UpdateInstanceMapDefinitions` replaces `properties` whole, so send
every property the definition already has plus the new one.

```json
"urn:atlas:ontology:packaging-plant:FillWeightDeviation": [
  {
    "type": "CalculatedStrategy",
    "functionUri": "urn:atlas:ontology:packaging-plant:DeviationFromSetpoint",
    "arguments": [
      { "type": "propertyRef",
        "parameter": "urn:atlas:ontology:packaging-plant:param/reading",
        "propertyUri": "urn:atlas:ontology:packaging-plant:FillWeight" },
      { "type": "literal",
        "parameter": "urn:atlas:ontology:packaging-plant:param/setpoint",
        "value": "500" }
    ]
  }
]
```

- **`parameter` joins an argument to a function parameter.** Its address is
  `urn:atlas:ontology:{the function's domain or library}:param/{name}`. Position is not used,
  so list an argument for every parameter.
- **A `parameter` that matches nothing is not an error.** That input reads as zero or empty and
  the calculation quietly returns a wrong number. Copy the names from `GetOntologyFunction`.
- **Another instance's property:** add `instanceUri` to the `propertyRef`, as that instance's
  exact id. It cannot name an instance in another domain.
- **`[Column]` placeholders are not filled in inside `arguments`.** A literal `value` and an
  `instanceUri` are taken as written, for every instance the definition makes. So in a series
  definition every instance reads the same other instance, and a constant that differs per
  instance cannot be a literal: make it a static property (`StaticStrategy` with `[Column]`)
  and bind it with a `propertyRef`.
- **Each instance reading its own other instance** (each filler reading a value off its own
  line) works through a Reference property, because a Reference strategy's `instanceUri` does
  take placeholders. Give the type a property with the same range as the one to read, source it
  in the definition with a `ReferenceStrategy` (`"instanceUri": "Plant.Line-[Line]"`,
  `propertyUri` the line's property), and bind the argument to that new property with a plain
  `propertyRef` and no `instanceUri`. Do not split the series into single definitions for this.
- **A function with no parameters** still needs `"arguments": []`.
- One definition wires the whole series: every instance it expands to gets the calculation.
- A calculated property may read another calculated property. A cycle is reported at compile.

Use `map-instances` for everything else about the definition.

## Step 5: compile and check

1. `CompileDomain`. Read the **whole** result. A function whose body does not compile does not
   stop the compile: the model is built, the compile succeeds, and the function is listed with
   its diagnostics under function errors. Every property wired to it then reads null.
2. Read the result next to its inputs:

```cypher
MATCH (f:Filler)
RETURN f.Label AS Filler, f.FillWeight.Value AS Input,
       f.FillWeightDeviation.Value AS Result, f.FillWeightDeviation.Quality AS Quality
LIMIT 10
```

3. Check the arithmetic on one row by hand. A plausible-looking number is not a checked one.
4. Read it over a window too, because that is a separate path (put the type that declares the
   property on the node):

```cypher
MATCH (f:Filler) UNWIND f.FillWeightDeviation AS d
WITH f, d WHERE d.Timestamp >= relative('-1h')
RETURN f.Label AS Filler, count(d) AS N, min(d.Value) AS Min, max(d.Value) AS Max
```

5. Report: the function and where it lives, the properties wired, the definitions changed, the
   compile result including any function errors, and the rows you checked.

## How a calculation behaves

Tell the user these when they matter; each one is a common surprise.

- **Nothing is stored.** A calculated value is computed when it is read. Over a time range it is
  computed from the inputs' history, so a calculation added today works over past data as far
  back as its inputs go, and no further.
- **Live, it waits for the slowest input.** A new result is released when every input has
  advanced. The other inputs are read at their latest value; they are not resampled onto a
  shared set of timestamps.
- **Quality is the body's decision.** A bad-quality input is still passed in and a result still
  comes out. To react to quality, take `TVQ` parameters and branch on `.Quality` (192 is good).
- **Changing a function needs a recompile**, and so does changing the wiring.

## When it is wrong

| Symptom | Likely cause | Check |
|---|---|---|
| Blank (null) after a clean compile | The function body did not compile and was set aside | The compile result's function errors; fix the body, compile again |
| `0` (or a constant) on every instance | A `parameter` key matches none of the function's parameters | Compare each argument with `GetOntologyFunction`; rule `I-B22` reports it as a warning |
| Null on a plain read, values over a window | An anchored function with more than one input | Read it with `UNWIND` and a window |
| Does not update | One input is not receiving values | Read each input's `.Timestamp` |
| A value that is a date or a huge number | The result or an input is a scalar property where a `TVQ` is needed | Step 2's table; fix the range in the ontology |
| `... function URI ... is not registered` on save | Misspelled `functionUri`, or the function is in a library the domain does not import | The address is `urn:atlas:ontology:{scope}:{Name}`; `GetDomainImports` |
| `... does not match any expanded instance id` | `instanceUri` names an instance that does not exist after expansion | Compare with the target definition's `instanceId` template and columns |
| A function already exists | The name is taken, possibly by a type or a property | Choose another name |
| Two functions set aside with a "signature collision" | Names that differ only by `-` and `_` | Rename one |
| Compile error on a body that looks right | It is an expression, not a statement | End with `return ...;` |
| `Circular dependency detected` | Calculated properties that read each other | Break the cycle named in the message |

More in the reference, including changing and removing functions.

## Rules

- Plan first and get the user's approval before any write.
- Never invent a formula, a limit or a setpoint. Ask, and say which constants you were given.
- Never remove a function or a property unless the user asked for that removal.
- Do not report a calculation as working until you have read a value from it and checked it.
