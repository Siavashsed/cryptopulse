# Backlink content - Your 3.1 Sharpe Crypto Backtest Is Probably Lying to You
**URL:** https://siavashsed.github.io/cryptopulse/backtesting-crypto-strategies-without-fooling-yourself/
**Generated:** 2026-12-28

---

## REDDIT
**Post to:** r/algotrading, r/quant, r/CryptoMarkets
**Title:** How many "great" backtests have you had that turned out to be one line of code?

In March 2021, around 2:40 a.m., I had an hourly momentum model on Binance pairs showing a Sharpe of 3.1. I was already mentally shopping for a second monitor.

The problem was a missing .shift(1) in pandas. The backtest was using information it couldn't have had at the moment of the trade.

What I check now before believing any result:

1. Is every signal lagged so it only uses data available at decision time? Watch candle timestamps especially, since a bar labeled 14:00 often isn't complete until 15:00.

2. How many variations did I try? If you test 200 parameter combos and keep the best one, that Sharpe is partly luck. Log every attempt, including the ugly ones.

3. Are dead coins in the dataset? Testing only on pairs that still trade today quietly removes many of the worst outcomes.

A result that looks too clean is now my cue to go hunting for bugs.

What's the sneakiest leak you've found in your own code? Full breakdown here: https://siavashsed.github.io/cryptopulse/backtesting-crypto-strategies-without-fooling-yourself/

---

## LINKEDIN
**Hook:** My crypto backtest showed a 3.1 Sharpe. One missing line of code was responsible.

It was March 2021, around 2:40 a.m. My hourly momentum model on Binance pairs looked exceptional. The culprit turned out to be a missing .shift(1) in pandas.

Look-ahead bias rarely announces itself. The code runs, the equity curve climbs, and nothing throws an error. That is why a beautiful result deserves more suspicion than an ugly one.

Three questions I ask before trusting a backtest:

Did the strategy use only data that existed at the moment of each decision?

Have I counted every variation I tried, not just the winner?

Does the test include coins that have since died or been delisted?

If any answer is no, the Sharpe ratio is describing your research process more than your edge.

Read the full analysis → https://siavashsed.github.io/cryptopulse/backtesting-crypto-strategies-without-fooling-yourself/

#AlgorithmicTrading #QuantitativeFinance #Backtesting #CryptoTrading #Python

---

## QUORA
**Answer this question:** How do I backtest a crypto trading strategy without fooling myself?

Assume your first good result is wrong and try to prove it. I learned this in March 2021, around 2:40 a.m., when an hourly momentum model on Binance pairs showed me a Sharpe of 3.1. A missing .shift(1) in pandas was behind it.

Start with timing. For every trade, ask whether you could have known each input at that moment. A signal calculated from a candle's close can't be filled at that same candle's open, and realistically may not be filled at the close either. Lag your signals, and check whether your data labels bars by open time or close time.

Second, count your attempts. If you try enough lookback windows, thresholds and coin lists, something will look brilliant by chance. Keep a log of every variation. The more you tried, the higher the bar the winner has to clear. Methods such as the deflated Sharpe ratio exist for this reason.

Third, include the dead coins. If your universe is built from what trades today, you have already filtered out many of the failures. Rebuild the list as it stood on each historical date, including pairs that were later delisted.

Fourth, charge yourself realistic costs: fees, spread, slippage, and funding if you trade perpetuals. High-turnover strategies are especially sensitive to these.

Finally, hold back a period of data you never touch while developing. Look at it once. If you keep adjusting after seeing it, it is no longer out of sample. Then paper trade and compare live fills with what the backtest assumed.

I walk through this in more detail here, if useful: https://siavashsed.github.io/cryptopulse/backtesting-crypto-strategies-without-fooling-yourself/

A smaller Sharpe you can explain is worth far more than a large one you can't.
