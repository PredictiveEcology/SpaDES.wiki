> Is there's a way of stopping the `SpaDES` simulation based on a condition, such as when some variable reaches a certain value?

Simply change the end time of the simulation mid-run: when your condition is met, change the end time to the current time.

Within your module:

```r
if (condition) end(sim) <- time(sim)
```