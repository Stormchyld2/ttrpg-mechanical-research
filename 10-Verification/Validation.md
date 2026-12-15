# VAL-01 · Defensive reactions · C06, C17–20, C24

Baseline and inherited scope in [audit](../07-Blackbox-Gap-Analysis/Audit.md). D05 targeted desk validation. External benchmarks T06 M129–132,285,297–299 and T08 Resistance and Armor. Blackbox Combat L12–18,37,44–68,231–255, Time and Actions L21,30–42,77,98,115–116, Optional Rules L158–167. These are fictional checks only.

## Model and results

Reuse the verified attack table and prior D20 conversion. Phase 2 Execution Record L33,59–62. Test the unresolved marginal decision, including partial cover and the optional NPC Group. Independent D100s, aware eligible defender at 50 declaring before dice, available reaction once per round. Low fictional profile, no armor. Gross loss below is before HP ceiling, injury feedback, incapacitation or interruption. Each row fixes all targets throughout the round. No push or optional Edge. Cover counts once outside the injury cap. A reduction in gross expectation does not predict survival.

Final acting target | Hit without / with reaction | Mean gross points without / with | Expected reduction
---|---|---|---
30 | 30% / 20.79% | .97000 / .70695 | .26305
40 | 40% / 28.40% | 1.29000 / .95780 | .33220
50 | 50% / 37.25% | 1.61000 / 1.25315 | .35685
70 | 70% / 55.62% | 2.25000 / 1.86540 | .38460

**One versus one.** At 50, opposing reduces hit risk 12.75 percentage points and gross loss about 22.16%. Higher-degree results survive opposition more often. Multiplying defended hit probability by the ordinary mean on a hit would overstate protection.

**Three distinct participants.** At 50 each, without defense expect 1.50 hits and 4.83 points. With one reaction expect 1.3725 hits and 4.47315 points. Probability of at least one hit changes from 87.5% to 84.3125%. Benefit is measurable but limited. Timing among identical guaranteed contests has no expected benefit under these assumptions.

**Timing sensitivity.** Against final targets 30,50,70, fixed gross total is 4.83. Defending the first leaves 4.56695, reserving for the last leaves 4.44540 if it occurs. If only those two choices are available and the later opportunity has probability q, waiting saves more expected gross loss only if q > .26305/.38460 ≈ .684. Equal stakes and continued eligibility assumed. Initiative, uncertainty and the optional Ready reaction change the decision. This does not assume player knowledge of hidden targets.

**Ranged and limited cover.** Starting at 50 with no other changes, partial cover shifts all three checks to 40. With one defense expected hits 1.084, gross 3.5378 and any hit 74.224%. With reaction already unavailable, partial cover alone gives 1.20 hits and 3.87 points. Substantial cover at 30 with one defense gives .8079 hits, 2.64695 points and 61.1871% any hit. Three distinct checks at the same target use 1−(1−defended probability)(1−ordinary probability)². This compares standing states. It does not allow movement during somebody else’s turn. Complete fictional obstruction bars direct checks. Movement on the next eligible turn, withdrawal, parley and disengagement can change exposure where feasible. No guaranteed substitute between turns in an open scene. Hunker Down is provisional and was not assumed.

**Optional NPC Group of three.** One target, all three eligible. One opposed roll with multiplicity capped at three. At 50 expected hits .85 → .6845, gross points 2.485 → 2.03315. Do not conflate this with three separate rolls. Only the first hit receives a degree bonus. See B04 on multiple targets.

## Reproduction and verdict

For a successful acting roll r at target A, let L and U be the number of defender faces strictly above that degree in quality and the number at least that good. At target D, the defender denies the result on clamp(D−A+r,L,U) faces because equality preserves status quo. Sum the complement within each acting band. Independent cross-check partitioned defender results into failures, lower degrees and same-degree strictly smaller signed margins. Winning pair counts in ascending success quality for A=30,40,50,70 are respectively (855,675,450,99), (1190,921,630,99), (1550,1230,846,99), (2300,1875,1287,100). Divide by 10,000 and weight by 2.5,3.5,4.5,5.5. The three previously published matching pairs agree. No repeat of the global harm enumeration.

**Derived and Inferred.** Measurable benefit supported. Timing matters conditionally. Alternatives exist when position, turn and fiction permit. At very unequal ratings benefits may be tiny. Player perception, actual opportunity frequency, pacing, correlated injury penalties and low-HP outcomes remain untested here. Preserve D05. No additional reactions or bonuses recommended.
