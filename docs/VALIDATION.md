# What was tested

This page distinguishes fixes for the reported scenarios from a claim that every possible game state has been tested.

## Reported battle problems

| Scenario | Setup | Observed result |
| --- | --- | --- |
| Lejes vs Olvan, Patrof-style levels | Leader 18, rival 23 | Victory, 70 HP and 20 MP remaining |
| Olvan vs Kamil, Patrof-style levels | Leader 18, rival 23 | Victory, 57 HP and 6 MP remaining |
| Lejes vs Wilme, Sky-stage levels | Both 24 | Victory, 81 HP and 98 MP remaining; four buffed attacks, with Wilme healing twice |
| Olvan vs Esuna, Sky-stage levels | Both 24 | Victory, 98 HP and 69 MP remaining after deliberately exposing an ICE 2 turn |

These four completed fights used constructed checkpoints with declared stage-appropriate gear and supplies. There were no mid-fight stat, inventory or RNG edits. They were run on the earlier balance build; the same 143-byte combat logic was relocated without a behavior change for final compatibility.

The Kamil fight remained demanding and used substantial healing resources. A viable tested strategy is not a promise that every character build or RNG sequence wins.

## Final v1.1 checks

| Check | Coverage | Result |
| --- | --- | --- |
| Standalone regression | 13 native test methods | Passed |
| All four optional mods plus Sevenfold last | 12 functional combat methods | Passed |
| Item-name code protection | Two code/hook preservation tests | Passed after reproducing the old collision |
| Optional growth boundaries | Player decade increments and disabled rival bonus | Passed after reproducing the shared-routine problem |
| Full native level-ups | 84 executions, 42 paired cases, all seven characters | Passed |
| Standalone growth preservation | All 42 comparisons against the pre-adapter build | Unchanged |
| Optional Bonus stat/gain comparisons | 252 stat and 252 gain comparisons | Expected decade bonus |
| Final all-mods live battle | Olvan 24 vs Esuna 24 | Victory, 102 HP and 69 MP; XP awarded and overworld return |
| Final all-mods cold boot | Mesen 2.1.1 | Passed |
| Static patch-priority/composition review | Exact uploaded optional patches and final IPS | Passed |

The final all-mods battle used one Power Bottle and two attacks. The first attack missed, Esuna used ICE 2, and the second attack won. It was a constructed native battle checkpoint, not a natural Sky Rune story encounter.

## Additional bounded coverage

Earlier combat testing included 224 stat fixtures, 252 ordered non-self matchups, 1260 damage checks and 91 native elemental events. Corrected event tests covered 144 callbacks, 72 hero/rival pairing triplets through victory/defeat/reclaim, 56 Rune award cases and 56 loss/reclaim pairs. These event routines are unchanged by the final optional-player adapter.

A historical test-record correction matters: item 5E is **Wind Rune**, and item 62 is **Sky Rune**. The older controller-driven transfer test using 5E establishes Wind transfer. Corrected native Sky tests use 62. No natural Sky quest completion is inferred from the mislabeled test.

## Additional gameplay checks

The final standalone build also received seven complete rival-identity fixtures, Gariso and its transition to Pharano, a Valsu/Monmo item-route test, and a Gorsia victory continued into the credits. These checkpoint-assisted checks are documented in [CAMPAIGN_CHECKS.md](CAMPAIGN_CHECKS.md). They do not establish a continuous natural campaign.

## What is not claimed

- A complete natural campaign playthrough
- Every map/dialogue branch or story-trigger order
- Every RNG sequence or a universal duel win rate
- Removal of all exploits
- Damage-limit coverage for drain, poison or scripted effects
- Save-file compatibility certification
- Compatibility with arbitrary hacks or later versions of the optional patches

The four reported battle scenarios are addressed by the changes and targeted tests. This does not establish that every possible community complaint is resolved.

## Patch provenance

The original v1.0 patch is retained in this repository. The final full IPS was composed from the authenticated previously validated clean-base patch and final changes, with independent write-set review and byte-exact reproduction against the verified working baseline. A fresh original clean-ROM roundtrip was not repeated for the final build because that original source copy was no longer available. This is an explicit verification limit, not a claim that it was performed.

| Artifact/setup | CRC32 |
| --- | --- |
| Required clean USA ROM | B3ABDDE6 |
| Original v1.0 IPS | 24F1B7A0 |
| Final v1.1 IPS | B89DF499 |
| Sevenfold v1.1 alone | 920AD5E5 |
| All four optional patches, then Sevenfold | 3318EC76 |

Standalone ROM SHA-256: `8c963a60e203036f8d0a6bf2bd6e8aba2e7d7d3670f5e417738f1b83abbe3aef`
