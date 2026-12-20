# SPX Intelligence Engine v3

One directional reading for MES from ten large-cap securities. The upper-right table shows **Bias**, **Score** and **Breadth**. The basket measures participation among these ten securities only.

[Copy the Pine v6 source](https://raw.githubusercontent.com/braylonsutton3/SPX-Intelligence-Engine/main/SPX_Intelligence_Engine.pine) · [View code](SPX_Intelligence_Engine.pine) · [MIT license](LICENSE)

## Installation

Open a standard one-minute or five-minute MES chart in TradingView. Create a new indicator in Pine Editor, replace the template with the complete source, save and add to chart. Remove older instances to avoid overlapping tables. The stock interval is fixed at five minutes. Disable **Summary only** to see individual securities.

## Read the table

| Field | Meaning |
| --- | --- |
| Bias | Bullish requires a score ≥ +20 and bullish confirmation. Bearish requires ≤ −20 and bearish confirmation. Otherwise a valid basket is neutral. |
| Score | Weighted mean of eligible security scores from −100 to +100. The magnitude describes alignment, not probability. |
| Breadth | Valid / enabled securities, then counts scoring ≥ +25 and ≤ −25. Remaining valid securities are neutral. |

For example, **10/10 · 2 up · 6 dn** includes two neutral names. The source close is available in the tooltip and Data Window. Missing data never counts as neutral.

## How one stock contributes

All times are New York time. Each stock resets at 09:30. A missing opening bar, discontinuity, invalid price or missing positive volume invalidates its session until the next intact open.

1. Compute cumulative VWAP using five-minute typical price × volume. Average the latest 20 session closes for the SMA. Before 11:10 use all completed closes since the open. The first full 20-bar SMA appears at 11:10.
2. Divide each distance and slope by mean true range over the same session window, floored at one tick. The opening bar uses high minus low. For each normalized value x, use u = max(|x| − 0.10, 0) and transform it to sign(x) × u / (1 + u).
3. Combine transformed close-minus-VWAP and close-minus-SMA at 55% and 45%. From 09:50, use 80% of that blend plus 10% each for the signed three-bar changes in SMA and VWAP. The first three closes use distance alone.
4. Lock the high and low of the first six bars at 10:00. Starting with the 10:05 close, use 80% trend and 20% transformed breakout distance. Inside the range the breakout term is zero. Outside it measures signed distance from the crossed boundary.
5. Multiply by 100. Seed smoothing from the first session reading, then blend 70% current raw score with 30% previous smoothed score.

The slope allocation preserves the prior total slope weight. These coefficients are design choices without predictive calibration.

## Basket and coverage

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

## Timing and availability

Each regular-session request reads the previous stock bar with lookahead on and an offset on every returned field. Its timestamp must match the expected five-minute boundary. The first scheduled reading is 09:35 when the next source bar arrives. No partial stock candle contributes.

- **CHECK TF** requires a standard one-minute or five-minute chart. **CHECK INPUTS** flags duplicates or fewer than eight enabled symbols.
- **CLOSED** covers times outside 09:30–16:00 weekdays. **OPENING** waits for the first completed bar.
- **CHART LAG**, **NO DATA** and **LOW DATA** indicate host delay, no matching observations or insufficient coverage. Holidays and early closes have no separate calendar. Delayed feeds, missing ticks and revisions can affect readings.

## Verification

External arithmetic checks covered the slope warm-up, both slope directions, cancellation and upside/downside opening-range contributions. Static checks covered table placement, row count, removal of the timing row and the confirmed score offset. V3 still requires TradingView compilation and visual replay.

Replay a full session on both chart intervals. Check the 09:35 reset, 09:50 slopes, 10:00 range lock, 10:05 first breakout contribution and 11:10 full SMA. Compare the Data Window at matching timestamps after reloading. Verify gaps, disabled symbols and insufficient coverage separately. Compare V3 with [V2](https://github.com/braylonsutton3/SPX-Intelligence-Engine/tree/7bc44a6f38cbb3277fe2514e2848d638a196fe69) on held-out sessions before claiming any forecast improvement.

## Scope and license

This indicator provides context for discretionary market observation. It places no orders and offers no evidence of a predictive edge. The sample is concentrated in large companies and can diverge from the broader index.

[MIT](LICENSE) covers the original source and documentation. TradingView data remains subject to provider terms.
