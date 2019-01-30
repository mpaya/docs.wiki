# R
### Installation of packages 
This can be applied to either R or Anaconda's R version.
```
update.packages(ask = FALSE)
install.packages(c("tidyverse","pheatmap","RColorBrewer","VennDiagram","reshape"))

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(c("DESeq2", "edgeR", "KEGGREST"))

```

### Change size of plot area
```
options(repr.plot.width=10, repr.plot.height=11)
```
