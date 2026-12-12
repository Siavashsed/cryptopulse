# Backlink content - Your Crypto Price Model Isn't Predicting Anything, It's Memorizing
**URL:** https://siavashsed.github.io/cryptopulse/ml-crypto-price-prediction-overfitting/
**Generated:** 2026-12-12

---

## REDDIT
**Post to:** r/algotrading, r/CryptoCurrency, r/quant
**Title:** My BTC model showed a 3.4 Sharpe in backtest and lost money within three weeks. Anyone else get burned by overfitting?

In March 2022 I trained a gradient-boosted model on one-minute BTC/USDT bars from Binance with 140 engineered features. The backtest looked incredible, with a Sharpe of 3.4. I put $20,000 behind it, and within three weeks it was clear the thing wasn't predicting anything. It had memorized the history.

Looking back, the warning signs were all there:

- 140 features on a single asset's price history is a lot of room to fit noise.
- I tuned hyperparameters against the same data I used to judge performance, so my test set was effectively contaminated.
- Crypto regimes shift hard. A pattern from a trending month can be the opposite of what works in a chop month.
- I never stress-tested with walk-forward validation or purged cross-validation, so leakage between train and test went unnoticed.

What changed my approach: far fewer features, strict out-of-sample windows that I touch once, and treating any Sharpe above 2 on a backtest as a bug to investigate rather than a result to celebrate.

Curious what others here use to catch overfitting before real money goes in. Do you trust walk-forward alone, or do you add something like deflated Sharpe or combinatorial purged CV?

I wrote up the full story and the checks I use now. Full breakdown here: https://siavashsed.github.io/cryptopulse/ml-crypto-price-prediction-overfitting/

---

## LINKEDIN
**Hook:** My trading model had a 3.4 Sharpe ratio in backtest. Three weeks live, it was losing money.

In March 2022 I trained a gradient-boosted model on one-minute BTC/USDT data with 140 engineered features. The backtest was beautiful. I put $20,000 behind it.

The model wasn't predicting anything. It had memorized history. With that many features and that much tuning against the same data, I had effectively built a very expensive lookup table for the past.

The lesson reaches well beyond crypto. When a result looks too good, the first question should be what leaked, not what to scale. Strict out-of-sample windows, walk-forward validation, and far simpler feature sets now come before any capital does.

Most ML price prediction tutorials skip this part. They show you the equity curve, not the three weeks after it.

If you build or evaluate quantitative models, how do you test for overfitting before going live?

Read the full analysis → https://siavashsed.github.io/cryptopulse/ml-crypto-price-prediction-overfitting/

#MachineLearning #AlgorithmicTrading #Crypto #QuantitativeFinance #DataScience

---

## QUORA
**Answer this question:** Why do machine learning models for crypto price prediction fail in live trading even when backtests look great?

Short answer: most of them were never predicting anything. They were memorizing history.

I learned this the hard way. In March 2022 I trained a gradient-boosted model on one-minute BTC/USDT bars from Binance with 140 engineered features. The backtest showed a Sharpe ratio of 3.4. I put $20,000 behind it, and within three weeks it was obvious the edge wasn't real.

Here is why this happens so often:

1. Too much capacity, too little signal. Crypto price data is extremely noisy. A flexible model with lots of features will find patterns in that noise, and those patterns look real in a backtest because the model has already seen them.

2. Contaminated validation. If you tune hyperparameters, pick features, or choose between models using the same test period, that period stops being out-of-sample. Every decision you make leaks a bit of the answer back in.

3. Regime changes. Crypto moves between trending, choppy, and crashing states. A model fit on one regime often has no idea what to do in another.

4. Ignoring costs. Fees, slippage, and latency can erase a thin edge entirely, especially on one-minute bars.

What I do now: use walk-forward validation, purge overlapping samples between train and test, keep the feature set small and explainable, and treat an unusually high Sharpe as a red flag to investigate. I also keep a final holdout set that I only look at once.

If you want the longer version of my own failure and the checklist I use, I wrote it up here: https://siavashsed.github.io/cryptopulse/ml-crypto-price-prediction-overfitting/

The key mindset shift: your job is not to find a model that fits the past, it's to try hard to break it before the market does.
