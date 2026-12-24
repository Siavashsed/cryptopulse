# Backlink content - Bitcoin Lost Half Its Value, Then BitMEX Went Dark
**URL:** https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bot-failures/
**Generated:** 2026-12-24

---

## REDDIT
**Post to:** r/algotrading, r/BitcoinMarkets, r/CryptoCurrency
**Title:** What does your bot do when the exchange stops accepting orders while you still have a position open?

March 12-13, 2020 is still one of the best stress tests to design against. Bitcoin fell from roughly $7,900 to below $4,000 in about a day, and BitMEX went offline in the middle of it.

The awkward case is a hedged book, such as long spot and short perpetuals. It looks market neutral until one venue rejects your orders. At that point you can't adjust one leg, while the other keeps trading and your margin picture changes underneath you.

Retry logic alone doesn't solve this. Three retries against an unavailable exchange is just the same failure three times. A sturdier design answers these in advance:

1. When do you stop retrying and declare the venue down?
2. Can you hedge the exposure somewhere else, and is collateral already there?
3. What do you do if an order's status is unknown?
4. Who gets alerted, and is the alert loud enough to wake them at 2 a.m.?
5. Is there a kill switch that doesn't depend on the failing API?

How are others handling this? Automatic failover, or flatten what you can and wait for a human?

Full breakdown here: https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bot-failures/

---

## LINKEDIN
**Hook:** A hedged position is only hedged while you can still trade both sides.

In March 2020, Bitcoin fell from roughly $7,900 to below $4,000 in about a day. The market's own plumbing made the selloff far worse.

Then BitMEX went offline. For anyone running automated strategies there, price risk was suddenly joined by a second problem: orders that could not get through.

Many bots are built to handle a rejected order by trying again. That works for a brief glitch. It does little when the venue itself is unavailable.

The lesson for system design is to plan the fourth step, after the three retries fail. Decide when to stop, where else to hedge, how to reconcile unknown orders, and when a human takes over.

Read the full analysis → https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bot-failures/

#Bitcoin #AlgorithmicTrading #RiskManagement #CryptoTrading #QuantFinance

---

## QUORA
**Answer this question:** Why do crypto trading bots fail during market crashes like Bitcoin's Black Thursday in March 2020?

Mostly because they are built around an assumption that breaks during a crash: that the exchange will be there and will respond normally.

On March 12 and 13, 2020, Bitcoin fell from roughly $7,900 to below $4,000 in about a day. The selloff was made far worse by the market's own infrastructure. Leveraged long positions were liquidated, that forced selling pushed prices lower, and lower prices triggered more liquidations. BitMEX, then a dominant derivatives venue, also went offline during the turmoil and attributed the outage to a DDoS attack.

For a bot, this creates several problems at once.

First, orders get rejected or time out. Simple retry logic assumes the fault is brief. If it isn't, the bot runs out of retries with the position still open.

Second, order status can become uncertain. A timeout does not prove an order failed. Resending it blindly can double your exposure.

Third, hedges stop behaving like hedges. If you are long spot and short perpetuals, losing access to one venue leaves you unable to manage one side of the trade.

Fourth, collateral may be in the wrong place. A backup exchange is of little use if it has no funds when you need it, and transfers can be slow when networks are busy.

The fix is to treat exchange failure as a normal state your system must handle. Set a clear point where retries stop, reconcile positions before sending anything new, keep margin buffers, prepare a secondary hedge venue, and make sure a human is alerted.

I go through this episode in more detail here, if you want further reading: https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bot-failures/
