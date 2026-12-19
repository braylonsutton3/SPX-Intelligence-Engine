# SPX Intelligence Engine v2

**A compact view of large-cap participation beside a Micro E-mini S&P 500 (MES) chart.** The indicator scores ten securities on confirmed regular-session bars, weights the scores by index exposure and checks how many stocks agree. The dashboard can show a strong weighted move with a neutral headline when too few names support the move.

[Open the Pine Script v6 source](SPX_Intelligence_Engine.pine) · [Installation](#installation) · [V2 verification](#v2-verification) · [MIT license](LICENSE)

## Reading the dashboard

| Field | Interpretation |
| --- | --- |
| Symbol | **BULLISH** at +25 or higher, **BEARISH** at −25 or lower, **NEUTRAL** between those thresholds. |
| Bias | Requires a composite of at least +20 or at most −20 and at least half of valid issuer votes in that direction, with more votes for it than against it. Otherwise neutral. |
| Score | Index-weighted average of valid scores on a −100 to +100 scale. It measures alignment and has no probability or return interpretation. |
| Breadth | Valid count over enabled count, then unweighted bullish and bearish counts. All other valid names are neutral. |
| Session | Opening range (OR) status and the latest matching stock close in New York time. |

For example, two heavyweights at +90 and eight neutral names can clear the score threshold. With only two bullish securities, the headline stays **NEUTRAL**. An unavailable composite displays a status and a dash.

## Installation

1. On a standard one-minute MES chart, open **Pine Editor → Create new → Indicator**.
2. Replace the template with [SPX_Intelligence_Engine.pine](SPX_Intelligence_Engine.pine). Save the script, select **Add to chart**, then save the layout.
3. Keep **Calculation interval** at five minutes for the default setup. New installations default to **Summary only**. Turn it off to restore the ten stock rows. Each symbol and weight can be edited together under **Basket**. Set a weight to zero to disable a row.

The table (middle right in summary mode, upper right in full mode) is the only overlay. TradingView’s **Data Window** exposes all ten scores, coverage, time and the first stock’s raw inputs. The script requires no external service or execution permissions.

## Architecture

```mermaid
flowchart TD
    A["Ten regular-session equity feeds"] --> B["Per-symbol session state"]
    B --> C["VWAP, trend and opening range"]
    C --> D["Bounded score and smoothing"]
    D --> E["Confirmed close and coverage checks"]
    E --> F["Weighted score"]
    E --> G["Issuer confirmation"]
    F --> H["Bias and dashboard"]
    G --> H
```

### Stock score

Each stock runs the same calculation in its own TradingView context. All intervals are in New York time.

1. **Scale.** Use the mean true range of the last 20 regular-session bars, floored at one tick. At 09:30 use high minus low to exclude the overnight jump. Only the range scale can carry prior regular bars into the morning.
2. **Distance.** Divide each signed price difference by the scale. For a normalized difference `x`, let `u = max(|x| − 0.10, 0)` and `f(x) = sign(x) × u / (1 + u)`. The dead band absorbs small differences and saturation limits outliers.
3. **Location and slope.** Session VWAP resets at 09:30 and uses volume-weighted bar typical prices `(H + L + C) / 3`. Location combines transformed close-minus-VWAP (55%) and close-minus-SMA (45%). The SMA uses the last 20 closes or all closes since the cash open when fewer are available. Trend uses location alone for the first three bars, then combines location (80%) and the transformed three-bar change in this session average (20%). This reduces overnight gap influence and can also mute genuine opening momentum. Grouping the two price distances limits redundant trend exposure.
4. **Opening range.** Accumulate highs and lows of bars starting in [09:30, 10:00). Through the 10:00 close the raw score is `100 × trend`. Subsequent bars use `100 × (0.8 × trend + 0.2 × f(distance beyond range / scale))`. The signed distance is zero inside, positive above and negative below the locked range.
5. **Stability.** Start each session with the first valid raw score. Thereafter take 70% of the new value and 30% of the previous smoothed score. The weights are engineering choices without statistical optimization.

### Basket and coverage

Defaults use the **Index Top Holdings** table from [State Street, SPY](https://www.ssga.com/us/en/individual/etfs/state-street-spdr-sp-500-etf-trust-spy?tab=overview), observed for **December 11, 2026**. The live source rolls forward. The snapshot below covers **36.02%** of the index.

| Security | Index weight | Security | Index weight |
| --- | ---: | --- | ---: |
| NASDAQ:AAPL | 8.11% | NASDAQ:GOOGL | 2.59% |
| NASDAQ:MSFT | 5.36% | NASDAQ:META | 2.49% |
| NASDAQ:NVDA | 5.07% | NASDAQ:GOOG | 2.07% |
| NASDAQ:AMZN | 4.07% | NYSE:LLY | 1.81% |
| NASDAQ:AVGO | 2.74% | NYSE:BRK.B | 1.71% |

The score and displayed counts keep both share classes. For bias only, NASDAQ:GOOG and NASDAQ:GOOGL share one vote based on their valid weight-averaged score using the same ±25 thresholds. Other symbols each get one vote. With all ten valid, five bullish securities including both Alphabet classes and three other companies supply only four of nine issuer votes. The bias then stays neutral even above +20. The basket covers nine issuers. Index membership and weights change, and the defaults stay fixed until edited.

The composite divides the sum of valid weight × score by total valid weight. Neutral securities retain their continuous scores. Missing names leave both sums. Publishing a bias requires at least **eight valid securities** and **80% of enabled weight**. Duplicate enabled symbols or fewer than eight enabled rows trigger **CHECK INPUTS**. Coverage is relative to the configured basket.

## Data integrity

- **Confirmed inputs.** Every field in the requested tuple is offset one source bar, including its close time. The script pairs that offset with [TradingView’s lookahead-on merge](https://www.tradingview.com/pine-script-docs/concepts/repainting/). It accepts an observation only when its timestamp equals the expected interval boundary. The first five-minute reading is available after 09:35 when the next source bar arrives.
- **Interval alignment.** Supported calculation intervals are 1, 3, 5, 10 and 15 minutes. A standard minute chart must divide the calculation interval evenly and align with the cash open. Other charts display **CHECK TF**. Ten dynamic contexts each request nine values over 1,200 source bars, within [Pine request limits](https://www.tradingview.com/pine-script-docs/writing/limitations/).
- **Session integrity.** Outside 09:30–16:00 ET on weekdays the dashboard reports **CLOSED**. A missing opening print, session gap, unavailable volume or incomplete bar invalidates that stock’s running session until the next intact open. Warming, stale, incomplete and low-coverage data are kept distinct from neutral votes.
- **Feed limits.** The weekday window has no separate holiday calendar. On holidays and after early closes, stale timestamps fail eligibility as the chart advances. A delayed live host can trigger **CHART LAG**. A frozen chart cannot refresh without ticks. Matching timestamps do not certify real-time exchange entitlements. Data revisions can change prior values.

## V2 verification

Arithmetic checks outside TradingView covered 78 expanding and rolling averages, an invalid session and seven bias cases including ties, missing coverage, threshold boundaries and Alphabet consolidation. V2 still needs Pine compilation, chart replay and phone layout checks.

For a predictive comparison, log both versions at the same confirmed five-minute closes. Compare signs against the following 15-minute MES return on held-out sessions. Report directional coverage and hit rates on both common signals and each version’s own signals. Keep flat returns separate. No improvement in forecast accuracy has been established.

## [V1 validation](https://github.com/braylonsutton3/SPX-Intelligence-Engine/tree/ed2b7300ca813b82be54a0183aff1d1dca076a81)

TradingView compiled and ran the release on a standard **one-minute MES** chart with **five-minute** stock inputs on **December 14, 2026**. During the open session, the Data Window showed the following confirmed observations. Reweighting the displayed constituent scores independently reproduced the displayed composites to two decimals.

| Close (ET) | Valid | Bullish | Neutral | Bearish | Composite | Bias |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 13:30 | 10/10 | 0 | 2 | 8 | −42.53 | Bearish |
| 13:35 | 10/10 | 1 | 2 | 7 | −34.97 | Bearish |
| 13:40 | 10/10 | 2 | 2 | 6 | −28.47 | Bearish |

All ten names reported on each update. The number of bearish names fell from eight to six while the weighted score moved toward zero. The 13:30 and 13:35 readings each reproduced after a script reload.

At 13:35, the AAPL comparison used the same five-minute close. TradingView’s anchored VWAP matched at **336.05**, a direct 20-close average matched at **333.36**, and mean true range matched at **0.72**. The first six bars produced **340.46 / 337.52**, matching both the 10:00 range and the later locked values. Temporary verification fields were removed before release.

Historical session checks returned zero eligible names at 18:00, 09:29 and 09:30, then ten at 09:35. Separate arithmetic checks covered concentration, neutral inputs, weight loss, renormalization and outlier bounds. Only the default chart and calculation pair received live verification. No trading-performance backtest was performed.

## Scope and license

This indicator provides context for discretionary market observation. It places no orders and offers no evidence of a predictive edge. The sample is concentrated in large companies and can diverge from the broader index.

[MIT](LICENSE) covers the original source and documentation. TradingView data remains subject to provider terms.
