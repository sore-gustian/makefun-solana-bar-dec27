# 35% probe, 12h momentum top-4, 100% allocation, -4% stop / +12% take-profit

The balanced member of a probe-and-rotate family for hourly Solana bars.
The first tradable bar buys a 35% equal probe across the seven-symbol
universe, 5% per name. That is deliberate middle ground: a rally from the
open is worth having exposure to, and a slide like the dev window's should
not decide the result before the strategy has seen a single trend reading.

Every 12 bars the bot ranks FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and
WIF by trailing 12-hour return and concentrates into the top 4 that are
positive, topping each toward 25% of equity. Names that drop out or turn
negative are sold, and if nothing has positive momentum the account waits
in cash. A -4% stop from cost and a +12% take-profit guard positions
between rotations.

On the 136-bar dev window with house fees and slippage modelled, it lost
about 188 USDC on 10,000 against buy-and-hold's -858 USDC, beating the
baseline in 8 of 11 rolling 72-hour slices; on a mirrored uptrend replay
of the same bars it made about +735 USDC. Deterministic, offline, run with
`node main.ts` over the bars-replay/v1 protocol via the vendored SDK.

Entered in the [make.fun bounty](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9).

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/sore-gustian/makefun-solana-bar-dec27/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/sore-gustian/makefun-solana-bar-dec27/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
