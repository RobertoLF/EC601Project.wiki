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
* Decomposing is the process of splitting a time series into it's 4 fundamental components: Level, trend, seasonality, and residuals.
* Decomposition is useful for better understanding the time series during analysis and for forecasting.
* The residual component of the time series is used in the partial autocorrelation function to determine the order of the autoregressive model that is fit to the data set. This model will be used to calculate the inefficiency of a cryptocurrency.
 


### Decomposing Process
* Statsmodels library: Python module that provides functions for the estimation of many different statistical models, as well as for conducting statistical tests, and statistical data exploration
*



# Autocorrelation


 

# Sprint 3 Objectives
* Refine algorithm for decomposing dataset and calculating autoregressive coefficients.
* Use autoregressive coefficients to calculate Adjusted Market Inefficiency Metric (AMIM) for Bitcoin
* If time, begin creating machine learning model for predicting price of a cryptocurrency.

