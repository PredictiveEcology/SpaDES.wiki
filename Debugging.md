## Debugging

1. R/Rstudio traceback and error inspector

    - [Debugging with RStudio](https://support.rstudio.com/hc/en-us/articles/205612627-Debugging-with-RStudio)

2. `spades(mySim, debug = TRUE)`

    By default shows you the scheduled and completed event lists.
    Can also pass character for a simList accessor function, *e.g.*, `spades(mySim, debug = 'objects')`

3. Insert a `browser()` call in your module
