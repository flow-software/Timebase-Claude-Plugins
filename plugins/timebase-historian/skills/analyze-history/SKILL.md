---
name: analyze-history
description: Read and analyse process history from the Timebase Historian - trends, averages, minimum and maximum, totals of running or stopped time, when something changed, comparisons between tags or periods, gaps and bad-quality data. Use when the user asks what a tag did over a period, how long a machine ran or was down, when a value crossed a limit, how two measurements compare, or wants history summarised, charted or exported.
---

# Analyse history from the Historian

Read stored values with `GetDataForMultipleTags` and work the answer out from them. The
Historian returns points and does no calculation, so the arithmetic is yours, and so is saying
plainly what the data does and does not support.

Historian tools are MCP tools named as written here; the server prefix depends on how the
connection was added. If none are available, use the `connect` skill. If you do not have exact
dataset and tag names, use the `find-tags` skill first: names are case-sensitive and a guess is
an error. The Historian's own guides are available through `GetSkill`
(`historian_bulk_data_retrieval_strategy`, `historian_tvq_concept`); prefer them where they
differ from this file.

The details of what comes back, and worked arithmetic, are in
[references/reading-history.md](references/reading-history.md). Read it before computing
anything over time.

## Step 1: settle the question

Before reading data, be sure of three things. Ask only for what is missing.

- **Which tags**, by exact name, and what each measures and in which unit.
- **Which period**, as a start and an end. "Yesterday" and "the last shift" need the user's time
  zone and, for a shift, its hours. Ask; do not assume UTC is their local time.
- **What kind of answer**: a number, a list of events, a comparison, or a description of the
  trend.

## Step 2: read

One call reads many tags from one dataset. Put every tag you need in that one call.

```
GetDataForMultipleTags(
  datasetName: "Packaging",
  tagNamesJson: "[\"Filler1.Speed\",\"Filler1.Running\"]",
  startTime: "2026-12-01T06:00:00Z",
  endTime:   "2026-12-01T12:00:00Z")
```

- `tagNamesJson` is a JSON array written as a string.
- Times are ISO 8601. Convert relative times and local times yourself. An offset such as
  `+02:00` is accepted; a word such as "yesterday" is an error.
- **Always give `startTime` when you want history.** Without it the answer is one point per
  tag, the most recent. That is the right call for "what is it now" and the wrong one for
  anything else.
- Omitting `endTime` means "up to now".
- Tags in different datasets need one call per dataset.

**Size the read.** A long period over many tags is a large answer. Start with the period the
question needs, not a wider one "to be safe". For a long period, read it in slices (a day at a
time, say) and keep running totals, and tell the user you are doing so. If a first read is far
larger than expected, stop and narrow it before going on.

## Step 3: check what came back

Do this every time, before any arithmetic:

1. **Does the period have data?** Compare the first and last real timestamps with the period
   asked for. If history starts later than the start, say so and answer for the part that
   exists.
2. **Drop the placeholder.** A first point dated in year `0001` with a null value means the tag
   had no value yet at the start of the range. It is not a reading.
3. **Look at quality.** `192` is good, `0` is bad, anything else uncertain. A null value with
   quality `0` is a bad reading. Leave bad readings out of statistics and report how long they
   lasted.
4. **Remember that a point is a change.** A tag can hold a point only where its value changed.
   Few points means the value was steady, not that data is missing, and the value at any moment
   is the last point at or before it.

## Step 4: work it out

The rule that decides most answers: **a value stays in force until the next point.** So:

- **How long was it running, stopped, above a limit?** Add up the time between each point and
  the next for the points that meet the condition. Do not count points.
- **Average over a period?** Weight each value by how long it was in force. A plain average of
  the points is wrong whenever the points are unevenly spaced, which is the normal case. Say
  "time-weighted average".
- **Minimum and maximum?** Take them from the points, and give the time each occurred.
- **When did it change?** Each point is a change. For a state tag, list the transitions with
  their times and the duration of each state.
- **Comparing two tags?** Line them up in time using the in-force rule. Their points will not
  share timestamps.
- **The first value of the period** is the last point at or before the start. If the answer
  contains a point exactly at the start, use it. If the first real point is after the start,
  the earlier stretch is unknown: say so, and do not assume a value for it.

For anything beyond a few dozen points, compute with code if you can run it in this session,
and keep the code short enough to show. Do not estimate statistics by eye from a long list.

## Step 5: answer

- Lead with the answer, with its unit, and the exact period it covers in the user's time zone.
- Say what it is based on: how many points, and any stretch that was bad quality or had no
  data. One line is enough when the data is clean.
- For a state or a stop, give start, end and duration.
- State what you could not determine. "No points in this period" and "the value did not change
  in this period" are different findings: check the last point before the period to tell them
  apart.
- Offer a chart or a table only if it helps, and say what a chart of changes-only data shows:
  steps, not a smooth line.

## What this cannot do

- **Write.** Nothing here changes the Historian.
- **Guarantee completeness.** You see what was stored. Whether the source sent every change is
  outside what these tools show.
- **Explain causes.** The history shows what happened and when. Why it happened needs the
  user's knowledge of the plant; offer the correlations you can see and label them as such.
