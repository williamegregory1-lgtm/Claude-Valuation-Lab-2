# Valuation-to-Option Pricing and Greeks Lab: Eli Lilly (LLY)

**Live dashboard:** https://williamegregory1-lgtm.github.io/Claude-Valuation-Lab-2/

Prices one listed LLY call three ways (an analyst-belief scenario payoff, a CRR risk-neutral lattice, and the market quote), then measures and validates its Greeks.

![Dashboard preview](assets/dashboard-preview.png)

## Headline result (valued 2026-12-03)

| | Value |
|---|---|
| Contract | LLY 2027-12-17 $1,400 American call (×100) |
| Spot | $1,390.95 |
| Analyst-scenario discounted payoff | **$160.46** |
| CRR value (500 steps, σ = 37.92%) | **$234.39** |
| Market bid / mid / ask | $226.00 / **$232.72** / $239.45 |

| Greek (per share) | Value | Units | Per contract |
|---|---|---|---|
| Delta | 0.6108 | $ per $1 stock move | 61.1 share-equivalents |
| Gamma | 0.000708 | delta per $1 stock move | 0.0708 |
| Vega | $5.39 | per 1 vol point | $539.43 |
| Theta | −$0.34 | per calendar day | −$33.77 |
| Rho | $6.39 | per 1 pct point of rate | $638.78 |

The CRR value sits inside the bid-ask spread. The analyst-scenario value is far lower because analyst targets are much less dispersed (17.6% log dispersion) than the option-implied volatility (σ√T ≈ 38.6%), and the five states cut off the upside tail.

## How it works

```
data/*.csv  ──►  valuation_option_lab.ipynb  ──►  docs/model_results.json  ──►  docs/index.html
 (inputs)          (analysis + validation)          (generated, never typed)      (dashboard)
```

1. **Equity valuation:** spot vs DCF, comparable companies and analyst targets.
2. **Five analyst states:** 5th/25th/50th/75th/95th percentile targets, weighted 10/20/40/20/10%.
3. **Scenario payoff:** probability-weighted call payoff, discounted at the risk-free rate.
4. **CRR lattice:** 500-step American binomial tree with a continuous dividend yield.
5. **Validation:** p* in (0,1), bounds, put-call parity, convergence, early exercise, horizon alignment, market parity and volatility choice.
6. **Greeks (Module 5):** closed-form BSM Greeks, finite-difference and lattice validation, delta/delta-gamma/multi-factor approximation tests, and Greek profiles across price and time.

GitHub Actions re-runs the notebook on every push and deploys the dashboard. If an input or a hard validation check fails, the deploy fails too.

## Model history

- `model_history/v1_initial_model/`: the original Module 4 model (synthetic data, European exercise), unchanged.
- [`CHANGELOG.md`](CHANGELOG.md): what changed in v2 (model improvement) and v3 (Greeks), and why.
- [`AI-USE.md`](AI-USE.md): AI-use disclosure.

## Run it locally

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace valuation_option_lab.ipynb
python -m http.server -d docs 8000   # then open http://localhost:8000
```

## Change the inputs

Edit only the CSVs in `data/`. See [`data/INPUT-GUIDE.md`](data/INPUT-GUIDE.md). Rates and volatility go in decimal form (`0.0471`, `0.3792`).

## Repo map

| Path | What it is |
|---|---|
| `data/` | Company inputs, analyst targets, source documentation |
| `valuation_option_lab.ipynb` | Analysis, validation, Greeks and decision memo |
| `docs/` | Published dashboard and generated JSON |
| `model_history/` | Original Module 4 model |
| `.github/workflows/deploy-pages.yml` | Executes the notebook and deploys to GitHub Pages |
| `instructor/` | Assignment brief, rubric, acceptance checklist |

Not investment advice. Under the stated assumptions the option trades near the model estimate. It is not labelled over- or underpriced.
