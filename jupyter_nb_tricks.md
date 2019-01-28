# R
### Preparation of packages in Anaconda's R
```
update.packages(ask = FALSE)
install.packages(c("tidyverse","pheatmap","RColorBrewer","VennDiagram"))

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("DESeq2", version = "3.8")

```

### Change size of plot area
```
options(repr.plot.width=10, repr.plot.height=11)
```
