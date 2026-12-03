# AI-use disclosure

**Tool:** Claude (Anthropic), used through claude.ai.

**How it was used**
- Code: drafting the Module 5 Greek, validation, approximation and profile cells; extending the Plotly dashboard; adding input checks for American exercise.
- Review: checking repository structure, GitHub Pages deployment and consistency between notebook outputs and the dashboard.
- Data: locating Eli Lilly's declared 2026 quarterly dividend. Market inputs (stock price, option quote, Treasury yield, analyst targets) were collected by me from Yahoo Finance and treasury.gov.

**How the output was verified**
- Re-ran the notebook from a clean state; all original Module 4 assertions and the new Greek checks pass.
- Greeks agree with finite-difference repricing to the documented tolerance and with Greeks read from the CRR lattice.
- Checked put-call parity, bounds and convergence outputs by hand against the printed tables.
- *[Add anything you checked yourself, e.g. one Greek or the option price recomputed by hand or on the BA II+.]*

**What I revised or rejected**
- *[Fill in, e.g. rewrote the memo in my own words; changed the selected contract; rejected X.]*
