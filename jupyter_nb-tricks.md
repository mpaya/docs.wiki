# R
### Preparation of packages in Anaconda's R
```
update.packages(ask = FALSE)
install.packages(c("tidyverse","pheatmap","RColorBrewer","VennDiagram"))

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(c("DESeq2", "KEGGREST"))

```

### Change size of plot area
```
options(repr.plot.width=10, repr.plot.height=11)
```
