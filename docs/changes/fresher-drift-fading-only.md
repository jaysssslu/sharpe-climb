# Fresher drift posterior (fading only)

This change touches only the drift posterior's fading:

- `strategy/drift-phases.js`: `FADING` 0.0005 -> 0.0035. The drift posterior weights old hours almost as much as new ones, so it averages over regimes that have already turned; fading faster lets it follow the current phase.

No other constants change: `ANCHOR_W` stays 0.35, `AVERSION` stays 38, `HOLD` stays 67, and there is no CBBTC drift scaling.

Local evidence: public Sharpe 6.85 vs head 6.70 (delta +0.150), gross 0.501, invested 99.4%, double-cost delta +0.163, fresh delta +0.142, SE 0.045.
