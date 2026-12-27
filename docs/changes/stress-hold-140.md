# Raise STRESS_HOLD 0.28 -> 1.4

Single-knob change: `STRESS_HOLD` in `strategy/joint-book.js` from 0.28 to 1.4.
No other parameters changed (`ANCHOR_W` stays at the head value 0.35, `BAND`
restored to the head value 1.4, `AVERSION` stays 38).

## Rationale

- The BAND family is falsified: official delta = 0.0188 against a pass margin
  of 0.2971 (about 16x short). A cost filter that only skips small trades has
  no more to give at this scale; the next test must be structural.
- STRESS_HOLD scales how long a trade must earn its cost while the stress
  regime is on (hold = HOLD * ... * (stressed ? STRESS_HOLD : 1)). At 0.28,
  stressed trades face a much shorter payback horizon, so the joint book
  rebalances aggressively exactly when variance is highest. Raising it to 1.4
  lengthens the stressed payback horizon instead of shortening it.
- Evidence (PR #19, independent synthetic holdout): 256 paths, paired gain
  +0.43, search gain +0.30, positive at double costs, turnover 1.06x head.
  On the public samples the same change is about -0.03 with mean gross about
  0.515: a public-sample loss is expected here and is not fitted away; gross
  stays above the 0.5 floor without adding a second knob to lift it.

## Decision rule

- Official delta < 0.05: stop this family; next test is the PR #22 paired-link
  robustness change.
- 0.05 <= delta < 0.15 and double-cost delta > 0: next single knob is
  AVERSION 38 -> 44.
- Delta >= 0.15: continue the stress direction, one knob at a time.
- Mean gross < 0.5: stop immediately.
