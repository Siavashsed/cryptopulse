# Backlink content - Grayscale's Court Win Broke Every Crypto Spread Model I Was Running
**URL:** https://siavashsed.github.io/cryptopulse/grayscale-ruling-2023-algorithmic-trading/
**Generated:** 2026-12-09

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/quant
**Title:** How do you size spread trades when a single court ruling can gap the whole thing? My GBTC discount trade got wrecked in minutes

I've been going back through my trade logs from the August 29, 2023 appeals court ruling in Grayscale v. SEC. It's a good case study in how badly most systematic setups price regulatory jump risk.

I'd carried a GBTC discount-to-NAV spread since April. My model treated the discount as mean-reverting, with a slow drift toward convergence. It put almost no probability on a binary legal event landing on a random morning. When the ruling printed, the spread collapsed in a few minutes. My signal stopped mattering and my fill latency was all that counted. I got out worse than the model assumed.

Three things I took from it:

1. A spread that looks like slow convergence can be hiding a discrete catalyst.
2. Stops built on normal volatility do nothing when the move is a gap.
3. Position size should come from the jump scenario, not from daily vol.

How do you handle event risk in discount or basis trades? Do you hard-cap exposure ahead of known court dates, or just accept the gap risk?

Full breakdown here: https://siavashsed.github.io/cryptopulse/grayscale-ruling-2023-algorithmic-trading/

---

## LINKEDIN
**Hook:** One court ruling collapsed a spread I'd carried for months in just a few minutes.

On August 29, 2023, the appeals court ruled in Grayscale's favor. I was watching a GBTC discount-to-NAV spread on my second monitor, a trade I'd held since April.

When the ruling printed, the spread collapsed in minutes. My model stopped mattering. My fill latency decided the outcome, and I exited at a worse level than I had planned.

The lesson went beyond one trade. Most systematic desks model discounts as slow, mean-reverting relationships. Regulatory events are binary, and they land without warning. If your sizing only reflects normal volatility, you're underpricing the jump.

Since then I size positions around the gap scenario first, and treat the signal as secondary. It's less elegant, but it survives the days that matter.

How does your desk price regulatory event risk?

Read the full analysis → https://siavashsed.github.io/cryptopulse/grayscale-ruling-2023-algorithmic-trading/

#AlgorithmicTrading #CryptoMarkets #QuantFinance #RiskManagement #Bitcoin

---

## QUORA
**Answer this question:** How did the 2023 Grayscale court ruling affect algorithmic trading strategies in crypto?

I was running a GBTC discount-to-NAV spread trade when the appeals court ruled for Grayscale on August 29, 2023, so I can tell you how it looked from a desk's point of view.

The ruling lifted bitcoin, but the bigger effect on systematic strategies was what it exposed. Many models, mine included, treated the GBTC discount as a mean-reverting spread that would slowly converge. That assumption works until a discrete legal event arrives. A ruling that raises the odds of a spot bitcoin ETF is a binary catalyst. The discount doesn't drift toward NAV. It gaps.

In my case the spread collapsed within a few minutes of the print. Two things became clear very quickly.

First, execution mattered more than the signal. Once the move starts, your edge is how fast you can get filled, not how good the model was. Latency, order routing and liquidity at the exit decided the outcome.

Second, standard risk controls failed. Stops and volatility-based sizing assume smooth price paths. A jump skips right over them, so the loss is set by the gap and not by the stop level.

What I changed afterward:

- I size positions around the jump scenario, not around daily volatility.
- I flag known regulatory calendar dates and cut exposure ahead of them when the trade is a slow-convergence structure.
- I treat any 'free' carry in a regulated-product spread as compensation for event risk, and I price it that way.

The broader point is that regulatory jump risk is a real risk factor, and most desks undercount it because it rarely shows up in backtests.

I wrote up the full trade and what I'd do differently here, if you want more detail: https://siavashsed.github.io/cryptopulse/grayscale-ruling-2023-algorithmic-trading/
