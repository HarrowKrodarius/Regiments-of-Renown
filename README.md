# GrimWorld 40,000 - Regiments of Renown [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Regiments of Renown](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Regiments of Renown adds a wide array of distinct Imperial
regiments to the Astra Militarum of Hammer of the Imperium,
each with its own armour sets and equipment. It is part of the
original "Regiments of Renown" mini-series.

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

## Content

The module contains apparel, weapons and pawn kinds for ten
regiments:

- Catachan Jungle Fighters, Elysian Drop Troops, Lucifer Black,
  Mordian Iron Guard, Steel Legion, Tallarn Desert Raiders,
  Tanith First, Tempestus Scions, Valhallan Ice Warriors and
  Vostroyan Firstborn.
- Regiment armour, fatigues, hats and helmets, the Elysian
  backpack and jetpack, and the Elysian jump pack.
- Regiment lasguns and lascarbines, Lucifer Black hellguns and
  bolter, Accatran plasma and melta weapons, autoguns, the
  Zarona MKII revolver, the heavy stubber, the Las-Lock and
  regiment melee weapons.
- Conscript, trooper and sergeant pawn kinds for eight regiments,
  with officers or lieutenants for some of them.

It has no faction, scenarios, buildings or vehicles of its own.
Research projects, workbenches and the weapon and apparel bases
come from Hammer of the Imperium.

The migration preserves the existing content and does not
introduce new gameplay balance changes.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only active distribution |
| Local compilation | Not required |
| Repository organization | Complete |
| Technical migration validation | Passed within documented scope |
| Development integration | Technical validation and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | Pending collection release readiness |

Historical RimWorld 1.6 files remain preserved but are not
actively maintained or newly validated.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Hammer of the Imperium | Required |
| Harmony | Required through Framework |
| Combat Extended | Optional compatibility |

All four mod requirements are explicitly declared as module
dependencies.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `Grimworld.RegimentsOfRenown`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. GrimWorld Framework.
5. Core Imperialis.
6. Hammer of the Imperium.
7. Regiments of Renown.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

The original Workshop publication identifier has been removed
from the continuation's active metadata.

No new continuation Workshop publication is announced here.

The initial collection-wide release belongs to Phase 02 and
remains subject to collection acceptance and applicable
redistribution permissions.

## RimWorld 1.7 Migration

### Heavy Stubber Round

Regiments of Renown defined its own heavy stubber round under
the same name as the Core Imperialis round. Because Regiments
loads later, it silently replaced Core's round for every user.

The Regiments copy is now `GW_ROR_Bullet_HeavyStubber`, with
its original statistics unchanged, and the Zarona MKII and the
Regiments heavy stubber use it. Core's round keeps its own
values. Under Combat Extended both weapons use Combat Extended
ammunition, so this change has no effect there.

### Repository Standardization

- Declared the Vanilla Expanded Framework dependency, whose
  classes the module already used.
- Established explicit Framework, Core and Hammer dependencies
  pointing at the maintained repositories.
- Removed a stale load-after entry for the retired CVN framework.
- Preserved the original module package ID.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Relocated 368 shared textures to Common/Textures, loaded
  through a new loadFolders.xml for 1.6 and 1.7.
- Added UTF-8/LF text rules and a standard .gitignore.
- Kept the per-regiment definition folders.

All relocated assets remain byte-identical. Texture paths
remain unchanged, and the only changed definition identifier
is the heavy stubber round.

## Repository Structure

    Regiments-of-Renown/
    |-- 1.6/
    |-- 1.7/
    |   `-- Defs/
    |       |-- Catachan/
    |       |-- Elysian/
    |       |-- LuciferBlack/
    |       |-- Mordian/
    |       |-- SteelLegion/
    |       |-- Tallarn/
    |       |-- Tanith1st/
    |       |-- TempestusScions/
    |       |-- Valhallan/
    |       `-- VostroyanFirstborn/
    |-- About/
    |-- Common/
    |   `-- Textures/
    |-- loadFolders.xml
    |-- BUILDING.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

## Validation

### Original Runtime Baseline

The original module passed startup acceptance with no error
markers. The duplicate heavy stubber round produced no error,
because the override is silent.

Run ID: `9079a6070b614149981d838fc0bcf65a` (30 passed, 0 failed).

### Automated Runtime Acceptance

Using the same profile (Harmony, RimWorld and official
expansions, Vanilla Expanded Framework, Vanilla Expanded
Security, Vehicle Framework, GrimWorld Framework, Core
Imperialis, Hammer of the Imperium and Regiments of Renown):

| Validation | Result |
| --- | --- |
| Runtime checks | 34/34 |
| Detected error markers | 0 |
| Native process exit code | 0 |
| Fresh native game log | Collected |
| Protected distributions | Unchanged |
| Original saves and configuration | Unchanged |

Run ID: `d07140f30a5442a4badc26285642a189`.

### Manual Gameplay and Save Acceptance

A 10-item gameplay and save/reload checklist was completed in
the maintainer's full 365-mod list, including Combat Extended.

| Test scope | Result |
| --- | --- |
| Research and crafting | Passed |
| Regiment apparel, including the Elysian jetpack | Passed |
| Weapons and the Elysian jump pack | Passed |
| Regiment pawn kinds | Passed |
| Save and reload | Passed |

The native Player.log from the session contained no errors
naming Regiments of Renown definitions.

Manual gameplay observations are tester-reported. Technical
acceptance applies only to the tested distributions, profiles
and scenarios.

## Known Limitations

The following areas remain outside the completed migration scope:

- Gameplay without Combat Extended.
- Under Combat Extended, regiment pawns spawn with a loaded
  weapon but no spare ammunition, because Combat Extended has
  no loadout patches for these pawn kinds (shared with Hammer
  of the Imperium; tracked for a later compatibility task).
- The Tallarn TDR goggles are barely visible from the side and
  not visible from the front or back.
- Not every regiment kit was inspected in game.
- Unused original textures, including the Lucifer Black cape
  set, are preserved but not loaded by any definition.
- Broader third-party mod compatibility.
- Historical save compatibility outside the tested colony.
- Final collection-wide redistribution and release review.

## Development

Regiments of Renown's active distribution is content-only.

No local C# compilation is required. See [BUILDING.md](BUILDING.md)
for development and validation procedures.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.
Astra Militarum bases, research and workbenches belong in Hammer
of the Imperium.

Regiments of Renown owns its regiment apparel, weapons and
pawn kinds.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The Original GrimWorld Team publishes its modules under Creative
Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Project Links

- [Original Regiments of Renown repository](https://github.com/GrimWorld-40-000/Regiments-of-Renown)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3550744255)
- [Regiments of Renown continuation](https://github.com/HarrowKrodarius/Regiments-of-Renown)
- [Migration task GW-006](https://github.com/HarrowKrodarius/Regiments-of-Renown/issues/1)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Hammer of the Imperium](https://github.com/HarrowKrodarius/Hammer-of-the-Imperium)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*
