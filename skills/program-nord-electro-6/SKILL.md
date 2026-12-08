---
name: program-nord-electro-6
description: Manages program presets on a Nord Electro 6 keyboard over USB with the `nord` CLI. Use only when the user names the Electro 6 ("electro 6", "E6", "my old Nord"). Charlie now plays a Nord Electro 7, so a plain "nord", "setlist", or "arrange programs" request goes to program-nord-electro-7.
---

# Nord Electro 6 Program Manager

Run every command from this skill's directory. `cd` there once and stay. Build the CLI with `make`. `make test` runs the unit tests (no hardware). `make test-integration` needs the keyboard on USB. `nord -h` prints the full usage.

## Memory layout

- 26 banks (A-Z) x 16 slots. Slots are `BANK:PAGE:PROG`, 4 pages x 4 programs, as on the keyboard and in `nord list`.
- `A` = `A:1:1`; `A:2:3` = bank A, page 2, prog 3.

| ID | Partition | Layout |
|----|-----------|--------|
| 4 | Program | 26 banks x 16 slots (default) |
| 5 | Live | same layout |

Use `-p N` for another partition, e.g. `nord list -p 5`.

## Commands

```bash
nord status                     # firmware, protocols, partitions
nord list                       # populated banks; ">" marks the active bank or slot
nord list -a                    # include empty banks
nord list -d                    # sample dependencies
nord list -v                    # per-slot sizes and metadata
nord list A                     # the 16 slots of bank A
nord copy A:1:3 F:2:1           # also "nord copy A F" (A:1:1 -> F:1:1)
nord move A:1:3 F:2:1           # source becomes empty
nord swap A:1:1 A:2:1
nord rename A:1:3 "Jazz Rhodes"
nord delete F:2:1               # idempotent on an empty slot
```

Gotchas:
- `copy` fails with status=4 if the destination is not empty. Delete first or pick an empty slot. The firmware gives the copy a unique name if the source name is taken.
- Names must be unique across all banks. The CLI checks before it sends and suggests an alternative.

## Plan: offline rearrangement

```bash
nord plan --before before.txt --after after.txt          # one shell command per line, ready for bash
nord plan --before before.txt --after after.txt --json   # [{"op":"swap","a":"A:1:1","b":"A:1:3"}, ...]
```

The planner computes the fewest `move` and `swap` ops that turn one slot snapshot into another. It needs no keyboard. A state file has one `ADDR  Name` per line; `#` lines and blank lines are ignored, and double quotes from `nord list` are stripped:

```
A:1:1  Come Together
A:1:3  Moondance
B:1:1  AintNoSunshine
```

The set of names in `before` must equal the set in `after`; the planner gives an error if a name is in only one. Do creates (copy a default preset, then rename) and deletes before or after the planner. It splits the slot permutation into paths and cycles: `len-1` moves per path (from the empty end backward) and `len-1` anchor swaps per cycle, which is optimal for {move, swap}.

## Setlist workflow

1. `nord list` for the current layout, and `nord list -d` for sample dependencies (pianos, organs).
2. Copy or move the programs into contiguous slots in setlist order; `nord plan` gives the moves.
3. `nord rename` each program to its song, then `nord list` to verify.

## Files

- `PROTOCOL.md`: the reverse-engineered USB protocol (message formats, CRC, partitions). Read it only to change the CLI.
- `source/`: `nord_cli.c` (commands), `nord_usb.{h,c}` (protocol), `nord_addr.h` (addresses), `nord_names.h` (name rules), `nord_planner.h` (planner).
- `tests/`: unit tests for addresses, names, and the planner; `tests/integration/` needs hardware.
