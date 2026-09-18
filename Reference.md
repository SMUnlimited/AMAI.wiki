# Reference

## Source layout

| Path | Role |
| --- | --- |
| `common.eai` | Shared AI engine and strategy build API. |
| `races.eai` | Shared race integration. |
| `Blizzard.eai` | Commander/game integration source. |
| `Jobs\*.eai`, `Jobs.txt` | Scheduled AI behaviors and their registration. |
| `REFORGED`, `TFT`, `ROC` | Version tables, race settings, strategies, and compatibility inputs. |
| `Languages` | Commander/chat translation sources. |
| `Commands.txt` | Commander command/menu definitions. |
| `Scripts` | Generated output installed into maps; do not edit directly. |
| `Electron` | Angular/Electron installer source and packaging tools. |

`Common.j`, `Natives.j`, and `Blizzard.j` are Warcraft III reference/runtime files and must not be modified. AMAI's editable commander source is `Blizzard.eai`.

## Strategy build API

The current shared source defines these core calls:

```jass
function BuildUnit takes integer qty, integer unitid, integer prio returns nothing
function BuildUpgr takes integer qty, integer unitid, integer prio returns nothing
function BuildItem takes integer qty, integer unitid, integer prio returns nothing
function SetBuildReact takes integer food, integer min1, integer unit1, integer min2, integer unit2, real enemy_strength, real strength1, real strength2, integer prio returns nothing
function AddBlock takes integer req_qty, integer req_type, boolean only_done, integer allow_qty, integer allow_type, integer expire_time returns nothing
function AddHarass takes integer groupnum, integer qty, integer unitid returns nothing
function Harass takes integer groupnum, integer harass_target, boolean avoid_towers, real strength_limit, real flee_percent, integer flee_number, boolean cond, integer min_time, integer time returns nothing
```

- `BuildUnit`, `BuildUpgr`, and `BuildItem` state desired totals and priority; they are goals, not an imperative build queue.
- `SetBuildReact` divides a food budget between two unit types according to a measured enemy strength and two thresholds.
- `AddBlock` delays one goal until a prerequisite quantity is started/completed or the expiry time is reached.
- `AddHarass` assigns units to a numbered harass group; `Harass` defines how and when that group acts.

Use calls already present in the selected race's `BuildSequence.ai` as canonical examples. Identifiers and available units differ by version.

## Generated identifier convention

The compiler-generated code commonly prefixes table identifiers with `u`, including units, buildings, upgrades, and items (for example `uFOOTMAN`, `uUPG_RANGED`, and `uHEALING_POTION`). Do not copy an identifier from old manual examples without checking the current target's tables and generated definitions.

## Commander modes used by installers

| Installer value | Mode |
| --- | --- |
| `0` | No Commander |
| `1` | Commander |
| `2` | AMAI versus Blizzard AI |

The lower-level `InstallVERToMap.bat` also contains an internal mode `3` for a tag-vs-tag layout. It is not exposed by the normal version-specific installers or documented as a standard end-user mode.

## Languages

The registered languages are English, Deutsch, Swedish, French, Spanish, Romanian, Russian, Portuguese, Norwegian, and Chinese. Their canonical names and hotkeys live in `Languages.txt`.

## Further source references

- [Current README](https://github.com/SMUnlimited/AMAI/blob/master/README.md)
- [AI source tree](https://github.com/SMUnlimited/AMAI)
- [Electron installer source](https://github.com/SMUnlimited/AMAI/tree/master/Electron)
