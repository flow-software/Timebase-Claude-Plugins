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

An instrument tag is a group of letters, then a loop number: `FIC-101`.

- The **first letter** is the measured or initiating variable.
- A letter straight after it may be a **modifier** of that variable (`PD` is pressure
  differential, `FQ` is flow totalised).
- The **letters that follow** are what the instrument does: indicate, record, control,
  transmit, alarm, switch.
- A final **modifier** can qualify a function: `H` high, `L` low.

The letter meanings below follow ISA-5.1 as published in ANSI/ISA-5.1-1984 (R1992). Later
editions, the current one being ANSI/ISA-5.1-2024, keep this scheme. Check the site's edition
for anything unusual.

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
| Q | Quantity | Integrate, totalise |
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
| C | | Control | |
| E | Sensor (primary element) | | |
| G | Glass, viewing device | | |
| H | | | High |
| I | Indicate | | |
| K | | Control station | |
| L | Light | | Low |
| M | | | Middle, intermediate |
| N | User's choice | User's choice | User's choice |
| O | Orifice, restriction | | |
| P | Point (test connection) | | |
| R | Record | | |
| S | | Switch | |
| T | | Transmit | |
| U | Multifunction | Multifunction | Multifunction |
| V | | Valve, damper, louver | |
| W | Well | | |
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
| `FQI-120` | F, Q, I | Flow totaliser, indicating |
| `LAH-301` | L, A, H | Level alarm, high |
| `LSLL-301` | L, S, L, L | Level switch, low-low |
| `TE-205` | T, E | Temperature element (the sensor itself) |
| `HS-110` | H, S | Hand switch |
| `SIC-400` | S, I, C | Speed indicating controller |

The first four rows are widely published examples. The rest are built from the tables above
in the same way. A repeated modifier, as in `LSLL`, is common practice for a second, more
extreme limit.

**The same letter means different things by position.** `S` first is speed; `S` later is
switch; `S` straight after the first letter can be safety. `L` first is level; `L` last is low.
Decode from left to right, deciding each letter's role before the next.

### The loop number

The number ties together everything in one control loop: `FT-101`, `FIC-101` and `FV-101` are
the transmitter, controller and valve of loop 101. When the user asks about one of them, the
others are the related tags to look at.

How numbers are assigned is each site's choice. Some number in sequence; many use the first
digits for the area or unit (`2xx` is area 2) or number in parallel across variables (`FT-101`
and `TT-101` are on the same equipment). Work out which from the existing tags, or ask.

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
- **Capitalisation and padding.** Pick one and keep it: `Line1` or `LINE01`, `FIC-101` or
  `FIC-0101`. Padded numbers sort correctly in a list.
- **One name, one thing.** Each name is unique in its dataset and is never reused for a
  different instrument.

Whatever is agreed, write the pattern down for the user in one line with an example, so the
next tags follow it.
