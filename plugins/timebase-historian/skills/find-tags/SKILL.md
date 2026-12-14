---
name: find-tags
description: Find datasets and tags in the Timebase Historian and say what they hold - which datasets exist, which tags are in one, what a tag measures, its units and its latest value. Use when the user asks what data the Historian has, which tag holds a measurement, what is being collected for a machine or area, what a tag's current or last value is, or names a tag loosely and the exact name is needed before reading its history.
---

# Find datasets and tags in the Historian

Answer "what is there" before anything reads history. This skill only reads, and every tool it
uses is available to any signed-in user. To create a dataset or a tag, use the `manage-tags`
skill.

Historian tools are MCP tools named as written here; the server prefix depends on how the
connection was added. If none are available, use the `connect` skill. The Historian's own short
guides are available through `GetSkill`: `historian_dataset_concept` and
`historian_tag_concept`. Read them if a term here is unclear, and prefer them where they differ
from this file, because they match the Historian you are connected to.

## How the Historian is organized

- A **dataset** is a named group of related tags, such as one process area or one data source.
- A **tag** is one stream of values over time. It has a data type, and often a description,
  units and custom fields.
- Names are **case-sensitive**. `Packaging` and `packaging` are different datasets.

## Step 1: which dataset

`GetAllDatasets` lists every dataset with its tag count, size and data age. The tag count
is the site's own tags; it leaves out the system tags described below. If the user named a
dataset, check it is in the list with that exact spelling. If there are several and the user
named none, show the list and ask, or search each for the tag they want when there are only a
few.

`GetDatasetByName` adds one dataset's retention settings: how long data is kept (purge age) and
how large it may grow (purge size). Use it when the user asks how far back history goes: data
older than the purge age is gone.

## Step 2: which tags

`GetTags` lists the tags in one dataset. Always pass `contains` when you know any part of the
name: it is a case-insensitive match on part of the tag name, and a large dataset listed in
full is a very long answer.

```
GetTags(datasetName: "Packaging", contains: "speed")
```

- `contains` is plain text, not a pattern. `Filler` works; `Filler*.Speed` does not.
- It matches the **name** only, not the description. If a search on the user's word finds
  nothing, try the vendor's abbreviation, a shorter fragment, or list the dataset in full once.
- **When names are instrument codes or equipment paths** (`FIC-101.PV`,
  `Packaging.Line1.Filler1.TT-205`), use the `tag-naming` skill. It decodes them with the ISA
  conventions, so a request for "the filler's flow" becomes a search on `FT`, `FI` or `FIC`,
  and it says which other tags belong to the same loop.
- When a name fragment matches many tags, show the user the candidates and let them choose. Do
  not pick one for them.

## Reading the answer

Tags come back in groups, called buckets:

- **User** holds the site's own tags. This is nearly always what the user means.
- **System** holds tags the Historian keeps about itself for that dataset, such as process
  memory and dataset state. Leave them out of an answer unless the user asks about the
  Historian's own health.

Each tag line gives the name, the data type in brackets, the description, then optional parts:

```
- Filler1.Speed (System.Double): Filler 1 speed [last: 2026-12-01T12:51:00.0000000Z  v=588.9  q=192]
- Dataset.State (System.Int16): System state [uom: 0=Recovering, 1=Starting, 2=Running, 3=Stopping, 4=Stopped] [format: 0] [last: ...]
```

- `uom` holds the tag's units, written as a number and a name: `[uom: 1=MB]` means the unit is
  MB. For a state tag it lists the states by number, as in the second line above, and the
  value is usually already shown as the state's name.
- `format` is how the value is meant to be displayed.
- A tag may have no `uom` and no `format`. Then the unit is not recorded: report the number
  without one and say so. Do not guess a unit from the tag's name.
- `last` is the latest stored point: timestamp in UTC, value, and quality. Quality `192` is
  good and `0` is bad; treat anything else as not good. When `last` is a good value, it
  answers "what is it now" without reading history.
- **When `last` shows `v=null`, there is no current value.** A null with a quality other than
  192 usually marks collection stopping, and it is often written to every tag at the same
  instant. Say there is no valid current value and since when, then read a short stretch of
  history before that time with `GetDataForMultipleTags` to report the last good value.
- A boolean tag shows `v=1` for true and `v=0` for false.
- **`last` is the latest stored point, not the time of the last reading.** A tag whose last
  point is a good value and has not changed keeps an old timestamp. Say "unchanged since" for
  such a tag, not "no data since". This does not apply when the last point is null.

## Reporting

- Give exact names in code formatting, with the description and unit beside each. Where a name
  is a code, add what it reads as, and say when that reading comes from the name alone and not
  from the tag's description.
- Convert timestamps to the user's time zone if they gave one, and say which zone you used.
  Otherwise report UTC and say so.
- If nothing matches, say what you searched for and in which dataset, and offer the next
  search. Do not invent a tag name.
- To go on to trends, statistics or comparisons, use the `analyze-history` skill with the exact
  dataset and tag names found here.
- To show these tags on equipment in Timebase Atlas, the `timebase-atlas` plugin's
  `bind-historian-tags` skill takes the exact dataset and tag names found here.
