---
title: "ML Application: Predicting Stock Market using Random Forests"
subtitle: "Using technical indicators and Random Forests to forecast JPM stock price movements"
category: "Classical ML"
tags: [machine-learning, random-forest, stocks, finance, python]
order: 10
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: In recent years, there has been a growing acceptance and utilization of machine learning techniques across different domains, including stock trading. Through using Random Forest model and technical indicators, we will evaluate how we can predict stock prices to maximize returns.

</div>

#### <mark class="hl-brown" markdown="span">Why did I choose to tackle this particular problem? </mark>

Predicting stock prices is a common pursuit due to the potential financial gains it could offer. As a data-enthusiast, being able to have accurate prediction on future stock prices sounds like the ultimate goal I should aim toward; imagine being able to accurately predict stock prices, how I’d be able to (1) gain unlimited financial upside, (2) manage risk in my portfolio, (3) do algorithmic trading (so that I can lay on the beach while earning money).

#### <mark class="hl-yellow" markdown="span">Framing the problem: How did I tackle this? </mark>

Like all data science problem, framing the problem is important. How I went about doing this is:

1. <mark class="hl-gray" markdown="span">**Like traders, I relied on Technical Indicators to help me arrive at my X-variables**</mark>

Technical indicators serve as vital tools in analyzing historical price and volume data to forecast future price movements. These metrics, derived from mathematical calculations, encompass a range of measures like moving averages, Relative Strength Index (RSI), Bollinger Bands, and more. Each indicator offers unique insights into market trends, momentum, volatility, and market sentiment, providing a comprehensive view of a stock's performance.

In this exercise, I used technical indicators such as [Momentum](https://www.investopedia.com/terms/m/momentum.asp), [Bollinger Bands](https://www.investopedia.com/terms/b/bollingerbands.asp) and [RSI](https://www.investopedia.com/terms/r/rsi.asp) as the x-variables. (Note: I will not go in depth technical indicators - encourage you to research deeper into technical indicators to learn more about what might/might not work in stock prediction)

{: start="2"}
1. <mark class="hl-gray" markdown="span">**Rely on forward looking adjusted price as the Y-variable**</mark>

As with all machine learning models, pinpointing the right y-variable, the target for prediction, is crucial. In predicting stock prices, I've defined this as future stock prices to forecast market shifts. The technical indicators of a stock form the X-axis data, encompassing diverse metrics like moving averages and trading volumes. This data is used to predict future prices (y-variables), creating a link between historical indicators and upcoming stock prices. This model trains on historical data to discern patterns, aiming to forecast future prices based on past technical metrics. It's a strategy that leverages technical analysis to predict stock market movements.

{: start="3"}
1. <mark class="hl-gray" markdown="span">**Rely on Random Forest Model as the underlying predictive modelling**</mark>

The Random Forest model, on the other hand, is a powerful ensemble learning technique that amalgamates multiple decision trees to make predictions. This algorithm leverages the power of multiple decision trees, aggregating predictions from diverse trees to enhance accuracy and reduce overfitting. It excels in handling large datasets, mitigating biases, and accommodating various types of input variables, making it an ideal choice for complex prediction tasks like stock price forecasting.

(Note: While Random Forest models are effective, on hindsight, I realized I could have explored other interesting models such as XGBoost, or more complex models like Deep Learning).

#### <mark class="hl-green" markdown="span">What were the results?</mark>

Throughout this model-building process, I relied on using the stock ticker JPM and trained on Jan 1, 2008 - Dec 31, 2009. My test data is also for JPM during Jan 1, 2010 - Dec 31, 2011.

1. I discovered is that employing random forest with a larger bag size helps achieve a higher probability (95%) of good performance.
2. I noticed that the window sizes that works optimally are as follows: Momentum and RSI use a 26-day window, while the Bollinger Band Percentage uses a 20-day window. Meanwhile, the dependent variable (Y-variable) in the training dataset is derived by taking the 9-day moving average of future values and comparing it against the current day's adjusted price.
3. Random Forest Results:

   <div class="table-wrap">
   <table>
     <tr><td></td><td><strong>In Sample</strong></td><td><strong>Out of Sample</strong></td></tr>
     <tr><td><strong>Cumulative Return</strong></td><td>12.6%</td><td>8.0%</td></tr>
   </table>
   </div>

#### <mark class="hl-orange" markdown="span">Resources</mark>

As always, here’s a few resources to help you learn more around the topic of stock prediction:

- Technical Indicators: [https://pypi.org/project/selenium/](https://www.ig.com/us/trading-strategies/10-trading-indicators-every-trader-should-know-190604)
- Random Forest: [https://www.ibm.com/topics/random-forest](https://www.ibm.com/topics/random-forest)

<div class="embed"><iframe src="https://www.youtube.com/embed/v6VJ2RO66Ag?rel=0" title="Embedded video" frameborder="0" allowfullscreen loading="lazy"></iframe></div>

Thanks for reading,

😊Marcus
