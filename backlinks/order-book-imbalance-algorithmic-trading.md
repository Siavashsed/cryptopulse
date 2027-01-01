# Backlink content - Your Order Book Signal Is Real. Fees Will Eat It.
**URL:** https://siavashsed.github.io/cryptopulse/order-book-imbalance-algorithmic-trading/
**Generated:** 2027-01-01

---

## REDDIT
**Post to:** r/algotrading, r/CryptoMarkets, r/quant
**Title:** Has anyone made order book imbalance pay after taker fees, or is it only useful for execution timing?

Sharing something that cost me a late night. I had a Python script reading BTCUSDT order book imbalance, and it kept calling the next mid-price move correctly. The paper account bled anyway.

The reason was the fee field, set to 10 basis points. At that rate, a taker round trip costs about 20 bps before spread and slippage. The move that imbalance predicts, usually over seconds or less, is often a small fraction of that. Being right about direction doesn't help if the move is too small to cover the cost of acting on it.

Where I think it still has value is timing a trade you already intended to make: deciding whether to cross the spread now or wait a moment. Using it passively is another route, but then you have to deal with queue position and adverse selection, and a simple backtest can easily flatter both.

Curious how others handle this. Do you use it as a filter on a slower signal, or only for execution?

I wrote this up in more detail. Full breakdown here: https://siavashsed.github.io/cryptopulse/order-book-imbalance-algorithmic-trading/

---

## LINKEDIN
**Hook:** A trading signal can be right again and again and still lose money.

I watched this happen at about 2 a.m. My Python script kept calling BTCUSDT's next mid-price move correctly, while the paper account bled. I had set the fee to 10 basis points.

Order book imbalance compares resting buy and sell interest to estimate which side is more likely to give way next. It carries information, but usually over seconds or less, where price moves are tiny. A taker paying 10 bps each way needs about 20 bps just to cover fees.

That changes the question from "Does it predict?" to "Is the predicted move larger than the cost of trading it?"

For many retail setups, the better use is timing an order you already plan to place, not generating trades by itself.

Read the full analysis → https://siavashsed.github.io/cryptopulse/order-book-imbalance-algorithmic-trading/

#AlgorithmicTrading #CryptoTrading #MarketMicrostructure #QuantitativeFinance #Bitcoin

---

## QUORA
**Answer this question:** Can you make money trading crypto using order book imbalance?

You can extract information from it, but turning that into profit is much harder, especially if you pay retail taker fees.

Order book imbalance measures how lopsided the resting orders are. A simple version takes bid size minus ask size, divided by their sum. A value near +1 means bids heavily outweigh asks, and a value near -1 means the opposite. When one side is thin, it is more likely to be consumed or pulled first, so the mid-price tends to move that way.

The catch is scale. This is usually a prediction over seconds or less, and the expected move is small. If you pay 10 basis points per side, a round trip costs about 20 basis points before spread and slippage. A signal can call direction well and still lose on nearly every trade. I saw exactly that with a BTCUSDT script on a paper account.

Before risking money, I would check four things:

1. Measure the average price move after each signal, not just the hit rate.
2. Subtract your actual fee tier, the spread and slippage.
3. Include realistic latency between receiving the book update and getting your order filled.
4. If you assume maker orders, model queue position and adverse selection. Your order often fills precisely when the price is about to move against you.

Also remember that displayed orders can be cancelled before they trade, so visible size is not firm intent.

The most practical use for many retail traders is execution: if you already want to buy or sell for another reason, imbalance can help you decide whether to act now or wait briefly.

For additional reading, I wrote about this here: https://siavashsed.github.io/cryptopulse/order-book-imbalance-algorithmic-trading/

— Marcus Webb
