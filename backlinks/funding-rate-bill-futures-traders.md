# Backlink content - Your Funding Rate Is a Bill, and Leverage Multiplies It
**URL:** https://siavashsed.github.io/cryptopulse/funding-rate-bill-futures-traders/
**Generated:** 2026-12-22

---

## REDDIT
**Post to:** r/algotrading, r/CryptoMarkets, r/Daytrading
**Title:** Do you budget for funding before opening a perp, or only notice it afterward?

Something I think gets underrated with perps: funding is charged on your position size, not on the margin you put up. That's why leverage makes it bite so much harder.

Take a $40,000 long with funding at 0.1% every 8 hours. That's $40 per payment, $120 per day, and about $1,080 over nine days if the rate holds. At 10x, your margin is $4,000, so those nine days cost 27% of it before price has done anything. You can be right on direction and still come out behind if the move is too small or too slow.

My pre-trade check now:

1. Current funding rate and how long it has been elevated
2. Expected holding time
3. Total funding over that window as a percentage of margin, not notional
4. The price move needed to cover funding plus fees

Rates change every interval, so treat this as an estimate. It can also flip negative, in which case longs get paid.

Curious how others handle it. Do you cap holding time, switch to dated futures, or hedge?

I wrote up the math. Full breakdown here: https://siavashsed.github.io/cryptopulse/funding-rate-bill-futures-traders/

---

## LINKEDIN
**Hook:** You can call the price correctly and still lose money on a perpetual future.

The reason is the funding rate, a recurring payment between longs and shorts. When it's positive, longs pay. When it's negative, shorts pay.

The catch is that funding is calculated on the full position, while your account feels it against your margin. At 0.1% every eight hours, holding for nine days costs about 2.7% of notional. At 10x leverage, that is roughly 27% of your margin.

Before entering a leveraged trade, estimate three things: how long you expect to hold, what funding will cost over that period, and how far price must move to cover it along with fees.

A trade thesis needs a direction, a time frame and a carrying cost.

Read the full analysis → https://siavashsed.github.io/cryptopulse/funding-rate-bill-futures-traders/

#CryptoTrading #AlgorithmicTrading #Derivatives #RiskManagement #PerpetualFutures

---

## QUORA
**Answer this question:** How does the funding rate affect profit and loss on leveraged perpetual futures?

A funding rate is a recurring payment between traders who are long and traders who are short a perpetual futures contract. Perpetuals have no expiry date, so funding is the mechanism that keeps their price close to the spot price. When the rate is positive, longs pay shorts. When it is negative, shorts pay longs.

The detail that catches people is that funding is calculated on your position's notional value, not on the margin you deposited.

Suppose you hold a $40,000 long and funding is 0.1% every eight hours. Each payment is $40, which is $120 a day. Over nine days, at a constant rate, you would pay about $1,080, or 2.7% of the position.

Now consider leverage. With no leverage, that is 2.7% of your capital. At 5x, your margin is $8,000 and the same bill is 13.5% of it. At 10x, your margin is $4,000 and it is 27%. The dollar cost is identical for the same position size, but it consumes far more of your cushion. If it is deducted from isolated margin, it also moves your liquidation price closer.

Before opening a trade, I suggest working out:

1. How long you realistically expect to hold
2. The total funding over that period if the current rate persists
3. The price move needed to cover funding, fees and slippage
4. What happens to your liquidation level as payments accumulate

Rates change from one interval to the next, and some exchanges use intervals shorter than eight hours, so check the contract you are trading.

For additional reading, I go through this further in Your Funding Rate Is a Bill, and Leverage Multiplies It: https://siavashsed.github.io/cryptopulse/funding-rate-bill-futures-traders/

– Marcus Webb
