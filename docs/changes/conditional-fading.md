# Conditional fading by symbol volatility

## What changed

`strategy/drift-phases.js`: the exponential fade rate is now per-symbol
instead of a single scalar.

- High-volatility symbols (own annualized variance above the cross-sectional
  median): `FADING_HIGH = 0.0035`.
- Low-volatility symbols (at or below the median): `FADING_LOW = 0.0005`,
  the head's value.

`unit[i] = sqrt(exp(-fade[i] * age) * own[i] / YEAR)`. The `info` cross-terms
`unit[i] * unit[l]` are unchanged in form and remain self-consistent.

## Why

The head's drift posterior weights old hours almost as much as new ones.
Fading faster lets it follow the current regime. A global fade applies the
same rate to every symbol, including low-volatility legs whose posterior is
already smooth; those legs gain little from faster fading and only add
turnover. Conditioning the fade on each symbol's own variance keeps the
high-volatility legs responsive while leaving low-volatility legs at the
head's rate.

## Expected local result

- Public sample Δ vs head: positive, ~+0.14 to +0.16.
- Mean gross exposure: above 0.5 (low-vol legs keep the head's smoother
  posterior, which supports exposure).
- Doubled-cost Δ: positive or near zero (turnover on low-vol legs is not
  increased).

These are in-sample numbers. The check's fresh paths decide.
