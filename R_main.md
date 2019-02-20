### Packages
* Work with data
  * [[tidyverse]]

* ChIP-Seq
  * [[ChIPpeakAnno]]

* Plots
  * [[ggplot]]
    * [[Histogram]]



### Histogram: plot and data table

Using `ggplot`, there are three functions in the [docs](https://ggplot2.tidyverse.org/reference/geom_histogram.html). I explored `geom_histogram` and `stat_bin`. 
* `geom_histogram` draws a histogram with a starting bar centered to `0`, with ranges `+- bin/2`
    * Changing `position` to `"stack"` or `"identity"`, and using `bins` or `binsize` give same behavior
    * The range of the x_axis must be extended by `bin/2` by each side
    * The table of results will start with half data from your intended start point.
* `stat_bin` can have `breaks` specified, such as `seq(0,1500,100)`
    * The first range is `0:bin`
    * Other arguments include `binwidth`, `bins` and `center`

The way to get the histogram table requires a new function.
```R
## The basic histogram function
p <- ggplot(data, aes(x=x)) +
  geom_histogram(binwidth = 100, position="stack")

## Customizable histogram function 
p2 <- ggplot(data, aes(x=x)) +
  stat_bin(breaks = seq(0,1500,100), position="identity")

## Get information of the heatmap
pg <- ggplot_build(p)
```

On `pg$data[[1]]` is the table with summary values.   :)


