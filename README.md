# EdgeBoard

**Live demo → [gsterk23.github.io/edgeboard](https://gsterk23.github.io/edgeboard)**

A browser-based toolkit for removing the vig from sports betting markets and identifying positive expected value. Built to make the math behind professional line evaluation accessible and fast.

---

## What it does

Sportsbooks bake a profit margin (the **vig**) into every line they post. A -110/-110 market has a 4.76% hold built in — meaning neither side actually represents a 50% probability. EdgeBoard strips that out to recover the **true market probability**, then lets you test whether any book's price beats that number.

### Three tools in one

**Odds Converter**
Converts between American, decimal, fractional, and implied probability — live as you type.

**Fair Value / Devig**
Enter a market's odds and select a devigging method:
- **Multiplicative** — redistributes margin proportional to each side's price. Standard approach used by sharp bettors and professional models.
- **Additive** — removes an equal probability slice from every outcome.

Supports 2-way and 3-way (e.g., soccer 1X2) markets.

**Multi-book consensus mode** is where it gets useful in practice: enter the same market as quoted across multiple sportsbooks, and EdgeBoard deviggs each independently before averaging. The output shows a per-book implied range alongside the consensus fair probability — so you can immediately see whether books are aligned or whether one is a pricing outlier.

**+EV Calculator**
Compare any sportsbook price against the consensus fair probability. Outputs:
- Edge (your probability minus the book's implied)
- Expected value per dollar staked
- Full, half, and quarter **Kelly Criterion** stake sizing in both percentage and dollar terms

"Use in +EV →" wires the devigged fair probability directly into the calculator in one click.

---

## Methodology

### Devigging

For a two-way market with decimal odds `d_A` and `d_B`:

```
p_A = 1 / d_A
p_B = 1 / d_B
overround = p_A + p_B          # > 1.0; the excess is the vig
hold = overround - 1

# Multiplicative (default)
fair_A = p_A / overround
fair_B = p_B / overround

# Additive
fair_A = p_A - (hold / n)
fair_B = p_B - (hold / n)
```

Extends naturally to n-outcome markets (3-way, futures).

### Multi-book consensus

Each book is devigged on its own terms (its own overround). The resulting fair probabilities are averaged across books, then re-normalized to sum to 1. This prevents a high-vig book from dragging the consensus toward its raw implied probabilities.

### Expected value

```
EV_per_dollar = (fair_prob × decimal_odds) - 1
```

### Kelly Criterion

```
f* = (fair_prob × decimal_odds - 1) / (decimal_odds - 1)
```

Where `f*` is the fraction of bankroll to stake. Kelly returns 0 (no bet) when `EV_per_dollar ≤ 0`.

---

## Stack

- Vanilla JavaScript (ES5-compatible, no build step)
- HTML5 / CSS3
- IBM Plex Mono for numeric output (tabular figures)
- Tested end-to-end in headless Chromium via Playwright

No dependencies, no framework, no API keys. Single HTML file — download and open locally or host anywhere.

---

## Related projects

| Project | Stack | Link |
|---|---|---|
| NFL Prop Predictor | Python, XGBoost, Streamlit | [github.com/gsterk23/nfl-prop-predictor](https://github.com/gsterk23/nfl-prop-predictor) |
| Sports Betting Intelligence Dashboard | Python, SQLite, Power BI | [github.com/gsterk23/sports-betting-dashboard](https://github.com/gsterk23/sports-betting-dashboard) |

---

## Background

Built as part of a broader sports analytics portfolio focused on probability modeling, line evaluation, and edge identification in prediction markets. The devig and fair value concepts here directly mirror the line-setting process used by legal sportsbooks and DFS operators when pricing player props and game lines.
