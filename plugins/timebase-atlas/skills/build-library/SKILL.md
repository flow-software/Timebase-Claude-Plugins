---
name: build-library
description: Create or extend a shared Timebase Atlas library - reusable entity types, properties, data types, enumerations, relationships and functions that several domains import. Use when the user wants a company or site-standards library, wants to move types out of a domain so other domains can reuse them, asks which shipped library (atlas-common, isa95-equipment, isa88, packml) to build on, or hits Library.MissingImport or a library dependency problem.
---

# Build an Atlas library

A library is a collection of shared type definitions that any number of domains import. It holds
types only: no instances, nothing to compile, no graph of its own. It becomes useful when a
domain imports it.

The process is the `build-domain` process with the `*Library*` tool family and two extra
concerns: what belongs in a library at all, and its dependencies. Atlas tools are MCP tools named
as written here; the server prefix in this session is whatever the user chose. If the write tools
are missing, use the `connect` skill: library writes need the Pulse Administrator role.

## Step 1: should this be a library?

| Put it in a library when | Keep it in the domain when |
|---|---|
| More than one domain will use the type | Only this domain needs it |
| It describes a kind of thing (`CentrifugalPump`) | It names one site, line or building |
| A second site would want all of it | It encodes local naming or layout |

One site-specific type in a shared library is what stops it being shareable. If the answer is
"domain", use `build-domain` instead.

## Step 2: settle the branch

Libraries are per branch: a type added on one branch exists only there until it is merged, and
no MCP tool lists branches. Ask the user which Atlas branch to work on before the first write and
pass that `branch` on every call. A call without it acts on the checked-out branch.

## Step 3: inspect what exists

1. `ListLibraries` - what is on this branch. `atlas-core` is the only library a fresh install
   holds and it is read only. Everything else, `atlas-common` included, is there only if someone
   imported it.
2. For each relevant library: `ListLibraryNodes`, `ListLibraryProperties`,
   `ListLibraryRelationships`, `ListLibraryDataTypes`, `ListLibraryEnumTypes`.
3. `GetLibraryNode` on a candidate base type to confirm its properties and parent chain before
   deriving from it.
4. For an existing target library: `GetLibraryImports`.

What the shipped libraries contain, and which to build on, is in
[references/standard-libraries.md](references/standard-libraries.md). A shipped library that is
not on the branch must be imported by the user in the Atlas web interface (**Libraries**, then
**Import**); there is no MCP tool that installs an example library.

Reuse order: use a library type that already exists; derive from one when the new type is a more
specific kind of it; only then define a new root.

## Step 4: plan and get approval

Delegate the design to the `architect` agent with the brief, the library name, the
branch, and the words "library plan". The modelling rules are the same as for a domain; see the
`build-domain` skill's `references/modelling-rules.md`. Library-specific points:

- **Dependencies.** A library can only reference types from libraries it imports: as a base type,
  a relationship endpoint or base, a property range, or an attachment target. The plan lists
  every such library.
- **No cycles.** If two libraries each want a type from the other, factor the shared part into a
  third. An import that would create a cycle is refused.
- **Layering.** Framework (`atlas-core`), then common vocabulary (`atlas-common`), then standards
  (`isa95-*`, `isa88-*`), then company-wide types, then the domain. A lower layer never imports a
  higher one.
- **Size.** Every type a domain imports counts toward the site's licensed type limit. Prefer
  several focused libraries over one catch-all so a domain imports only what it models.
- **Labels and comments on everything.** They appear in the interface for every domain that
  imports the library.
- **Leave open what consumers must decide.** A library `TVQ` property whose value type differs
  per consumer can stay open; a domain pins it on its own type without editing the library.

Present the plan and wait for approval. Nothing is written before that.

## Step 5: build

Delegate to the `builder` agent with the approved plan, the library name and the branch,
or run the calls yourself in this order:

1. `CreateLibrary` with `name`, `description` and `dependencies` (every library the plan
   references). For an existing library, `AddLibraryImport` for each missing one.
2. `DefineLibraryNodes` - one array, parents before children.
3. `DefineLibraryEnumTypes` - any enumerations the properties will bind.
4. `DefineLibraryProperties` - properties with scalar or already-existing data type ranges,
   including the field properties of new data types.
5. `DefineLibraryDataTypes` - each with its `fields` in order and its `timeAxisField`.
6. `DefineLibraryProperties` again - properties ranged at the data types from step 5.
7. `DefineLibraryRelationships` - a parent before the relationships that specialise it; edge
   properties must already exist.
8. `DefineLibraryFunctions` - if the plan has calculations.

Every tool takes an array and is all-or-nothing: one rejected item means nothing in that call was
written and the error names the item by array index. Fix that item and resend the whole array.

A call rejected with `Library.MissingImport` means the library references a type from a library
it does not import. Run `AddLibraryImport`, then resend the same array unchanged.

## Step 6: verify

`ListLibraryNodes`, `ListLibraryProperties`, `ListLibraryDataTypes`, `ListLibraryEnumTypes` and
`ListLibraryRelationships`, compared against the plan: base types, ranges, field order, time
axis, endpoints.

A library cannot be compiled or queried on its own. To prove it, import it into a domain
(`AddDomainImport`), derive or instantiate one type, run `CompileDomain` and query the result.
Offer this; do not create a scratch domain without asking.

## Changing a library later

- `UpdateLibrary*` tools are partial merges for most fields, but list fields are full
  replacements: `properties` on a type, `attachToTypes` on a property, `fields` on a data type,
  `members` on an enumeration. Read the current value with the matching `Get*` tool first.
- `UpdateLibraryDataTypes` and `UpdateLibraryEnumTypes` also replace `label` and `comment`:
  omitting either clears it.
- Local names cannot be changed. A rename is a new type plus a removal.
- Every domain that imports the library needs a recompile to pick up a change.
- `RemoveLibrary*` and `DeleteLibrary` are permanent and are blocked while something still
  references the target. Never run them unless the user asked for that removal explicitly, and
  never remove references in other domains or libraries to "unblock" a delete without asking.
- `RemoveLibraryImport` is blocked while the library still references a type of the imported
  library.
