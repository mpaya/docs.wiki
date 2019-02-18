## ngs.plot
### Installation 
```bash
cd ~/software
tar xzf ngsplot-2.61.tar.gz

## prepare environment
echo 'export PATH=~/software/ngsplot/bin:$PATH' >> ~/.bash_profile
echo 'export NGSPLOT=~/software/ngsplot' >> ~/.bash_profile

## These lines will go inside scripts
source ~/.bash_profile
PATH=~/software/anaconda2/bin/:$PATH
```

Some packages need to be installed in R.
```R
install.packages("doMC", dep=T)
install.packages("caTools", dep=T)
install.packages("utils", dep=T)
```

Install databases. If the one desired cannot be installed, making up a name just works.
```bash
## Arabidopsis database is ready for easy installation
ngsplotdb.py install ngsplotdb_Tair10_21_3.00.tar.gz
```

### Usage
```
Usage: ngs.plot.r -G genome -R region -C [cov|config]file
                  -O name [Options]
## Mandatory parameters:
  -G   Genome name. Use ngsplotdb.py list to show available genomes.
  -R   Genomic regions to plot: tss, tes, genebody, exon, cgi, enhancer, dhs or bed
  -C   Indexed bam file or a configuration file for multiplot
  -O   Name for output: multiple files will be generated
## Optional parameters related to configuration file:
  -E   Gene list to subset regions OR bed file for custom region
  -T   Image title
## Coverage-generation parameters:
  -F   Further information provided to select database table or plottype:
         This is a string of description separated by comma.
         E.g. protein_coding,K562,rnaseq (order of descriptors does not matter)
              means coding genes in K562 cell line drawn in rnaseq mode.
  -D   Gene database: ensembl (default), refseq
  -L   Flanking region size (will override flanking factor)
  -N   Flanking region factor
  -RB  The fraction of extreme values to be trimmed on both ends
         default=0, 0.05 means 5% of extreme values will be trimmed
  -S   Randomly sample the regions for plot, must be: (0, 1]
  -P   #CPUs to use. Set 0 (default) for auto detection
  -AL  Algorithm used to normalize coverage vectors: spline (default), bin
  -CS  Chunk size for loading genes in batch (default=100)
  -MQ  Mapping quality cutoff to filter reads (default=20)
  -FL  Fragment length used to calculate physical coverage (default=150)
  -SS  Strand-specific coverage calculation: both (default), same, opposite
  -IN  Shall interval be larger than flanking in plot? (0 or 1, default=automatic)
  -FI  Forbid image output if set to 1 (default=0)
## Plotting-related parameters:
### Misc. parameters:
    -FS Font size (default=12)
### Avg. profiles parameters:
    -WD Image width (default=8)
    -HG Image height (default=7)
    -SE  Shall standard errors be plotted? (0 or 1)
    -MW  Moving window width to smooth avg. profiles, must be integer
           1=no (default); 3=slightly; 5=somewhat; 9=quite; 13=super.
    -H   Opacity of shaded area, suggested value: [0, 0.5]
           default=0, i.e. no shading, just lines
    -YAS Y-axis scale: auto (default) or min_val,max_val(custom scale)
    -LEG Draw legend? 1 (default) or 0
    -BOX Draw box around plot? 1 (default) or 0
    -VLN Draw vertical lines? 1 (default) or 0
    -XYL Draw X- and Y-axis labels? 1 (default) or 0
    -LWD Line width (default=3)
### Heatmap parameters:
    -GO  Gene order algorithm used in heatmaps: total(default), hc, max,
           prod, diff, km and none (according to gene list supplied)
    -LOW Low count cutoff (default=10) in rank-based normalization
    -KNC K-means or HC number of clusters(default=5)
    -MIT Maximum number of iterations (default=20) for K-means
    -NRS Number of random starts (default=30) in K-means
    -RR  Reduce ratio (default=30). The parameter controls the heatmap height
           The smaller the value, the taller the heatmap
    -SC  Color scale used to map values to colors in a heatmap
           local(default): base on each individual heatmap
           region: base on all heatmaps belong to the same region
           global: base on all heatmaps together
           min_val,max_val: custom scale using a pair of numerics
    -FC  Flooding fraction:[0, 1), default=0.02
    -CO  Color for heatmap. For bam-pair, use color-tri(neg_color:[neu_color]:pos_color)
           Hint: must use R colors, such as darkgreen, yellow and blue2
                 The neutral color is optional (default=black)
    -CD  Color distribution for heatmap (default=0.6). Must be a positive number
           Hint: lower values give more widely spaced colors at the negative end
                 In other words, they shift the neutral color to positive values
                 If set to 1, the neutral color represents 0 (i.e. no bias)
```

### Single plot
```bash
ngs.plot.r \
-G Bra3.0 \
-R bed \
-E MACS2_callpeak_broad_Peaks.bed \
-C bams/2_filt-markdup_FL_C1.bam \
-O test_plot \
-T H3K4me3 \
-FL 300
```

### Multiplot

Multiplots require a configuration file. It has three columns: (1) ChIp file (or ChIP:INPUT), (2) list of genes (if the genome is not on the database, provide BED files), and (3) title on the figures.
```
# base command: ngs.plot.r -G Bra3.0 -R bed -C config_both.txt -O both -P 6 -FL 300 -IN 1
# Use TAB to separate the three columns: coverage file<TAB>gene list<TAB>title
# "title" will be shown in the figure's legend.
bam_files/2_filt-markdup_ChIP.bam:bam_files/2_filt-markdup_INPUT.bam	gene_lists/Bra_3.0_genes.bed	"Leaves"
bams/2_filt-markdup_FL_C1.bam:bams/2_filt-markdup_FL_I1.bam	gene_lists/Bra_3.0_genes.bed	"Flowers"
```
And run the command
```bash
ngs.plot.r \
-G Bra3.0 \
-R bed \
-C config_both.txt \
-O both \
-P 6 \
-FL 300 \
-IN 1
```
