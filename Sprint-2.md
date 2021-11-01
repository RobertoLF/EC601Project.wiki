# CryptoCompare API
### Why CryptoCompare?
* Free version provides full historical price data on a variety of cryptocurrencies.
* API documentation is easy to follow and quick to set up (<15 minutes).
* 100,000 calls/month limit is more than sufficient for purposes of project.
* Capability to automate trades (outside scope of project, but a nice feature to have if project is to be turned into  a real product in the future).


### Some Example Results

![](https://github.com/RobertoLF/EC601Project/blob/1f7134c7f7b2eee4d28bc609dcdf27d75de35191/Images/hourlyBTC_90days.png)
![](https://github.com/RobertoLF/EC601Project/blob/41b9ba853bed02e3113bddbacfb66c5d854a03bd/Images/hourlyDOGE_90days.png)


# Decomposing Time Series

### Purpose of Decomposing Time Series
* Decomposing is the process of splitting a time series into 3 separate components: trend, seasonality, and a residual series.
* Decomposition of a time series and working with the residual series is required to determine the presence of short-term correlation.

### Decomposition Process
* Statsmodels library: Python module that provides functions for the estimation of many different statistical models, as well as for conducting statistical tests, and statistical data exploration.
* seasonal_decompose() is a useful method within the statsmodel library that helps us decompose the time series. 
* A decomposed time series can be represented using either an additive or multiplicative model.  
  * General guideline is to use an additive model when the seasonal variation is relatively constant over time, and use a multiplicative model when there is a trend present. 
  * The seasonal_decompose() requires that either an additive or multiplicative model be specified as a parameter and we chose additive given that BTC prices are trending upwards.

### Result
![](https://github.com/RobertoLF/EC601Project/blob/d6df984e0cf419400833e9f33d72c958b52e2f80/Images/BTC_decomposed.png)

# Autocorrelation


 

# Sprint 3 Objectives
* Refine algorithm for decomposing dataset and calculating autoregressive coefficients.
* Use autoregressive coefficients to calculate Adjusted Market Inefficiency Metric (AMIM) for Bitcoin
* If time, begin creating machine learning model for predicting price of a cryptocurrency.

