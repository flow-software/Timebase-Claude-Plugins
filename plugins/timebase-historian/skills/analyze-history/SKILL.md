---
name: analyze-history
description: Read and analyze process history from the Timebase Historian - trends, averages, minimum and maximum, totals of running or stopped time, when something changed, comparisons between tags or periods, gaps and bad-quality data. Use when the user asks what a tag did over a period, how long a machine ran or was down, when a value crossed a limit, how two measurements compare, or wants history summarized, charted or exported.
---

# Analyze history from the Historian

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

- **Which tags**, by exact name, and what each measures and in which unit. When names are
  instrument codes or carry suffixes such as `PV`, `SP` and `OUT`, use the `tag-naming` skill
  to tell what kind of signal each one is before comparing them: a measurement, a setpoint, a
  controller output, or an on and off state.
- **Which period**, as a start and an end. "Yesterday" and "the last shift" need the user's time
  zone and, for a shift, its hours. Ask; do not assume UTC is their local time. For a period
  that ends "now", get the current time from the session (the date you were given, or a clock
  command if you can run one) and pass it as an explicit `endTime`, so every read uses the
  same end.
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

**Each tag returns at most its first 100 points.** When a tag has more, its list ends with a
line such as `... and 236 more point(s) (showing first 100)`. You have not read the period
until that line is gone:

1. Take the timestamp of the last point you received for the tag that was cut off.
2. Call again with `startTime` set to that timestamp and the same `endTime`.
3. Repeat until no tag is cut off. Drop the point each new slice repeats from the one before.

Tags change at different rates, so one may be cut off while another is complete. Re-read
only the tags that were cut off. Never answer from a cut-off list as if it were the whole
period, and tell the user when a long period took several reads.

**Size the read.** Start with the period the question needs, not a wider one "to be safe". A
question over weeks of fast-changing tags is many slices: say so before starting, and offer a
narrower period or fewer tags.

## Step 3: check what came back

Do this every time, before any arithmetic:

1. **Does the period have data?** Compare the first and last real timestamps with the period
   asked for. If history starts later than the start, say so and answer for the part that
   exists.
2. **Drop the placeholder.** A first point dated in year `0001` with a null value means the tag
   had no value yet at the start of the range. It is not a reading.
3. **Clamp the point before the start.** The first real point can be dated just before your
   start time: it is the value that was in force when the range began. Treat it as starting
   at the start time.
4. **Look at quality and nulls.** `192` is good, `0` is bad, anything else is not good. A null
   value is never a reading: with quality `0` it is a bad reading, and with another quality it
   usually marks collection stopping, often on every tag at the same instant. From a null
   point until the next point the value is unknown. Leave that time out of statistics and
   report how long it lasted.
5. **Do not trust the point count in the heading.** It includes the placeholder, the point
   before the start and any nulls.
6. **Remember that a point is a change.** A tag can hold a point only where its value changed.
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
  share timestamps. Compare like with like: a `PV` against its own `SP` shows how well a loop
  held its target, and tags with the same loop number (`FT-101`, `FIC-101`, `FV-101`) belong
  together. A setpoint steps and an output is a percentage, so neither is averaged with a
  measurement.
- **The first value of the period** is the last point at or before the start, which the
  Historian returns as the first point when there is one. If the first real point is after the
  start, the tag had no value before it: that stretch is unknown, so say so and do not assume a
  value for it.
- **The last value of the period** holds from its point to the end of the period, unless a
  null point ends it sooner.
- **No unit recorded?** Report the number without one and say the tag has no unit. Do not
  infer it from the name.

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

- **Write.** This skill changes nothing. To enter values, use the `write-values` skill.
- **Guarantee completeness.** You see what was stored. Whether the source sent every change is
  outside what these tools show.
- **Trust a name over the data.** What a tag name reads as under the ISA conventions is a
  reading of the name. The tag's description, units and values decide what it is.
- **Explain causes.** The history shows what happened and when. Why it happened needs the
  user's knowledge of the plant; offer the correlations you can see and label them as such.
