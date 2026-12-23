# stasis-quantile-forecaster

Zero-dependency Python 3.13 quantile forecaster for bounded event-attribution time series using standard-library modules only (`os`, `zlib`, `json`, `math`).

## Modeling approach

- **Dual-scale exponential volatility & jump damping**: Combines fast, medium, and slow half-lives (`18.0`, `65.0`, `220.0` minutes) with outlier damping (`jump_k=5.5`) and Bernoulli variance scaling.
- **Rational survival stasis & horizon adaptation**: Models tick stasis decay via a rational hazard function (`stasis_pow=0.68`, `stasis_k=2.5`) blended with causal multi-horizon scaling.
- **Boundary-damped tail quantiles**: Computes monotonic `[0.05, 0.25, 0.50, 0.75, 0.95]` quantiles with lower and upper boundary damping near `[0, 1]`.

## Usage

```bash
INPUT_DIR=input OUTPUT_DIR=out python3 main.py
```
