# Master Professional Quantitative Trading Dashboard Report

**Evidence, Models, Signals, Data Architecture, UX, Validation, and Implementation Roadmap**

**Primary markets:** NASDAQ-100 / NQ / QQQ / NDX; S&P 500 / ES / SPX / SPY; major FX pairs; gold / GC / XAU/USD; silver / SI / XAG/USD  
**Master-report date:** July 2026  
**Purpose:** A consolidated technical and trading-design specification combining the strongest material from the deep-research and professional quantitative-trading reports.

> This report is a system-design and research document, not individualized investment advice. Every model, indicator, threshold, and playbook must be validated on the exact instruments, feeds, sessions, execution assumptions, and holding periods for which it will be used.

---

## Table of contents

1. [Executive summary](#executive-summary)
2. [Most important conclusions](#most-important-conclusions)
3. [Signal taxonomy](#signal-taxonomy)
4. [Pricing, volatility, and options framework](#pricing-volatility-and-options-framework)
5. [Unified signal hierarchy and implementation priorities](#unified-signal-hierarchy-and-implementation-priorities)
6. [Asset-class implementation](#asset-class-implementation)
7. [Evidence and effectiveness assessment](#evidence-and-effectiveness-assessment)
8. [Recommended signal combinations and playbooks](#recommended-signal-combinations-and-playbooks)
9. [Market data, vendors, costs, and system architecture](#market-data-vendors-costs-and-system-architecture)
10. [Dashboard design and visualization](#dashboard-design-and-visualization)
11. [Implementation roadmap and calculation guidance](#implementation-roadmap-and-calculation-guidance)
12. [Backtesting, validation, and model governance](#backtesting-validation-and-model-governance)
13. [Indicators to avoid or treat cautiously](#indicators-to-avoid-or-treat-cautiously)
14. [Final recommended MVP](#final-recommended-mvp)
15. [Advanced roadmap](#advanced-roadmap)
16. [Selected references and data resources](#selected-references-and-data-resources)

---
## Executive summary

The most effective dashboard is not the one with the most indicators. It is a layered market-state system that answers five questions:

1. What is the price and volatility regime?
2. Is participation confirming the move?
3. Where are liquidity and positioning concentrated?
4. Could hedging flows amplify or suppress movement?
5. How much risk should be taken?

The strongest practical findings are:

- Realized-volatility measurement, volatility forecasting, trend, liquidity, breadth and disciplined position sizing should form the core.
- Options analytics are most reliable for volatility expectations and positioning context—not precise directional forecasts.
- Public gamma, vanna and charm exposure calculations are estimates built on assumptions about dealer inventory. They should be labelled accordingly.
- SPX options provide the strongest options-derived context for ES/SPY trading. QQQ and NDX should be tracked separately for NQ rather than indiscriminately combined.
- COMEX options are the best transparent derivatives proxy for gold and silver. GLD/SLV options are useful secondary views.
- Exchange-traded FX options capture only part of the market. OTC FX options averaged roughly $634 billion per day in 2025, far exceeding exchange-traded activity, so CME data is a useful but incomplete proxy. [BIS 2025 FX market analysis](https://www.bis.org/publ/qtrpdf/r_qt2512b.htm)
- Raw “options flow,” premium totals, put/call ratios, walls and max-pain levels are frequently overinterpreted.
- Higher-order Greeks become valuable only when the dashboard already has a defensible volatility surface, reliable positions and high-quality intraday data.
- Dealer gamma is best treated as a conditional regime variable: negative estimated gamma plus weak liquidity plus trend confirmation is more meaningful than negative gamma alone.

The recommended build order is:

- **Stage 1:** Market regime, volatility, trend, breadth, VWAP, volume profile, order imbalance, options volatility, basic positioning and risk.
- **Stage 2:** Fitted volatility surfaces, estimated gamma regimes, 0DTE monitoring, classified options flow and cross-market positioning.
- **Stage 3:** Participant-level or open/close data, full-depth books, portfolio-level dealer-inventory reconstruction, event models and execution-aware forecasting.

---

## Most important conclusions

| Conclusion | Evidence | Dashboard implication |
|---|---:|---|
| Realized volatility is persistent and forecastable | Strong | Make RV/HAR volatility forecasting a core module |
| Implied volatility contains forward-looking information | Strong | Display IV relative to its own history and forecast RV |
| Volatility risk premia exist, especially in equity indices | Strong, but directional timing is unstable | Use IV–forecast-RV primarily for volatility and risk decisions |
| Order-flow imbalance explains very short-horizon price changes | Strong microstructure evidence | Useful for confirmation and execution, not long-horizon prediction |
| Trend/momentum works across futures markets over appropriate horizons | Strong long-run evidence | Use multi-horizon trend as a common cross-asset signal |
| Dealer hedging can affect price dynamics | Credible and growing | Use gamma as a conditional regime variable |
| Public GEX accurately reveals actual dealer inventory | Weak | Never label public OI-based estimates “dealer positions” without qualification |
| 0DTE automatically destabilizes SPX | Not supported as a general claim | Track 0DTE dynamically; do not assume it is always short gamma |
| Strike OI automatically creates support/resistance | Plausible but conditional | Require proximity, fresh volume and price/order-flow confirmation |
| Net premium flow predicts direction | Limited and vendor-dependent | Keep out of the MVP or apply a low confidence weight |
| Higher-order Greeks directly predict price | Weak | Use them to model conditional hedging sensitivity, not as standalone entries |
| Max pain predicts expiration price | Mostly anecdotal | Exclude from the main signal engine |

Research using actual SPX market-maker trade records found market makers were generally positive gamma during the examined 0DTE sample. Gamma usually reduced volatility, while the largest estimated volatility increases were not unusual compared with normal changes in realized volatility. [Amaya, Garcia-Ares, Pearson and Vasquez, 2025](https://cdn.cboe.com/resources/education/research_publications/gammasqueezes.pdf)

That does not make gamma irrelevant. Other work finds negative dealer-gamma proxies interact with low liquidity to produce intraday momentum and fragility. The critical variable is therefore:

$$
\text{Gamma state} \times \text{Liquidity} \times \text{Price shock},
$$

not gamma in isolation. [Barbon and Buraschi, “Gamma Fragility”](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3725454)

---

## Signal taxonomy

| Category | Highest-value components | Primary role |
|---|---|---|
| Market regime | Trend, realized-volatility percentile, liquidity, correlation, macro-event state | Regime indicator |
| Price and momentum | Multi-horizon returns, moving-average slope, breakout state, efficiency ratio | Predictive/confirmatory |
| Volatility | RV, HAR-RV, ATR, IV, term structure, skew, IV–RV spread | Forecast and risk |
| Options pricing | Forward price, discount curve, implied dividends, IV solver, no-arbitrage checks | Infrastructure |
| Dealer positioning | Estimated gamma, zero gamma, gamma concentration, vanna/charm scenarios | Regime/context |
| Options positioning | OI by strike/expiry, OI change, delta-weighted OI, expiry concentration | Positioning/support-resistance |
| Options flow | Delta-weighted signed flow, volatility flow, opening/closing activity | Confirmation |
| Breadth | Advance/decline, percentage above VWAP/MA, up-volume, sector participation | Confirmation/regime |
| Order flow | Trade imbalance, order-book imbalance, CVD, absorption, spread/depth | Intraday confirmation |
| Volume structure | Anchored VWAP, volume profile, value area, low-volume nodes | Context/support-resistance |
| Futures positioning | CFTC COT, term structure, basis, roll positioning | Swing context |
| Macro/cross-asset | Rates, USD, credit, volatility, yield curve, economic events | Regime/risk |
| Risk management | Forecast volatility, liquidity-adjusted stops, exposure and correlation limits | Risk |
| Validation | Signal decay, stability, calibration, net performance | Governance |

---

## Pricing, volatility, and options framework

### Model selection by use case

| Model or framework | Best use in this dashboard | Why it belongs | Main limitation |
|---|---|---|---|
| **Black–Scholes–Merton** | SPX/NDX-style European options, initial IV extraction, analytic Greeks | Fast closed form; market-standard implied-vol language. citeturn25view0turn26view0 | Assumes flat vol and continuous diffusion. citeturn26view1 |
| **Black 1976** | ES/NQ/GC/SI/FX futures options | Designed for forward/futures contracts where futures value is reset and forward-style treatment is natural. citeturn13search0 | Still leaves smile/skew to the implied-vol layer. |
| **CRR binomial / tree methods** | SPY/QQQ and other American-style options, especially around ex-dividend dates | Discrete-time tree framework generalizes naturally and converges to Black–Scholes in the limit. citeturn12search0 | Slower than closed form; surface-wide recalculation is heavier. |
| **Jump-diffusion** | Stress testing crash-sensitive wings in indices and metals | Merton’s jump-diffusion was explicitly introduced to allow discontinuous returns. citeturn12search1turn12search7 | Calibration can be unstable intraday. |
| **Local volatility** | Repricing along a fully fitted surface; scenario engines | Captures the entire smile exactly at a point in time; standard “Dupire-style” local vol is the classical smile-fitting extension. citeturn14search9 | Smile dynamics can be wrong for hedging. citeturn14search9 |
| **SABR** | FX-style smile dynamics, commodities, event-centric skew motion | Hagan et al. introduced SABR to handle smile dynamics more realistically than local vol. citeturn14search9 | Most natural for smile/risk management, less direct for broad all-asset dashboarding. |
| **SVI parameterization** | Production IV-surface fitting and interpolation | Gatheral and Jacquier show arbitrage-free SVI fits and demonstrate strong fits on SPX data. citeturn15search1turn15search13 | Parameterization, not a structural pricing model. |

### Option-pricing infrastructure

For liquid European-style index options, Black–Scholes–Merton remains useful as a common language for implied volatility and Greeks:

$$
d_1=\frac{\ln(S/K)+(r-q+\frac{1}{2}\sigma^2)T}{\sigma\sqrt T},
\qquad
d_2=d_1-\sigma\sqrt T.
$$

For futures options, Black-76 is normally the more natural baseline:

$$
C=e^{-rT}[F N(d_1)-K N(d_2)].
$$

The model should not itself generate trades. Its practical value is:

- Converting prices into comparable implied volatilities.
- Computing sensitivities.
- Normalizing strikes using forward moneyness.
- Supporting scenario analysis.
- Detecting inconsistent or stale quotes.

Use midpoint prices only when the quote is reasonably tight. For illiquid options, preserve bid-IV and ask-IV as an interval instead of pretending there is one precise implied volatility.

Implementation requirements:

- Underlying spot or futures price.
- Full option bid/ask and timestamp.
- Strike, expiry and option type.
- Interest-rate curve.
- Dividend or financing assumptions.
- Exercise style and settlement rules.
- Contract multiplier and corporate-action adjustments.

### Greeks and higher-order Greeks

| Greek | Definition | Best dashboard use |
|---|---|---|
| Delta | $\partial V/\partial S$ | Directional exposure and delta-adjusted flow |
| Gamma | $\partial^2V/\partial S^2$ | Hedge sensitivity to spot moves |
| Vega | $\partial V/\partial \sigma$ | Volatility exposure |
| Theta | $\partial V/\partial t$ | Time-decay and expiry scenarios |
| Rho | $\partial V/\partial r$ | Longer-dated rate sensitivity |
| Vanna | $\partial \Delta/\partial \sigma=\partial Vega/\partial S$ | Delta changes caused by IV changes |
| Charm | $\partial\Delta/\partial t$ | Delta drift as time passes |
| Vomma/volga | $\partial Vega/\partial \sigma$ | Convexity to volatility |
| Speed | $\partial Gamma/\partial S$ | How gamma changes around strikes |
| Color | $\partial Gamma/\partial t$ | Gamma evolution toward expiry |

Delta, gamma and vega are essential. Vanna and charm are conditionally useful. Vomma, speed and color are mainly advanced diagnostics.

A common retail mistake is to plot a second-order Greek surface and infer direction from its sign. A Greek measures local sensitivity. It does not reveal:

- Who owns the option.
- Whether the holder is hedging.
- The hedge frequency.
- Whether the exposure is offset elsewhere.
- Whether the hedge will use futures, ETFs, baskets or other options.

### Realized and implied volatility

Realized variance over a session can be estimated as:

$$
RV_t = \sum_{j=1}^{M} r_{t,j}^{2}.
$$

Five-minute returns are a reasonable starting point for retail-quality data. One-minute sampling is more responsive but more sensitive to microstructure noise.

Use:

- Daily, 5-day and 20-day annualized RV.
- Intraday RV relative to the normal time-of-day curve.
- Overnight versus regular-session variance.
- Downside/upside semivariance.
- Jump proxies using realized variance versus bipower variation.

A high-value forecasting baseline is HAR-RV:

$$
\log RV_{t+1}
=
\beta_0+
\beta_d\log RV_t+
\beta_w\log \overline{RV}_{t-4:t}+
\beta_m\log \overline{RV}_{t-21:t}
+\epsilon_{t+1}.
$$

HAR-RV is parsimonious and captures volatility persistence across daily, weekly and monthly horizons. [Corsi’s HAR-RV research](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=626064)

For options, fit IV against forward log-moneyness:

$$
k=\log(K/F_T),
$$

not raw strike. Store the surface as $\sigma(k,T)$ or total variance:

$$
w(k,T)=\sigma^2(k,T)T.
$$

Recommended metrics:

- ATM IV by maturity.
- 25-delta risk reversal.
- 25-delta butterfly.
- Put-wing and call-wing slope.
- Term-structure slope.
- Surface curvature.
- IV percentile and robust z-score.
- Changes in IV holding moneyness constant.

Cboe’s VIX methodology aggregates option prices across strikes to estimate expected variance rather than using a single ATM option. [Current Cboe volatility-index methodology](https://cdn.cboe.com/resources/indices/Cboe_Volatility_Index_Mathematics_Methodology.pdf)

### Realized versus implied volatility and VRP

A practical volatility spread is:

$$
VRP^{proxy}_{t,T}
=
IV_{t,T}^{2}
-
\widehat{RV}_{t,t+T}.
$$

Use forecast realized variance—not merely trailing realized volatility—so the comparison is horizon-aligned.

Interpretation:

- Large positive spread: options embed substantial uncertainty/risk premium relative to the model’s base forecast.
- Small or negative spread: options may be inexpensive, or the RV forecast may be missing an event.
- Sudden widening: often risk aversion, event demand or deteriorating liquidity.
- Sudden compression: volatility supply, post-event decay or complacency.

The existence of an equity-index variance risk premium is well documented, although its ability to time directional equity returns is less stable than many presentations imply. [Bollerslev, Tauchen and Zhou](https://academic.oup.com/rfs/article-pdf/22/11/4463/24429122/hhp008.pdf)

### GEX and dealer gamma positioning

For contract $i$, a common dollar-gamma measure for a 1% underlying move is:

$$
GEX_i =
s_i \times OI_i \times M_i \times \Gamma_i \times S^2 \times 0.01,
$$

where:

- $s_i$ is the assumed dealer-position sign.
- $OI_i$ is open interest.
- $M_i$ is the contract multiplier.
- $S$ is underlying price.
- $\Gamma_i$ is unit gamma.

Aggregate:

$$
GEX(S)=\sum_i GEX_i(S).
$$

The zero-gamma or gamma-flip level is the root:

$$
S^*: GEX(S^*)=0.
$$

This should be solved by repricing the entire chain over a spot grid. Simply interpolating today’s aggregate GEX is insufficient because gamma itself changes nonlinearly with spot and time.

The main uncertainty is $s_i$. Public OI reveals outstanding contracts but not:

- Which participant is long.
- Whether a market maker is on the other side.
- Whether positions are covered.
- Whether exposure is offset across strikes, expiries or underlyings.
- Whether the dealer hedges continuously.
- Whether the position has changed intraday.

Recommended versions:

1. **Unsigned gamma concentration:** No dealer assumptions.
2. **Heuristic dealer GEX:** Clearly labelled and scenario-based.
3. **Flow-adjusted GEX:** Updates positions using classified opening/closing trades.
4. **Inventory GEX:** Based on participant/open-close data; institutional grade.

Calculate at least three dealer-sign scenarios rather than publishing a falsely precise single value.

### Vanna and charm flows

Estimated vanna-related delta change:

$$
\Delta Hedge_{\text{vanna}}
\approx
-\sum_i Position_i \times Vanna_i \times \Delta \sigma_i \times M_i.
$$

Estimated charm-related delta change:

$$
\Delta Hedge_{\text{charm}}
\approx
-\sum_i Position_i \times Charm_i \times \Delta t \times M_i.
$$

These are scenario calculations, not guaranteed future trades.

Vanna becomes relevant when:

- Positioning is concentrated.
- IV changes materially.
- Spot and IV are moving together.
- The market is not dominated by a fresh macro shock.

Charm becomes relevant when:

- Options are close to expiry.
- Delta is concentrated near important strikes.
- Spot is relatively stable.
- Expected time decay is not overwhelmed by spot or IV movement.

For very short-dated options, speed and charm can be individually large, but their net effect may partly offset under reasonable pricing assumptions. This is another reason not to convert one Greek into a deterministic flow forecast. [0DTE Greek and hedge analysis](https://cdn.cboe.com/resources/education/research_publications/gammasqueezes.pdf)

### Open interest, walls and expected move

Open-interest concentration is useful for identifying where optionality is concentrated. It does not reveal direction.

Recommended strike score:

$$
WallScore_K =
z(\text{DollarGamma}_K)
+0.5z(\Delta OI_K)
+0.5z(\text{RecentVolume}_K)
-0.5z(\text{DistanceFromSpot}_K).
$$

Display:

- OI by strike and expiry.
- One-day change in OI.
- Gamma-weighted OI.
- Distance from spot in forecast-volatility units.
- Whether recent price action accepted or rejected the level.

Expected move can be approximated by:

$$
EM \approx F \times IV_T\sqrt{T},
$$

but a better implementation derives option-implied quantiles from a fitted risk-neutral distribution.

Expected move is a volatility range, not a promise that price remains inside it. The familiar one-standard-deviation interpretation only applies under strong distributional assumptions.

### Options flow and trade-direction inference

A defensible flow pipeline should:

1. Synchronize each print with the prevailing quote.
2. Identify complex/multi-leg executions where possible.
3. Infer aggressor using bid/ask location and quote changes.
4. Flag crossed, locked, stale and wide markets.
5. Compute delta, gamma and vega notionals.
6. Separate 0DTE from longer-dated flow.
7. Distinguish opening and closing activity when data allows.
8. Require underlying-price confirmation.

Example:

$$
SignedDeltaFlow_i =
Direction_i \times Contracts_i \times Multiplier_i \times |\Delta_i|.
$$

But buying a call is not necessarily bullish. It may be:

- A closing purchase.
- One leg of a spread.
- A covered-call adjustment.
- A volatility trade.
- A hedge against a short position.
- A trade against a stale quote.

SEC research demonstrates that complex trades frequently reflect rolls and position restructuring, making single-leg interpretation dangerous. [SEC, “Simple Roles for Complex Options”](https://www.sec.gov/files/dera-simp-rule-complx-opt-2503.pdf)

Consolidated OPRA data supplies last sales and quotations, but does not by itself disclose complete economic intent. [OPRA overview](https://www.opraplan.com/)

### Order flow, CVD and liquidity

Trade-based CVD:

$$
CVD_t = \sum_{i\leq t} Sign_i \times Volume_i.
$$

Order-flow imbalance at the best quotes can incorporate:

- Bid/ask size changes.
- Limit-order additions.
- Cancellations.
- Marketable trades.

Academic evidence finds a strong short-horizon relationship between order-flow imbalance and price changes, with greater sensitivity when depth is low. [Cont, Kukanov and Stoikov](https://academic.oup.com/jfec/article/12/1/47/816163)

Use CVD and OFI for:

- Breakout confirmation.
- Absorption detection.
- Execution timing.
- Identifying price/flow divergence.

Do not use them as universal directional forecasts. They are venue-specific and horizon-sensitive. This is especially important in fragmented spot FX and CFD feeds.

### Breadth, trend and volume structure

Recommended breadth measures for indices:

- Percentage of constituents above session VWAP.
- Percentage above 20-, 50- and 200-day averages.
- Advance/decline line.
- Up-volume ratio.
- Equal-weight versus cap-weight return.
- Sector participation.
- New highs minus new lows.
- Percentage with positive short-term momentum.

The strongest use is confirmation:

- Index up + breadth expanding: healthier continuation.
- Index up + breadth contracting: concentration/divergence warning.
- Index down + breadth recovering: potential exhaustion.
- Breakout with weak breadth: reduce conviction.

For volume structure, prioritize:

- Session and anchored VWAP.
- Prior-day value area.
- High- and low-volume nodes.
- Initial balance.
- Volume accepted above/below important reference levels.

Volume profile is descriptive. It becomes actionable only when combined with price response and flow.

---

## Unified signal hierarchy and implementation priorities

The reports use two complementary definitions of priority:

- **Research and trading priority:** how much robust decision value a component contributes after costs and data limitations.
- **Operational priority:** how important the component is for describing the immediate market state once the core trend, volatility, and risk layers exist.

The resulting hierarchy is:

| Tier | Components | Primary purpose |
|---|---|---|
| **Tier 1 — Core state and risk** | Forecast volatility, realized volatility/HAR-RV, multi-horizon trend, liquidity, event state, volatility-adjusted position sizing | Defines whether a trade should be taken and how much risk is permissible |
| **Tier 2 — Confirmation and structure** | Breadth, VWAP, volume profile, CVD/OFI, spread/depth, IV level/skew/term structure, IV versus forecast RV | Confirms participation, execution quality, and whether movement is accepted |
| **Tier 3 — Conditional options context** | OI concentration, gamma concentration, scenario-based GEX, zero-gamma range, 0DTE segmentation | Estimates when hedging may suppress or amplify movement |
| **Tier 4 — Slow positioning and cross-asset context** | CFTC COT, basis, term structure, rates, USD, real yields, correlation regimes | Adds swing-horizon crowding and macro confirmation |
| **Tier 5 — Advanced conditional diagnostics** | Classified options flow, vanna, charm, vomma, speed, color, inventory reconstruction | Useful only when inputs, position assumptions, and validation are strong |

A core design rule follows: **no dealer-flow or higher-order-Greek signal should override a contradictory price, trend, breadth, liquidity, or risk state.**

### Detailed signal formulas, data requirements, and update cadence

The biggest mistake in trading dashboards is to treat all indicators as equal. They are not equal in portability, latency, or robustness. The list below is ordered by practical value for your universe.

### Operational market-state priority after the core stack is built

This table ranks the live market-state overlays once trend, forecast volatility, liquidity, and risk sizing are already available. It is not a replacement for the evidence-based build order above.

| Priority | Signal family | Why it deserves this rank |
|---|---|---|
| **Highest** | **Price-vol regime state** | Every other options or flow signal behaves differently in low-vol pinning regimes versus high-vol dislocations; this is the base conditioning variable. citeturn38view0turn17search10turn17search7 |
| **Highest** | **Dealer gamma regime and zero-gamma level** | Gamma sign changes the direction of dealer hedge feedback and therefore realized-vol behavior. Academic and industry work both point to market-quality differences between positive- and negative-gamma states. citeturn23search10turn23search1 |
| **High** | **Order-flow imbalance and liquidity** | At short horizons, price changes track order-flow imbalance and market depth more directly than coarse volume measures. citeturn8search2turn8search6turn22search18 |
| **High** | **IV skew and term-structure deformation** | Surface shape changes often lead or confirm regime changes better than level alone, especially around event risk. citeturn26view1turn15search1turn14search9 |
| **Medium-high** | **Open-interest concentration and put/call crowding** | Useful for identifying strike magnets, wall effects, and crowding, but OI is a slower dataset and not a true real-time position feed. citeturn39search3turn39search9turn3news38 |
| **Medium** | **Vanna and charm flow windows** | Material around expiry, vol crushes, and event decay, but more model-sensitive and more dependent on dealer-sign assumptions. citeturn28view0turn23search0turn23search13 |
| **Medium** | **CFTC positioning** | Strong medium-horizon crowding signal, especially for FX futures, metals, ES, and NQ proxies, but weekly and lagged. citeturn18search19turn18search3 |
| **Lower but valuable** | **High-order Greek concentration** | Useful as a context layer and for risk flags, but rarely a standalone trigger. citeturn28view0turn33search3 |

#### Signal formulas, required fields, and latency class

| Signal | Core formula | Minimum required fields | Sensible update cadence | Notes |
|---|---|---|---|---|
| **Realized-vol versus implied-vol spread** | \(RV_n=\sqrt{A\cdot \frac{1}{n}\sum r_t^2}\); edge proxy \(=\text{ATM IV}-RV_n\) | Underlying trades or bars; option IV or ATM option quotes | 1s–1m intraday, daily for slower models | Use for regime classification first, alpha second. Cboe VIX/CVOL are useful reference curves. citeturn38view0turn17search10turn17search7 |
| **Skew / smile / term structure** | examples above | Option quotes across strikes and expiries, rates, dividends/carry | 1–5s intraday for live dashboard; end-of-day archive | Fit surface, then compute diagnostics; do not compute off sparse raw points only. citeturn26view1turn15search1turn16search0 |
| **GEX** | \(GEX_{pt}=\sum_i s_i\,\Gamma_i\,OI_i\,M_i\); per 1% move \(GEX_{1\%}\approx S^2\cdot0.01\cdot GEX_{pt}\) | Option chain, OI, multiplier, spot, Greeks, dealer-sign proxy \(s_i\) | Recompute on quote updates; OI refresh daily | Most useful outputs are **net GEX**, **zero-gamma**, and **gamma by strike/expiry**. Gamma sign matters for realized-vol feedback. citeturn23search10turn23search1turn39search3 |
| **Vanna exposure / flows** | \(VEX_{1volpt}\approx \sum_i s_i\,Vanna_i\,OI_i\,M_i\,S\cdot0.01\) | Same as GEX plus surface IV | 1–5s near events and expiries | Best interpreted around vol compression or post-event IV crush. citeturn28view0turn23search13 |
| **Charm exposure / flows** | \(CharmFlow_{1day}\approx \sum_i s_i\,Charm_i\,OI_i\,M_i\,S\cdot\Delta t\) | Same as GEX plus consistent day-count convention | 1–5s near expiry; daily baseline | Most powerful into 0DTE and expiry-week pinning regimes. citeturn28view0turn20search0turn20search10 |
| **OI concentration / put-call crowding** | \(PCR_{OI}=OI_{puts}/OI_{calls}\); wall score = OI clustered by strike and expiry | Daily OI by strike/expiry and contract metadata | Daily after clearing | OI is from prior settlement, so avoid treating it as live positioning. citeturn39search3turn39search9 |
| **CFTC positioning** | Net spec \(=\text{non-commercial long}-\text{non-commercial short}\); z-score or percentile overlay | CFTC COT data by market code | Weekly | Best for ES/NQ, metals, and IMM FX futures as spot-FX proxies. Report released Friday on Tuesday positions. citeturn18search19turn18search3 |
| **Order-book imbalance** | \(OBI_N=\frac{\sum_{l=1}^NQ^b_l-\sum_{l=1}^NQ^a_l}{\sum_{l=1}^NQ^b_l+\sum_{l=1}^NQ^a_l}\) | MBO or depth snapshots, bid/ask prices and sizes | Event-driven; aggregate to 100ms, 1s, 1m | Strong short-horizon signal in centralized, order-driven markets. citeturn8search2turn37search13turn22search1 |
| **Microprice / fair-price proxy** | microprice is a mid-price adjustment based on spread and imbalance; practical top-of-book proxy uses bid/ask prices and opposite-side sizes | Best bid/ask and sizes | Event-driven | Use in futures and ETFs with full book access; treat spot FX broker books as venue-specific. citeturn22search18turn37search1 |
| **Liquidity and impact** | relative spread \(=(ask-bid)/mid\); Kyle \(\lambda\) from \(|\Delta p|=\lambda|q|+\epsilon\); Amihud \(=|r_d|/\$Vol_d\) | Quotes, sizes, signed flow or volume, returns | Spread/depth: live; impact: 1m–daily | Use for execution quality and “signal tradability,” not only directional inference. citeturn8search0turn8search1turn8search13 |
| **Auction imbalance / cross-market basis** | basis \(=futures-ETF/index\) after carry normalization; auction imbalance from official exchange feed | Futures quotes, ETF quotes, fair-value inputs, NOII where available | Event-driven, especially at open/close | Nasdaq TotalView includes NOII and full book depth, which is valuable around crosses. citeturn4search13turn4search6 |

A crucial implementation detail is that **dealer-sign inference is not directly observable from open interest alone**. Open interest can tell you size concentration, but not which side dealers actually hold. Academic work on the impact of option hedging uses richer position or trade-repository information, and that is the correct benchmark for “ground truth.” An OI-based GEX model is therefore best treated as an **industry proxy** that works well as a structural map, but should be continuously validated against realized-vol and order-flow outcomes. citeturn23search0turn23search10

---

## Asset-class implementation

| Market | Primary options source | Best order-flow source | Important caveat |
|---|---|---|---|
| SPX / ES / SPY | SPX/SPXW first; SPY secondary | ES futures | Keep SPX and SPY exposures separate before converting to common notional |
| NDX / NQ / QQQ | Track NDX and QQQ separately | NQ futures | Different participants and settlement structures make naïve aggregation risky |
| Major FX | CME currency options/CVOL as transparent proxy | CME futures plus venue-specific spot feed | Most FX options activity is OTC and not visible in one consolidated book |
| Gold | COMEX GC options; GLD secondary | GC futures | XAU/USD spot/CFD volume is fragmented |
| Silver | COMEX SI options; SLV secondary | SI futures | Lower liquidity means wider spreads and noisier surface estimates |

### SPX and ES

SPX options are the strongest listed-options source for S&P 500 positioning. ES is normally the cleanest intraday price, liquidity and execution instrument. SPY options add retail and ETF-specific positioning, but should not simply be added contract-for-contract to SPX.

Convert everything to consistent dollar delta, dollar gamma or vega units.

### NDX and NQ

Monitor:

- NDX options positioning.
- QQQ options positioning.
- NQ price and order flow.
- Breadth of Nasdaq-100 constituents.
- Concentration in the largest technology names.

If NDX and QQQ positioning agree, confidence improves. If they disagree, the disagreement is itself useful context.

### FX

CME options and CVOL provide transparent implied-volatility, skew and OI information. CME’s CVOL methodology estimates expected volatility from the broader implied-volatility curve. [CME CVOL methodology](https://www.cmegroup.com/market-data/cme-group-benchmark-administration/files/cvol-methodology.pdf)

However, exchange data is a partial proxy for OTC dealer books. The BIS reported that OTC FX turnover reached approximately $9.6 trillion per day in April 2025 and FX-options turnover more than doubled from 2022. [BIS Triennial Survey](https://www.bis.org/statistics/rpfx25_fx.htm)

Therefore:

- Use CME positioning as transparent sample information.
- Do not label CME gamma “global EUR/USD dealer gamma.”
- Give more weight to trend, rates, carry, macro surprises and accessible order flow.

### Gold and silver

Best hierarchy:

1. COMEX futures and options.
2. CME CVOL/QuikVol metrics where available.
3. CFTC positioning.
4. GLD/SLV options as secondary US investor proxies.
5. Spot XAU/USD or XAG/USD for execution context.

CME supplies OI tools and daily volume/OI reports for metals. [CME open-interest heatmap](https://www.cmegroup.com/tools-information/quikstrike/open-interest-heatmap.html)

---

## Evidence and effectiveness assessment

| Indicator | Assessment | Main limitation |
|---|---|---|
| Realized volatility/HAR | Strong | Structural breaks and event risk |
| Implied volatility | Strong volatility information | Contains risk premium, not pure forecast |
| IV term structure and skew | Strong descriptive; moderate predictive | Directional meaning is regime-dependent |
| Trend/momentum | Strong across broader horizons | Whipsaw in range-bound markets |
| Order-flow imbalance | Strong at short horizons | Requires accurate, timely venue data |
| Bid/ask spread and depth | Strong for risk/execution | Depth can disappear or be cancelled |
| Breadth | Plausible and practically valuable | Thresholds can be data-mined |
| Dealer gamma using actual inventory | Credible | Actual inventory is rarely public |
| Dealer GEX inferred from OI | Plausible but noisy | Position-sign assumptions dominate |
| Vanna/charm scenarios | Mechanically valid | Actual position and hedge behaviour unknown |
| Strike OI walls | Contextually useful | OI is stale and directionless |
| Delta-adjusted flow | Plausible confirmation | Aggressor and strategy inference errors |
| Net premium flow | Limited | Premium exaggerates expensive/long-dated trades |
| Raw put/call ratio | Weak alone | Mixes hedging, speculation and spreads |
| COT positioning | Useful swing context | Weekly and delayed |
| Volume profile | Useful context | Not independently predictive |
| CVD | Useful intraday confirmation | Feed and classification dependent |
| Max pain | Mostly anecdotal | Weak causal foundation |
| Higher-order Greek “signals” | Mostly theoretical alone | Often just repackaged exposure |

---

### Ranked dashboard components

Scoring convention: **10 is best**. For cost, 10 means inexpensive. For difficulty, 10 means easy to implement.

### Core quality scores

| Rank | Component | Evidence | Actionability | Clarity | Data | Cost | Ease | Regime reliability | Priority |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Forecast volatility + risk sizing | 9 | 10 | 9 | 10 | 10 | 8 | 9 | 9.4 |
| 2 | Realized volatility/HAR | 9 | 9 | 9 | 10 | 10 | 8 | 9 | 9.1 |
| 3 | Multi-horizon trend/momentum | 9 | 9 | 10 | 10 | 10 | 9 | 7 | 9.0 |
| 4 | IV level, skew and term structure | 9 | 8 | 8 | 7 | 6 | 6 | 8 | 7.7 |
| 5 | Breadth and participation | 7 | 8 | 9 | 9 | 9 | 8 | 7 | 8.1 |
| 6 | VWAP and volume structure | 7 | 8 | 9 | 10 | 10 | 9 | 7 | 8.4 |
| 7 | Spread, depth, OFI and CVD | 8 | 9 | 8 | 6 | 6 | 5 | 7 | 7.2 |
| 8 | IV versus forecast RV | 8 | 8 | 8 | 7 | 6 | 6 | 7 | 7.3 |
| 9 | Macro/event/cross-asset regime | 7 | 8 | 8 | 9 | 10 | 7 | 7 | 8.0 |
| 10 | OI concentration and expiry map | 6 | 7 | 8 | 8 | 8 | 7 | 6 | 7.1 |
| 11 | Estimated gamma regime | 6 | 7 | 6 | 7 | 6 | 4 | 5 | 5.9 |
| 12 | CFTC positioning | 6 | 6 | 8 | 10 | 10 | 9 | 6 | 7.6 |
| 13 | Classified options flow | 5 | 7 | 5 | 5 | 4 | 3 | 4 | 4.7 |
| 14 | Vanna/charm flow scenarios | 4 | 5 | 4 | 5 | 4 | 3 | 4 | 4.1 |

### Trading and market suitability

| Component | Intraday | Swing | Indices | FX | Gold/silver |
|---|---:|---:|---:|---:|---:|
| Forecast volatility/risk | 9 | 10 | 10 | 10 | 10 |
| Realized volatility/HAR | 9 | 9 | 10 | 9 | 9 |
| Trend/momentum | 8 | 10 | 9 | 9 | 9 |
| IV/skew/term structure | 8 | 9 | 10 | 7 | 8 |
| Breadth | 9 | 8 | 10 | 3 | 4 |
| VWAP/volume profile | 9 | 7 | 9 | 6 | 9 |
| OFI/CVD | 10 | 4 | 9 | 6 | 9 |
| IV versus RV | 7 | 9 | 10 | 7 | 8 |
| Macro/cross-asset | 7 | 9 | 9 | 10 | 10 |
| OI concentration | 8 | 7 | 10 | 6 | 8 |
| Estimated gamma | 9 | 6 | 10 | 4 | 6 |
| COT | 2 | 9 | 6 | 9 | 9 |
| Options flow | 9 | 6 | 9 | 3 | 5 |
| Vanna/charm | 8 | 5 | 9 | 3 | 5 |

---

## Recommended signal combinations and playbooks

### A. Gamma regime + trend + breadth + liquidity

Conditions:

- Estimated gamma materially negative.
- Price breaks an established range.
- Breadth expands in the direction of the break.
- ES/NQ depth is below normal or spread/impact is elevated.

Logic: negative gamma supplies a plausible amplification channel; trend and breadth show the move actually exists; liquidity determines whether hedging demand can matter.

Invalidation:

- Price returns to value/VWAP.
- Breadth rapidly reverses.
- Estimated gamma changes sign after surface/OI updates.
- Breakout occurs without volume or order-flow confirmation.

### B. Positive gamma + value area + fading order flow

Conditions:

- Estimated gamma positive and stable.
- No major scheduled event.
- Price reaches a high-volume/OI area.
- Aggressive flow fails to produce further movement.

Potential use: controlled mean-reversion setup.

Do not fade merely because gamma is positive. A macro shock can overwhelm hedging stabilization.

### C. IV term structure + HAR-RV + event calendar

Conditions:

- Front IV is high relative to forecast RV.
- A known catalyst falls inside the expiry.
- Back-term IV remains relatively stable.

Use: distinguish event premium from a broad volatility-regime change.

Invalidation: realized volatility begins tracking or exceeding implied volatility.

### D. Vanna scenario + IV change + spot confirmation

Conditions:

- Position estimate implies meaningful vanna.
- IV changes materially.
- Spot moves in the corresponding hedging direction.
- No conflicting breadth or macro signal.

Treat as continuation confirmation, not a forecast made before IV moves.

### E. OI concentration + volume profile + OFI

Conditions:

- A large OI/gamma strike overlaps a volume-profile node.
- Price approaches within a volatility-adjusted distance.
- Order flow shows either absorption or acceleration.

This distinguishes a decorative “wall” from a level currently affecting price behaviour.

### F. Trend + COT + macro regime

Best for FX and metals:

- Daily/weekly trend agrees.
- COT positioning is supportive but not at an extreme vulnerable to reversal.
- Rates, USD and real-yield relationships confirm.

Avoid double-counting: price trend, moving-average slope, breakout and momentum oscillator may all represent the same underlying information.

---

## Market data, vendors, costs, and system architecture

### Cost and procurement tiers

| Tier | Suitable sources | Practical use |
|---|---|---|
| Free | CFTC COT, CME daily reports/tools, delayed exchange chains, FRED/economic data | Research, swing signals, MVP prototypes |
| Retail | Broker feeds, ThetaData, Databento entry plans | Live chains, OPRA trades/NBBO, moderate-history backtesting |
| Professional | Cboe DataShop/LiveVol, full Databento feeds, OptionMetrics, ORATS, dxFeed | Reliable history, surfaces, flow research |
| Exchange/direct | Cboe proprietary feeds, Cboe Open-Close, CME MDP full depth | Participant-aware flow and institutional microstructure |

Examples as of July 2026:

- ThetaData advertises US-options plans ranging from approximately $40 to $160 per month, depending on history and tick functionality. [ThetaData pricing](https://www.thetadata.net/pricing)
- Databento introduced a $199-per-month standard OPRA plan in 2025, with other usage and professional tiers available. [Databento OPRA plans](https://databento.com/blog/introducing-new-opra-pricing-plans)
- CME offers real-time futures/options APIs with usage pricing plus applicable licensing fees. [CME real-time API](https://www.cmegroup.com/market-data/real-time-futures-and-options-data-api.html)
- Cboe’s Open-Close data classifies activity by participant, buy/sell and open/close, but covers Cboe exchanges rather than automatically revealing the entire market. [Cboe Open-Close](https://datashop.cboe.com/cboe-options-open-close-volume-summary)

Do not choose a vendor based only on “real-time options data.” Verify:

- Historical NBBO availability.
- Quote-condition handling.
- Corrections and busted trades.
- Complex-order flags.
- Open-interest timestamp convention.
- Greeks methodology.
- Index and underlying timestamps.
- Redistribution restrictions.
- Futures-options coverage.
- Full-depth versus top-of-book data.

---

### Official feeds, normalized APIs, schemas, latency, and storage

### Primary and official sources

For the markets in scope, the most important distinction is between **official market infrastructure** and **normalized third-party delivery**. Direct or official sources are the best truth set; normalized APIs are often the best engineering compromise.

| Source | What it covers | Why it matters | Main caveat |
|---|---|---|---|
| **OPRA** | Consolidated U.S. listed options trades and quotes from participant exchanges | Canonical public tape for SPX, SPY, QQQ, listed index and equity options. citeturn21search0turn21search1turn30search3 | Extremely high throughput; trade side is not disseminated. citeturn31view0turn33search4 |
| **Cboe Hanweck / Global Options Analytics / DataShop** | Real-time or historical IV, Greeks, theoretical values, trade-by-trade analytics | Best-in-class official options analytics layer; also useful as a benchmark against internal calcs. citeturn16search0turn16search2turn16search1 | Mostly U.S. listed options focus, licensing/commercial procurement required. |
| **CME MDP 3.0** | Futures and options on futures market data, including MBO/MBP variants | Core source for ES, NQ, gold, silver, and listed FX futures/options microstructure. citeturn4search1turn4search20 | Engineering-heavy binary feed and order-book reconstruction. |
| **CME Greeks and IV API** | Real-time and historical Greeks/IV for top CME contracts across 7 asset classes | High-quality, exchange-derived analytics for equities, metals, FX, and more. citeturn16search6turn33search5 | Coverage is curated, not every contract. |
| **Nasdaq TotalView** | Full equities order book and NOII | Essential for QQQ/SPY underlier microstructure and open/close auction signals. citeturn4search6turn4search13 | Equity-book only, not futures. |
| **OCC** | Official options open interest and product metadata | Daily OI, exercise style, settlement characteristics. citeturn39search3turn29search0turn29search2 | OI is settlement-derived and lagged. |
| **CFTC PRE / COT API** | Weekly futures and futures+options positioning | Best official positioning source for ES/NQ, metals, and IMM FX contracts. citeturn18search3turn18search4turn18search19 | Weekly and lagged by construction. |
| **OANDA v20** | OTC FX spot quotes and trading API | Useful for spot FX price/position execution workflows across major pairs. citeturn5search3turn5search10 | Streaming prices are capped at **4 per second per instrument**, which is insufficient for serious microstructure inference. citeturn5search10 |

The FX case deserves special treatment. BIS data shows that FX is an **OTC market** with global daily turnover of **$9.6 trillion** in April 2025, so there is no single consolidated public order book equivalent to OPRA or CME for spot FX. That means your dashboard should treat broker or ECN-level spot-FX order flow as **venue-specific**, and use **listed FX futures/options plus CFTC IMM positioning** as the cleanest official structure layer. citeturn9search1turn9search3

### Normalized and developer-friendly APIs

| Vendor or API | Coverage relevant to this build | Best use | Important limitation |
|---|---|---|---|
| **Databento** | Equities, OPRA options, CME futures/options and historical schemas; OPRA consolidated NBBO via CMBP-1 and TCBBO; spot FX marked “coming soon” on main catalog | Excellent for research and production if you want one normalized interface across OPRA, Nasdaq-style equities, and CME-style futures. citeturn5search1turn33search4turn33search11 | Not the right answer today if live spot FX is core. citeturn5search1 |
| **Massive** | Stocks, options, futures, indices, forex through REST/WebSockets | Good all-round developer API for multi-asset prototyping. citeturn5search0turn16search12 | Less suitable than direct feeds for true microstructure-grade options/futures reconstruction. |
| **Theta Data** | U.S. options with first-, second-, and third-order Greeks; historical and real-time streaming | Strong choice when your differentiator is options analytics and higher-order Greeks. citeturn33search3turn33search0 | FAQ indicates no CME futures data currently. citeturn33search16 |
| **dxFeed** | OPRA data, options analytics, unusual options screener, broad market-data services | Useful if you want consolidated options plus value-added analytics. citeturn21search9turn6search8turn6search4 | Commercial and vendor-style abstraction rather than official direct feed. |
| **Intrinio** | Real-time options chains with NBBO, trade, Greeks, and IV | Good for application-layer chain analytics and retail-facing tools. citeturn6search5turn6search13 | Less natural for futures, FX, and exchange-depth reconstruction. |

### Required normalized data schema

Below is the minimum schema I would standardize internally. The field names are implementation guidance, but the categories are dictated by the official data products above.

| Entity | Key fields to retain | Why you need them |
|---|---|---|
| **Underlying quotes and trades** | `ts_event`, `symbol`, `venue`, `bid_px`, `bid_sz`, `ask_px`, `ask_sz`, `last_px`, `last_sz`, `trade_conditions` | Base inputs for realized vol, spreads, order imbalance, execution state, and option underlier marks. Supported by Nasdaq TotalView, CME MDP 3.0, and OANDA pricing streams. citeturn4search6turn4search1turn5search10 |
| **Option quotes and trades** | `root`, `expiry`, `strike`, `cp_flag`, `exchange`, `bid`, `ask`, `bid_sz`, `ask_sz`, `last`, `last_sz`, `nbbo_bid`, `nbbo_ask`, `multiplier` | Needed for IV extraction, surface fitting, and flow aggregation. OPRA disseminates quotes and last sale; normalized schemas such as CMBP-1 and TCBBO are especially useful. citeturn21search0turn33search4 |
| **Reference and contract metadata** | `exercise_style`, `settlement_style`, `contract_multiplier`, `trading_hours`, `corp_action_adjustments`, `dividend_forecast`, `hard_to_borrow` | Required to avoid model and settlement errors, especially across SPX vs SPY/QQQ. Cboe Hanweck explicitly highlights dividends, borrow, and corporate-actions inputs. citeturn20search10turn29search0turn16search0 |
| **Greeks / theoreticals** | `iv`, `delta`, `gamma`, `vega`, `theta`, `rho`, `vanna`, `charm`, `vomma`, `speed`, `color`, `theo_px` | Can be computed internally or sourced externally; still store both for benchmarking. citeturn16search0turn33search3turn16search6 |
| **Open interest and positioning** | `oi`, `oi_change`, `put_call_side`, `market_code`, `noncommercial_long`, `noncommercial_short`, `commercial_long`, `commercial_short` | Structural positioning layer for walls, pinning, and medium-horizon crowding. citeturn39search3turn18search19turn18search4 |
| **Rates and carry inputs** | `treasury_curve`, `dividend_yield` or dividend schedule, `forward_px` | Cboe volatility-index methodology explicitly depends on Treasury yields; option pricing depends on carry and forward extraction. citeturn38view0turn25view0 |

### Sampling and latency design

The dashboard should explicitly separate **event time**, **analytics time**, and **display time**. That is the only sane way to handle OPRA-level burstiness and mixed-frequency signals.

A practical policy is:

- **Event-driven** reconstruction for CME MBO/MBP and equity books.
- **1-second to 5-second** surface recalculation for live options views, with faster recalculation near the money and near expiry.
- **100 ms, 1 s, 1 min** rolling summaries for order-flow and liquidity.
- **Daily** refresh for OI and exchange official volume/OI reports.
- **Weekly** refresh for CFTC positioning.

This schedule matches the nature of the upstream data: OPRA publishes at very high message rates; CME supports event-based depth feeds; OCC open interest is previous-settlement-derived; CME volume/OI reports are preliminary at day-end and official the following morning; and CFTC COT is released Friday based on Tuesday positions. citeturn31view0turn4search1turn39search3turn39search2turn18search19

### Storage and compute recommendation

For a serious but still manageable build, I would recommend:

- **Kafka** as the central event bus, because the platform supports durable event storage and exactly-once processing modes. citeturn24search3turn24search7turn24search11
- **ClickHouse** for hot analytical storage, because the MergeTree family is explicitly designed for high ingest rates, large event volumes, partitioning, replication, and high-performance columnar retrieval. citeturn24search0turn24search8turn24search16
- **Parquet on object storage plus DuckDB** for research and backtests, because DuckDB’s Parquet support is efficient and pushes filters and projections into scans. citeturn24search1turn24search9
- **QuestDB** as a strong alternative if the dominant requirement is ultra-low-latency time-series ingestion and simple SQL over hot tick data. citeturn24search2turn24search6

A sensible pattern is therefore **hot cache and event bus → analytical warehouse → cold research lake**.

```mermaid
flowchart LR
    A[Exchange and broker sources] --> B[Feed handlers and connectors]
    B --> C[Raw event bus]
    C --> D[Normalizer and schema mapper]
    D --> E[Hot analytics store]
    D --> F[Cold Parquet lake]
    E --> G[Surface and Greeks engine]
    E --> H[Order-flow and liquidity engine]
    E --> I[Positioning engine]
    G --> J[Signal API]
    H --> J
    I --> J
    F --> K[Research and backtesting]
    J --> L[Dashboard and alerts]
```

The strategic reason to separate these layers is that official feeds differ radically in message density and semantics. OPRA’s burst profile makes direct full-tape processing expensive, while CME’s MDP 3.0 depth data is naturally reconstructive and event-driven. A mixed architecture lets you keep fidelity where it matters and only downsample after reconstruction. citeturn31view0turn4search1turn33search13

```mermaid
flowchart TD
    A[Underlier price and depth] --> E[Market-structure engine]
    B[Option chain quotes and trades] --> C[IV and Greeks engine]
    C --> D[GEX Vanna Charm engine]
    F[Open interest and CFTC] --> G[Positioning engine]
    E --> H[Regime classifier]
    D --> H
    G --> H
    H --> I[Discretionary dashboard]
    H --> J[Systematic signal store]
    I --> K[Alerts and execution checklist]
    J --> L[Backtest and live strategy logic]
```
---

## Dashboard design and visualization

### Operating panels and setup-score design

### Top bar: risk state

Display:

- Instrument and session.
- Current regime.
- Forecast volatility.
- Event countdown.
- Recommended risk multiplier.
- Data freshness/quality.

### Panel 1: market regime

- Multi-horizon trend table.
- RV percentile.
- Intraday RV versus normal curve.
- Cross-asset confirmation.
- Correlation regime.

### Panel 2: price and participation

- Candlestick chart with VWAP and key anchored VWAPs.
- Volume-profile levels.
- Breadth time series for indices.
- Equal-weight versus cap-weight comparison.

### Panel 3: volatility

- ATM IV term structure.
- IV versus forecast RV.
- Skew and curvature.
- Surface-change heatmap.
- Expected-move bands.

### Panel 4: options positioning

- OI heatmap by strike and expiry.
- Gamma concentration.
- Estimated gamma-regime badge.
- Zero-gamma range with uncertainty band.
- 0DTE versus non-0DTE exposure.

### Panel 5: order flow and liquidity

- CVD/OFI.
- Spread and top-of-book depth percentile.
- Absorption/failed-auction alerts.
- Session volume curve.

### Panel 6: setup score

Do not use one opaque score. Show component contributions:

$$
Score =
w_T Trend+
w_B Breadth+
w_V Volatility+
w_P Positioning+
w_F Flow-
w_R Risk.
$$

Display confidence and data quality separately from bullish/bearish direction.

---

### Single-monitor layout, UX rules, and visualization technology

### Recommended screen structure

A professional dashboard should not look like a data dump. It should answer, in order: **What regime are we in? Where are the important levels? What is pushing price right now? What can break the regime?**

A performant single-monitor layout might look like this:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ REGIME STRIP: Spot | RV/IV | GEX sign | Zero-gamma | Skew slope | Liquidity │
├───────────────────────┬─────────────────────────┬────────────────────────────┤
│ PRICE + LEVELS        │ IV SURFACE + TERM       │ FLOW + POSITIONING         │
│ Candle / footprint    │ ATM curve by tenor      │ Net GEX by strike          │
│ VWAP / HVN / LVN      │ Skew by tenor           │ Vanna / Charm by expiry    │
│ Zero-gamma overlay    │ Event-premium panel     │ PCR OI / call-put walls    │
│ Call-wall / put-wall  │ CVOL / VIX / realized   │ CFTC net spec percentile   │
├───────────────────────┴─────────────────────────┴────────────────────────────┤
│ ORDER BOOK + EXECUTION: spread | depth | imbalance | microprice | impact    │
├──────────────────────────────────────────────────────────────────────────────┤
│ ALERTS / PLAYBOOKS: gamma flip, vol crush, wall breach, auction imbalance   │
└──────────────────────────────────────────────────────────────────────────────┘
```

For multi-asset support, the dashboard should use the **same conceptual panels** but adapt the data sources. For ES/NQ/GC/SI, use CME depth, CME Greeks/IV, and CME OI tools. For SPX/SPY/QQQ, use OPRA/Cboe/OCC + Nasdaq TotalView for the underlier. For spot FX, use OANDA or another broker-specific quote source for price, but listed CME FX futures/options and CFTC data for structure and positioning. citeturn4search1turn16search6turn21search0turn39search3turn4search13turn5search10turn9search1

### UX rules that matter

The highest-value UX rules are simple:

First, show **state changes, not raw values**. A rising GEX from negative to less negative is more important than the absolute number in isolation. The same is true for skew steepening, depth collapse, and PCR shifts.

Second, make every plot **time-aligned and cross-filterable**. If the user clicks an expiry on the GEX-by-expiry chart, the term-structure, skew, and OI panes should all re-scope.

Third, reserve the loudest visual treatment for regime boundaries: **zero-gamma**, **major OI walls**, **ATM IV term inversion**, **auction imbalance**, **relative spread blowout**, and **basis dislocations**.

Fourth, time conventions must be explicit. SPX daily expiries, nearly 24x5 SPX trading hours, ETF American exercise, and CME session boundaries all change what “today” means in time-decay and pinning calculations. citeturn20search0turn10search3turn10search15turn29search0

### Visualization library comparison

| Library | Best fit for this project | Strengths | Constraints |
|---|---|---|---|
| **TradingView Advanced Charts** | Primary price-chart canvas for discretionary traders | Purpose-built financial charting, rich technical-analysis UX, host with your own data. citeturn6search11turn35search4 | Not redistributable in public repos; licensing and usage terms must be respected. citeturn35search8 |
| **Lightweight Charts** | Ultra-fast embedded price panels | Very small, open-source, high-performance financial charts. citeturn35search11 | Less feature depth than full TradingView library. |
| **Plotly Dash** | Fastest path for Python research-to-dashboard workflow | MIT-licensed, reactive, built for data apps, live updates supported, websocket callbacks now available. citeturn36search7turn7search5turn36search8 | Browser performance can lag on extreme point counts if you do not pre-aggregate. |
| **Apache ECharts** | Dense, interactive analytical panels | Open-source under Apache 2.0, can render very large datasets with progressive rendering and real-time streaming. citeturn34search8turn7search4 | Financial-chart ergonomics are not as turnkey as TradingView. |
| **Highcharts** | Polished enterprise dashboards | Strong stock charts and Boost/WebGL module for larger data volumes. citeturn7search10 | Commercial license required for company/internal business use. citeturn34search5turn34search17 |
| **D3** | Custom volatility-surface and signal-design work | Maximum flexibility; SVG/Canvas/HTML building block. ISC licensed. citeturn34search7turn34search3 | Slowest path to production because you must build much more yourself. |

My own recommendation is straightforward: **TradingView or Lightweight Charts for price**, **ECharts for dense analytical panels**, and **Dash for the fastest quant-research-to-web-app path**. If the team is primarily Python-oriented, Dash is the best default shell; if the team is primarily front-end and wants highly tuned rendering, ECharts plus a separate analytics service is stronger. citeturn35search4turn35search11turn36search7turn7search4
---

## Implementation roadmap and calculation guidance

### Stage 1: minimum viable dashboard

Build these 10 components:

1. Multi-timeframe price trend.
2. Session and anchored VWAP.
3. Volume profile and prior-session structure.
4. Realized volatility and intraday volatility curve.
5. HAR-RV forecast.
6. Volatility-adjusted position sizing.
7. Index breadth.
8. CVD/basic OFI from the primary futures venue.
9. ATM IV, skew and term structure.
10. OI concentration with expected-move bands.

Suggested update frequencies:

| Metric | Update |
|---|---|
| Price/VWAP/CVD | Tick to 1 second |
| OFI/depth | 100 ms–1 second if the data supports it |
| Breadth | 5–30 seconds |
| RV/intraday volatility | 1 minute |
| Trend | On bar close |
| IV surface | 30 seconds–5 minutes |
| OI | Once daily after official publication |
| HAR forecast | Daily, optionally refreshed intraday |
| Risk multiplier | 1–5 minutes and after shocks |

### Defensible surface procedure

```text
for each expiry:
    compute forward and discount factor
    reject crossed/stale/zero-bid quotes
    convert bid, midpoint and ask to implied volatility
    map strikes to log-forward-moneyness
    fit total variance with smoothness and no-arbitrage constraints
    publish only the liquid moneyness range
```

Start with monotone splines or SVI-style fitting. Do not begin with a complex neural surface model.

### Defensible GEX procedure

```text
load official start-of-day open interest
join current option quotes and reference data
calculate forward-consistent IV and gamma
calculate unsigned gamma concentration
apply several dealer-sign scenarios
reprice chain over a spot grid
find zero-gamma roots under each scenario
publish median estimate plus scenario range
```

Critical cleaning:

- Respect contract multipliers.
- Separate AM- and PM-settled expirations.
- Use the correct remaining trading time for 0DTE.
- Do not apply equity dividend assumptions to futures options.
- Preserve prior-day OI as prior-day information.
- Exclude or downweight impossible and extremely wide quotes.

### Thresholds

Prefer rolling empirical percentiles over universal constants:

$$
z_t^{robust}
=
\frac{x_t-\operatorname{median}(x)}
{1.4826 \times MAD(x)}.
$$

Calculate by instrument, session and time of day. A fixed CVD or gamma threshold will not transfer cleanly from ES to NQ, gold or silver.

---

### Team, sequencing, and delivery effort

### Implementation roadmap and effort

For an open-ended budget, I would plan the build in two stages: a **high-quality research and discretionary v1** followed by a **production systematic v2**.

A realistic estimate for **v1** is **about 14 to 20 weeks** for a small but strong team. A realistic estimate for **v2** with direct-feed hardening, validation, and systematic integration is **another 12 to 20 weeks**. Those estimates are synthesis, but they are grounded in the actual complexity of OPRA throughput, CME depth reconstruction, and surface/Greeks computation. citeturn31view0turn4search1turn16search0turn16search6

```mermaid
gantt
    title Suggested implementation roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b

    section Foundations
    Universe, conventions, contracts, calendars     :a1, 2026-07-14, 14d
    Canonical schema and symbol mapping             :a2, after a1, 21d

    section Data
    Official positioning and OI ingestion           :b1, 2026-07-21, 21d
    Options and futures live feed integration       :b2, 2026-08-04, 42d
    Equity underlier book and auction data          :b3, 2026-08-18, 28d

    section Analytics
    IV surface and pricer engine                    :c1, 2026-08-18, 35d
    Greeks, GEX, vanna, charm engine                :c2, 2026-09-01, 35d
    Order-flow and liquidity engine                 :c3, 2026-09-08, 35d

    section Product
    Dashboard UX and alert framework                :d1, 2026-09-15, 28d
    Validation bench and replay backtests           :d2, 2026-09-22, 35d

    section Hardening
    Latency tuning, monitoring, failover            :e1, 2026-10-20, 28d
    Pilot trading rollout                           :e2, 2026-11-10, 21d
```

A practical staffing pattern is:
- **one quant / derivatives engineer** for pricing, surface fitting, and exposure math,
- **one market-data engineer** for ingestion, schema, and latency,
- **one full-stack engineer** for dashboard UX and alerting,
- **optional execution / microstructure specialist** if full tick-signing and slippage modeling are central.

The best “first shipping” version is not the most exotic version. It is the version that gets these things right, in this order: **instrument conventions, timestamp discipline, clean IV extraction, stable surface fitting, dealer-flow map, and tradability filters**. If that core is correct, the dashboard will already be useful for both discretionary and systematic workflows; if it is wrong, extra sophistication will only make the mistakes harder to see. citeturn20search10turn29search0turn31view0turn8search6
---

## Backtesting, validation, and model governance

### Dataset construction

Every row must record what was actually available at that moment:

- Original exchange timestamp.
- Vendor receipt timestamp where available.
- Publication delay.
- OI effective date.
- Quote and trade corrections.
- Contract rolls and expiry rules.
- Constituents known on that historical date.

### Testing structure

Use:

1. Initial training period.
2. Validation period for model selection.
3. Untouched test period.
4. Rolling or expanding walk-forward retraining.
5. Separate results by volatility, trend and liquidity regimes.

Do not randomly shuffle time-series observations.

### Evaluation by signal type

| Signal type | Suitable evaluation |
|---|---|
| Directional | Net return, hit rate, information coefficient, drawdown |
| Volatility forecast | QLIKE, MSE on log variance, calibration |
| Regime classification | Transition accuracy and conditional return distributions |
| Levels/walls | Touch, reject, break and follow-through probabilities |
| Flow | Forward returns by horizon and decay curve |
| Risk model | VaR exceptions, expected shortfall and realized drawdown |
| Composite | Incremental value over a simpler benchmark |

### Required realism

Include:

- Bid/ask spreads.
- Slippage as a function of volatility and depth.
- Commissions and data cost.
- Futures roll costs.
- Option surface staleness.
- Latency.
- Partial fills.
- Market impact if intended size is meaningful.
- Separate overnight and intraday returns.

### Avoiding false discoveries

- Pre-register the economic logic and expected sign.
- Maintain a research ledger of every tested variant.
- Apply false-discovery-rate controls or much higher significance thresholds.
- Prefer stable parameter regions over the single best parameter.
- Test whether the signal adds value after simpler factors.
- Cluster correlated indicators before building composites.
- Run placebo timestamps and shuffled-event tests.
- Measure signal decay.

Financial-factor research faces unusually severe multiple-testing problems; conventional $t>2$ thresholds are often inadequate after extensive strategy mining. [Harvey, Liu and Zhu](https://academic.oup.com/rfs/article/29/1/5/1843824)

For GEX specifically, compare:

- Unsigned gamma.
- Several dealer-sign assumptions.
- Vendor estimates.
- Flow-adjusted estimates.
- Lagged versus same-day OI.
- Positive/negative gamma interacted with liquidity.
- Results excluding major macro-event days.

If the signal works only for one sign convention and one arbitrary scale, it is not robust.

---

### Core market-structure and data risks

### Core risks and edge cases

The main implementation risks are not theoretical. They are data and market-structure mismatches.

**Dealer-sign ambiguity** is the largest conceptual risk. An OI-based GEX map is useful, but it is still a proxy, because OI does not reveal who is long or short. Treat your GEX and VEX dashboards as structural estimates and validate them continuously against realized-vol and price behavior. citeturn23search0turn23search10

**Options trade classification** is another major risk. OPRA disseminates quotes and trades, but not aggressor side, so options “order flow” from OPRA alone is always at least partly inferred. That is acceptable for dashboarding if clearly labeled, but it is weaker than MBO-based futures/equity flow. citeturn21search0turn33search4

**Lagged OI and positioning** can easily create false precision. OCC states that its open interest figures are derived from the previous day’s settlement, and CME’s official volume/OI is confirmed the morning after the preliminary release. CFTC COT is weekly and Tuesday-based. These are structural signals, not live tape. citeturn39search3turn39search2turn18search19

**American exercise and dividends** matter for SPY and QQQ. The wrong model will contaminate IV, charm, and pin-risk estimates around ex-dividend dates. SPX is cleaner because it is European exercise and cash-settled. citeturn29search0turn20search10

**Session and expiry nonlinearity** matters more than many teams expect. Daily SPX expiries, near-24x5 index-option access, and 0DTE mechanics make time decay and gamma decay highly nonlinear, especially in the final trading hours. citeturn20search0turn20search10turn10search15

**Spot FX microstructure is venue-specific**, because the market is OTC and decentralized. If your systematic logic needs full-book order-flow pressure, use listed CME FX futures as the cleanest centralized proxy or obtain ECN-specific data; do not over-interpret retail broker quote streams. citeturn9search1turn5search10

**Quote quality filtering** is not optional. Cboe’s volatility-index methodology explicitly filters quotes and notes that crossed or null key quotes can prevent proper calculation. Your IV engine should do the same. citeturn38view0
---

## Indicators to avoid or treat cautiously

### Exclude from the primary signal engine

- Max pain.
- Raw call/put volume.
- Raw premium totals.
- Social-media unusual-options alerts.
- Generic fear/greed gauges.
- Unverified “dark-pool levels.”
- Unconstrained zero-gamma calculations.
- Higher-order Greek surfaces without position information.
- Composite scores whose weights cannot be explained.

### Keep only as context

- Call and put walls.
- Put/call ratios.
- Net premium flow.
- 0DTE volume totals.
- Vanna/charm projections.
- COT extremes.
- Volume-profile nodes.
- Dealer gamma estimates.

The right question is not “Did price touch the wall?” It is:

> Conditional on volatility, distance, trend, liquidity, breadth and recent flow, did the level improve the forecast beyond a simpler price-only model?

---

## Final recommended MVP

The MVP should contain four screens.

### Screen 1: decision state

- Trend: intraday/daily/weekly.
- Forecast volatility.
- Breadth.
- Liquidity.
- Macro-event state.
- Risk multiplier.
- Long/short/neutral setup score with component breakdown.

### Screen 2: execution

- Price.
- Session and anchored VWAP.
- Volume profile.
- CVD/OFI.
- Spread/depth percentile.
- Prior-day and overnight levels.

### Screen 3: volatility and options

- ATM IV term structure.
- Skew.
- IV versus HAR-RV.
- Expected move.
- OI heatmap.
- Expiry concentration.

### Screen 4: validation

- Recent signal performance.
- Performance by regime.
- Data-quality status.
- Model drift.
- Current thresholds versus historical distribution.

This MVP offers substantially more realistic value than immediately building dealer-vanna surfaces or a retail options-flow scanner.

---

## Advanced roadmap

### Stage 2: advanced dashboard

Add:

- Arbitrage-controlled IV surfaces.
- Scenario-based dealer gamma.
- Zero-gamma uncertainty bands.
- Gamma by expiry and strike.
- 0DTE versus non-0DTE segmentation.
- Flow classification with complex-order handling.
- Delta/vega/gamma-adjusted flow.
- Vanna and charm scenario matrices.
- COT normalization.
- Cross-asset volatility and correlation regimes.
- Automated event studies.

### Stage 3: institutional-grade system

Add:

- Cboe participant/open-close or equivalent proprietary data.
- Full-depth CME books.
- Direct-feed rather than consolidated-feed timestamps.
- Inventory reconstruction from contract inception.
- Multi-venue trade synchronization.
- Surface models with calendar and butterfly no-arbitrage constraints.
- Probabilistic volatility and return distributions.
- Execution-cost and fill-probability models.
- Online model monitoring.
- Portfolio-wide exposure aggregation.
- Scenario stress testing for gap, volatility and liquidity shocks.

The institutional advantage would come less from displaying more Greeks and more from possessing better data about positions, order type, participant category, latency, liquidity and actual execution costs.

---

## Selected references and data resources

### Academic and regulatory research

- Amaya, D., Garcia-Ares, P., Pearson, N. D., and Vasquez, A. [“0DTE Index Options and Market Volatility: How Large is Their Impact?”](https://cdn.cboe.com/resources/education/research_publications/gammasqueezes.pdf)
- Barbon, A., and Buraschi, A. [“Gamma Fragility.”](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3725454)
- Bollerslev, T., Tauchen, G., and Zhou, H. [“Expected Stock Returns and Variance Risk Premia.”](https://academic.oup.com/rfs/article-pdf/22/11/4463/24429122/hhp008.pdf)
- Cont, R., Kukanov, A., and Stoikov, S. [“The Price Impact of Order Book Events.”](https://academic.oup.com/jfec/article/12/1/47/816163)
- Corsi, F. [“A Simple Long Memory Model of Realized Volatility.”](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=626064)
- Harvey, C. R., Liu, Y., and Zhu, H. [“…and the Cross-Section of Expected Returns.”](https://academic.oup.com/rfs/article/29/1/5/1843824)
- U.S. Securities and Exchange Commission. [“Simple Roles for Complex Options.”](https://www.sec.gov/files/dera-simp-rule-complx-opt-2503.pdf)

### Exchange, market and data documentation

- Bank for International Settlements. [2025 Triennial Survey of OTC FX turnover](https://www.bis.org/statistics/rpfx25_fx.htm)
- Bank for International Settlements. [“Global FX Markets When Hedging Takes Centre Stage”](https://www.bis.org/publ/qtrpdf/r_qt2512b.htm)
- Cboe. [Volatility Index Mathematics Methodology](https://cdn.cboe.com/resources/indices/Cboe_Volatility_Index_Mathematics_Methodology.pdf)
- Cboe DataShop. [Open-Close Volume Summary](https://datashop.cboe.com/cboe-options-open-close-volume-summary)
- CME Group. [CVOL methodology](https://www.cmegroup.com/market-data/cme-group-benchmark-administration/files/cvol-methodology.pdf)
- CME Group. [Open-Interest Heatmap](https://www.cmegroup.com/tools-information/quikstrike/open-interest-heatmap.html)
- CME Group. [Real-Time Futures and Options Data API](https://www.cmegroup.com/market-data/real-time-futures-and-options-data-api.html)
- CFTC. [Commitments of Traders](https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm)
- OPRA. [Options Price Reporting Authority](https://www.opraplan.com/)
- Databento. [OPRA pricing plans](https://databento.com/blog/introducing-new-opra-pricing-plans)
- ThetaData. [Options-data pricing](https://www.thetadata.net/pricing)

---

## Consolidation note

This master report removes repeated explanations, retains the deep-research report’s stronger model-selection, market-data, architecture, latency, storage, and visualization guidance, and integrates the professional report’s stronger treatment of forecast volatility, trend, breadth, risk sizing, playbooks, evidence ranking, backtesting, governance, and feature prioritization.
