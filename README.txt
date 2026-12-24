THE 7TH SAGA: SEVENFOLD BALANCE v1.1
By RetchERezzed

A balance update for The 7th Saga (USA), built on Sevenfold Balance v1.0
Seven distinct apprentices, less grinding and fairer rival battles

CONTENTS
--------
the_7th_saga_sevenfold_balance_v1_1.ips
README.txt

REQUIRED ROM
------------
The 7th Saga (USA), unheadered, 1,572,864 bytes
Clean ROM CRC32: B3ABDDE6
Sevenfold v1.1 alone CRC32: 920AD5E5
IPS CRC32: B89DF499
SNES checksum: 7F4D
Checksum complement: 80B2
SHA-256: 8c963a60e203036f8d0a6bf2bd6e8aba2e7d7d3670f5e417738f1b83abbe3aef

INSTALLATION
------------
1) Back up your ROM and saves
2) Start with the clean USA ROM matching CRC32 B3ABDDE6
3) Apply this IPS with an IPS-compatible patcher
4) Without other patches, confirm the resulting CRC32 is 920AD5E5
5) Open the patched ROM in your SNES emulator

Apply this full patch to the clean ROM, not on top of an older Sevenfold
release. No ROM is included. Earlier v1.0 releases remain unchanged.

OPTIONAL PATCH COMPATIBILITY
----------------------------
Elnard Item Names v0.92: Compatible
Elnard Color Palette v1.0: Compatible
Elnard Level-up Bonus v1.0: Compatible
Elnard Item Stats v1.0: Compatible

These optional patches are not required or bundled. There is one Sevenfold
patch, whether you use none, some or all of them.

For a combined setup:
1) Start with the clean unheadered USA ROM
2) Apply the optional Elnard patches you want
3) Apply Sevenfold Balance v1.1 LAST

Sevenfold takes precedence where changes overlap. Its equipment choices win
over six conflicting bytes in Elnard Item Stats. Its compatibility code keeps
the optional player level-up bonus working while retaining Sevenfold's
removal of rival growth bonuses. The optional bonus stays inactive unless
the separate Elnard Level-up Bonus patch has been installed.

Do not apply these optional patches after Sevenfold. Extra patches change
the ROM CRC32. With all four exact versions above, the combined CRC32 is
3318EC76. The standalone CRC32 remains 920AD5E5.

WHAT v1.1 CHANGES
-----------------
All seven rival apprentices have a limit on a single physical or elemental
hit: 37.5% of the target's maximum HP, rounded up. At 100 maximum HP, the
limit is 38 damage. Physical critical hits are included before the limit.
This gives a healthy character time to react, heal or defend. Wounded
characters can still be defeated. Drain, poison and scripted damage are
outside these two damage limits.

Rival Wilme receives 50% extra battle HP, rounded down, capped at 999.
Playable Wilme and his source NPC stats are unaffected.

Ordinary monsters and bosses keep their existing damage behavior.
Patrof retains its existing selection-time level capture: leader level +5.
Previously raised rival levels are not reduced.

The new code uses space that does not conflict with Elnard Item Names.
Optional Elnard Level-up Bonus uses an independent player-only growth path.

REPORTED BATTLE PROBLEMS ADDRESSED
---------------------------------
Lejes versus Olvan at Patrof: physical spikes now include the critical-hit cap
Olvan versus Kamil at Patrof: tested win without resurrection or memory edits
Olvan versus Esuna: ICE 2 is covered by the elemental damage limit
Lejes versus Wilme: extra rival HP prevents the reported two-hit finish in
our tested buffed-attack case

All four constructed fights were won using legal stage gear and declared
supplies. This establishes viable tested strategies, not a guaranteed win
for every save or RNG sequence. Full natural campaign progression was not
played through. The damage limit does not cover drain, poison or scripts.

DAMAGE-LIMIT EXAMPLES
---------------------
100 maximum HP: at most 38 damage per covered rival hit
130 maximum HP: at most 49 damage per covered rival hit
180 maximum HP: at most 68 damage per covered rival hit

RETAINED SEVENFOLD FEATURES
---------------------------
Seven distinct apprentice roles and revised spell progression
Reduced-grind experience and reward tuning
Equipment and economy adjustments
Removal of hidden rival growth bonuses and rival MP doubling
Maximum-roll seeds: +4 to the corresponding stat
Vanilla spell names

Kamil: balanced fighter and healer
Olvan: durable guardian with healing and protection
Esuna: fast elemental caster with an Ice focus
Wilme: powerful physical bruiser with limited spells
Lux: armored technology specialist with Laser and Thunder
Valsu: healing and support caster with early Ice
Lejes: dark caster with Fire, drain and late control

SPELL PROGRESSION
------------------
Kamil: 3 FIRE 1; 5 HEAL 1; 8 PURIFY; 14 FIRE 2; 16 ICE 1;
       18 HEAL 2; 22 F SHID; 28 REVIVE1; 30 ICE 2; 36 HEAL 3
Olvan: 3 HEAL 1; 7 FIRE 1; 12 DEFNSE1; 17 HEAL 2; 20 PURIFY;
       24 FIRE 2; 28 F SHID; 32 PROTECT; 39 HEAL 3; 42 REVIVE1
Esuna: 1 ICE 1; 4 HEAL 1; 8 ICE 2; 11 BLZRD 1; 12 PURIFY;
       15 PETRIFY; 16 FIRE 1; 18 MPCTCHR; 21 FIRE 2; 27 BLZRD 2;
       30 F BALL; 42 VACUUM1; 56 VACUUM2
Wilme: 5 FIRE 1; 10 HPCTCHR; 14 FIRE 2; 16 POWER; 22 AGILITY;
       28 F BIRD; 32 DEFNSE1
Lux:   4 LASER 1; 8 LASER 2; 12 THNDER1; 18 DEFNSE1; 20 HEAL 1;
       22 F SHID; 26 THNDER2; 34 LASER 3
Valsu: 1 HEAL 1; 3 ICE 1; 4 DEFNSE1; 5 PURIFY; 8 HEAL 2;
       10 REVIVE1; 16 AGILITY; 18 F SHID; 20 POWER; 22 HEAL 3;
       23 EXIT; 27 PROTECT; 30 RANER; 34 REVIVE2
Lejes: 1 FIRE 1; 3 HPCTCHR; 6 PETRIFY; 10 F BIRD; 12 DEFNSE2;
       16 FIRE 2; 20 MPCTCHR; 26 F BALL; 28 RANER; 38 BLZRD 1;
       40 VACUUM1; 52 VACUUM2

TESTING
-------
Tested in Mesen 2.1.1 with constructed complete rival battles, targeted
native combat and event checks, and optional-patch growth tests across all
seven characters. Full natural campaign progression is not claimed.

SPECIAL THANKS
--------------
Nati for 7th Saga Redux, 7th Saga: The New Class and The 7th Saga Game
Mechanics Guide

zgoat17 / Dr. Fail for The 7th Saga ROM Data Guide

Shatai for Easier 7th Saga, culix for 7th Saga: Edited Edition, and
QortalSeth, ze1 / zanto1 and IrohDW for public editors and table research

JoeHiYo for the Elnard patches and gameboy9 for the player-growth work
credited by Elnard Level-up Bonus

The GameFAQs 7th Saga community and ROMhacking.net, RomHack Plaza and
Romhack.ing for preserving research, tools, hacks and documentation

Sevenfold Balance is a separate patch with its own balance decisions

ADDITIONAL GAMEPLAY CHECKS AND HELP
-----------------------------------
Final standalone v1.1 checks include victories, XP awards and overworld
returns against all seven rival identities, a Valsu/Monmo Fire Bottle route,
Gariso and the transition into the past, and Gorsia through the credits.
These use declared test encounters or imported checkpoints. They are not
a continuous new-game-to-ending campaign or every story branch.

Player guide, complaint coverage and complete test boundaries:
https://github.com/RetchERez/7th_Saga_Sevenfold_Balance_v1_0

The original encounter system, story, rune-theft recovery and other
original mechanics remain. This is not a claim to fix every complaint
or every exploit in the original game.
