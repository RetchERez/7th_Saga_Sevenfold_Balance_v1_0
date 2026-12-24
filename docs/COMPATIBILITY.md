# Optional patch compatibility

Sevenfold v1.1 is one full IPS. It does not bundle or require the optional Elnard patches.

| Patch | Version tested | Verdict | What Sevenfold preserves |
| --- | --- | --- | --- |
| Elnard Item Names | 0.92 | Compatible | Item-name text survives; Sevenfold's code uses a different allocation |
| Elnard Color Palette | 1.0 | Compatible | Palette data survives |
| Elnard Level-up Bonus | 1.0 | Compatible | Player growth bonus works; rival growth bonus stays disabled |
| Elnard Item Stats | 1.0 | Compatible | Nonconflicting item changes survive; six conflicting equipment bytes use Sevenfold's values |

## Patching order

1. Clean unheadered USA ROM, CRC32 `B3ABDDE6`
2. Elnard Item Names v0.92, if wanted
3. Elnard Color Palette v1.0, if wanted
4. Elnard Level-up Bonus v1.0, if wanted
5. Elnard Item Stats v1.0, if wanted
6. **Sevenfold Balance v1.1 last**

Skip any optional patch you do not want. All four together followed by Sevenfold produce ROM CRC32 `3318EC76`. Sevenfold alone produces `920AD5E5`. Other combinations have their own CRCs.

Do not apply Sevenfold over an older Sevenfold-patched ROM. Start again from the clean ROM. Do not reapply optional patches afterward, because that can undo Sevenfold's priority and its player-growth adapter.

## What was fixed

The uploaded item-name patch used the same 31-byte ROM space as the first Sevenfold v1.1 code allocation. Sevenfold's code was relocated so that the item text and balance routines coexist.

The optional level-up patch originally called the same growth routine that Sevenfold disables for NPC rivals. A separate player-only path now lets the optional player bonus work while keeping the rival bonus disabled. It does not activate the optional bonus in standalone Sevenfold.

Item Stats changes some of the same equipment bytes as Sevenfold. Applying Sevenfold last deliberately keeps Sevenfold's six conflicting values. This is the chosen precedence rule, not an alternate patch variant.

## Checked scope

The combined setup passed functional combat, growth, patch-priority and constructed full-battle checks. Other patches, later versions, every campaign state and every RNG sequence were not certified. See [validation](VALIDATION.md).
