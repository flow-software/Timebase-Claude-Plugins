# Changelog

## timebase-historian

### 0.2.4 (preview)

- Adds privacy policy, documentation and support links for the plugin's directory listing, and a
  README section on where your data goes. No change in behavior.

### 0.2.3 (preview)

- Adds the Timebase icon for the plugin's directory listing. No change in behavior.

### 0.2.2 (preview)

- US English throughout. No change in behavior.
- `find-tags` points to the `timebase-atlas` plugin's `bind-historian-tags` skill for putting
  tags on Atlas instances.

### 0.2.1 (preview)

- `tag-naming` reads and checks ISA-5.1 tags in more depth: prefixes and suffixes, parsing by
  position, which variable a loop is named for, safety and on/off letters, open, close, run
  and stop modifiers, loop numbering methods, a checklist for new instrument codes, and a list
  of points where published sources disagree.

### 0.2.0 (preview)

- New skills for a Pulse administrator: `manage-tags` (create datasets, add and edit tags)
  and `write-values` (write values to existing tags).
- `connect` explains read versus administrator access.
- A user without the administrator role still gets the read skills only: the Historian hides
  the write tools from them.
- New skill `tag-naming`: reads tag names written as ISA-5.1 instrument codes and ISA-95 or
  ISA-88 equipment paths, and proposes names for new tags. `find-tags`, `analyze-history` and
  `manage-tags` use it. The site's own convention always comes first.
- Every write asks you to confirm in Claude Code, and an unattended run cannot write.

### 0.1.0 (preview)

First version.

- A bundled connection to the Historian MCP server: enter the Historian address, sign in to
  Pulse in the browser. No client secret. Needs Historian and Pulse 2.0.2 or later, and a Pulse
  client named `Claude` set to **User access only** with `Historian` in its audiences.
- Skills: `connect`, `find-tags`, `analyze-history`.
- Read only in this version.

| Plugin | Historian and Pulse |
|---|---|
| 0.1.0 | 2.0.2 or later |

## timebase-atlas

### 0.2.2 (preview)

- Adds privacy policy, documentation and support links for the plugin's directory listing, and a
  README section on where your data goes. No change in behavior.

### 0.2.1 (preview)

- Adds the Timebase icon for the plugin's directory listing. No change in behavior.

### 0.2.0 (preview)

- New skill `calculate-properties`: write a function with a C# body, wire it to a property with
  a Calculated strategy, compile and check the result. Covers `TVQ` inputs and outputs, per
  instance constants, anchored functions, changing and removing functions, and what to check
  when a calculated property reads blank or zero.
- New skill `bind-historian-tags`: find Historian tags, match them to instances and properties,
  build one binding path per series, check ranges and pins, and verify the values against the
  Historian.
- New agent `reviewer`: checks a plan against what exists before a change, checks a build
  against its plan afterward, or audits an existing domain. It reports and changes nothing.
- `architect`, the plan format and `builder` now plan and build functions and the properties
  that hold their results. `domain-analyst` and the interview collect calculated values.
- `query-atlas` reference: the complete list of built-in functions, the supported operators and
  predicates, list comprehensions, querying types with `IS TYPE`, proxy nodes and
  `FollowProxyNode` for relationships that end in another domain, integer division, case
  sensitive text matching, the default lookback of an `UNWIND` without a window, and the need
  to put the declaring type on the node when reading history.
- `map-instances` reference: relationship ends and Reference strategies in another domain
  (`sourceDomain`, `targetDomain`, `sourceBranch`, `targetBranch`, `domain`, `branch`), and how
  Calculated arguments are joined to function parameters.
- US English throughout. The `build-domain` rules reference is renamed to
  `references/modeling-rules.md`.

### 0.1.0 (preview)

First version.

- A bundled connection to the Atlas MCP server: enter the Atlas address, sign in to Pulse in
  the browser. No client secret. Needs Atlas and Pulse 2.0.2 or later, and a Pulse client named
  `Claude` set to **User access only**.
- Skills: `connect`, `build-domain`, `build-library`, `map-instances`, `query-atlas`,
  `explain-model`.
- Agents: `domain-analyst`, `architect`, `builder`.

| Plugin | Atlas and Pulse |
|---|---|
| 0.2.0 | As 0.1.0. Relationships to another domain need an Atlas release that has them |
| 0.1.0 | 2.0.2 or later for the bundled connection. On 2.0.0 and 2.0.1 the skills and agents work over a connection you add by hand; see the plugin README |
