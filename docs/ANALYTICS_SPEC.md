# Analytics Specification

Status: proposed normative definitions  
Initial instrument: dated ES futures contract; continuous series only under an approved roll policy

## 1. General contract

Every analytic implementation must declare:

- identifier and semantic version;
- eligible instruments, sessions, and input fields;
- event interval, lookback, horizon, timezone, and annualization basis;
- exact missing/stale/outlier policy;
- parameters and parameter-set version;
- output units and observed/derived/inferred/scenario classification;
- maximum input event/publication time (`as_of`) and source watermark;
- minimum history and warm-up status;
- quality status and reason flags;
- numerical tolerance and independent validation reference.

The formulas below are definitions, not evidence that an output predicts returns. Software tests establish correctness; walk-forward studies establish usefulness.

## 2. Shared conventions

Let `P_t` be a positive close or trade price at event time `t`. Use log return:

$$
r_t = \log(P_t/P_{t-1}).
$$

Do not bridge scheduled session breaks, contract rolls, or missing intervals unless the analytic explicitly models that return. Regular trading hours (RTH), extended trading hours (ETH), and overnight components are calculated separately before any declared aggregation.

Defaults requiring approval during Phase 0:

| Convention | Proposed baseline |
|---|---|
| Intraday sampling | 5-minute close-to-close for RV baseline; 1-minute bars retained |
| Annualization | 252 trading days for daily variance; actual configured intervals/session for intraday |
| Timezone/display | Exchange timezone plus UTC API timestamps |
| Price input | Dated ES contract; no silent continuous-series substitution |
| Missing bar | Mark incomplete; do not synthesize a zero return |
| Robust normalization | Rolling median and MAD by instrument/session/time bucket |
| Numeric precision | float64 calculation; fixed decimal canonical prices; analytic-specific tolerances |

## 3. Price and trend

### 3.1 Horizon return

$$
R_{t,h}=\log(P_t/P_{t-h}).
$$

Output: decimal log return, horizon, price field, and completeness. MVP proposed horizons are session-to-date, 30 minutes, 2 hours, 1 trading day, and 20 trading days. Horizon availability depends on the approved roll policy.

### 3.2 Trend state

The MVP must start with an explainable, non-optimized definition. Proposed component set:

- sign of `R_{t,h}` for approved horizons;
- exponentially weighted mean return divided by an exponentially weighted volatility estimate;
- close relative to session VWAP.

Each component is emitted independently. A categorical `up`, `neutral`, or `down` state may be emitted only with versioned thresholds and an explanation array. It is not a trade signal.

Tests:

- scale invariance under multiplying all prices by a positive constant;
- zero returns for constant prices;
- no output before full warm-up;
- no return across a roll/break unless policy permits it.

## 4. VWAP and volume structure

### 4.1 Trade-based VWAP

For eligible trades `i` since anchor `a`:

$$
VWAP_{a,t}=\frac{\sum_{i=a}^{t}p_i q_i}{\sum_{i=a}^{t}q_i}.
$$

If only bars exist, the bar approximation must be named `bar_vwap_proxy`, use a declared representative price (proposed typical price `(H+L+C)/3`), and never be labeled exact trade VWAP.

Anchors in the prototype: session open and user-selected replay timestamp. Future named anchors need an event source and cannot be backdated using future knowledge.

Quality behavior:

- no output when cumulative eligible volume is zero;
- corrected/busted trades follow the source revision policy;
- exclude non-price-forming conditions only through a versioned eligibility table.

Invariants: VWAP lies within eligible min/max trade price and is unchanged by splitting one trade into equal-price child trades.

### 4.2 Volume profile

The profile allocates eligible volume to deterministic price bins of width `b`, preferably an integer number of ticks. Trade data assigns volume to the trade-price bin. A bar-only approximation must name and version its allocation rule.

- Point of control (POC): bin with maximum volume; ties use a deterministic rule (proposed closest to session VWAP, then lower price).
- Value area: expand from POC by the adjacent higher-volume side until at least parameter `a` of total volume is included (proposed `a=0.70`). Exact tie behavior is versioned.
- HVN/LVN: local prominence definitions are research parameters; the prototype may show POC/value area without claiming nodes.

Outputs: bin edges/centers, volume, percentage, POC, value-area low/high, method, and approximation flag.

Tests cover tick alignment, conservation of total eligible volume, tie behavior, empty input, and invariance to input ordering after event-time sort.

## 5. Realized volatility

### 5.1 Realized variance

For valid, equally sampled intraday returns in a declared window:

$$
RV_{t}^{var}=\sum_{j=1}^{M} r_{t,j}^{2}.
$$

This is realized variance over the window and has squared-return units. Do not call it annualized volatility.

### 5.2 Annualized realized volatility

If a full-day variance estimate is available:

$$
RV_t^{ann}=\sqrt{A_d\,RV_t^{day}}, \qquad A_d=252.
$$

For a partial session, either publish cumulative variance without annualizing or scale using a validated intraday variance curve. Naively multiplying partial-session variance by elapsed-time ratio is not the default.

Multi-day annualized value over `n` daily realized variances:

$$
RV_{t,n}^{ann}=\sqrt{\frac{252}{n}\sum_{d=t-n+1}^{t}RV_d^{day}}.
$$

This resolves the research document's ambiguity between sum-of-squared-return realized variance and root-mean-square annualized volatility.

### 5.3 Intraday variance curve

For time bucket `u`, estimate the historical cumulative fraction:

$$
f_u=\operatorname{median}_d\left(\frac{RV_{d,0:u}}{RV_{d,full}}\right).
$$

Use only prior sessions available at the current `as_of`. Emit current cumulative variance, historical percentile, `f_u`, sample count, window, and completeness. Buckets require enough comparable sessions and the same RTH/ETH definition.

### 5.4 Semivariance and jumps

Upside/downside semivariance and bipower-variation jump proxies remain post-MVP unless explicitly added to a roadmap slice. Their definitions must not be inferred from display labels.

Tests:

- variance is nonnegative and zero for constant prices;
- scaling all prices leaves log-return variance unchanged;
- no look-ahead in the intraday baseline;
- missing/break intervals behave as configured;
- hand-worked and independent library/reference cases agree within tolerance.

## 6. HAR-RV forecast

Use daily realized variance from a fixed intraday sampling definition. The baseline is:

$$
\log(RV_{t+1}+\epsilon)=
\beta_0+
\beta_d\log(RV_t+\epsilon)+
\beta_w\log(\overline{RV}_{t-4:t}+\epsilon)+
\beta_m\log(\overline{RV}_{t-21:t}+\epsilon)+e_{t+1}.
$$

Requirements:

- `epsilon` is a versioned numerical floor justified by data scale.
- Weekly and monthly means use only observations known at forecast creation.
- Training is rolling or expanding; the first baseline is ordinary least squares with documented refit cadence.
- Forecast conversion back to variance declares whether and how lognormal bias correction is applied.
- Output includes forecast horizon, variance, annualized volatility, prediction interval if validated, training cutoff, coefficients, sample size, and quality.
- Benchmark against historical mean and last-value forecasts.

Evaluation:

$$
QLIKE(y,\hat y)=\frac{y}{\hat y}-\log\left(\frac{y}{\hat y}\right)-1,
$$

plus MSE on log variance and calibration by volatility regime. `y` and `hat y` must be positive and horizon-aligned.

Tests cover design-matrix construction, lag boundaries, coefficient recovery on synthetic data, positive inverse-transform output, serializable model artifacts, and strict training cutoff.

## 7. Risk multiplier

The MVP risk output is a volatility target multiplier, not position advice:

$$
m_t^{raw}=\frac{\sigma_{target}}{\max(\hat\sigma_t,\sigma_{floor})},
$$

$$
m_t=\operatorname{clip}(m_t^{raw},m_{min},m_{max})\times q_t\times l_t.
$$

Where:

- `hat sigma_t` is the horizon-aligned forecast annualized volatility;
- `q_t` is a data-quality factor in `[0,1]`, with blocking quality forcing zero/unavailable;
- `l_t` is a separately explained liquidity factor in `[0,1]` when validated, otherwise `1`;
- target, floor, cap, and factors are approved versioned configuration.

Outputs expose raw multiplier, cap/floor effects, quality/liquidity factors, final multiplier, units, and reasons. The product must not convert it into contracts without account equity, stop distance, and mandate-specific rules; portfolio sizing is out of MVP scope.

Tests: monotone non-increasing in forecast volatility, bounds, zero/unavailable on blocking quality, and component-to-final reconciliation.

## 8. Flow and liquidity

These analytics are conditional on qualifying trades/quotes.

### 8.1 Trade-signed CVD

$$
CVD_t=\sum_{i\le t}s_iq_i, \quad s_i\in\{-1,0,+1\}.
$$

The classifier method and version are mandatory. Provider aggressor side is preferred. Quote-test or tick-rule inference reports an unknown fraction and quality. Unknown (`0`) volume is excluded from signed total but included in denominator diagnostics.

Outputs: signed cumulative volume, buy/sell/unknown volume, classification coverage, reset anchor, source venue.

### 8.2 Top-of-book imbalance

Snapshot imbalance:

$$
OBI_t=\frac{Q_t^b-Q_t^a}{Q_t^b+Q_t^a}.
$$

No output when denominator is zero. This is not event-based OFI. A Cont-style order-flow imbalance requires consecutive quote event semantics and its own versioned event rules; the UI must not conflate the two.

### 8.3 Spread and microprice

$$
mid_t=(bid_t+ask_t)/2,
\qquad relspread_t=(ask_t-bid_t)/mid_t.
$$

Top-of-book microprice proxy:

$$
micro_t=\frac{ask_t Q_t^b+bid_t Q_t^a}{Q_t^b+Q_t^a}.
$$

Crossed/locked/stale quotes follow quality policy. Outputs state venue and sampling; they are not global liquidity.

Tests cover bounds (`OBI` in `[-1,1]`, microprice within valid spread), symmetric book behavior, zero sizes, quote ordering, classifier fixtures, and venue isolation.

## 9. Breadth (production Phase 6)

For effective point-in-time constituent set `C_t`:

$$
BreadthAboveVWAP_t=\frac{\sum_{i\in C_t}w_i I(P_{i,t}>VWAP_{i,t})}{\sum_{i\in C_t}w_i}.
$$

Equal weight (`w_i=1`) is the default; cap-weighted is a separate series. Output coverage count/weight, missing members, membership publication version, and constituent price as-of dispersion. Suppress or degrade when approved coverage falls below a threshold.

Advance/decline and up-volume measures require explicit reference close, corporate-action adjustment, halt/missing policy, and effective membership. Tests include historical membership, split-adjusted examples, coverage thresholds, and no survivorship leakage.

## 10. Options analytics (production Phase 7)

### 10.1 Quote eligibility

Reject or flag crossed, stale, impossible, zero/negative, extremely wide, and no-arbitrage-violating quotes under versioned rules. Preserve bid and ask IV bounds when midpoint precision is unjustified.

### 10.2 Pricing models

- SPX European cash-settled options: Black-Scholes-Merton or forward/discount-factor equivalent.
- Futures options in future markets: Black-76.
- American ETFs such as SPY/QQQ require an early-exercise-aware model and dividend/borrow inputs and are out of the first options slice.

Forward log-moneyness:

$$
k=\log(K/F_T), \qquad w(k,T)=\sigma^2(k,T)T.
$$

The first production options slice uses liquid quote interpolation for basic ATM/term/skew diagnostics. It must not claim a globally arbitrage-free surface. An arbitrage-controlled SVI/spline surface is future research work.

### 10.3 Implied volatility solver

Solve model price equals eligible option price with a bracketed method and explicit lower/upper volatility bounds. Return failure reasons, price source (`bid`, `mid`, `ask`), forward, discount factor, time-to-expiry/calendar, and model version.

Validate against analytic prices, put-call parity within market spreads/carry uncertainty, monotonicity, and independent reference cases.

### 10.4 Term, skew, and expected move

- ATM IV: interpolated at `k=0` inside a qualified liquid range.
- Term slope: difference or annualized total-variance slope between named maturities; label exact convention.
- Skew: proposed 25-delta put IV minus 25-delta call IV; delta convention must be fixed. A raw strike slope is a separate analytic.
- Expected move proxy:

$$
EM=F_T\sigma_{ATM,T}\sqrt{T}.
$$

Output both price units and percent, with expiry/time convention. It is a volatility scale under model assumptions, not a containment probability.

### 10.5 OI concentration

Aggregate prior-published OI by strike and expiry. At minimum output OI, OI change using compatible publication dates, distance from forward/spot in forecast-volatility units, and data age. Direction/support/resistance is not inferred.

The research `WallScore` weights are unvalidated and therefore excluded from MVP until preregistered and tested.

## 11. Research-only exposure analytics

### 11.1 Unsigned gamma concentration

$$
UGC_i=OI_i M_i |\Gamma_i|S^2(0.01).
$$

This shows concentration without a dealer sign claim.

### 11.2 Scenario GEX

$$
GEX_i^{(c)}=s_i^{(c)}OI_iM_i\Gamma_iS^2(0.01),
\qquad GEX^{(c)}(S)=\sum_iGEX_i^{(c)}(S).
$$

`c` indexes named sign scenarios. A zero-gamma level is a root found by repricing the entire eligible chain over spot under each scenario. Publish scenario roots/ranges and no-root/multiple-root cases; never label the result observed dealer inventory.

### 11.3 Vanna/charm scenarios

$$
\Delta Hedge_{vanna}^{(c)}\approx-\sum_i Position_i^{(c)}Vanna_i\Delta\sigma_iM_i,
$$

$$
\Delta Hedge_{charm}^{(c)}\approx-\sum_i Position_i^{(c)}Charm_i\Delta tM_i.
$$

These require a position scenario, IV/time shock, surface/model version, and hedge convention. They are conditional sensitivities, not predicted trades.

Release gates for all exposure analytics: quality-controlled surface, explicit OI publication timing, contract/settlement tests, at least three sign scenarios, numerical bump validation of Greeks, and out-of-sample interaction studies.

## 12. Regime and setup presentation

No opaque score ships in the MVP. The state payload includes components:

```text
component, direction (-1/0/+1 or continuous), confidence,
quality, value, threshold/percentile, horizon, as_of, explanation
```

If a later composite is approved:

$$
Score_t=\sum_j w_j x_{j,t}
$$

it must expose all `w_j x_j`, avoid double-counting correlated transforms, define missing-component behavior, benchmark against simpler models, and version weights. Confidence cannot be derived solely from score magnitude.

## 13. Thresholds and normalization

Prefer empirical, point-in-time thresholds by instrument, session, and time bucket:

$$
z_t^{robust}=\frac{x_t-\operatorname{median}(x_{<t})}{1.4826\,MAD(x_{<t})}.
$$

Define behavior for zero MAD, minimum sample size, rolling window, winsorization, and structural breaks. Percentiles are calculated on prior observations only. Threshold selection occurs in training/validation data and is frozen before the test period.

## 14. Validation matrix

| Family | Software validation | Statistical/product validation |
|---|---|---|
| Price/VWAP/profile | Hand examples, properties, aggregation reconciliation | Usability and level-event studies only if predictive claims are made |
| RV | Independent calculation, invariants, missing/session tests | Forecast calibration and regime stability |
| HAR-RV | Synthetic recovery, cutoff and serialization tests | Walk-forward QLIKE/log-MSE vs naive baselines |
| Risk multiplier | Monotonicity, caps, explanation reconciliation | Drawdown/exposure stability; no return optimization alone |
| CVD/OBI/liquidity | Recorded sequence cases and bounds | Forward-response decay by liquidity/volatility regime |
| Breadth | Membership/corporate-action point-in-time tests | Incremental value beyond ES price/trend |
| IV/term/skew | Reference prices, solver/Greek finite differences, parity checks | Quote coverage/stability and horizon-aligned RV comparison |
| OI/GEX | Publication timing, units, repricing/scenario tests | Scenario robustness and interaction with liquidity/price shock |

All predictive studies include realistic timestamps, spreads/slippage where a trading outcome is claimed, walk-forward splits, parameter stability, multiple-testing records, and an untouched test period.
