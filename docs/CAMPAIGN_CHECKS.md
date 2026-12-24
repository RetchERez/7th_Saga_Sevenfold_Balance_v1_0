# Additional v1.1 gameplay checks

These checks used the final standalone ROM, CRC32 **920AD5E5**. The IPS remains **B89DF499**. They extend the earlier Mesen and native-routine tests described in [validation](VALIDATION.md).

## All seven rival identities

Each row is a constructed level-24 field encounter, using Olvan or Lejes, declared equipment and supplies, the original rival initializer and AI, and controller inputs after setup. The temporary encounter selection was restored byte for byte before the first combat command. No HP, MP, stats, items or RNG were edited during combat.

| Hero | Rival | Levels | Actions | Finishing HP / MP | XP awarded | Overworld return |
| --- | --- | --- | --- | --- | --- | --- |
| Olvan | Kamil | 24 / 24 | 7 | 106 / 57 | 1537 | Passed |
| Lejes | Olvan | 24 / 24 | 32 | 130 / 98 | 1537 | Passed |
| Olvan | Esuna | 24 / 24 | 4 | 163 / 69 | 1537 | Passed |
| Lejes | Wilme | 24 / 24 | 8 | 130 / 98 | 1537 | Passed |
| Olvan | Lux | 24 / 24 | 7 | 133 / 69 | 1537 | Passed |
| Olvan | Valsu | 24 / 24 | 5 | 150 / 69 | 1537 | Passed |
| Olvan | Lejes | 24 / 24 | 18 | 141 / 21 | 1537 | Passed |

These are seven successful fixtures, not every hero/rival combination or RNG sequence. They supplement the earlier level-18/23 Patrof pressure tests. They do not change Patrof's leader-plus-five selection rule.

Olvan used Power Axe, Courage Armor and Brill Shield. Lejes used Brill Sword, Seas Robe and Mask, as in the earlier stage-gear review. Each encounter declared Water Rune, Star Rune, two Power Bottles, two Protect Bottles, five Potion 2s and three Magic Herb 1s. The successful policies used Star Rune and one Power Bottle, then attacks and healing when needed. Supplies are setup declarations, not a new economy playthrough.

## Bosses and ending

| Check | Setup and result | Scope |
| --- | --- | --- |
| Gariso | Valsu 40 with generated stats and matching XP; won with 128 HP / 28 MP | Moonlight, buffs, healing and repeated invisibility cycles exercised |
| Gariso aftermath | Continued the victory into Pharano in the past | Rune removal and story transition observed |
| Monmo | Constructed Valsu 40 encounter; Star Rune, Light Rune and five Fire Bottles; finished at 216 HP / 202 MP | Confirms an item-based route despite Valsu's Ice-only attack spell |
| Gorsia | Valsu 53 with generated stats and matching XP; won with 157 HP / 57 MP, then reached the credits | Rune effects, healing, MP recovery and the ending exercised |
| Save conversion | Imported progression serialized by the game's own save routine; checksum verified; cold-booted and loaded | A specific converted save works; this is not certification of all old saves |

The endgame progression came from Ragnarosen's public checkpoint pack on [Zophar's Domain](https://www.zophar.net/savestates/zsnes/7th-saga-the.html). Its boosted character stats were replaced before the counted combat tests. The final Gariso and Gorsia reruns also matched accumulated XP to their starting levels. Gariso stayed at level 40 through Pharano; Gorsia stayed at level 53 through the credits. Its 69 controller decisions used all seven runes, defensive support, Power, healing, one Magic Herb 2 and two Recovery items. This is a successful prepared strategy, not a universal win-rate or natural acquisition test.

A private headless Snes9x 2005 harness, with the historical Snes9x ZSNES-state reader adapted for import, supplied the additional controller tests. The original native-routine and Mesen checks remain separate evidence. Source and action records are retained in the QA materials. No emulator or ROM is included in the public download.

## What this does not establish

A continuous new-game-to-credits campaign, every map and dialogue branch, all seven solo campaigns, natural item acquisition, universal save compatibility, or a guarantee against every possible bug has not been completed. Saves and constructed encounters intentionally skip travel and grinding. This page must not be presented as a full natural campaign certification.

The tests found no additional demonstrated Sevenfold ROM defect requiring a balance change. Failures caused by an incomplete battle policy or the controller harness were retained as QA records and corrected in the harness, rather than treated as game defects.
