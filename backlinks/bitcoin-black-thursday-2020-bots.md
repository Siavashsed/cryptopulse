# Backlink content - Bitcoin Lost Half Its Value in a Day and Exposed Every Weak Bot
**URL:** https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots/
**Generated:** 2026-12-17

---

## REDDIT
**Post to:** r/algotrading, r/BitcoinMarkets, r/CryptoCurrency
**Title:** Does your bot's risk limit still work when the exit side of the book disappears?

On March 12 Bitcoin dropped roughly 50% in under 24 hours, and I've been thinking about what that did to automated strategies. I was running a small market-making script across three venues. Around 3 a.m. my fills dried up while my inventory kept climbing. By the time I got to the screen I was holding about four times my position limit, because my exit orders weren't getting filled either.

The uncomfortable part is that the bot did exactly what I told it to. I had built it for a market with continuous liquidity, and that market vanished. A position limit that only gates new quotes doesn't help when the exit side is dead. Exchange slowdowns and API throttling under load made it worse.

What I changed afterward was mostly boring: hard inventory kill switches that live outside the strategy loop, wider quotes (or no quotes) when volatility spikes, and testing against the worst days in the data instead of average ones.

Curious how others handle this. Do you have a circuit breaker that doesn't depend on the same data feed as your strategy? Full breakdown here: https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots/

---

## LINKEDIN
**Hook:** My trading bot ended up holding four times its position limit during Bitcoin's 50% crash.

On March 12, Bitcoin fell roughly 50% in under 24 hours. I was running a small market-making script across three venues, and around 3 a.m. my fills dried up while my inventory kept climbing.

By the time I got to the screen, I was holding about four times my position limit. The bot hadn't malfunctioned. It was built for a market with steady liquidity, and that market disappeared overnight.

Three takeaways for anyone running automated strategies:

1. Risk limits have to cover exit orders, not just new quotes.
2. Kill switches should live outside the strategy loop, so they don't fail along with it.
3. Backtest on stress days, not average ones.

Most bots weren't broken that day. They were designed for a calmer world than the one they got.

Read the full analysis → https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots/

#AlgorithmicTrading #Bitcoin #QuantFinance #RiskManagement #CryptoTrading

---

## QUORA
**Answer this question:** Why did so many crypto trading bots fail during the March 2020 Bitcoin crash?

I can answer this from the inside, because my own bot was one of the casualties. I was running a small market-making script across three venues. Around 3 a.m. on March 12 my fills dried up while my inventory kept climbing, and by the time I got to the screen I was holding roughly four times my position limit.

Most bots failed for a few connected reasons.

First, they were calibrated to normal conditions. Volatility models, spread assumptions and sizing rules were tuned on data where a 10% daily move was extreme. A drop of roughly 50% in under 24 hours put every one of those assumptions outside its tested range.

Second, liquidity vanished on the side that mattered. Market makers pick up inventory in a falling market and depend on being able to exit. When order books thin out, exit orders sit unfilled while the position keeps growing. A position limit that only restricts new quotes does nothing in that situation, which is exactly what bit me.

Third, infrastructure was stressed at the same moment as the strategy. Exchanges slowed down and APIs throttled requests, and a bot that expects clean data and instant confirmation gets fragile very quickly when neither is available.

My advice: put hard inventory limits and a kill switch outside the strategy process, widen or pull quotes automatically when volatility spikes, and test against your worst days rather than the average ones. None of this is exotic, but it only feels necessary after you've watched it fail.

I wrote up my own account of that night, including what broke and what I changed, if you want additional reading: https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots/
