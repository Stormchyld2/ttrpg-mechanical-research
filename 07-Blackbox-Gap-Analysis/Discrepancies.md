# Final mechanical gap register

D10 · B05 closed after independent verification on 2026-12-15. No open finding. [Pre-correction baseline](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/tree/d8d8bcca43debc2bad7f641248793a5676a2751c). Paths below are under Rules and Mechanics unless identified otherwise.

## B05 · C35/C40 · E missing transition dependency · P3 bounded clarification · CLOSED 2026-12-15

**Approved, implemented and independently verified (Claude, 2026-12-15, [verdict](../10-Verification/Claude.md)). Closed.** Core, Signal Lost and Dead Zone. Applies to Advanced or Simulation entering Standard. No new Custom conversion authorized. The following evidence describes the original gap.

**Documented authority.** [Optional Rules L69–71](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/blob/d8d8bcca43debc2bad7f641248793a5676a2751c/Rules%20and%20Mechanics/Optional%20Rules.md#L69-L71), L280, [L296–300](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/blob/d8d8bcca43debc2bad7f641248793a5676a2751c/Rules%20and%20Mechanics/Optional%20Rules.md#L296-L300), L489 and L497 allow boundary changes with review, require continuity and reserve missing conversion rules for owner-approved adjudication. GM authority to establish unknown history does not settle a known fraction. [Survival L755–770](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/blob/d8d8bcca43debc2bad7f641248793a5676a2751c/Rules%20and%20Mechanics/Survival.md#L755-L770) defines the two methods, consequences and protected stamina. Game Master/Game Master Rules L261 requires integer Standard ticks. F28 Reconciliation Record L147,150,165 preserves history. Characters/Character Sheets L150 provides recording space. Neither recording nor retaining the old value supplies a new integer opening balance.

**Reproduction and impact.** Starting clear, one completely missed water day and one half-supplied day under Advanced produce 1.5 water shortage and 5 + 3 protected stamina loss, assuming sufficient stamina. Food stays supplied. At an agreed boundary the group wants Standard. Rounding up to two immediately imposes the physical penalty and HP recovery lock without a new exposure. Rounding down discards half a day. Retrospective Standard scoring would count the half-supplied day as supplied despite the recorded fractional charge. Keeping 1.5 directly violates the integer record. The group can keep playing in its old mode. It cannot execute this specific handover consistently from the cited procedures alone. No claim of a blocker for ordinary survival play.

**External context.** T04 SRD 5.2.1 pp181,185, Dehydration and Malnutrition, and T06 v1.0 p25 lines 58–64 (M315) separate shortage from recovery. Neither is authority for converting Blackbox counters. This finding follows from the internal F28/F20 dependency. Phase 2 Execution Record L79–80 and Migration Register L2064 cover ordinary accounting, not this change of representation. PP-003/004 and D06 remain settled.

**D10 disposition.** Jay approved deferral. [GM-09 B05](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/blob/b0f2767c1c0882131a16fe7da707f3de6417066b/Rules%20and%20Mechanics/Survival.md#b05) at `b0f2767c1c0882131a16fe7da707f3de6417066b` controls. Continue the active fractional method for both categories until both clear. Other mechanics may switch immediately. See [targeted validation](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/blob/b0f2767c1c0882131a16fe7da707f3de6417066b/Phase%204%20Validation%20Matrix.md#b05-targeted-validation) for repeat selections, new shortages during recovery, whole-day controls, stamina limits and dependencies.

**Acceptance.** With the example above, two readers must identify the same applicable method, balance, protected loss and next review without recharging the past. Under the approved deferral, six fully supplied days reduce 1.5 to zero in quarter steps. The next Standard review starts clear. Clearing the balance permits ordinary recovery without granting automatic stamina. Also verify an already clear character and a second uncleared category. Recheck F20/F28 and the tracker only.

## Resolved history

B01–B04 remain closed by D08 and [targeted verification](../10-Verification/Validation.md#d08-implementation-checks). The original [B02–04 evidence](Ambiguities.md) and B01 below retain their original baseline. All earlier pending labels are historical.

**D08 · Resolved at [Blackbox d8d8bcca43debc2bad7f641248793a5676a2751c](https://github.com/Stormchyld2/Blackbox-Protocol-Tabletop/commit/d8d8bcca43debc2bad7f641248793a5676a2751c).** Jay approved B01–04 on 2026-12-15. [Verification](../10-Verification/Validation.md#d08-implementation-checks) supersedes historical pending labels below. Original evidence and line references remain pinned to 491fd45dabf9ecd0da019fdeadd273aafadc5853.

## Historical audit evidence

All records inherit the [audit pin](Audit.md), all-era scope where the named module applies, and **pending Jay, no change authorized**. Blackbox line evidence and T06 M references are Documented. Effects are Derived for fixed inputs. Diagnoses are Inferred and directions Proposed. External references establish relevance only.

## B01 · C23/C36 · Documentation inconsistency · High confidence

**Collision severity.** Combat L395,399–413,423–430 expressly cites Worldbuilding/Hazards and Animals L8,23 H-12. The latter starts at Moderate. The later approved F12B L320 explicitly includes Low for Slow and permits reductions down to Low. T06 M327,330 illustrate event-specific loss. This is a conflicting reference range, with the specific F12B procedure controlling.

At a fictional Slow fixed-obstacle impact with equal adjustments and zero mitigation, Combat L18,58–64 yields 1–4 with mean 2.5. Applying a Moderate floor gives 2–5 with mean 3.5. The difference can cross Injuries and Recovery L12 severity thresholds. Align the H-12 summary to F12B on author approval. Preserve one roll and separate Hull and occupant resolution. Accept when the two lookup routes agree at Slow.


### Owner and exact proposed edit

At the baseline in Audit, Combat L320,395,399,423–428 expressly selects the speed mapping. Worldbuilding/Hazards and Animals L8 defers to Combat. Its L23 is the single contrary severity range found in a collision and H-12 search of the 39 files behind the audit (K0–38). Game Master/Game Master Rules L600 is an index, Survival L796 groups references, Travel and Environment L208 separates journey speeds and L499–505 is historical. Optional Rules L166,183 retains the owner. No second circumstance justifying a Moderate floor was located. Revision history does not establish why the summary differs.

**Proposed only.** Worldbuilding/Hazards and Animals.md L23 H-12, replace only the cell “Moderate profile to Extreme profile by speed” with “Low to Extreme by speed class. Apply Combat F12B, Ramming and collisions, steps 1–3 for vehicle and occupant adjustments.” Keep the warning and mitigation columns.

**Walkthrough.** EQ-108 at full 2 Hull, open, no Hull armor, fixed obstacle at Slow, D20=5. Base 1. Approved Low leaves 1 Hull (damaged, −10) and inflicts 1 on the occupant before HP clamp. A Moderate floor instead leaves 0 Hull (disabled, chase ends) and inflicts 2. Same shared die, no degree bonus. An enclosed occupant's step reduction can mask the disagreement even when Hull differs. No independent condition roll or automatic fuel fire follows from the reference. Combat L18,403,417,425–428 and Injuries and Recovery L12–23 control downstream states. Recommend reference alignment only. This preserves the approved distribution and all presets. No confirmed calculation defect.

[Procedural ambiguity register B02–04](Ambiguities.md) retains the other findings under their original IDs.
