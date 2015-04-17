# Overview
What is a technical analysis strategy?
Some technical strategies: [stockcharts](http://stockcharts.com/school/doku.php?id=chart_school:trading_strategies)

## stategies
We will test these strategies over different stocks (e.g AAPL) and indices (e.g S&P) and compare performance.
### Filter
x-percent filter: if the percentage changes of price from time t-l to t is greater than x percent, buy and hold the security until it drops at least x percent. We will use a 1-day period


| Condition           | Decision      |
| -------------       |:-------------:|
| 1-(pt/pt-1) > x/100 | buy/hold      |
| 1-(pt/pt-1) < x/100 | sell/stay out |
### Moving Average Crossover
fast moving average crosses slower, either going up or down.

| Condition           | Decision      |
| -------------       |:-------------:|
|MAt-fast > MAt-slow  | buy/hold      |
|MAt-fast < MAt-slow  | sell/stay out |

#### RSI2
When 2-period RSI moves below 10, which is considered deeply oversold, buy. Conversely, traders can look for short-selling opportunities when 2-period RSI moves above 90

### Basline buy and hold
As the name suggests, buy and hold for extended period of time (in our case, the back-testing period).