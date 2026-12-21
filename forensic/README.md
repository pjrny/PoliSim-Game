# Forensic engine tap-in (branch: forensic-engine-tapin)

Purpose: connect PoliSim-DBE to the Authentic Human forensic engine
(Cloudflare Workers AI + OpenRouter free tiers, meta-prompt v1) so
simulation results are scored daily against real economic data and the
simulator is enriched per year. Aligns with repo Phase 2 (Cloudflare
Worker + D1) and Phase 3 (FRED/World Bank/IMF pipeline + backtest/
calibration) — this branch is the tap-in point, main stays untouched.

## Tap-in points found (2026-12-20 inspection)

- game/data/history.json + game/data/fred_official/ — real US baseline
  (FRED/HUD/CDC) the sim already compares against.
- game/js/engine.js, fiscal_engine.js, big_cycle.js — core math:
  policy levers x Dalio Big Cycle determinants, quarterly turns.
- game/js/attribution.js, delayed_outcomes.js — outcome attribution,
  the natural scoring surface.
- game/js/live_feed.js, realworld_events.js, weekly_events.js —
  real-world event ingestion points.
- game/js/macro_v1.js, market_data.js, fiscal_data.js — metric series.
- node game/test.js / fiscal_test.js — engine self-tests to extend
  with calibration checks.

## What the forensic lane adds

1. Results export: each run emits JSON (seed, levers, quarterly metric
   series, election outcomes) to a results/ folder or Worker endpoint.
2. Daily scoring: Worker pulls FRED/World Bank/IMF series via public
   APIs, scores sim-vs-real (error, calibration, drift per metric),
   stores in D1, digests to the morning verification queue.
3. Per-year deep dive: free-model synthesis of where the sim diverged
   and why, verified before any coefficient change. Math changes are
   proposals (approve/edit/skip), versioned like the meta-prompt.
4. Analytics endpoint: POST a run, get calibration calculations back.

## Rules

- Additive only on this branch; no main changes without owner ruling.
- No secrets in repo (OPENBB_API_KEY etc. stay in Actions secrets /
  Worker secrets). Public research data only to free-tier models.
- Coefficient/elasticity changes require backtest evidence attached.
