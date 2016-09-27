## R/Rstudio traceback and error inspector

See [debugging with RStudio](https://support.rstudio.com/hc/en-us/articles/205612627-Debugging-with-RStudio).

## Simulation debugging

```r
spades(mySim, debug = TRUE)
```

By default shows you the scheduled and completed event lists.
Can also pass character for a simList accessor function, *e.g.*,

```r
spades(mySim, debug = 'objects')
```

## Debugging a module

Insert a `browser()` call in your module, which allows you to step through your module code.
