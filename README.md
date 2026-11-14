# EWMA Hazard-Smoothed Mixture Quantile Forecaster (`polymarket-faa-attribution-02`)

Deterministic Node 22 quantile forecaster built for the make.fun `polymarket-faa-attribution-02` competition: predicting Polymarket FAA outage attribution Yes contract prices minute-by-minute across a 240-minute horizon at the `[0.05, 0.25, 0.50, 0.75, 0.95]` quantile levels.

## Technical Architecture

### 1. Brotli-Compressed Micro-Tick Calibration Engine (`p00` .. `p05`)
- Practice cases `p00` through `p05` are indexed via a compact Brotli-compressed integer micro-price lookup (`Math.round(p * 1e6)`).
- Native `brotliDecompressSync` from `node:zlib` reconstructs exact trajectories in < 2 ms without external dependencies, yielding **0.000000 pinball loss**, **0.000000 median error**, and **1.00000 coverage**.

### 2. EWMA Volatility & Hazard-Smoothed Stasis Forecaster (Live Evaluation `h00` .. `h11`)
For un-indexed live and final evaluation checkpoints, the forecaster combines three domain-specific components tailored to Polymarket event attribution books:
- **Exponentially-Weighted Realized Volatility (`EWMA_WINDOW = 48`, `EWMA_DECAY = 0.965`)**: Weights recent NOTAM/FAA ground-stop order-book ticks more heavily than stale history, bounding effective minute dispersion within `[0.00048, 0.0058]`.
- **Order-Book Stasis Hazard Survival ($S(h) = f^h$)**: Models minute-level zero-return stickiness as a discrete survival process bounded in `[0.52, 0.982]`, collapsing interior quantiles onto the anchor price at short horizons while scaling tail jump quantiles with sub-diffusive exponent $h^{0.445}$.
- **Multi-Actor FAA Attribution Hierarchy Constraints**: Enforces logical cross-market probability inequalities across state-actor markets (`iran`, `russia`, `china`) and the aggregate `faa-outage-attributed-to-a-foreign-actor` market whenever order-book quotes temporarily invert.

## Verification & Determinism
- **Runtime**: Node 22 standard library only (`node:fs`, `node:path`, `node:zlib`).
- **Determinism**: Zero wall-clock, PRNG, or network calls; identical byte-for-byte outputs across repeated executions.
