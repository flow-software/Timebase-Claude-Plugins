---
name: manage-tags
description: Create datasets and add or edit tags in the Timebase Historian - a new dataset with its retention, new tags with their data type, description and units, or changes to an existing tag's details or a dataset's retention. Use when the user wants to create or set up a dataset, add tags, define units or states for a tag, fix a tag's description or data type, or change how long a dataset keeps history. Needs a user signed in as a Pulse administrator.
---

# Create datasets and tags in the Historian

Set up where data will live: datasets, and the tags inside them. Every tool here changes the
Historian and none can be undone, so nothing is created or changed before the user has seen
exactly what and said yes.

Historian tools are MCP tools named as written here; the server prefix depends on how the
connection was added. The Historian's own guides are available through `GetSkill`
(`historian_dataset_concept`, `historian_tag_concept`, `historian_json_input_formats`). Read
`historian_json_input_formats` before the first call here, and prefer the guides where they
differ from this file.

## Step 1: can this session write?

Look for `CreateDataset` and `AddTagsToDataset` among the Historian tools (search for them by
name if tools are deferred).

- **They are there:** the user is signed in as a Pulse administrator. Go on.
- **They are not there, but `GetAllDatasets` is:** the user is signed in without the
  administrator role. The Historian hides the write tools from them, and a call by name is
  refused. Say so and stop. Do not look for another way: making someone an administrator is the
  site's decision.
- **No Historian tools at all:** use the `connect` skill.

## Step 2: look first

Never create from a name alone. Names are case-sensitive, and a near miss is a different
dataset or tag.

1. `GetAllDatasets` to see what exists. If the user's dataset is there under a slightly
   different spelling, ask which they mean.
2. For tags, `GetTags` on the dataset with `contains` set to part of each name, to see whether
   the tag already exists and how the site names its tags. A new dataset has no tags of its
   own yet: look at another dataset for the pattern.
3. `GetTags` also lists a **System** group, tags the Historian keeps about itself. They are not
   the site's tags and are not counted in `GetAllDatasets`. Do not copy their names or types.

## Step 3: settle the names

Names are permanent: there is no tool to rename a dataset or a tag. Use the `tag-naming` skill
to settle them before anything else.

- **The site already has a convention:** follow it exactly, and say which existing tags you
  took it from.
- **It has none, or this is the first dataset:** propose one based on the ISA conventions,
  the ISA-95 equipment hierarchy for where and ISA-5.1 instrument identification or a plain
  meaning for what, with example names built from the user's own equipment. Get the pattern
  agreed before proposing the list of names.
- **The user gives exact names:** use them as given. If they break the site's own pattern,
  point that out once and then do as asked.

Avoid `/` and spaces in new tag names. A dataset name allows only letters, digits, spaces,
underscores and hyphens.

## Step 4: settle the details with the user

**A dataset** needs:

| Detail | What it is |
|---|---|
| Name | Letters, digits, spaces, underscores and hyphens only. It cannot be renamed here |
| Purge age, in days | How long history is kept. Older data is removed for good |
| Purge size, in GB | How large the dataset may grow before the oldest data is removed |

Ask for the retention. Do not invent it: it decides how much history the site keeps.

**A tag** needs a name and a data type, and should have a description and units:

| Field | JSON key | Notes |
|---|---|---|
| Name | `n` | Case-sensitive. As settled in Step 3, such as `Filler1.Speed` or `Line1.Filler1.FIC-101.PV` |
| Data type | `t` | Exactly one of `System.Double`, `System.Int32`, `System.Int64`, `System.Boolean`, `System.String`. Anything else is refused |
| Description | `d` | What it measures, in plain words. Always give one for a coded name, so the next person can read it |
| Units | `u` | A JSON object. For a measurement, one entry: `{"1":"rpm"}`. For a state tag, one entry per state: `{"0":"Stopped","1":"Running","2":"Faulted"}` |
| Format | `f` | How the value is displayed, such as `0.0` |
| Fields | `fl` | Free key and value details, a JSON object such as `{"Area":"Mixing"}` |

Choose the data type from what the value is, and ask when it is not obvious: a count is
`System.Int32`, a measurement `System.Double`, on or off `System.Boolean`, a numbered state
`System.Int32` with the states in the units. Existing tags may show other types, such as
`System.Int16`, that came from a collector. New tags made here use the five above.

Leave out format and fields unless the user asks for them. A dataset's late-data settings are
shown by `GetDatasetByName` and cannot be set with these tools.

## Step 5: show the plan and wait for a yes

List exactly what will be created or changed: the dataset with its retention, and each tag with
its type, description and units. For a change to an existing tag, show before and after. Wait
for the user to agree. An instruction to "set up the tags" earlier in the conversation is not
agreement to a plan they have not seen.

Claude Code also asks the user to confirm each of these tools as it is called, even when the
tool is allowed by a permission rule. That prompt is the Historian's, and it cannot be switched
off. It does not replace the plan: the plan is where the user sees the whole change at once.
In a run with nobody to answer, such as a scheduled one, these tools are denied. Say so, and do
not look for another way.

## Step 6: make the change

**Create a dataset:** `CreateDataset(name, purgeAge, purgeSize)`.

**Add tags:** one `AddTagsToDataset` call with every new tag.

```
AddTagsToDataset(
  datasetName: "Mixing",
  tagsJson: "[{\"n\":\"Mixer1.Speed\",\"t\":\"System.Double\",\"d\":\"Mixer 1 speed\",\"u\":{\"1\":\"rpm\"},\"f\":\"0.0\"},
              {\"n\":\"Mixer1.Running\",\"t\":\"System.Boolean\",\"d\":\"Mixer 1 running\"}]")
```

- It adds **new** tags only. If any name already exists the whole call is refused and nothing
  is added. Take those names out and add the rest; change the existing ones with
  `UpdateTagInDataset`.
- The dataset must exist first.

**Change one tag:** `UpdateTagInDataset(datasetName, tagName, ...)` with only what is changing:
`newDescription`, `newFormat`, `uomJson`, `fieldsJson`, `newDataType`. What you leave out is
kept. Giving `uomJson` or `fieldsJson` replaces that whole object, so include the entries that
should stay.

**Change a dataset's retention:** `UpdateDataset(datasetName, newPurgeAge, newPurgeSize)`.

> **Lowering the purge age or size deletes history.** Data older or larger than the new limit
> is removed and cannot be recovered. Say this in plain words, with the dataset's current
> setting and how much history it holds (`GetDatasetByName`), and get an explicit yes for that
> specific change before calling.

Changing a tag's data type does not convert the values already stored. Warn the user before
changing the type of a tag that holds history.

## Step 7: read it back

Do not report success from the tool's answer alone.

- After `CreateDataset`: `GetDatasetByName` and confirm the retention.
- After adding or changing tags: `GetTags` with `contains`, and compare each tag's type,
  description and units with the plan.

Report what is now there, and anything that differs from the plan.

## When a call is refused

The answer begins `ERROR:` and says why. The common ones:

| Refusal | What to do |
|---|---|
| A dataset with that name already exists | Use it, or choose another name. Ask the user |
| An invalid name | Use only letters, digits, spaces, underscores and hyphens |
| These tags already exist | Remove them from the list, or change them with `UpdateTagInDataset` |
| Not a data type the Historian stores | Use one of the five listed above |
| The dataset could not be found | Check the exact name with `GetAllDatasets`. Names are case-sensitive |
| `MCPTool requires permission`, with no `ERROR:` | Claude Code could not ask a person to confirm, because the run is unattended. This is the client's denial, not the Historian's, and agreeing in the message does not get past it | Run it in an interactive session and approve the prompt |

## What this cannot do

- **Delete or rename.** There is no tool to delete or rename a dataset or a tag. That is done
  in the Historian's own interface.
- **Undo.** A change stays. To reverse one, make the opposite change.
- **Write values.** Use the `write-values` skill.
