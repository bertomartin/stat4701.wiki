We will build a back testing framework for investigating trading strategies. In particular, we will implement a strategy based on news sentiment analysis.

### Why?

Why would you want to backtest your strategy?

### Selecting a strategy
What is a trading strategy? To us, a trading strategy consists of 2 main components.

1. An idea (**WHY**). This is usually due to your experience and philosophy on how the market operates. The most straightforward are ideas based on past price performance. For example, if the stock went up for the past 3 days, it's likely to go up on the 4th day. The idea is what you use to generates the signal.

2. Trading Rules (**HOW**).
  * Do you intend to only play one side of the market or both. For example, going long when you see your signal or implementing a more complex idea where there are multiple signals for when to go long or short.
  * Profit Protection includes taking profit after you've gain a certain percentage to protect gains.
  * Downside Protection includes getting out of a position that has gone against you at a predetermined percentage loss.
  * Position Sizing includes determining how much of your trading capital to risk on each trade.

### Backtesting
When we backtest, what we are essentially saying is that under the conditions we used, our strategy was profitable. If those conditions were to continue, or repeat themselves, than we would have a profitable strategy in our hands.

### Understanding performance measures
1. cumulative returns
2. annualized returns
3. drawdowns
4. sharpe ratio

### Parameter Optimization
After seeing the results of your strategy, you may be interested in seeing how this strategy would work in different scenarios. For example, instead of choose the 200dma, what if you've chosen the 20dma? This is called parameter optimization. 

When optimizing a parameter, you optimization with respect to a variable of interest, such as the Sharpe ratio or Cumulative returns.


## Process
1. Get the Data
  - We do this using **quantmod** as described below
  - split the data into in sample/out of sample
2. Create your indicators
  - This is done using **quantmod** which uses the **TTR** package to get this done.
3. Construct trading signals from trading rules.
  - addition of the new signal column
4. Calculate the returns based on signal.

5. Evaluate the strategy, calculate performance summary

**When do we compute the signal and when do we trade?**
* use the closing prices to compute the signals, but with a lag of 1 day.

**How do we calculate returns?**
* open to close: buy at open, sell at close: dailyReturn(Cl(gspc)) <--arithmetic return
* close to close: buy at close, sell at close : Delt(Cl(gspc)), gspc is an xts object <--- arithmetic

note: cumulative return is the entire amount of money an investment gained over the entire period of time.
annualized return is the amount of money the investment has earned in 1 year.

Since we will need to calculate **Cumulative Returns**, we have to figure out how to do this.
Log returns:  diff(log(Cl(gspc)))
If you have log returns, you can simply add the values for t, t+1 and t+2 together and then take the exponent to get the 3 day cumulative return.

another way for log returns: ROC(Cl(gspc))

To get monthly returns from daily data, you can do: as.xts(to.monthly(gspc)), then run the returns functions above.

Similarly, you can calculate the periodic returns for any period (Quarterly, Yearly…) by applying appropriate modifications to the methods above.

**how do we chart returns?**

1. chart.Histogram(returnVector, methods=c(“add.centered”, “add.rug”, “add.risk”)) 
This gives the returns distributed in a Histogram,compared to the normal distribution and with the VaR provided.

2. charts.PerformanceSummary(returnVector) 
Very useful plot showing cumulative return, daily (or periodic) return and drawdown. Takes as input artihmetic returns under default settings. Change to log returns by setting geometric=F in the function call.

3. chartSeries(priceVector) 
Use this more for charting price movements than returns. This is a versatile and powerful function and can be used for all sorts of technical analysis. You can add a various technical indicators using the ‘TA=…’ parameter entry

**buying/selling/holding?**
1. we can use a buy or stay out strategy (when signal is 1, buy, when 0, stay out)
2. we can use a buy/sell strategy where we play both sides.
3. for the index, we'll just use a buy & hold strategy until the end of the testing period.

## Data
_head output of a sample quanmod ticker_

The adjusted Column is the columns adjusted for dividends and splits.

issue: how do we adjust for splits? the adjusted column includes dividends. We want to use closing prices adjusted for splits, or we just use a period where there were no splits.

## Technical Indicators
Technical indicators can be broken up into four categories:
* Trend
  - e.g Moving Averages (simple and exponential)
* Volatility
  - e.g Bollinger Bands
* Momentum
  - e.g CCI, RSI
* Volume
  - Chaiken Money Flow, Volume

We use the **quantmod** package to explore the time-series stock market data. This package depends on another package called **TTR** (Technical Trading Rules). The TTR package is used for calculating the values of the different technical indicators. We can then compare these values to come up with our trading indicators. Our trading rules are then executed against the indicators. The quantmod package wraps TTR to make it easier to add the technical indicators to the chart series plots. However, as explained below, we will not be using the chartSeries plot extensively, since our aim is to explore and analyze the data.

### notes
When using the **quantmod** package, the data you get back is wrapped in an **xts** object. xts is good for time series analysis because it provides a number of utilities for querying the data, such as _limiting_, _filtering_, _selecting_ and _joining_ by time period. With the quantmod package you can use the **chartSeries** command, passing in an xts object, and this will plot a graph that looks like something you'd see on Bloomberg...It has price and volume data over time. This is great for getting an overview of price action, however, what we want to do is to investigate this data, and as we've seen in class, ggplot2 is an excellent package for doing so.
***
To use ggplot, we extract the time and the data that we want (such as volume, high, low, closing) and construct a dataframe. To get the time component of the object, we use the *index* function: index(Vo(GSPC)). In this example, first the volume is extracted (which leads to a new xts object), then the index function is used to get the time component. To get the actual volume that we'll use as part of the dataframe, we use: drop(coredata(Vo(GSPC))). Next, we simply create a *data frame* and use the extracted components as aesthetics to ggplot.
