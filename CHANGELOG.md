# Changelog and revision note

The repository shows three stages: the initial model, a documented improvement, and the Module 5 Greeks extension. The initial model is kept unchanged in `model_history/v1_initial_model/`.

## v1: Initial model (Module 4)
- Python notebook converting analyst targets into five weighted states (5th/25th/50th/75th/95th percentiles, 10/20/40/20/10% weights), a discounted scenario payoff, and a 200-step CRR lattice.
- Validation: 0 < p* < 1, no-arbitrage bounds, European put-call parity, lattice convergence (25–500 steps), analyst-horizon alignment, bid ≤ ask.
- Plotly dashboard published to GitHub Pages by GitHub Actions.
- Inputs were **synthetic demonstration data** ("Asteron Systems, ASTR"), priced as a **European** call.

## v2: Model improvement
**What changed**
1. **Real company and contract.** Replaced the synthetic inputs with Eli Lilly (LLY): the FIN 450 DCF ($1,002.59 per diluted share), comparable-company value ($551), 10 dated analyst targets, the Dec 3, 2026 closing price, the matched 1-year Treasury rate, the declared $1.73 quarterly dividend, and a listed LLY call.
2. **American exercise.** LLY options are American. The lattice now prices the contract with early exercise (`exercise_style = american`), and a new check compares American and European values on identical inputs.
3. **Stronger input checks.** The notebook now verifies `maturity_years` against the actual expiration date, records the contract multiplier, flags wide spreads or zero bids, and warns if any input is still marked as a placeholder.
4. **Volatility checked, not copied.** Yahoo quotes 43.28% IV for the call and 32.57% for the put at the same strike and expiry. Market put-call parity holds with the model's rate and dividend inputs (residual about $0.45), so the gap comes from Yahoo's carry assumptions. The model uses the call/put average (37.92%) and reports the CRR value under each candidate volatility, plus the IV implied by the call midpoint (37.61%).
5. **Quote-quality flags:** open interest (66) and volume (4) are low, so the midpoint is treated as a reference, not an executable price.
6. **Lattice steps raised from 200 to 500** to cut discretisation error in both the price and the lattice-based Greeks.

**Why it improved the model**
- The v1 model was correct but described a contract that does not exist. An American call priced as European is mis-specified in principle. For this contract the measured early-exercise premium is zero, as theory predicts when the dividend yield (≈0.50%) is below the risk-free rate (4.71%). The model now *shows* that rather than assuming it.
- The maturity-vs-expiry check catches a common input error (entering 1.0 years for a 379-day option) before it silently changes every output.

**What it affected**
- *Assumptions:* exercise style, inputs, lattice steps.
- *Calculations:* CRR price (American), new early-exercise comparison.
- *Outputs:* every dashboard number now reflects LLY.
- *Validation:* new early-exercise, expiry-consistency, spread, liquidity and placeholder checks.
- *Convergence test (disclosed):* with the real contract, going from 200 to 500 steps moves the price $0.068. That exceeds the original $0.05 absolute tolerance, which was sized for the ~$8 demo option; here it is 0.029% of a $234 price. The original test is **still computed and reported** (it shows as a warning on the dashboard). A relative test (gap < 0.05% of price) was added and is used as the hard stop for convergence. No other original assertion was changed.
- *Visualisation:* contract strip shows expiry and multiplier; the model-checks panel includes the early-exercise test.

## v3: Module 5 Greeks extension
- **Greeks:** delta, gamma, vega, theta and rho from closed-form Black-Scholes-Merton with a continuous dividend yield, using the same inputs and valuation date as the CRR price. Units are stated: vega and rho per 1 percentage point, theta per calendar day, all per share with per-contract (×100) figures.
- **Validation:** central finite differences (S ±0.1%, σ ±0.1 vol pt, T ±1 day, r ±1 bp) plus a second method, Greeks read directly from the American CRR lattice. Tolerances are fixed in advance.
- **Approximation tests:** delta-only and delta-gamma vs full repricing for ±2/5/10/20% stock moves; a multi-factor (stock, vol, time, rate) estimate vs full repricing for a small move and a stress move.
- **Greek checks:** delta in range, gamma ≥ 0, units reported, FD agreement, same inputs as the price, per-share vs per-contract distinguished.
- **Risk profile:** dollar effect per contract of a typical one-day change in each input, and an illustrative delta hedge showing rebalancing after ±5% moves.
- **Dashboard:** new steps 7–9 with Greek cards, interactive delta, gamma and vega profiles across stock prices (today vs three months to expiry), theta across time to expiry, a validation table, and approximation charts. Spot and strike are marked on every price-axis chart.
- **Memo:** restructured to the five Module 5 headings.
