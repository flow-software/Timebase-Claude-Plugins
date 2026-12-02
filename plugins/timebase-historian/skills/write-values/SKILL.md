---
name: write-values
description: Write time-series values into existing tags in the Timebase Historian - manual readings, lab results, values from a file or a calculation, or test data. Use when the user wants to enter, load, import or record values against tags, add a reading for a time, or load a set of points from a table or CSV. Needs a user signed in as a Pulse administrator.
---

# Write values to the Historian

Put values into tags that already exist. A write cannot be undone and there is no tool to
delete a value, so nothing is written before the user has seen exactly what and said yes, and
every write is read back afterwards.

Historian tools are MCP tools named as written here; the server prefix depends on how the
connection was added. The Historian's own guides are available through `GetSkill`
(`historian_tvq_concept`, `historian_json_input_formats`). Read `historian_json_input_formats`
before the first write, and prefer the guides where they differ from this file.

## Step 1: can this session write?

Look for `WriteDataToTag` among the Historian tools (search by name if tools are deferred).

- **It is there:** the user is signed in as a Pulse administrator. Go on.
- **It is not there, but `GetAllDatasets` is:** the user is signed in without the administrator
  role. The Historian hides the write tools from them. Say so and stop.
- **No Historian tools at all:** use the `connect` skill.

## Step 2: confirm the target exists

Use `GetAllDatasets` for the exact dataset name and `GetTags` with `contains` for the exact tag
names. Names are case-sensitive. For each tag, note:

- its **data type**, because every value must match it;
- its **latest point** (`last`), because a point older than it is late data and is handled
  differently. A tag with no `last` has no data yet.

If a tag does not exist, stop and offer the `manage-tags` skill. Do not write to a name that is
not there: the Historian refuses it.

## Step 3: build the points

Each point is a timestamp, a value and a quality.

| Part | JSON key | Rule |
|---|---|---|
| Timestamp | `t` | ISO 8601 **with a zone**: end with `Z` for UTC, or an offset such as `+02:00`. A timestamp with no zone is refused |
| Value | `v` | Must match the tag's data type: a number for `System.Double`, `System.Int32` and `System.Int64`, `true` or `false` for `System.Boolean`, text in quotes for `System.String` |
| Quality | `q` | `192` for a good reading. Use `0` for a known bad one. Ask before using anything else |

Five rules decide whether a point is stored, and how:

1. **A point newer than the tag's latest point is stored at once.** Give points oldest first.
2. **A point older than the tag's latest point is late data.** The Historian stores it when it
   is within the dataset's late-data age, which `GetDatasetByName` shows in days. It does not
   appear at once: allow about a minute before reading it back. It reads back with quality
   `193`, not the `192` you sent, which marks it as late. Older than the late-data age, or older
   than the dataset's purge age, it is dropped.
3. **A point at a timestamp that already holds a value does not replace it.** The tool still
   answers that it was written. There is no way to correct a stored value through these tools:
   say so if that is what the user is asking for.
4. **Never a future time.** A future-dated point is stored, and then sits ahead of every real
   reading. Check each timestamp against the current time before writing. If you cannot read a
   clock in this session, the `last` timestamp of a System tag in `GetTags` is close to now.
5. **The right type.** A value of the wrong type, such as text in a number tag, is stored as an
   empty value with good quality. It is not refused. Check every value against the tag's type
   yourself.
**The user's time zone.** A time the user gives without a zone is in their local time. Ask
for the zone if you do not know it, convert to UTC or add the offset, and show the converted
times in the plan.

A value equal to the one before it may not be stored as a new point, because the Historian
keeps changes. That is expected: the earlier value is still in force.

## Step 4: show the plan and wait for a yes

Show the dataset, each tag, how many points, the first and last timestamps in both the user's
time and UTC, and a sample of the values. For more than a handful of points, show the first few
and the last few, and the total. Say which points are late data, and which would land on a
timestamp that already holds a value and so will not be stored. Wait for the user to agree to
this plan.

Claude Code also asks the user to confirm each write as it is called, even when the tool is
allowed by a permission rule. That prompt is the Historian's, and it cannot be switched off. In
a run with nobody to answer, such as a scheduled one, the write tools are denied. Say so, and
do not look for another way.

## Step 5: write

**One tag:** `WriteDataToTag(datasetName, tagName, tvqsJson)`.

```
WriteDataToTag(
  datasetName: "Mixing",
  tagName: "Mixer1.Speed",
  tvqsJson: "[{\"t\":\"2026-12-02T10:00:00Z\",\"v\":120.5,\"q\":192},
              {\"t\":\"2026-12-02T10:01:00Z\",\"v\":121.0,\"q\":192}]")
```

**Several tags in one dataset:** `WriteDataToMultipleTags(datasetName, dataJson)`, where
`dataJson` maps each tag name to its array of points. If any tag in it does not exist, nothing
is written for any of them.

For a large load, write in batches of a few hundred points and read each batch back before the
next, so a problem is found early. Tell the user it is being done in batches.

## Step 6: read it back, every time

The tool's answer is not proof. `WriteDataToTag` says "Wrote 5 value(s)" for five points sent,
including one at a timestamp that already held a value and was not stored.
`WriteDataToMultipleTags` gives no point count, only the number of tags.

1. **Read the warning.** An answer ending `WARNING: N value(s) were dropped by write policy`
   lists why: `clock skew` (seen for a point at the same time as the tag's latest point),
   `past purge point` (older than the dataset keeps), `past late-data window`. Those points are not in the
   Historian.
2. **Read the data.** `GetDataForMultipleTags` over the range you wrote, with a start time.
   **If any point was late data, wait about a minute first**: a read straight after the write
   does not show it yet, and reporting it as missing would be wrong. If it is still absent
   after a minute, read once more before concluding anything.
   Compare the timestamps and values with what you sent. A read returns at most 100 points per
   tag, so read a long load back in slices.
3. **Report what is there**, not what was sent: how many points landed, the first and last, and
   every point that is missing or came back empty, with the likely reason from the rules above.

When comparing, allow for how values read back: late points come back with quality `193`,
`true` and `false` come back as `1` and `0`,
and a first line dated in year `0001` with an empty value is not one of your points. It means
the tag had no value before the range you read.

If points are still missing after waiting, do not simply send them again. Work out which rule
applies, tell the user, and agree what to do.

## When a call is refused

The answer begins `ERROR:` and nothing was written.

| Refusal | What to do |
|---|---|
| The dataset could not be found | Check the exact name with `GetAllDatasets` |
| No such tag in dataset | Check the exact name with `GetTags`, or add the tag with `manage-tags` |
| The timestamp has no time zone | Add `Z` or an offset to every timestamp |
| Not valid JSON | Fix the JSON. `tvqsJson` is an array; `dataJson` is an object of arrays |
| `MCPTool requires permission`, with no `ERROR:` | Claude Code could not ask a person to confirm, because the run is unattended. This is the client's denial, not the Historian's, and agreeing in the message does not get past it | Run it in an interactive session and approve the prompt |

## What this cannot do

- **Delete or correct a stored value.** There is no delete, and a second write at the same
  timestamp does not replace the first.
- **Backfill beyond the late-data age.** Older points are dropped.
- **Create the tag or the dataset.** Use the `manage-tags` skill first.
- **Undo.** What is written stays until the dataset's retention removes it.
