https://bedtools.readthedocs.io/en/latest/index.html

# Installation

```
cd ~/software
wget https://github.com/arq5x/bedtools2/releases/download/v2.27.1/bedtools-2.27.1.tar.gz
tar -zxvf bedtools-2.27.1.tar.gz
cd bedtools2
make
```

# Usage

```
bedtools [sub-command] [options]
```
List of sub-commands

|             |            |             |            |           |
|-------------|------------|-------------|------------|-----------|
| annotate    | complement | igv         | multicov   | shift     |
| bamtobed    | coverage   | intersect   | multiinter | shuffle   |
| bamtofastq  | expand     | jaccard     | nuc        | slop      |
| bed12tobed6 | flank      | links       | overlap    | sort      |
| bedpetobam  | fisher     | makewindows | pairtobed  | subtract  |
| bedtobam    | genomecov  | map         | pairtopair | tag       |
| closest     | getfasta   | maskfasta   | random     | unionbedg |
| cluster     | groupby    | merge       | reldist    | window    |

### Example of usage
Find total length of coverage between genes and peaks, and length of all genes
```
sed 1d ${peaks} | cut -f1-4 | \
~/software/bedtools2/bin/coverageBed -a <(awk '$3=="gene"' $gff) -b stdin | \
awk 'END { print s,g } { s += $11; g += $12; }'
```


