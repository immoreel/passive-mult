# Passive Mult

A passive multiple for 1U Eurorack rows: 8 jacks, no power needed. Use it as two separate 1-to-3 mults or as one 1-to-7 mult.

## How it works

The jacks form two groups of four: J1–J4 and J5–J8. The first group is normalled to J5:

- **Nothing in J5:** all eight jacks are connected, so one signal can go to up to seven outputs.
- **Cable in J5:** the groups are separate, and J5 feeds J6–J8.

Only patch **one** output into each group. This is a mult, not a mixer.

It is unbuffered, so a 1 V/oct pitch signal may drop slightly when it feeds several modules.

## Parts

8 × WQP-PJ398SM 3.5 mm mono jacks (Thonkiconn style). That's all.

## Files

| Path | Contents |
|---|---|
| `passive mult.kicad_pro` | KiCad 10 project, main board (60 × 22.15 mm) |
| `passive mult frontpanel.kicad_pro` | KiCad project, front panel (60.6 × 39.65 mm) |
| `fab/` | Gerbers and drill file for the main board |
| `erc.txt`, `DRC.rpt`, `copper.txt` | Check reports |

The reports cover the design files only, not a finished board.

## License

[WTFPL](LICENSE), version 2. Do what the fuck you want to. Copyright © 2026 immoreel.

Provided as is, without any warranty. Building and using it is at your own risk.

KiCad library parts keep their own license.
