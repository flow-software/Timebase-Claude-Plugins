# ISA naming reference

A summary for reading and proposing tag names. It is not a copy of the standards, which are
published by the International Society of Automation and should be consulted directly for
formal work.

## 1. Where: the equipment hierarchy

**ISA-95** (IEC 62264) names the levels of an enterprise. **ISA-88** (IEC 61512) names the
levels inside a batch process cell. Together:

| Level | ISA-95 name | Batch (ISA-88) | Continuous | Discrete | Example |
|---|---|---|---|---|---|
| 1 | Enterprise | | | | `Acme` |
| 2 | Site | | | | `Durban` |
| 3 | Area | | | | `Packaging` |
| 4 | Work center | Process cell | Production unit | Production line | `Line1` |
| 5 | Work unit | Unit | Unit | Work cell | `Filler1` |
| 6 | | Equipment module | | | `Dosing` |
| 7 | | Control module | | | `FIC-101` |

- Storage has its own names at levels 4 and 5: storage zone and storage unit.
- An **equipment module** is a small group that does one job, such as a dosing skid. A
  **control module** is a single instrument or loop. ISA-5.1 names sit at that level.
- A tag name rarely carries every level. The enterprise and site are usually the Historian
  itself, and the area is often the dataset.

A full path reads from the largest thing to the smallest:

```
Durban.Packaging.Line1.Filler1.FIC-101.PV
site   area      line  unit    loop    signal
```

## 2. What: ISA-5.1 instrument identification

An instrument tag is a group of letters, then a loop number: `FIC-101`. A letter's meaning
depends entirely on its position, so read a tag position by position, never letter by letter.

```
[prefix-]  FIRST  [variable   [readout]  [output]  [function  -NUMBER  [suffix]
           LETTER  modifier]                        modifier]
  PP1   -    P        D          A                     L      -  501      A
```

| Position | Answers | In `PP1-PDAL-501A` |
|---|---|---|
| Prefix | Which plant, complex or unit | `PP1` |
| First letter | What is measured, or what starts the action | `P`, pressure |
| Variable modifier | How that variable is qualified | `D`, differential |
| Readout or passive function | How it is shown or sensed | `A`, alarm |
| Output or active function | What it does | none here |
| Function modifier | Which limit or state | `L`, low |
| Number | Which loop | `501` |
| Suffix | Which of several identical loops or parts | `A` |

So `PP1-PDAL-501A` reads as: in unit PP1, pressure differential alarm low, loop 501, item A.

**Parsing, in order:**

1. Split off a prefix, before the first separator, and a suffix, the letters or digits after
   the number.
2. The first letter is the measured or initiating variable.
3. Treat the second letter as a variable modifier only if it has a modifier meaning **and**
   reads sensibly as one. `PD` is pressure differential. `PI` is not a modified pressure,
   because `I` has no modifier meaning: it is pressure indicator.
4. Read the remaining letters left to right as readout, then output, then function modifier.
5. The number identifies the loop, not the device.

The letter meanings below follow ISA-5.1 as published in ANSI/ISA-5.1-1984 (R1992), with the
function modifiers that later editions added. The current edition is ANSI/ISA-5.1-2024. See
"Where sources disagree" at the end of this section before relying on a column.

### First letter

| Letter | Measured or initiating variable | As a modifier after the first letter |
|---|---|---|
| A | Analysis (composition, pH, conductivity and so on) | |
| B | Burner, combustion | |
| C | User's choice | |
| D | User's choice | Differential |
| E | Voltage | |
| F | Flow rate | Ratio (fraction) |
| G | User's choice | |
| H | Hand (manual) | |
| I | Current (electrical) | |
| J | Power | Scan |
| K | Time, time schedule | Time rate of change |
| L | Level | |
| M | User's choice | Momentary |
| N | User's choice | |
| O | User's choice | |
| P | Pressure, vacuum | |
| Q | Quantity | Integrate, totalize |
| R | Radiation | |
| S | Speed, frequency | Safety |
| T | Temperature | |
| U | Multivariable | |
| V | Vibration, mechanical analysis | |
| W | Weight, force | |
| X | Unclassified | X axis |
| Y | Event, state or presence | Y axis |
| Z | Position, dimension | Z axis |

**"User's choice" letters mean whatever the site decided.** `C` is often conductivity, `D`
density, `M` moisture or motor, but none of that is in the standard. When a name starts with
C, D, G, M, N or O, find out what the site means from the tag's description and units, or ask.

### Succeeding letters

| Letter | Readout or passive function | Output function | Modifier |
|---|---|---|---|
| A | Alarm | | |
| B | User's choice | User's choice | User's choice |
| C | | Control | Close |
| D | | | Deviation |
| E | Sensor (primary element) | | |
| G | Glass, gauge, viewing device | | |
| H | | | High |
| I | Indicate | | |
| K | | Control station | |
| L | Light | | Low |
| M | | | Middle, intermediate |
| N | User's choice | User's choice | User's choice |
| O | Orifice, restriction | | Open |
| P | Point (test connection) | | |
| R | Record | | Run |
| S | | Switch | Stop |
| T | | Transmit | |
| U | Multifunction | Multifunction | Multifunction |
| V | | Valve, damper, louver | |
| W | Well, probe | | |
| X | Unclassified | Unclassified | Unclassified |
| Y | | Relay, compute, convert | |
| Z | | Driver, actuator | |

### Reading a tag, worked

| Tag | Letters | Reads as |
|---|---|---|
| `FI-001` | F, I | Flow indicator |
| `TT-001` | T, T | Temperature transmitter |
| `FV-001` | F, V | Flow valve: the control valve of a flow loop |
| `ZSH-001` | Z, S, H | Position switch, high |
| `FIC-101` | F, I, C | Flow indicating controller |
| `PDT-210` | P, D, T | Pressure differential transmitter |
| `FQI-120` | F, Q, I | Flow totalizer, indicating |
| `LAH-301` | L, A, H | Level alarm, high |
| `LSLL-301` | L, S, L, L | Level switch, low-low |
| `TE-205` | T, E | Temperature element (the sensor itself) |
| `HS-110` | H, S | Hand switch |
| `SIC-400` | S, I, C | Speed indicating controller |
| `ZSC-110`, `ZSO-110` | Z, S, C or O | Position switch, closed and open: the two limit switches of one valve |
| `PSV-301` | P, S, V | Pressure safety valve, a self-acting relief valve |
| `PSE-302` | P, S, E | Pressure safety element, such as a rupture disc |
| `XV-120` | X, V | On/off valve |
| `TG-205` | T, G | Temperature gauge, read locally only |
| `HIC-110` | H, I, C | Hand indicating controller: a manual loading station |
| `PK-210` | P, K | Pressure rate of change |
| `AI-150` | A, I | Analyzer indicator |
| `VI-160` | V, I | Vibration indicator |
| `YS-170` | Y, S | Event, state or presence switch |

A repeated modifier, as in `LSLL`, is common practice for a second, more extreme limit.

One loop number expands into the tags of its parts:

| Loop | Transmitter | Indicator | Indicating controller | Valve |
|---|---|---|---|---|
| `P-101` | `PT-101` | `PI-101` | `PIC-101` | `PV-101` |
| `F-202` | `FT-202` | `FI-202` | `FIC-202` | `FV-202` |
| `L-303` | `LT-303` | `LI-303` | `LIC-303` | `LV-303` |
| `PD-501` | `PDT-501` | `PDI-501` | | |

Watch for `PV`: as an instrument tag it is a pressure valve, and as a suffix (`FIC-101.PV`) it
is a process value. Position tells them apart.

### Rules for particular letters

- **`A` and `V`.** `A` is analysis of the process stream: composition and physical properties.
  Analysis of machinery, such as vibration, takes `V`.
- **`G` and `I`.** `G` is a gauge or glass that is only read where it stands. `I` is an
  indication of a measurement or signal. Only an `I` is likely to have a signal in a historian.
- **`S`.** Straight after `F`, `P` or `T`, on a self-acting device that protects against an
  emergency, it means safety: `PSV`, `PSE`, `TSV`, `TSE`, `FSV`. Anywhere else after the first
  letter it is a switch: `PS` is a pressure switch, `LS` a level switch.
- **`K`.** After a measured variable it is time rate of change (`PK`, `WK`). As a function it
  is a control station (`HIK`).
- **`J`.** Scan: a periodic, not continuous, reading of two or more variables.
- **`X`.** Unclassified, with the meaning given by a note on the drawing. Many sites, and
  later editions of the standard, use `X` first as on/off: `XV` is an on/off valve.
- **`Y`.** For things driven by an event, a presence or a state, not by time.
- **`Z`.** First, it is position or dimension. Later editions also use it for a safety
  instrumented system.
- **`CV`.** A self-actuated control valve, and nothing else.
- **User's choice letters.** `C`, `D`, `M`, `N` and `O`, `G` as a first letter, and `B` and
  `N` as later letters, mean whatever the site has written down in its own standard and on
  its drawing legends. Typical choices are `C` conductivity, `D` density and `M` moisture, but
  do not assume them.

### Which variable a loop is named for

A loop is named for the property that is measured, derived, or starts the action. It is not
named for how the device is built, or for what is adjusted to control it.

| Situation | Loop letter | Not |
|---|---|---|
| Vessel pressure controlled by adjusting a flow | `P` | `F` |
| Differential pressure across an orifice plate, used to work out flow | `F` | `P` or `PD` |
| Differential pressure used to find a level or an interface in a vessel | `L` | `PD` |
| Differential pressure across a filter bed | `P` or `PD` | |

This matters when reading history. An `FT` may physically be a differential pressure
transmitter, and an `LT` may be one too. The tag says what the signal means, which is what
the analysis should use. And a valve named `PV-101` is moved to control pressure, even though
what it changes is a flow.

**The same letter means different things by position.** `S` first is speed; `S` later is
switch; `S` straight after the first letter can be safety. `L` first is level; `L` last is low.
Decode from left to right, deciding each letter's role before the next.

### The loop number

The number ties together everything in one control loop: `FT-101`, `FIC-101` and `FV-101` are
the transmitter, controller and valve of loop 101. When the user asks about one of them, the
others are the related tags to look at.

How numbers are assigned is each site's choice, within three methods:

| Method | How it works | Looks like |
|---|---|---|
| Parallel | A separate sequence for each variable letter, so numbers repeat across letters | `F-101`, `F-102`, `P-101`, `P-102`, `T-101` |
| Serial | One sequence across every loop, so a number is never repeated | `F-101`, `P-102`, `T-103`, `L-104` |
| Parallel and serial | Parallel for chosen variables, one shared sequence for the rest | `F-101`, `P-101`, then `T-201`, `L-202` |

This decides what a shared number means. Under serial numbering, `FT-101` and `TT-101` cannot
both exist, so two tags with the same number are always one loop. Under parallel numbering
they can, and a shared number says only that the site chose to line them up, often because
they are on the same equipment. Work out which method a site uses from its existing tags
before saying two tags belong together, or ask.

Common practice for the number itself:

- Three or more digits, with the leading digits often coding the area, unit or drawing
  (`2xx` is area 2).
- Numbers ending in zeros (`100`, `2000`) are often kept for special or critical loops.
- Gaps are left in a sequence so loops can be added later.
- A separator sits between the letters and the number (`F-101`). With a prefix it usually
  sits between the prefix and the letters instead (`PP1-FT101`).
- A suffix letter or digit tells apart identical loops on identical equipment (`PT-501A`,
  `PT-501B`).

### Checking a proposed tag

Before proposing an instrument code for a new tag, check that:

- the first letter is the property measured or starting the action, not what is adjusted and
  not how the device is built;
- the later letters run in order: readout, output, function modifier;
- a second letter read as a variable modifier really has a modifier meaning;
- `S` is read as safety only after `F`, `P` or `T` on a self-acting protective device;
- a local-only gauge uses `G`, not `I`;
- any user's choice letter is one the site has defined;
- every tag of one loop carries the same number, and the number follows the site's method.

### Where sources disagree

Say so when one of these affects an answer. Do not settle it silently.

| Item | The disagreement |
|---|---|
| Which column a meaning sits in | Published tables place some meanings in different columns: `J` scan, `K` control station, `Q` integrate or totalize, and the `X`, `Y` and `Z` axes appear as a variable modifier in some and as a readout or output function in others. The tags read the same either way (`PJ` pressure scan, `HIK` hand indicating control station, `FQI` flow totalizer indicating), so decode the whole tag and do not argue from the column |
| `FQ` | Read as flow with a totalize modifier, or as flow plus a totalize function. Either way it is a flow total |
| `PS`, `TS`, `FS` | Sometimes glossed as pressure, temperature or flow safety. Read here as a switch, like `LS`, with safety kept for protective elements and valves (`PSE`, `PSV`) |
| `X` as a first letter | Unclassified in older editions, on/off in later ones and in common use |
| Editions | This summary was checked against a transcription of the 1984 (R1992) edition and a summary of the 2024 edition. The site's own copy of the standard, and its own tagging standard, decide |

## 3. Suffixes for signals in a control system

Historians usually store several signals for one loop, told apart by a suffix after the
instrument tag. These come from control system practice, not from ISA-5.1, and vary by vendor.

| Suffix | Usually means | What kind of signal |
|---|---|---|
| `PV` | Process value | The measurement. A number in the tag's units |
| `SP` | Setpoint | The target. Set by a person or a program; steps, does not drift |
| `OUT`, `OP`, `CV` | Controller output | Usually 0 to 100 percent, to a valve or drive |
| `MODE`, `AM` | Auto or manual mode | A state |
| `HH`, `H`, `L`, `LL` | Alarm limits | The configured limit, a number |
| `HHA`, `HA`, `LA`, `LLA`, `ALM` | Alarm active | On or off |
| `STS`, `STAT`, `RUN`, `FLT` | Status, running, fault | A state, or on and off |
| `CMD` | Command | What was asked for, not what happened |
| `TOT` | Total | A running total that only rises until reset |

When a suffix is not in this table, read it from the tag's description and units, or ask.

## 4. A pattern to propose when a site has none

Offer this as a starting point, built from the user's own equipment, and adjust it with them.

```
<Area>.<Line or cell>.<Unit>.<Instrument tag>.<Signal>
Packaging.Line1.Filler1.FIC-101.PV
```

or, where the site prefers plain meanings to instrument codes:

```
<Area>.<Line or cell>.<Unit>.<Measurement>
Packaging.Line1.Filler1.Speed
```

Points to settle with the user:

- **Levels in the name.** Leave out any level the dataset already carries. If the dataset is
  `Packaging`, the name can start at the line.
- **Codes or meanings.** Instrument codes match the drawings and the control system, and suit
  process plants. Plain meanings are easier for people who do not read P&IDs, and suit packaging
  and discrete lines. Some sites use the code in the name and the meaning in the description.
- **Separator.** A dot between levels, a hyphen inside an instrument tag (`FIC-101`).
- **Capitalization and padding.** Pick one and keep it: `Line1` or `LINE01`, `FIC-101` or
  `FIC-0101`. Padded numbers sort correctly in a list.
- **Loop numbering.** If the names use instrument codes, agree the numbering method from
  section 2 (parallel, serial or both), what the leading digits mean, and leave gaps for
  loops added later.
- **User's choice letters.** If the site wants `C`, `D`, `M`, `N` or `O`, write down what
  each means before the first tag uses it.
- **One name, one thing.** Each name is unique in its dataset and is never reused for a
  different instrument.

Whatever is agreed, write the pattern down for the user in one line with an example, so the
next tags follow it.
