# Reading what `GetDataForMultipleTags` returns

## The shape of an answer

```
Data for 2 tag(s) in dataset 'Packaging' (2026-12-01T10:00:00.0000000Z .. 2026-12-01T11:00:00.0000000Z):
## Filler1.Running - 3 point(s)
- 2026-12-01T10:00:00.0000000Z  v=1  q=192
- 2026-12-01T10:12:00.0000000Z  v=0  q=192
- 2026-12-01T10:37:00.0000000Z  v=1  q=192
## Filler1.Speed - 58 point(s)
- 2026-12-01T10:00:00.0000000Z  v=603.2  q=192
- ...
```

- The first line repeats the dataset and the range actually read, in UTC.
- Each tag has a heading with its point count, then one line per point: timestamp in UTC,
  value, quality.
- A boolean is `1` or `0`. A missing value is `null`.

## Three things that look like data and are not

| What you see | What it means |
|---|---|
| A first point dated `0001-01-01...` with `v=null  q=0` | The tag had no value yet at the start of the range. Drop it |
| `v=null  q=0` at a real time | A bad reading at that time. The value is unknown from then until the next point |
| A single point when you gave no `startTime` | The most recent stored point, not the tag's history |
| `v=null` with a quality other than `0`, such as `q=28`, often on every tag at once | Collection stopped at that time. The value is unknown from then until the next point |
| A first point dated shortly before your `startTime` | The value in force when the range began. Treat it as starting at the start time |
| A last line `... and 236 more point(s) (showing first 100)` | The list was cut off. Read on from the last timestamp shown |
| The count in a heading, such as `336 point(s)` | All stored points in the range, including placeholders, nulls and the point before the start. Not the number of readings |

## A point is a change

A tag can hold a point only where its value changed. A machine that ran steadily for three
hours can have one point for those three hours. This has two consequences:

1. **Few points is not missing data.** To tell "steady" from "no data", look at the point before
   the stretch: if it is good quality and nothing follows, the value held.
2. **Points are not evenly spaced**, so nothing may be computed by counting or plainly averaging
   them.

## Worked example: how long was it stopped?

`Filler1.Running` from 10:00 to 11:00, points as above.

| From | To | Value | Duration |
|---|---|---|---|
| 10:00 | 10:12 | 1 (running) | 12 min |
| 10:12 | 10:37 | 0 (stopped) | 25 min |
| 10:37 | 11:00 | 1 (running) | 23 min |

The last interval ends at the end of the period, not at the next point. Stopped for 25 minutes,
running for 35, one stop.

Counting points would have given "two running, one stopped", which says nothing about time.

## Worked example: time-weighted average

A level with points at 10:00 (40), 10:50 (60) and 10:55 (20), over 10:00 to 11:00.

- 40 was in force for 50 minutes, 60 for 5 minutes, 20 for 5 minutes.
- Time-weighted average = (40 x 50 + 60 x 5 + 20 x 5) / 60 = 2,400 / 60 = **40**.
- The plain average of the three points is (40 + 60 + 20) / 3 = 40 by coincidence here. Move
  the last point to 10:59 and the weighted answer becomes about 42.7 while the plain average
  stays 40. Always weight.

If part of the period is bad quality or unknown, leave that time out of both the sum and the
divisor, and report the average as covering the remaining time.

## The value at the start of the period

The value in force at the start is the last point at or before it, and the Historian returns it
as the first point of the answer, with its own earlier timestamp.

- Use that point's value from the start time onward. Do not count the time before the start.
- When reading in slices, each slice begins with the point the one before ended on. Keep one.
- If the first point is the year-0001 placeholder, the tag had no value at the start. The
  stretch up to the first real point is unknown.

## Reading more than 100 points

Each tag returns at most its first 100 points. A list that was cut ends with
`... and N more point(s) (showing first 100)`.

1. Note the timestamp of the last point shown for that tag.
2. Call again with `startTime` equal to that timestamp, the same `endTime`, and only the tags
   that were cut off.
3. The new list begins with that same point. Drop the duplicate and append the rest.
4. Stop when the list has no cut-off line.

A tag at one point a minute fills 100 points in about 100 minutes, so eight hours is about
five reads.

## Quality

| Code | Meaning | In statistics |
|---|---|---|
| `192` | Good | Use |
| `0` | Bad | Leave out, and report the duration |
| Other, such as `64`, with a value | Uncertain | Leave out by default and say so; include only if the user asks |
| Any, with a null value | Not a reading | Leave out. The value is unknown until the next point |

## Times

- Everything is returned in UTC with a `Z`.
- Send times as ISO 8601. `2026-12-01T08:00:00+02:00` and `2026-12-01T06:00:00Z` are the same
  moment and both are accepted.
- A day in the user's time zone is not a UTC day. "Yesterday" for a user at UTC+2 runs from
  22:00Z two days ago to 22:00Z yesterday. Work out the UTC range and state the local one in
  the answer.

## How far back

History older than the dataset's purge age has been removed. `GetDatasetByName` shows the purge
age in days. A period that reaches further back returns only what is left: say so.
