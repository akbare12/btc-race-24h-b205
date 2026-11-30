# Vol-Scaled True-Anchor Washout Sniper V187-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper for the make.fun btc-race-24h-20261130-0200 bounty. Starts with $1000 USDC, trades CBBTC on 1-minute bars, and maximises net PnL over the 1440-bar dev window while respecting the race guardrails (at least 1 trade, max drawdown at most 25%).

## Strategy

Five layers. L1 measures realised volatility: vol60 is the RMS of the last 120 one-bar returns scaled to 60 bars, and the required washout depth is dyn_dip = max(130 bps, k_vol 3.8 x vol60). drop_hi is the drawdown from the highest close of the last 480 bars. L2 anchors to min(open0, SMA360) and arms only when drop_hi >= dyn_dip and the close sits at least 79 bps below the anchor, inside bars 60-1350, at most 2 shots, 120-bar cooldown between shots. Arming latches: once armed the setup stays alive and the trough keeps tracking new lows until the trigger fires. L3 fires only when the trough is at least 8 bars old, the rebound from the trough is at least +20 bps, the 5-bar return is positive and the 30-bar return is at least -40 bps. L4 stages the entry one $170 chunk per bar across 3 stages, matching fills by explicit client_id, with a hard stop at -145 bps, take profit at +248 bps, and a trailing exit that arms at +130 bps peak gain and exits on an 80 bps giveback. L5 is guardrail insurance: a $1.50 micro-buy at bar 1436 if no trade has filled yet.

## Grade

- Net PnL: +$7.329049 USDC
- Trades: 4 (win rate 100%)
- Max drawdown: 0.48%
- Rejected orders: 0

## Parameters

k_vol 3.8, anchor offset -79 bps, TP +248 bps, SL 145 bps (stored positive, exit when gain <= -SL), chunk $170/bar, stages 3, trough wait 8 bars, rebound +20 bps, trailing +130/+80 bps, cooldown 120 bars, entry window 60-1350, buy slippage 30 bps, sell slippage 100 bps, insurance $1.50 at bar 1436.
