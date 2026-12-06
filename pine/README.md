# SMC Structure • Zones • Signals (Pine Script v5)

File: `smc_structure_zones_signals.pine`. Paste it into the TradingView Pine Editor, click **Add to chart**, then open **Settings**.

## How it works

| Area | What it draws |
|---|---|
| Structure | Swing pivots. **BOS** (dashed) is a close through the last swing in the trend direction. **MSS / CHoCH** (thick solid) is a close through the last swing against the trend. HH / HL / LH / LL labels are optional. |
| Order Block | On every break: the last opposite-colour candle at the lowest (bullish) or highest (bearish) point between the broken swing and the break. |
| FVG | Three-candle gap that is at least *FVG minimum size* % of price. |
| IFVG | An FVG that a candle **closes** through turns into a zone of the opposite direction. |
| Breaker | An OB that a candle **closes** through turns into a zone of the opposite direction. |
| Mitigation Block | On each MSS: the candle of the swing that the MSS broke. A bullish MSS uses the broken swing-high candle and gives a Bull MB; a bearish MSS uses the broken swing-low candle. |
| Zone life | Every zone extends to the right. A close through an OB or FVG flips it. A close through an IFVG, Breaker or MB deletes it. |
| S/R | Pivots of *Pivot length* (default 10), drawn as right-extended lines with a "Support / Resistance + price" label. A close through a level removes it. Near-duplicate levels are skipped. The number of levels is capped. |
| Signals | **BUY**: the trend is bullish, the HTF is bullish, the candle trades into an active bullish zone, and it closes green. **SELL** is the mirror. The score is 1–5 stars: the number of different zone types touched, +1 for discount (BUY) or premium (SELL) of the current swing range, and +1 near support (BUY) or resistance (SELL). Entry is the close. SL sits beyond the touched zones plus an ATR buffer. TP = Entry ± RR × risk. |
| Pre-entry | **Approaching**: price comes within X ATR of an aligned zone (fires once each time price enters that band). **Confirmation**: price is near or inside an aligned zone, and the confirmation TF (default 5m) closes beyond its last micro swing in the trade direction. The chart shows a `5m✓` marker. |

## Settings

- **General**
  - Master switch: hides every drawing. Alerts keep working.
  - ATR length and colours.
- **1) Market structure**
  - Swing length (default 8).
  - BOS, MSS and HH/HL labels on or off.
  - Max structure drawings kept.
- **2) Zones**
  - Turn each zone type on or off.
  - FVG minimum size %.
  - *Show only zones near price* within X ATR (default on, 5 ATR).
  - *Max active zones* (default 20; the zone farthest from price is dropped first).
  - Label offset.
- **3) Support / Resistance**
  - Pivot length (10), max levels (6), merge distance (0.5 ATR) and colours.
- **4) Entry signals**
  - Minimum score (3), Risk:Reward (2) and SL ATR buffer (0.25).
  - Near-S/R distance used for the score.
  - Show only the latest signal.
  - Minimum bars between signals (20).
  - Line length.
- **4b) HTF filter**
  - On or off, timeframe (4H) and EMA length (50). The filter uses the last *closed* HTF candle against its EMA.
- **5) Pre-entry alerts**
  - Approaching distance (1 ATR).
  - Confirmation timeframe (5m).
  - Sensitivity: the micro-pivot bars (2).
  - Maximum distance to the zone (0.5 ATR).
  - Show markers.

## Alerts

Open **Create alert**, pick this indicator, then choose one of these conditions:

- Bullish BOS / Bearish BOS
- Bullish MSS / Bearish MSS
- BUY signal / SELL signal / Any BUY / SELL signal
- Approaching BUY zone / Approaching SELL zone
- LTF confirmation BUY / SELL

Use **Once Per Bar Close** and turn on *Notify on app* to get push notifications on your phone.

## Non-repainting notes

- All state changes are gated by `barstate.isconfirmed`, so nothing appears or changes until the bar closes.
- The HTF filter uses `request.security(..., expr[1], lookahead_on)` and reads only closed HTF bars.
- Confirmation from a lower TF uses `request.security_lower_tf`, read at chart-bar close. If the confirmation TF is higher than the chart, the script uses the same `[1]` + `lookahead_on` pattern.
- Pivots are confirmed `Swing length` bars after the swing. This lag is inherent: labels are placed back on the pivot bar, but they only appear once the pivot is confirmed.
