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

## Comparative calculations · C02–08, C13, C17, C21, C31

Derived for independent fair dice, no unrelated bonuses. Locators use the [matrix key](../06-Comparative-Matrix/Coverage.md). Outcome definitions differ. None of these examples estimates actual session frequency.

* **Help.** K21.145–154 gives T50 → 55 → 60 with zero, one or two eligible helpers, assuming room under all caps. T04 pp6–8,182–183 at 11+ has 10 winning faces. Advantage leaves 100 double misses in 400 pairs, or 75% success. Disadvantage requires both wins, 25%. Advantage does not stack. T07 L3948–54 can change the lead and shares risk. Treating each Blackbox helper as a second independent chance would materially overstate its effect.
* **Thresholds.** T05 ch8 Checks, Step 4. For an ordinary unmodified d20 against DC11 the counts from critical failure to critical success are 1/9/9/1 after natural extremes. At DC10 they are 1/8/10/1. Enumerated each face and checked 1, 10, 11, 20 against the ten-point bands and one-step adjustments. A one-point shift here converts a failure to ordinary success. K8.36–38 instead gates Exceptional by qualification. At T50 levels 2/3/4/5 yield 0/6/11/16 qualifying faces. At T5 all eligible tiers saturate at five including 01. This is quality conditional on access, not added success probability.
* **Distribution.** T07 L155–180,3003–35. Enumerating 81 four-die tuples and expanding (1+x+x²)^4 gives counts 1,4,10,16,19,16,10,4,1 from −4 to +4. Against fixed equal passive opposition, 19 ties and only 5 style results. An eligible +1 changes the latter to 15. K21.95–104 and INV-01 use absolute bands. Do not equate style with a fixed percentile tier.
* **Pool returns.** T08 L45–53,1876. With n positive dice, at least partial is 1−(3/6)^n and at least one six is 1−(5/6)^n. Enumerated miss/partial/six-inclusive counts for one through three dice are 3/2/1, 9/16/11 and 27/98/91. Thus one stress to assist buys 25 then 12.5 percentage points of at least partial. T06 M45–50 ordinary unpushed D6 pool uses the six event for success, so the same two dice give 11/36 against 27/36 for T08 at least partial. Exclude zero pools, pushes and step dice.
* **Opposition.** T13 §§2.3.5–7, identical TN10 without masteries or spends. Each die has 10 misses, 9 ordinary and 1 double result. Even unequal missed rolls separate. Only 20 diagonal pairs stand off, leaving 190 wins each of 400 by symmetry. K21.65,95 T50 each has 2,500 dual failures and 50 matched successes, leaving 3,725 wins each of 10,000. A contest deciding narrative control has less deadlock than ordinary opposed task success. Blackbox already distinguishes relative-only comparisons.
* **Growth.** K0.12 at skill s below 99. Expected increase per mark is (100−s)/100 times the mean of min(j,99−s) for j=1…4. Enumerating all 2,000 D100/D20 pairs gives 1.25, .125, .09, .0525 and .02 at 50,95,96,97,98. At 99 no check. At 98 the two winning faces include 100, each granting one point. Substituting the task critical-failure rule would halve that rate.
* **Initiative.** K25.24–32 effective DEX/PER 49/50 → 50/50 changes stat 49 to 50 and modifier −1 to 0, using floor even below zero. Against a fixed IM0 opponent the strict score advantage rises from 171/400 to 190/400 (sum 1…18 versus 1…19). Tiebreaks still apply. This can alter the ordering in B03 without authorizing a new action.
* **Recovery.** K13.55 stable, moderate, four HP below full, no further losses. At R59 without care four eligible intervals are necessary. At R60 two restore HP but reassessment still waits until three. With successful qualifying care every interval, ceiling of 4/3 still cannot shorten that floor. T08 L2188 recovery progress and T13 §2.8.3 consequences cannot supply missing Blackbox care prerequisites.


## Findings resolution checks

[Documentation test](../07-Blackbox-Gap-Analysis/Discrepancies.md) and [round traces](../07-Blackbox-Gap-Analysis/Ambiguities.md) use the audit baseline. These are desk checks. Proposed sequencing has no canonical force.

* B01. On EQ-108 with full 2 Hull, the Low profile disables on 15 of 20 faces, Moderate on all 20. Difference equals the five faces in the first base band. An open occupant also sees the one-point profile shift before HP clamp. This verifies why the conflicting summary matters.
* B02. Highway minus Urban spans two adjacent steps. Urban minus Urban spans none. A slower pursuer's chance of closing switches from zero to 3,725/10,000 at equal T50 under the alternative scene assumption. This is conditional on feasibility.
* B03. With A rolling 49 against 50, a B roll of 51–58 at 60 succeeds with margin 9–2. At 50 each fails. Thus at least eight possible B faces reverse the strict winner for that fixed A roll. Face 59 at 60 instead ties margin 1. The example does not estimate how often an intervening change occurs.
* B04. Local independent caps allow at most four hits in the two-member, two-target example. Two contributions assigned once can produce at most two. This is a ceiling comparison with qualifying rolls, not a prediction of observed harm.
* The six-system checks in [Audit](../07-Blackbox-Gap-Analysis/Audit.md) include team roll probabilities, conditional costs and elapsed-time floors. No human playtest or balance verdict follows.

## D08 implementation checks

Canonical d8d8bcca43debc2bad7f641248793a5676a2751c versus 491fd45dabf9ecd0da019fdeadd273aafadc5853. Research checkpoint f9b074f9706fb12d4ed75cd0aa5fc0e88e70bb34. All four resolved in the same implementation commit. Freeze Record and Migration Register record limited exceptions. Character Creation L253 already carries 2026-12-15. Original comparison citations retain old line numbers.

* B01. Hazards and Animals L23 now routes to Combat L431–436. EQ-108 open at 2 Hull, armor 0, Slow fixed obstacle. Both paths use Low and the same D20. At 5 the vehicle retains 1 Hull and is damaged, occupant harm 1. At 6 Hull reaches zero. All 20 faces checked, 15 disable. No profile or mitigation changes.
* B02. Combat L403–425,433. EQ-111 Highway vs EQ-115 Urban on an open route permits automatic separation. GM-declared Urban vs Urban removes that advantage. A current Urban fixed impact uses Moderate even for a Highway catalogue vehicle. Half Hull gives −10 without class demotion. No journey conversion.
* B03. Combat L419–429,455–461, Time and Actions L21,30–32,77. Start near, Road pursuer A and Highway quarry B. At 18 A commits one main. At 13 A’s passenger spends their main on a legal vehicle check. B spends the reaction and loses. Two harm less one applicable armor takes B from 7 to 6 of 12. At 9 B commits one main and resolves once. A 49/50 succeeds, B 56 against adjusted 50 fails. End engaged with no free capture, extra movement or reaction. Without damage B 56/60 wins by margin 4 over 1, ending far. At equal 50, 40/40 or 70/80 holds near. Disable B or end pursuit by withdrawal before 9 and there is no contest. A’s main remains spent. No change to escape or six-second round timing.
* B04. Combat L233–255 and summary L302,309. Two eligible members with two strong wins produce two hits per target, first hit bonus per target only. No +5 for membership. Checked 210 single-target size/reach/degree cases and 2,835 pairs across sizes 2–8, reach 0–8 per target and five shared outcome levels. Independent ceilings, reaction, mitigation and attrition retained.

Focused cross-reference review included F11, R02, F12B/C, Optional Rules, travel, GM index and sheet references. No new conflict found in reviewed material. Scenario walkthroughs and bounded calculations only. Human playtest and Claude review remain unverified. Source holds and partial coverage remain unchanged.

Remote main readback matched all four intended files. GitHub returned no push workflow runs or commit statuses for this change at verification. No CI pass claimed.
