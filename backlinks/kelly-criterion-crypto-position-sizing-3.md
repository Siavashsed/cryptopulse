# Backlink content - Kelly Says Risk 25% on That Trade. Risk 6% Instead
**URL:** https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-3/
**Generated:** 2026-12-31

---

## REDDIT
**Post to:** r/algotrading, r/CryptoMarkets, r/quant
**Title:** How much do you trust your win rate when plugging it into Kelly?

Something worth checking before sizing with Kelly: how wide the error bars on your inputs are.

Say you've logged 41 trades with a 58% win rate. That sounds like a solid edge. But the rough 95% interval on that sample runs from about 43% to 73%. With even payoffs, full Kelly at 58% says risk 16% per trade. At the low end of that range, it says don't take the trade at all.

And that's before fees, slippage, funding on perps, or a market regime that changes on you. Kelly assumes you know your edge. Most of us are estimating it from a small, noisy sample.

That's the case for fractional Kelly. In the standard approximation, quarter Kelly still gets about 44% of the maximum growth rate with far smaller swings, and leaves much more room for being wrong. For many crypto traders, something like 0.5% to 2% of the account per trade is a sensible landing spot.

How do you handle this? Fixed fraction, shrunken estimates, or something else?

Full breakdown here: https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-3/

---

## LINKEDIN
**Hook:** A 58% win rate over 41 trades tells you far less than you think.

The rough 95% confidence interval on that sample runs from about 43% to 73%. One end is a strong edge. The other is a losing strategy.

This matters because the Kelly criterion treats your win rate and payoff ratio as known facts. Feed it an optimistic estimate and it will confidently tell you to oversize.

Fractional Kelly is the practical answer. Risking about a quarter of the suggested amount gives up some theoretical growth, but sharply reduces volatility and leaves room for estimation error. In crypto, where fees, funding and sudden regime changes all eat into an edge, that room matters.

Before asking how much to risk, ask how sure you are of the numbers behind the answer.

Read the full analysis → https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-3/

#CryptoTrading #RiskManagement #AlgorithmicTrading #KellyCriterion #PositionSizing

---

## QUORA
**Answer this question:** How much of my account should I risk per crypto trade using the Kelly criterion?

Considerably less than the formula tells you. A common starting point is about a quarter of the Kelly figure, and for many crypto traders the sensible number ends up between 0.5% and 2% of the account per trade.

For a simple win-or-lose bet, Kelly is W − (1 − W) / R, where W is your win rate and R is your average win divided by your average loss. With a 50% win rate and winners twice the size of losers, you get 25%. Quarter Kelly is about 6%.

Even that can be too much, because the formula assumes W and R are exactly right. Yours are estimates. A 58% win rate measured over 41 trades has a rough 95% confidence interval of 43% to 73%, which covers everything from a losing system to an exceptional one.

The penalty for error is lopsided. In the standard approximation, half Kelly keeps about 75% of the maximum growth rate and quarter Kelly about 44%, both with smaller drawdowns. Betting double the true Kelly amount reduces expected growth to roughly zero.

To apply it:

1. Calculate W and R after fees, slippage and funding.
2. Use conservative values, especially with fewer than a few hundred trades.
3. Take a quarter of the result or less.
4. Treat that as the amount lost if your stop is hit, not as position size. Risking 1% with a 5% stop means a position worth 20% of the account.
5. Count correlated positions together, since several altcoin longs can behave like one large trade.

Stops can slip, so leave a margin. For further reading, there is a breakdown here: https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-3/
