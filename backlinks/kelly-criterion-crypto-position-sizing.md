# Backlink content - Full Kelly Will Wreck Your Crypto Bot. Quarter Kelly Won't
**URL:** https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing/
**Generated:** 2026-12-04

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/quant
**Title:** My backtest said risk 19% per trade. Live, the bot lost 37% in nine hours. Anyone else sizing with fractional Kelly?

I ran a perpetual futures mean-reversion bot on Binance last year. The backtest implied a Kelly fraction of roughly 19% of equity per trade, so that's what I used. One Tuesday night in March 2023 it went from $14,200 to $8,900 in nine hours.

The lesson wasn't that Kelly is wrong. It's that Kelly is extremely sensitive to your edge estimate, and in crypto that estimate is almost always inflated. Fat tails, regime shifts, funding costs, slippage during liquidation cascades and overfit parameters all push the real edge below what the backtest shows. If you overestimate the edge by 2x, full Kelly doesn't just underperform, it can push you past the point where expected growth turns negative.

Quarter Kelly gives up some upside in the ideal case, but it cuts drawdowns dramatically and leaves room for your edge estimate to be wrong. Since switching, the bot's equity curve is a lot less dramatic and I've stopped checking my phone at 3am.

Curious what fraction others here use, and how you estimate your edge out of sample. Do you haircut the backtest win rate first?

Full breakdown here: https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing/

---

## LINKEDIN
**Hook:** My backtest said risk 19% per trade. The live bot lost 37% in nine hours.

In March 2023, a mean-reversion bot I ran on Binance perpetual futures went from $14,200 to $8,900 overnight. The position size came straight from the Kelly criterion applied to my backtest.

Kelly maximizes long-run growth, but only if your edge estimate is accurate. In crypto it rarely is. Fat tails, regime changes, slippage and overfitting all mean the real edge is smaller than the historical one, and the cost of overestimating it grows fast at full Kelly.

The practical fix is fractional Kelly. Quarter Kelly sacrifices a modest amount of theoretical growth in exchange for far shallower drawdowns and a margin of safety against your own model error.

The broader takeaway for anyone building systematic strategies: position sizing is a risk-of-ruin decision first and an optimization problem second. Size for the edge you can defend, not the edge you measured.

Read the full analysis → https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing/

#AlgorithmicTrading #Crypto #RiskManagement #QuantitativeFinance #TradingBots

---

## QUORA
**Answer this question:** What is the Kelly criterion, and how should you use it for position sizing in crypto trading bots?

The Kelly criterion gives the bet size that maximizes the long-run growth rate of your capital. In its simple form, the fraction to risk is f = (bp - q) / b, where p is your win probability, q is 1 - p, and b is the payoff ratio. It's elegant, and it's dangerous in practice for one reason: it assumes you know your true edge.

You don't. In crypto especially, the edge you measure in a backtest is usually overstated. Returns are fat-tailed, regimes shift abruptly, funding rates and slippage eat into results, and parameter tuning quietly overfits the history. Kelly is highly sensitive to these errors. If your real edge is half of what you estimated, betting full Kelly puts you at a size where growth is roughly zero with brutal volatility, and past that point expected growth goes negative.

I learned this personally. A perpetual futures mean-reversion bot I ran in March 2023 had a backtest implying about 19% of equity risked per trade. It dropped from $14,200 to $8,900 in nine hours. The strategy wasn't broken so much as the sizing was built on an optimistic number.

What I do now:

1. Haircut the backtest edge before computing Kelly, using out-of-sample or walk-forward results rather than in-sample.
2. Use a fraction of Kelly. Half Kelly keeps roughly 75% of the growth with much lower variance, and quarter Kelly is more forgiving still for noisy crypto strategies.
3. Add hard caps on per-trade risk and total exposure regardless of what the formula says.
4. Re-estimate the edge on a rolling basis and shrink size automatically when live results diverge from the backtest.

I wrote up the full numbers and the drawdown comparison here if you want more detail: https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing/

The short version: treat Kelly as an upper bound, not a target.
