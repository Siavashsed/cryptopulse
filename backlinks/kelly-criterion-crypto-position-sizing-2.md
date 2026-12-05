# Backlink content - Full Kelly Position Sizing Will Wreck Your Crypto Account
**URL:** https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-2/
**Generated:** 2026-12-05

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/quant
**Title:** Anyone else get burned sizing crypto trades with full Kelly? Here's what happened to me

In March 2021 I backtested an ETH mean-reversion system with a 56% hit rate, plugged the numbers into the Kelly formula, and sized every trade at 11% of the account. Then four losers landed in a row and I got a very expensive lesson.

The problem isn't the formula. It's the inputs. Kelly assumes you know your true win rate and your payoff ratio. In crypto, you don't. Your backtest hit rate is an estimate from a regime that probably won't repeat, and a small error in that estimate gets amplified into a huge error in position size. Fat tails and sudden volatility shifts make it worse, because losing streaks are longer and uglier than the textbook assumes.

What I do now is use somewhere between a third and a half of the Kelly number, and I haircut the win rate before calculating anything. You give up some theoretical growth, but the drawdowns become survivable, and surviving is the whole game.

Curious what fraction others here run. Do you size off backtests, live results, or something more conservative like fixed fractional?

I wrote up the full math and the mistakes I made. Full breakdown here: https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-2/

---

## LINKEDIN
**Hook:** My Kelly-sized ETH system lost me a painful chunk of capital in four trades.

In March 2021 I backtested a mean-reversion strategy with a 56% hit rate, fed it into the Kelly formula, and risked 11% of the account per trade. Four consecutive losers later, I understood why theory and practice diverge.

Kelly is mathematically optimal only if your inputs are accurate. In crypto, they rarely are. Win rate and payoff ratio come from backtests on a market regime that shifts constantly, so the formula ends up dressing guesses as statistics.

The fix is simple but unglamorous: size at a third to a half of the Kelly figure, and discount your estimated edge before you calculate. You sacrifice a little theoretical growth in exchange for drawdowns you can actually survive.

Risk management isn't about maximizing the best case. It's about staying in the game long enough for your edge to matter.

Read the full analysis → https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-2/

#AlgorithmicTrading #CryptoTrading #RiskManagement #QuantitativeFinance #PositionSizing

---

## QUORA
**Answer this question:** Should you use the full Kelly criterion for position sizing when trading crypto?

Short answer: no. Use a fraction of the Kelly number, usually a third to a half, and never the full figure.

I'm a former quant trader, and I learned this the hard way. In March 2021 I backtested an ETH mean-reversion system with a 56% hit rate, ran it through the Kelly formula, and sized each trade at 11% of the account. Four losers in a row showed me how fragile that was.

Here's why full Kelly is dangerous in crypto:

1. The inputs are estimates, not facts. Kelly needs your true win probability and payoff ratio. What you actually have is a backtest result from one market regime. A few points of error in your win rate can double your recommended position size.

2. Crypto has fat tails. Returns aren't normally distributed, so losing streaks and gap moves are far worse than the formula's assumptions. Full Kelly also implies drawdowns of 50% or more are routine, even when your edge is real.

3. Regimes change. A mean-reversion edge that worked in a ranging market can vanish in a trend, and your sizing doesn't know that.

What works better in practice:

- Use fractional Kelly (a third to a half).
- Haircut your backtested win rate before plugging it in.
- Cap any single position at a hard percentage of the account regardless of what the formula says.
- Recalculate on live results, not just historical ones.

You give up some theoretical growth, but you gain survivability, which matters far more when you can't trust your own numbers.

If you want the longer version with the math and my own mistakes, I covered it here: https://siavashsed.github.io/cryptopulse/kelly-criterion-crypto-position-sizing-2/
