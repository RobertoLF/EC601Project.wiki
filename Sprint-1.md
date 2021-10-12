# Product Mission

To sort cryptocurrencies based on their market efficiency metric and predict the future prices on the most inefficient cryptos using machine learning.

To generate positive investment returns by automating the trading of various different cryptocurrencies. 

# Comprehensive Literature Review

## Short Term bitcoin market prediction via machine learning

Introduction

***

* Analyzes the predictability of bitcoin market for 1-min, 5-min, 15-min, and 1-hr timeframes. Various machine learning models were tested, but ultimately gradient boosting classifiers and recurrent neural networks were best at predicting prices.
* While able to achieve positive returns before transaction costs, when factoring in transaction costs due to the short term trading the net return was negative.
* Machine learning has been done more in equities and bond markets, but not so much crypto.
* Historically, most predictive studies only focused on technical features such as historic prices.
* Longer time horizons tend to be more accurate.
* Bitcoin market has become increasingly more efficient over the years.

Methodology

***

* Main categories for return-predictive features for this study
* Technical: bitcoin returns
* Blockchain-based:# of bitcoin transactions
* sentiment/interest-based: # of related tweets, twitter sentiment with google NLP. 
* Asset-based: World returns, SP500, VIX, Gold, EUR/USD
* Types of models that were tested: Logistic Regression (LR), Feedforward neural network (FNN), Long short-term memory (LSTM), Gated recurrent Unit (GRU), Random Forest, Gradient Boosting Classifier, Ensemble Model (combination of all)
* Data pulled from Bloomberg, Twitter, and Blockchain.com
* Python 3.7 used with pandas and numpy


Results

***

* All models provided a predictive accuracy between 50% and 57%, with LSTM and GBC being the most accurate.
* Accuracy of only slightly above 50% means bitcoin predictability is somewhat limited.
* Most important feature is bitcoin return data (technical), especially at shorter time frames. So for longer time frames transaction volume and twitter information is more important.
* While the >50% accuracy produced positive trading returns (before transaction costs), the transaction cost compounds quickly due to the high frequency of trades. Resulting in negative returns.

Questions/Takeaway:

***

* How will our project differ from this study?
* Maybe a focus on longer term trading (days, weeks) vs (minutes, hours) will minimize transaction costs.
* Bitcoin is considered an efficient market due to its popularity, our goal is to focus specifically on inefficient markets (i.e less popular cryptocurrencies)
* What other sentiment/internet sources can be used to gauge interest in an asset? Reddit? Stocktwits?
* If the barrier of transaction costs can not be overcome, can machine learning be applied to other assets? Stocks? Bonds?

## A simple but powerful measure of market efficiency

***

Introduction

***

*Derives a measure to quantify the level of market efficiency (AMIM) and provides an analysis of its theoretical properties.
*AMIM facilitates a simple comparison of the efficiency levels for different assets over different time periods.
*AMIM shows significant time variation, and reflects major economic events, such as the financial crisis of 2008–09.

***

Methodology

***

* The first step is to estimate the auto-correlation coefficients in the return time series through standard regression methods, and then standardize them. 
*The second steps is to derive a raw measure of the market inefficiency magnitude (MIM), using the previously estimated values. 
*The third step derives the confidence interval under the null hypothesis of efficient markets for MIM.
*In the final step, we adjust MIM with its confidence interval to derive our measure AMIM.

***

Results

*AMIM 


# MVP User Stories

* As an investor, I want a product that quickly predicts the price of any crypto of my choosing (within a few minutes at most)
* As an investor, I want returns greater than the market average (~8% - 10%).
* As an investor, I want to analyze the market efficiency of any crypto of my choosing. 
* As an investor, I want to minimize broker fees and transaction fees.
* As an investor, I want to minimize the number of trades I need to make to minimize the work needed to make money.
* As an investor, I want a product that shows me results in a nice format.
* As an investor, I want an automated trading platform.
* As an investor, I want the ability to select my timeframe for trading (hours, days, weeks)

# MVP 

Sort 5 hand-picked cryptocurrencies by their market efficiency, choose the single most inefficient, and apply machine learning to that single one and predict future price in short term (few hours, one day, one week?)


# Technologies to evaluate and reason for choosing them

* Blockchain.com
* Binance API
* CryptoCompare
* Reddit API
* Twitter API



# Setup of Development Environment
Python 3.7



# Sprint 2 Goals
