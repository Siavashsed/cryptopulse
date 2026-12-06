# Backlink content - Fees, Slippage and Latency Cost My Bot 61% of Its Edge
**URL:** https://siavashsed.github.io/cryptopulse/slippage-latency-fees-kill-algo-strategies/
**Generated:** 2026-12-06

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/quant
**Title:** My ETH mean-reversion bot backtested at 31% and made 12% live. Where did the other 19 points go?

I ran a mean-reversion bot on ETH/USDT starting in March 2022. The backtest said 31% annualized. After eight weeks live it was sitting at 12%. I remember refreshing the fill log at 2 a.m., convinced the exchange was cheating me.

It wasn't. When I broke the gap down, it was almost all costs the backtest had treated as zero or close to it.

Three things did the damage:

1. Fees. A strategy that trades often pays them on every round trip, and taker fees on both sides add up much faster than most people expect.
2. Slippage. The backtest filled me at the signal price. Live, I was crossing the spread, and in thin moments I was walking the book.
3. Latency. By the time my order landed, the price that triggered the signal had often already moved. Mean-reversion is especially exposed, because you're buying into the move that's still in motion.

Added together, they ate about 61% of the edge I thought I had.

What I changed: I now model costs per fill instead of a flat percentage, test with pessimistic slippage, and drop any strategy whose edge disappears when I double the fee assumption.

How are you modelling execution costs in your backtests? Flat fee, order book replay, or something else?

Full breakdown here: https://siavashsed.github.io/cryptopulse/slippage-latency-fees-kill-algo-strategies/

---

## LINKEDIN
**Hook:** My trading bot lost 61% of its edge, and the signal was never the problem.

In March 2022 I ran a mean-reversion bot on ETH/USDT. The backtest showed 31% annualized. After eight weeks live, it was at 12%.

I spent a night convinced the exchange was cheating me. It wasn't. The gap came almost entirely from costs my backtest had quietly assumed away: fees, slippage and latency.

This is the most common way algorithmic strategies die. The signal can be perfectly valid, but if the model assumes you fill instantly at the quoted price, the results are fiction.

The fix isn't a better signal. It's a more honest simulation. Model costs fill by fill, stress-test with pessimistic slippage, and reject any strategy that stops working when you double the fee assumption.

If your edge can't survive realistic friction, it was never an edge.

Read the full analysis → https://siavashsed.github.io/cryptopulse/slippage-latency-fees-kill-algo-strategies/

#AlgorithmicTrading #QuantFinance #CryptoTrading #Backtesting #TradingStrategy

---

## QUORA
**Answer this question:** Why do profitable backtested crypto trading bots lose money when they go live?

The short answer is that most backtests assume trading is free, and live markets aren't. I've been through this myself, so here's the version I wish someone had given me.

In March 2022 I ran a mean-reversion bot on ETH/USDT. The backtest showed 31% annualized. After eight weeks live it was at 12%. The signal hadn't broken. Costs had eaten most of the edge.

There are three main culprits:

**1. Fees.** Every round trip pays fees on both sides. For a high-frequency or mean-reversion strategy that trades often, this compounds quickly. A backtest that uses a tiny flat fee, or none, will overstate results badly.

**2. Slippage.** Backtests usually fill you at the price where the signal fired. In reality you cross the spread, and larger orders or thin order books push the fill price further against you. It's worst during volatile moments, which is often exactly when your signals trigger.

**3. Latency.** Between the signal, your order reaching the exchange, and the fill, the market keeps moving. For strategies that depend on small price differences, a few hundred milliseconds can erase the expected profit.

There are other causes too, such as overfitting to historical data and look-ahead bias, but execution costs are the ones people underestimate most.

What helps:

- Model fees per trade using your actual tier, maker versus taker.
- Add pessimistic slippage, and make it larger when volatility is high.
- Delay simulated fills to reflect realistic latency.
- Paper trade before risking real capital, and compare the fills to your backtest.
- Discard any strategy whose edge disappears when you double your cost assumptions.

I wrote up my own numbers and the breakdown in more detail here, if useful as additional reading: https://siavashsed.github.io/cryptopulse/slippage-latency-fees-kill-algo-strategies/

The general rule: if a strategy only works in a frictionless simulation, it doesn't work.
