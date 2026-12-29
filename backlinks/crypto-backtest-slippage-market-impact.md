# Backlink content - Slippage Is Why Your Winning Crypto Backtest Bleeds Cash Live
**URL:** https://siavashsed.github.io/cryptopulse/crypto-backtest-slippage-market-impact/
**Generated:** 2026-12-29

---

## REDDIT
**Post to:** r/algotrading, r/algorithmictrading, r/CryptoMarkets
**Title:** How are you modeling slippage in crypto backtests? Candle-close fills fooled me

In April 2021 I had a mean reversion bot on SOL perps that backtested at 61% over 14 months. Live trading taught me that the backtest was filling me at prices nobody was offering in my size.

Assuming you get the candle close hides four separate costs: the spread, the fee, the delay between signal and fill, and the impact of your own order eating through the book. Each looks small on one trade, but a high-turnover strategy pays them over and over.

My suggestion before funding anything: re-run the test with fills delayed, taker fees on both sides, and a slippage penalty that grows with order size relative to visible depth. Then double the penalty and see whether the edge survives. If it only works under perfect fills, I wouldn't trade it.

Curious what others do here. Fixed basis points, a square-root impact model, or replaying order book snapshots?

I wrote up the longer version. Full breakdown here: https://siavashsed.github.io/cryptopulse/crypto-backtest-slippage-market-impact/

---

## LINKEDIN
**Hook:** Your backtest may be profitable only because it trades at prices you could never get.

Most simple backtests assume the candle close is yours. The live market charges you the spread, the fee, the delay and the dent your own order leaves in the book.

I learned this in April 2021 with a mean reversion bot on SOL perpetuals. The backtest showed 61% over 14 months. That number described a market that filled me more kindly than the real one would.

Size matters too. An order that is harmless at small scale can walk through several price levels when you scale it, so a strategy's edge has a capacity limit.

Before you fund a system, make the backtest pessimistic. If the edge disappears, you found out cheaply.

Read the full analysis → https://siavashsed.github.io/cryptopulse/crypto-backtest-slippage-market-impact/

#AlgorithmicTrading #CryptoTrading #Backtesting #QuantitativeFinance #RiskManagement

---

## QUORA
**Answer this question:** Why does my crypto trading bot make money in backtesting but lose money in live trading?

The most common culprit I look for first is the fill assumption. Many backtests buy and sell at the candle close, as if that price were waiting for you in any quantity. It isn't.

Live, you pay several costs. The spread: a market buy lifts the ask and a market sell hits the bid. The fee, charged on both entry and exit. The delay: price can move between your signal and your fill. Market impact: if your order is larger than the size resting at the best price, it walks into worse levels. On perpetual futures, funding payments can also add to the bill if you hold through them.

Here is an illustration. Suppose fees are 0.05% per side, and spread plus slippage cost another 0.05% per side. That is 0.20% per round trip. Over 500 trades at full position size, the drag adds up to 100 percentage points before compounding. A strategy with a thin average edge cannot survive that.

I ran into this in April 2021 with a mean reversion bot on SOL perpetuals that had backtested at 61% over 14 months.

To test your own bot, delay every fill by at least one bar or a realistic latency, apply taker fees, and scale slippage with order size relative to book depth. Compare live fills against the prices your backtest would have assumed, trade by trade. Then stress the costs by doubling them.

Also rule out lookahead bias and overfitting, since both produce the same symptom.

I go deeper on the slippage and impact side in my article, if useful: https://siavashsed.github.io/cryptopulse/crypto-backtest-slippage-market-impact/

Marcus Webb
