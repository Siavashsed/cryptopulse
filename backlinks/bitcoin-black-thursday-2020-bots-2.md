# Backlink content - Bitcoin Lost Half Its Value, and the Bots' Plumbing Broke
**URL:** https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots-2/
**Generated:** 2026-12-31

---

## REDDIT
**Post to:** r/algotrading, r/BitcoinMarkets, r/CryptoCurrency
**Title:** Does your backtest assume your orders will always get through? March 2020 says they might not

Something worth revisiting if you run bots: the March 12-13, 2020 crash was an infrastructure event as much as a price event.

Most backtests model slippage and fees. Far fewer model rejected orders, API timeouts, a venue going offline, or collateral that can't move fast enough because the network is congested.

That matters most for "hedged" strategies. A basis trade that is long spot on one exchange and short a perpetual on another looks market neutral on paper. But if one side stops accepting orders, you can't adjust the pair as a unit. You may be holding directional or liquidation risk in the middle of the most violent move of the year.

Questions I'd ask of any bot: What happens after repeated order rejections? Does it know its real position if a request times out? Is there enough margin on each venue to survive without a transfer? Is there a kill switch that doesn't depend on the exchange behaving?

Curious how others stress test for this.

Full breakdown here: https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots-2/

---

## LINKEDIN
**Hook:** On March 12, 2020, a hedged trade was only as safe as its exchange connections.

Bitcoin's crash that week is usually told as a price story. For anyone running automated strategies, it was also an infrastructure story.

Many trading bots rest on a quiet assumption: when the signal fires, the order gets filled. Under extreme stress, orders can be rejected, APIs can stall, and collateral can be slow to move between venues.

A backtest built on historical prices will not show this. It records where the market traded, not whether you could have traded there.

The practical lesson is to test failure as deliberately as you test returns. Simulate a dead venue, a timed-out order and a stranded hedge leg. Decide in advance what the system does next.

Read the full analysis → https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots-2/

#AlgorithmicTrading #Bitcoin #RiskManagement #CryptoTrading #QuantFinance

---

## QUORA
**Answer this question:** What happened to crypto trading bots during the Bitcoin crash of March 2020?

The short version is that many of them faced two problems at once: an extreme price move and unreliable infrastructure.

On March 12 and 13, 2020, Bitcoin fell by roughly half, dropping below $4,000 at the low. Heavy selling triggered liquidations on leveraged venues, which added more selling pressure. BitMEX, then a major derivatives exchange, went offline for a period on March 13 and later attributed the disruption to a DDoS attack. Ethereum became congested, gas prices jumped, and some MakerDAO collateral auctions cleared at close to zero because competing bids did not get through.

For a bot, this breaks a basic assumption: that it can always act. A strategy might correctly decide to cut risk and then have the order rejected or time out. A timeout is especially awkward, because the bot may not know whether the order reached the exchange. Retrying blindly can double a position, while doing nothing can leave it exposed.

Hedged strategies were not automatically safe. If you are long spot on one exchange and short a perpetual on another, each leg depends on its own venue, margin and connection. Profit on one side does not protect the other from liquidation unless you can move funds in time.

The lesson is to design for failure. Reconcile positions before retrying, keep spare margin on each venue, limit leverage, and define what the system does when an exchange stops responding.

If you want more detail, I wrote about it here: https://siavashsed.github.io/cryptopulse/bitcoin-black-thursday-2020-bots-2/

A good test for any bot: assume your most important order fails at the worst moment, then ask what happens next.
