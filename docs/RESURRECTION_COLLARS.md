# Resurrection collars

[Development guide](DEVELOPMENT.md) · [Configuration](CONFIGURATION.md)

`[Actions] Resurrection Collars = true` independently controls the resurrection
table's collar picker. It defaults on without changing saved Zombie Equipment
or other settings. Both collar pickers display **Collars**, while their stable
IDs are `ResurrectionCollars` and `ZombieCollars`. Default titles are centralized
in `src/Core/PickerIdentity.cs`. `[Inventory Names] Resurrection Collars` and
`Zombie Equipment - Collars` independently customize their next-open names.

## Integration

- A separate Harmony owner patches only
  `UIResurrectionWindowData.OnCollarPressed`, using a prefix and finalizer to
  bracket picker construction. Initialization failure leaves earlier features
  available. No native consumption or resurrection-start method is patched.
- The existing shared constructor postfix recognizes the active opening scope.
  It requires single callback/predicate delegates declared on and bound to that
  exact resurrection-data instance. Unknown wrappers, owners, or layouts retain
  vanilla. Compiler-generated lambda names are never matched.
- Scope restoration handles nested calls and exceptions; native exceptions are
  returned unchanged. After construction, the policy retains the original native
  predicate, so refresh and click-time validation do not require an active scope.
- The real `UIMultiInventoryWindowData.MultiInventory` remains untouched. Its
  default access includes the player, eligible current-zone storage, and bags
  exposed by the game's helper. For zombie upgrades, storage access depends on
  [how the equipment window was opened](ZOMBIE_EQUIPMENT.md#native-scope-and-action-matching).
- Visibility includes every nonempty ItemType.Collar. The unchanged native
  predicate uses ItemDef.SkullsInBorders(WhiteSkulls, RedSkulls) for selectability.
  Unsuitable collars remain visible and disabled; unrelated items stay hidden.
- Plain items group by full definition ID. The existing validator rejects
  instance properties, durability, bags, internal contents, or capacity, even
  for disabled collars, and restores the original interface on failure.
- The shared session decorates combined counts without changing stored Count,
  UID, or ownership. Selection refreshes real sources and forwards a currently
  accessible representative to the original callback. The callback retains the
  actual item in Collar and updates the normal resurrection UI.

Disabling restores an open picker on the next plugin frame; enabling applies on
the next opening. Neither setting alters a selection already retained by the
resurrection window.

## Selected-slot quantity correction

The same Resurrection Collars setting also controls the selected collar slot's
counter. Vanilla UIResurrectionWindow.RedrawLite calls collarCell.Draw(data.Collar),
which copies the real stack Count into UIItemCell.Value. UpdateCountLabel then
shows that quantity, even though preparation only consumes one unit.

A separate display-only Harmony owner installs postfixes on RedrawLite and Hide.
After the native draw, ResurrectionCollarDisplay identifies only the window's
private collarCell. For a nonempty collar it temporarily renders with Value=1
through the normal UpdateCountLabel method, which hides single-item counters,
then restores the original cached Value in a finally block. It never writes to
the item or replaces its reference. UpdateCountLabelAsRegularItem is deliberately
avoided because it forces counters visible, even for one item. Collars (ItemType
45) are outside CanItemBeEquipped's ranges, so the native normal-item branch applies.

The feature tracks open resurrection windows to redraw the selected slot when the
setting changes. Disabled draws are untouched; disabling restores a fresh native
stack counter, and enabling hides it again. Unchanged settings do not cause
recurring redraws. Hidden windows are forgotten; shutdown restores visible native
slots before unpatching. Display initialization/runtime failure leaves inventory
consolidation available and attempts native restoration; a failed native redraw
is not retried. No global item-cell draw patch is installed. Inventory counters,
zombie-equipment slots, callbacks, tooltips, selected UID/Count, and consumption
remain outside the correction's scope.

## Delayed consumption and native limitations

The game reserves nothing when a collar is selected. PrepareResurrection later
asks the originally captured MultiInventory to remove one unit by selected UID,
then creates the zombie using the collar definition ID. One unit never requires
consumption across multiple stacks. No virtual count is passed to consumption.

CanStartResurrectionWithReason checks Collar.IsEmpty and skull ranges, but does
not verify that the UID still exists in an accessible inventory. Whole-stack
removal can leave the retained object nonempty, and the native multi-inventory
removal does not report failure to resurrection. Consequently, changes after
selection can leave a stale native selection. The mod preserves this behavior:
it does not reserve a collar, rebind after selection, prevent preparation, or
silently consume another equivalent stack. Gameplay reachability of those changes
requires in-game testing; this is not a stale-selection fix.

## Verification

The checks compile the production contract, scope patches, settings declarations,
and shared policy/snapshot/view code against test-only stand-ins. They verify
owner/action isolation, nested/exception cleanup, visible disabled entries,
equivalent totals and variants, source retention, settings independence, and
distinct collar IDs with unchanged titles. They do not execute native skull
arithmetic, Harmony interception, Unity rendering, or resurrection consumption.
Selected-slot checks run the production display feature and postfixes against
small redraw/counter stand-ins. They check exact cache restoration, unchanged
item/reference/UID/Count/callbacks, other-cell isolation, live settings and shutdown,
empty/unrelated slots, and recovery from display or native-redraw failures.

Manual checks:

1. Put equivalent collars in player inventory, bags, and eligible zone storage.
   Check Collars, exact combined totals, separate definitions, and no other items.
2. Test bodies with different skull totals: unsuitable collars must remain
   visible but unselectable, and suitable collars must follow native eligibility.
3. Select, cancel, reopen, and prepare resurrection. Selection/cancellation alone
   consumes nothing; preparation consumes one unit from a real source.
4. Test depletion or movement before clicking, where gameplay permits it. If a
   source changes after selection, compare with vanilla; no new behavior is added.
5. Toggle Resurrection Collars and Zombie Equipment independently. Check live
   disabling, identical default titles, zone-access differences, and regression
   behavior for all existing actions, mouse input, controllers, and empty lists.
6. Select stacks of one, ten, and more across repeated selections. With Resurrection
   Collars enabled, the selected slot must show an icon without a quantity; the
   inventory picker must retain combined totals. Toggle off while the table is open
   to restore the native quantity and back on to hide it. Check cancellation and
   preparation still preserve native behavior and consume only one collar.
