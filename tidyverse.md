```R
install.packages("tidyverse")
library(tidyverse)
```

[[Data import|https://github.com/rstudio/cheatsheets/blob/master/data-import.pdf]]

## tidyr
There are two fundamental verbs of data tidying:

* `gather()` takes multiple columns, and gathers them into key-value pairs: it makes “wide” data longer.
* `spread()` takes two columns (key & value), and spreads into multiple columns: it makes “long” data wider.

tidyr also provides `separate()` and `extract()` functions which makes it easier to pull apart a column that represents multiple variables. The complement to `separate()` is `unite()`.

| Tidying |  |  |
|---|---|---|
| `extract()` | Extract one column into multiple columns. | `extract(data, col, into, regex = "([[:alnum:]]+)", remove = TRUE, convert = FALSE, ...)` |
| `gather()` | Gather columns into key-value pairs. | `gather(data, key = "key", value = "value", ..., na.rm = FALSE, convert = FALSE, factor_key = FALSE)`|
| `nest()` | Nest repeated values in a list-variable. | `nest(data, ..., .key = "data")` |
| `separate()` | Separate one column into multiple columns. | `separate(data, col, into, sep = "[^[:alnum:]]+", remove = TRUE, convert = FALSE, extra = "warn", fill = "warn", ...)` |
| `separate_rows()` | Separate a collapsed column into multiple rows. | `separate_rows(data, ..., sep = "[^[:alnum:].]+", convert = FALSE)` |
| `spread()` | Spread a key-value pair across multiple columns. | `spread(data, key, value, fill = NA, convert = FALSE, drop = TRUE, sep = NULL)` |
| `unite()` | Unite multiple columns into one. | `unite(data, col, ..., sep = "_", remove = TRUE)` |
| `unnest()` | Unnest a list column. | `unnest(data, ..., .drop = NA, .id = NULL, .sep = NULL, .preserve = NULL)` |

| Implicit and explicit missing values |   |   |
|---|---|---|
| `complete()` | Complete a data frame with missing combinations of data. | `complete(data, ..., fill = list())` |
| `drop_na()` | Drop rows containing missing values | `drop_na(data, ...)` |
| `expand()` `crossing()` `nesting()` | Expand data frame to include all combinations of values | `expand(data, ...); crossing(...)` |
| `fill()` | Fill in missing values. | `fill(data, ..., .direction = c("down", "up"))` |
| `full_seq()` | Create the full sequence of values in a vector. | `full_seq(x, period, tol = 1e-06)` |
| `replace_na()` | Replace missing values | `replace_na(data, replace, ...)` |
| `uncount()` | "Uncount" a data frame | `uncount(data, weights, .remove = TRUE, .id = NULL)` |

#### Examples
```R
mini_iris <-
  iris %>%
  group_by(Species) %>%
  slice(1)
mini_iris %>% gather(key = "flower_att", value = "measurement", -Species)

## quasiquotation can be handled
var <- "x"
df %>% separate(!!var, c("key","value"), ":")
```


## dplyr

