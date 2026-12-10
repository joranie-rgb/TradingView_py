# V7.5.3 MNQ1! entry timing comparison

On December 10, 2026, TradingView Strategy Tester compared the released V7.5.3
three-bar entry rule with event-bar-only entries and a fixed 0.5 ATR drift cap.
The cap improved net P&L in the first window and reduced it in the second.
V7.5.3 retains the three-bar baseline with no drift cap.

## Setup

- Symbol `CME_MINI:MNQ1!`, one-minute bars, electronic session and contract
  back adjustment enabled. Entry session 09:30–15:45 America/New_York.
- Both directions were enabled in every run. Directional results come from
  one combined strategy per run, with shared position, cooldown and daily
  trade limits.
- The comparison used the V7.5.3 release Pine source at
  `453e3e409dfc989ff0d09d943648c80b6fb22cd1`. The scratch copy reproduced the
  original three-bar baseline on each window. Properties included $100,000
  initial capital, $2.50 commission per contract per fill, and one tick of
  slippage in the standard runs. The stress runs used four ticks of emulator
  slippage with the original sizing inputs held fixed.
- The baseline accepts an eligible setup on its event bar or up to three
  bars later. Event-bar-only sets Signal Validity Bars to zero. The drift
  variant keeps the three-bar window and freezes the confirmed setup close
  and ATR on the event bar. A buy is eligible only if submission close minus
  setup close is at most `0.5 × setup ATR`. A sell is eligible only if setup
  close minus submission close is at most that amount. Favorable drift does
  not trigger the cap. Existing execution and risk gates still apply.
- Standard runs used `process_orders_on_close = true`. The next-bar scratch
  variant explicitly set it to `false`. TradingView showed One tick under
  Order execution delay. The cap still evaluated drift at submission close.

## November 29–December 10, 2026

The chart's available-range report used bar-close processing and one tick of
slippage. Amounts below are net USD. Counts are closed trades.

| Rule | Buy count | Buy win rate | Buy net | Buy PF | Sell count | Sell win rate | Sell net | Sell PF | Combined net | Combined PF | Max drawdown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Three-bar baseline | 14 | 42.86% | +236.50 | 1.242 | 13 | 30.77% | −356.50 | 0.680 | −120.00 | 0.943 | 1,008.50 |
| Event bar only | 14 | 35.71% | −170.50 | 0.855 | 13 | 23.08% | −650.00 | 0.482 | −820.50 | 0.662 | 1,264.50 |
| Three bars + 0.5 ATR cap | 13 | 46.15% | +291.50 | 1.320 | 14 | 28.57% | −312.00 | 0.751 | −20.50 | 0.991 | 943.50 |

Event-bar-only net P&L fell by $407.00 for buys and $293.50 for sells.
The cap improved buy net P&L by $55.00 and sell net P&L by $44.50, for a
combined improvement of $99.50. Sell and combined net P&L remained negative.

## November 15–26, 2026

TradingView's available-range report in Bar Replay showed November 15–26
at the fixed November 27 Replay date selection. This report window did not
overlap the first window. The cap threshold was fixed before the comparison.
The second window compared the cap and baseline under each execution model.

| Fill model | Slippage (ticks) | Rule | Buy count | Buy win rate | Buy net | Buy PF | Sell count | Sell win rate | Sell net | Sell PF | Combined net | Combined PF | Max drawdown |
| --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Bar close | 1 | Baseline | 12 | 16.67% | −525.50 | 0.606 | 15 | 26.67% | −509.50 | 0.669 | −1,035.00 | 0.640 | 1,371.50 |
| Bar close | 1 | 0.5 ATR cap | 10 | 10.00% | −670.50 | 0.402 | 17 | 23.53% | −596.00 | 0.687 | −1,266.50 | 0.582 | 1,390.50 |
| Next bar | 1 | Baseline | 12 | 16.67% | −525.50 | 0.606 | 15 | 26.67% | −509.50 | 0.669 | −1,035.00 | 0.640 | 1,371.50 |
| Next bar | 1 | 0.5 ATR cap | 10 | 10.00% | −670.50 | 0.402 | 17 | 23.53% | −596.00 | 0.687 | −1,266.50 | 0.582 | 1,390.50 |
| Bar close | 4 | Baseline | 12 | 16.67% | −540.50 | 0.599 | 15 | 26.67% | −526.00 | 0.662 | −1,066.50 | 0.633 | 1,395.50 |
| Bar close | 4 | 0.5 ATR cap | 10 | 10.00% | −684.00 | 0.397 | 17 | 23.53% | −615.50 | 0.680 | −1,299.50 | 0.575 | 1,417.50 |
| Next bar | 4 | Baseline | 12 | 16.67% | −540.50 | 0.599 | 15 | 26.67% | −526.00 | 0.662 | −1,066.50 | 0.633 | 1,395.50 |
| Next bar | 4 | 0.5 ATR cap | 10 | 10.00% | −684.00 | 0.397 | 17 | 23.53% | −615.50 | 0.680 | −1,299.50 | 0.575 | 1,417.50 |

- At one tick the cap reduced buy net P&L by $145.00 and sell net P&L by
  $86.50, a combined reduction of $231.50. At four ticks it reduced buy net
  P&L by $143.50 and sell net P&L by $89.50, a combined reduction of $233.00.
- Raising slippage from one to four ticks reduced baseline net P&L by $31.50
  and cap net P&L by $33.00. The cap ranked lower at both settings.
- At each slippage setting, the reported next-bar aggregates matched the
  corresponding bar-close aggregates. Individual fill times and prices were
  not reconciled. These results leave fill equivalence unverified.

## Decision and limits

Keep the released three-bar baseline. The cap's $99.50 improvement reversed
to a $231.50 deterioration under the original execution assumptions in the
separate window. Event-bar-only was tested in the first window only. Every
run closed 27 trades, but the buy/sell mix changed with the rule. The tables
describe strategy-level results. Matched-trade placement, actual execution
costs and performance on additional windows remain unverified.

The tables transcribe TradingView emulator reports. After testing, the
temporary instances were removed and the original chart symbol and inputs
were restored. This record makes no changes to the released strategy code.
