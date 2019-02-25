```R
install.packages("tidyverse")
library(tidyverse)
```

[[Data import|https://github.com/rstudio/cheatsheets/blob/master/data-import.pdf]]

## tidyr
[Full list of functions](https://tidyr.tidyverse.org/reference/index.html)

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

df %>% mutate(x = replace_na(x, 0))
```


## dplyr
[Full list of functions](https://dplyr.tidyverse.org/reference/index.html)

dplyr is a grammar of data manipulation, providing a consistent set of verbs that help you solve the most common data manipulation challenges:

* `mutate()` adds new variables that are functions of existing variables
* `select()` picks variables based on their names.
* `rename()` changes the name of a variable keeping all the rest
* `filter()` picks cases based on their values.
* `summarise()` reduces multiple values down to a single summary.
* `arrange()` changes the ordering of the rows.

These all combine naturally with `group_by()` which allows you to perform any operation “by group”. Also, multiple `join_()` are available.

#### Examples
```R
## Get contents of a column
mtcars %>% pull(cyl)

## filter by a parameter, grouped by another variable
starwars %>% group_by(gender) %>% filter(mass > mean(mass, na.rm = TRUE))

## Select accepts multiple formats
select(iris, obs = starts_with('S'))

## mutate has various functions
mtcars %>% as_tibble() %>% mutate(
  mpg = NULL,  # drop variable
  disp = disp * 0.0163871  # convert to litres
  rank = min_rank(desc(mpg))
)

## tables can be ordered by categories
mtcars %>% group_by(cyl) %>% arrange(desc(wt), .by_group = TRUE)
```
