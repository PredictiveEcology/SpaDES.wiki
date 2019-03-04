> Is there's a way of stopping the `SpaDES` simulation based on a condition, such as when some variable reaches a certain value?

Simply change the end time of the simulation mid-run: when your condition is met, change the end time to the current time.

Within your module:

```r
if (condition) end(sim) <- time(sim)
```

With care, you can also manipulate the event queue. For example, if you remove *all* the events in the queue, then it will the time will proceed until the end time (i.e., end(sim) )
```r
# remove all events in the event queue
if (condition) events(sim) <- events(sim)[0]
```