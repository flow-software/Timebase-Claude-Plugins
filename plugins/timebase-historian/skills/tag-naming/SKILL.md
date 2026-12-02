---
name: tag-naming
description: Read and write Timebase Historian tag names using the industrial ISA conventions - ISA-5.1 instrument identification (FIC-101, TT-205, LAH-301) and the ISA-95 and ISA-88 equipment hierarchy (site, area, line, unit). Use when the user asks what a tag name means, which tag measures something when names are instrument codes, how to name new tags or a new dataset, or wants a naming convention proposed, checked or explained. Also use from the find-tags, analyze-history and manage-tags skills whenever tag names look like instrument codes or equipment paths.
---

# Tag naming with the ISA conventions

A historian tag name usually has two parts: **where** the measurement is, and **what** it is.
Two families of industrial standards cover them:

- **ISA-95** (and **ISA-88** for batch) name the levels of a plant, which gives the "where".
- **ISA-5.1** identifies instruments by letters and a loop number, which gives the "what".

This skill does two jobs with them: **reading** names that already exist, and **proposing**
names for new tags. The letter tables and worked examples are in
[references/isa-naming.md](references/isa-naming.md). Read it before decoding or proposing
anything.

## The rule above all the others

**The site's own convention wins.** These standards are a starting point that most plants adapt.
What a plant actually does is in its existing tags, so look there first, and treat a difference
from the standard as the site's choice, not as a mistake.

- Never rename or "correct" an existing tag. There is no tool to rename one, and history,
  displays and reports are tied to the name.
- Never tell the user their naming is wrong. If asked for a review, describe what differs from
  the standard and what that costs, and leave the decision to them.
- ISA-5.1 is written for instruments on drawings, not for historian tags. A site that names tags
  by what they mean (`Filler1.Speed`) is following a different and equally valid practice.

## Job 1: reading names

Use this when a name looks like an instrument code or an equipment path.

1. **Split the name** on the site's separators (usually `.`, sometimes `_`, `-` or `/`) into
   the equipment path, the instrument tag and any suffix.
2. **Decode the instrument tag** by position, with the letter tables: a prefix, the first
   letter as the measured variable, a letter after it that may modify the variable, the letters
   that follow as functions, the loop number, and a suffix. Follow the parsing order in the
   reference file: a letter's meaning depends on where it stands.
3. **Decode the suffix**, if there is one, with the suffix table: `PV`, `SP`, `OUT` and so on.
4. **Read the path** against the equipment hierarchy.
5. **Check against the tag itself.** `GetTags` shows the description, units and data type. They
   outrank the decoding. A tag named `TT-101` with units of bar is a pressure, whatever its
   letters say: say that the name and the details disagree.

Then say what you concluded and how sure you are:

- State the reading in plain words: "`FIC-101.PV` reads as the measured value of flow
  controller 101".
- **Say it is a reading of the name**, and which parts came from the description and units.
- Where a letter is the site's own choice (the standard leaves several open) or the name does
  not fit the pattern, say you cannot tell and ask. Do not guess a meaning into an answer.
- Where published sources disagree, as listed in the reference file, say so instead of
  settling it silently.
- Two tags with the same number are one loop only under some numbering methods. Check which
  the site uses before saying they belong together.

**When looking for a tag:** `GetTags` filters on part of the name, not the description. If the
user asks for "the filler's flow" and the names are instrument codes, search on the likely
letters (`FT`, `FI`, `FIC`) and on the equipment's name or number, then confirm the candidates
with their descriptions.

**When analysing history:** the function letters and the suffix say what kind of signal it is,
which decides how to treat it. A `PV` is a measurement, an `SP` is a target a person or program
set, an `OUT` is a controller's output in percent, and a switch or alarm (`LSH`, `PAH`) is an
on or off state. Compare like with like, and say which is which in the answer. The first
letter says what the signal means, not how it is sensed: an `FT` is a flow even when the
device is a differential pressure transmitter.

## Job 2: proposing names

Use this when new tags or a new dataset are being created.

1. **Find the site's convention.** Look at the dataset's existing tags, and at other datasets
   if this one is new. Work out the separator, the order of the parts, the capitalisation, how
   numbers are padded, and whether instruments are named by code or by meaning.
2. **A convention exists: follow it exactly**, even where it differs from the standard. Say
   which existing tags you took the pattern from. Where the site names tags by meaning, name a
   switch or an alarm by meaning too (`Filler1.BowlLevelHighHigh`), and offer to put the
   instrument code in the description so the tag can still be matched to the drawings.
3. **No convention exists: propose one, and get it agreed before any tag is created.** Offer the
   pattern in the reference file, with two or three example names built from the user's own
   equipment. Ask:
   - which levels of the hierarchy go in the name, and which are already carried by the dataset;
   - instrument codes, plain meanings, or both;
   - the separator and the number padding.
4. **Build each name** from the agreed pattern, and check every one against it before proposing.
   For an instrument code, run the checklist in the reference file first: the commonest mistake
   is naming a loop for what is adjusted, or for how the device is built, instead of for what
   is measured.
5. **Put the meaning in the tag's details as well as the name.** The description says what is
   measured in plain words, the units carry the unit or the list of states, and a field such as
   `Area` can carry the path. A coded name with no description cannot be read by the next
   person.

Names are permanent, so settle the pattern with the user first and the list of names second.
Creating the tags themselves is the `manage-tags` skill's job.

### What the Historian accepts

- Tag names are **case-sensitive** and must be unique within a dataset.
- Dots, hyphens and underscores are safe and common.
- **Avoid `/` and spaces** in new names. The Historian accepts them, but a slash is also a path
  separator in addresses and other systems, and a space is easy to mistype and hard to see.
- **Dataset names** allow only letters, digits, spaces, underscores and hyphens: no dots.

## What this skill does not do

- It does not create, change or rename anything. It reads names and proposes them.
- It does not replace the standards. The tables here cover the letters and levels in common
  use. For anything formal, such as a specification or an audit, the site should work from its
  own copy of ISA-5.1, ISA-95 and ISA-88, and its own tagging standard if it has one.
