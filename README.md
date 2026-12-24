# The 7th Saga: Sevenfold Balance v1.1

**By RetchERezzed**

Seven distinct apprentices, less grinding, and fairer rival battles. Sevenfold Balance rebalances the USA release while keeping the original seven-rune adventure and vanilla spell names.

## Download v1.1

**[Download the v1.1 ZIP](https://raw.githubusercontent.com/RetchERez/7th_Saga_Sevenfold_Balance_v1_0/main/downloads/7th_Saga_Sevenfold_Balance_v1_1.zip)**

The ZIP contains **one full IPS patch and README.txt**. No ROM, emulator or optional Elnard patches are included. You can use Sevenfold by itself or with any of the four compatible patches below.

## Install

1. Back up your ROM and saves
2. Start with **The 7th Saga (USA), unheadered, 1,572,864 bytes**, CRC32 **B3ABDDE6**
3. If wanted, apply the optional Elnard patches first
4. Apply **Sevenfold Balance v1.1 LAST**
5. Open the patched ROM in your SNES emulator

This is a full patch. Start from the clean ROM, or that clean ROM with the optional patches applied. Do not stack it on top of an older Sevenfold release.

| Setup | Expected ROM CRC32 |
| --- | --- |
| Clean USA ROM | `B3ABDDE6` |
| Sevenfold v1.1 alone | `920AD5E5` |
| All four listed Elnard patches, then Sevenfold v1.1 | `3318EC76` |

The v1.1 IPS CRC32 is **B89DF499**. These are ROM/IPS checksums, not the ZIP checksum. Other optional-patch combinations have different ROM CRCs. [ZIP SHA-256](downloads/SHA256SUMS.txt)

## Optional patch compatibility

**All four can be used together. Apply them first, then Sevenfold last. Sevenfold takes precedence where changes overlap.**

| Optional patch | Tested version | Status |
| --- | --- | --- |
| Elnard Item Names | 0.92 | Compatible |
| Elnard Color Palette | 1.0 | Compatible |
| Elnard Level-up Bonus | 1.0 | Compatible |
| Elnard Item Stats | 1.0 | Compatible |

For the tested four-patch setup, apply Item Names, Color Palette, Level-up Bonus and Item Stats, then Sevenfold v1.1. None of these optional patches is required.

The optional player level-up bonus works without restoring the hidden rival bonus. Six conflicting equipment bytes use Sevenfold's values. Item Names may change the item labels you see in game.

Do not apply the optional patches after Sevenfold. There are no separate Sevenfold compatibility variants. See [compatibility details](docs/COMPATIBILITY.md).

## What v1.1 changes

| Area | v1.1 behavior |
| --- | --- |
| Rival physical attacks | One hit is limited to 37.5% of the target's maximum HP, rounded up |
| Rival critical hits | The same limit applies after critical damage is calculated |
| Rival elemental attacks | The same maximum-HP damage limit applies |
| Rival Wilme | 50% extra battle HP, rounded down, capped at 999 |
| Playable Wilme | Unchanged by the rival HP adjustment |
| Ordinary enemies and bosses | Retain Sevenfold v1.0 damage behavior |
| Elnard patch support | Item-name collision fixed; optional player growth kept separate from rival growth |

### How much can a covered rival hit deal?

| Maximum HP | Maximum damage per hit | HP left after two maximum hits from full HP |
| --- | --- | --- |
| 100 | 38 | 24 |
| 130 | 49 | 32 |
| 180 | 68 | 44 |

This is a physical/elemental hit limit, not invulnerability. Wounded characters can still die. **Drain, poison and scripted damage are outside these two limits.** Healing, defensive buffs, equipment and supplies still matter.

## Reported rival-battle problems

The four results below are from the earlier balance build; final-build checks are listed in the linked validation notes.

| Reported problem | Response in v1.1 | Targeted test result |
| --- | --- | --- |
| Lejes could be one-shot by Olvan in Patrof | Physical spikes, including criticals, receive the limit | Lejes 18 / Olvan 23: won |
| Olvan needed resurrection or memory-edit workarounds against Kamil | The rival hit limit provides a recovery window | Olvan 18 / Kamil 23: won without those workarounds |
| Esuna's ICE 2 could one-shot Olvan | ICE 2 is included in the elemental limit | Olvan 24 / Esuna 24: won; a covered ICE 2 dealt 68 against 180 maximum HP |
| Wilme fell in two buffed hits | Rival-only HP reserve | Lejes 24 / Wilme 24: won after four buffed attacks; Wilme healed twice |

These were **constructed complete battle tests** using legal stage gear and declared supplies, with no mid-fight stat, inventory or RNG edits. They demonstrate viable tested strategies. They do not establish a universal win rate or a full natural campaign playthrough. The Kamil fixture remained resource-intensive.

Fresh final-build encounters against **all seven rival identities** also reached victory, XP award and overworld return. Gariso, a Valsu/Monmo item route, and Gorsia through the credits received additional checkpoint-assisted checks. [Gameplay evidence](docs/CAMPAIGN_CHECKS.md).

The four reported scenarios above are covered. This is not a claim that every possible community complaint or campaign state has been resolved. See [test scope and limitations](docs/VALIDATION.md).

## Choose your apprentice

| Apprentice | Role | Main tools |
| --- | --- | --- |
| Kamil | Balanced fighter and healer | Fire, Ice, healing and revival |
| Olvan | Durable guardian | Healing, protection and limited Fire |
| Esuna | Fast elemental caster | Ice focus, later Fire and control |
| Wilme | Physical bruiser | High HP/Power, short Fire and support list |
| Lux | Armored technology specialist | Laser, Thunder and defensive support |
| Valsu | Healer and support caster | Early Ice, healing, revival and support |
| Lejes | Dark caster | Fire, drain and late control |

[View the full spell-learning charts](docs/SPELLS.md).

### Level 1 base stats

These are starting ROM-table values before equipment or seeds, not a prediction of later random growth.

| Apprentice | HP / MP | Power / Guard | Magic / Speed |
| --- | --- | --- | --- |
| Kamil | 17 / 8 | 5 / 4 | 4 / 4 |
| Olvan | 20 / 4 | 5 / 6 | 3 / 3 |
| Esuna | 14 / 18 | 2 / 3 | 6 / 5 |
| Wilme | 22 / 3 | 7 / 6 | 2 / 4 |
| Lux | 22 / 5 | 5 / 8 | 4 / 3 |
| Valsu | 16 / 12 | 3 / 4 | 5 / 4 |
| Lejes | 16 / 10 | 4 / 3 | 5 / 5 |

## Retained from v1.0

- Revised apprentice stats, roles and spell progression
- Reduced-grind experience and reward tuning
- Equipment and economy adjustments
- Removed hidden rival growth bonuses and rival maximum-MP doubling
- Seeds reliably give +4 to the corresponding stat
- Vanilla displayed spell names

## Common questions

**Do I need all four Elnard patches?** No. Sevenfold works on its own. They are optional.

**Will the patches work together?** The listed uploaded versions were tested together with Sevenfold applied last. Do not assume the same result for other versions or unrelated hacks.

**Are Patrof rivals always the same level as me?** No. Patrof captures the leader's level plus five when that rival is selected. The existing general rival callback requests the leader's level, and an already higher NPC is not reduced. v1.1 preserves that behavior.

**Does this remove every exploit?** No. The reported fights were won without resurrection or mid-fight memory-edit workarounds. Exploit removal is not a feature claim.

**Can I keep my old save?** Back it up first. Save-file compatibility was not separately certified. The update does not promise to rebuild stats already gained on an existing save.

**Has the entire campaign been played through?** Checkpoint-assisted testing now reaches the ending and credits, with complete final-build victories against all seven rival identities. A continuous new-game-to-ending campaign and every story branch have not been run. [Exact coverage](docs/CAMPAIGN_CHECKS.md).

## Help and feedback

[Player guide](docs/PLAYER_GUIDE.md) | [Complaint coverage chart](docs/COMPLAINTS.md) | [Additional gameplay checks](docs/CAMPAIGN_CHECKS.md)

## Credits

Thanks to Nati; zgoat17 / Dr. Fail; Shatai; culix; QortalSeth; ze1 / zanto1; IrohDW; JoeHiYo; gameboy9; and the GameFAQs, ROMhacking.net, RomHack Plaza and Romhack.ing communities for their public research, tools and related work. The included README gives additional context.

## Earlier release

The original [v1.0 ZIP](7th_saga_sevenfold_balance_v1_0.zip) is retained for history. The repository URL still contains `v1_0`; the current download at the top of this page is **v1.1**.

[Changelog](CHANGELOG.md)
