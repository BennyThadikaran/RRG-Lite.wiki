Knowing how the formula works, helps to understand and interpret the values on the RRG charts.

I used ChatGPT and this article on [Z-score](https://statisticsbyjim.com/basics/z-score/) to understand the formula.

The formula itself was picked from [An0n1mity/RRGPy](https://github.com/An0n1mity/RRGPy).

### 1. Relative Strength (RS) ratio
 
Relative strength measures the stock's performance in comparison to a benchmark index like `NIFTY 50`.

A rising RS indicates the stock is outperforming the Index and and a declining RS shows under performance.

The Relative strength of a stock is determined by dividing the stock price with the benchmark index.

![RS formula](https://res.cloudinary.com/doyu4uovr/image/upload/s--yE7LyzWq--/f_auto/v1730460669/RRG-Lite/rs_formula.png)

Multiplying the result by 100, gives a percentage measure.

### 2. Standardization of RS (Z-Score)

![RS Ratio formula](https://res.cloudinary.com/doyu4uovr/image/upload/s--6DgLo6mW--/f_auto/v1730460669/RRG-Lite/rs_ratio_formula.png)

**The first part,** subtracts the RS from it moving average (14 periods by default). This measures how the RS performs against its average. A positive value indicates the RS is above average and vice versa.

**The second part,** divides the resulting value with the standard deviation of RS. 

The result is a multiple of the Std.Dev. (How many standard deviations is the RS from its average.). Values can be above or below 0.

**The final step** adds 100 to serve as a baseline. All values are now above or below 100.

### 2. RS Momentum

RS Momentum uses Rate Of Change (ROC) of RS as the basis for calculations. 

ROC measures the rate at which the RS ratio changes over time. (How fast is the RS ratio increasing or decreasing)

In RRG-Lite, the RS is compared against its value 52 week prior to determine rate of change.

![ROC RS formula](https://res.cloudinary.com/doyu4uovr/image/upload/s---C7YO9YW--/f_auto/v1730461746/RRG-Lite/roc_formula_aovzva.png)

**The first part**, RS ratio is divided by its value from a previous period. This compares the current RS ratio to its old value.

- A positive value indicates an increase and vice versa.
- An unchanged RS ratio will result in 1. We correct this in the next step.

**The second part**, reduces 1 and normalizes the values. If the RS ratio is unchanged, the result in 1. Reducing 1 makes it 0. All values are now centered around 0.

**The final part**, converts the result into a percentage change relative to the old value.

**To calculate the momentum value**, we apply the same earlier Z-score standardization formula.

![RS Momentum Formula](https://res.cloudinary.com/doyu4uovr/image/upload/s--X8dvvck5--/f_auto/v1730461746/RRG-Lite/rs_momentum_formula_v1_m0njvp.png)

### Summary

To summarize, both the RS ratio and RS momentum are multiples of Standard deviation.

Both indicate how far the values have deviated from their average.

.