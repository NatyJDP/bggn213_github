# Class 12: Transcriptomics & RNA-Seq Data Analysis
Nataly A. Galvis-Barrera

## Background & Set-Up

The data for this hands-on session comes from a published RNA-seq
experiment where airway smooth muscle cells were treated with
dexamethasone (dex), a synthetic glucocorticoid steroid with
anti-inflammatory effects.

Install DESeq2: BiocManager::install(“DESeq2”)

Data import:

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names = 1)
metadata <- read.csv("airway_metadata.csv")
```

> Q1. How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

> How many total samples (experiments) are there, and of those how many
> “control” samples are there?

``` r
ncol(counts)
```

    [1] 8

or

``` r
nrow(metadata)
```

    [1] 8

For the control:

``` r
sum(metadata$dex == "control")
```

    [1] 4

or

``` r
table(metadata$dex)
```

    control treated 
          4       4 

## Exploratory Analysis

Let’s extract just the “control” samples and then just the “treated”
samples into two separate tables/dataframes.

Make the control dataframe:

> Q3.How can we calculate the mean per gene without dividing by a fixed
> number of samples?

``` r
control.inds <- metadata$dex == "control"
control.counts <- counts[ , control.inds]
```

Check that the dimensions of this new dataframe look right:

``` r
dim(control.counts)
```

    [1] 38694     4

Now, do the same thing for treated:

> Q4. Calculate the mean count per gene for the treated samples.

``` r
treated.inds <- metadata$dex == "treated"
treated.counts <- counts[ , treated.inds]
dim(treated.counts)
```

    [1] 38694     4

Let’s calculate the means for these two sets of samples.

``` r
control.means <- rowMeans(control.counts)
treated.means <- rowMeans(treated.counts)
meancounts <- data.frame(control.means, treated.means)
```

**Side note:** We can use rowMeans() instead of dividing by 4. It
calculates the mean using the selected samples, so the code still works
if the number of samples changes.

Now, we can plot the means of control vs. treated samples. Points above
the diagonal will indicate upregulated genes, and points below the
diagonal with indicate downregulated genes.

> Q5. Make a scatter plot comparing control and treated mean counts.
> Which geom is used?

``` r
library(ggplot2)
ggplot(meancounts) +
aes(control.means, treated.means) +
geom_point(alpha = 0.2)
```

![](class12_files/figure-commonmark/unnamed-chunk-11-1.png)

With geom_point() to make the scatter plot, each point represents a
gene, comparing its mean count in the control and treated groups.

The data is highly skewed, resulting in severe over-plotting. So, we
need to log-transform our data to make it more readable.

> Q6. How can both axes be displayed on a logarithmic scale?

``` r
library(ggplot2)
ggplot(meancounts) +
aes(control.means, treated.means) +
geom_point(alpha = 0.2) +
scale_x_log10() +
scale_y_log10()
```

    Warning in scale_x_log10(): log-10 transformation introduced infinite values.

    Warning in scale_y_log10(): log-10 transformation introduced infinite values.

![](class12_files/figure-commonmark/unnamed-chunk-12-1.png)

We used scale_x_log10() and scale_y_log10() to display both axes on a
logarithmic scale. This makes the points easier to distinguish. However,
This still isn’t the most readable, so let’s try something different.

We often use the concept of “fold-change”, which is just the log
fraction of treated over control.

We often use log2 to calculate fold-change, because it returns intuitive
values for how much change it’s representing. For example:

• log2(1) = 0, i.e., no change = 0 • log2(2) = 1, i.e., 100% increase •
etc.

``` r
log2(20/20)
```

    [1] 0

``` r
log2(40/20)
```

    [1] 1

``` r
log2(10/20)
```

    [1] -1

Now let’s apply this to our data & add it to a new column in our
dataframe:

``` r
meancounts$log2fc <- log2(meancounts$treated.means/meancounts$control.means)
head(meancounts)
```

                    control.means treated.means      log2fc
    ENSG00000000003        900.75        658.00 -0.45303916
    ENSG00000000005          0.00          0.00         NaN
    ENSG00000000419        520.50        546.00  0.06900279
    ENSG00000000457        339.75        316.50 -0.10226805
    ENSG00000000460         97.25         78.75 -0.30441833
    ENSG00000000938          0.75          0.00        -Inf

All of the NaN (not a number) and Inf (infinity) values are there
because we didn’t remove the zero count genes first.

Then, we can just go ahead and remove all the genes that have less than
10 counts anywhere, since these genes had either zero counts or such low
counts that they aren’t significant for our analysis.

Fold change is the treated mean divided by the control mean. Taking log2
gives 0 for no change, 1 for twice the count, and −1 for half the count.

``` r
to.keep <- rowSums(meancounts[,1:2]) > 10
mycounts <- meancounts[to.keep, ]
```

This filter keeps genes when the sum of their control and treated mean
counts is greater than 10.This filter keeps genes when the sum of their
control and treated mean counts is greater than 10.

> Q7. How many genes do we have left after this filter?

``` r
nrow(mycounts)
```

    [1] 16490

> Q8. How many genes are up-regulated with a log2fc \>= +2?

``` r
sum(mycounts$log2fc >= 2)
```

    [1] 127

> Q9. How many genes are down-regulated with a log2fc \<= -2?

``` r
sum(mycounts$log2fc <= -2)
```

    [1] 142

> Q10. Do you trust these exploratory results? Why or why not?

No. These results are an initial assessment We have compared group means
without accounting for differences in sequencing depth or variation
among samples, and we have not tested statistical significance. We
didn’t take into accouint outliers or details that are necessary for a
good analysis.

## DESeq Analysis

Now, let’s do this properly & put some stats behind these numbers.

``` r
library(DESeq2)
```

    Cargando paquete requerido: S4Vectors

    Cargando paquete requerido: stats4

    Cargando paquete requerido: BiocGenerics

    Cargando paquete requerido: generics

    Adjuntando el paquete: 'generics'

    The following objects are masked from 'package:base':

        as.difftime, as.factor, as.ordered, intersect, is.element, setdiff,
        setequal, union

    Adjuntando el paquete: 'BiocGenerics'

    The following objects are masked from 'package:stats':

        IQR, mad, sd, var, xtabs

    The following objects are masked from 'package:base':

        anyDuplicated, aperm, append, as.data.frame, basename, cbind,
        colnames, dirname, do.call, duplicated, eval, evalq, Filter, Find,
        get, grep, grepl, is.unsorted, lapply, Map, mapply, match, mget,
        order, paste, pmax, pmax.int, pmin, pmin.int, Position, rank,
        rbind, Reduce, rownames, sapply, saveRDS, table, tapply, unique,
        unsplit, which.max, which.min

    Adjuntando el paquete: 'S4Vectors'

    The following object is masked from 'package:utils':

        findMatches

    The following objects are masked from 'package:base':

        expand.grid, I, unname

    Cargando paquete requerido: IRanges

    Adjuntando el paquete: 'IRanges'

    The following object is masked from 'package:grDevices':

        windows

    Cargando paquete requerido: GenomicRanges

    Cargando paquete requerido: Seqinfo

    Cargando paquete requerido: SummarizedExperiment

    Cargando paquete requerido: MatrixGenerics

    Cargando paquete requerido: matrixStats

    Adjuntando el paquete: 'MatrixGenerics'

    The following objects are masked from 'package:matrixStats':

        colAlls, colAnyNAs, colAnys, colAvgsPerRowSet, colCollapse,
        colCounts, colCummaxs, colCummins, colCumprods, colCumsums,
        colDiffs, colIQRDiffs, colIQRs, colLogSumExps, colMadDiffs,
        colMads, colMaxs, colMeans2, colMedians, colMins, colOrderStats,
        colProds, colQuantiles, colRanges, colRanks, colSdDiffs, colSds,
        colSums2, colTabulates, colVarDiffs, colVars, colWeightedMads,
        colWeightedMeans, colWeightedMedians, colWeightedSds,
        colWeightedVars, rowAlls, rowAnyNAs, rowAnys, rowAvgsPerColSet,
        rowCollapse, rowCounts, rowCummaxs, rowCummins, rowCumprods,
        rowCumsums, rowDiffs, rowIQRDiffs, rowIQRs, rowLogSumExps,
        rowMadDiffs, rowMads, rowMaxs, rowMeans2, rowMedians, rowMins,
        rowOrderStats, rowProds, rowQuantiles, rowRanges, rowRanks,
        rowSdDiffs, rowSds, rowSums2, rowTabulates, rowVarDiffs, rowVars,
        rowWeightedMads, rowWeightedMeans, rowWeightedMedians,
        rowWeightedSds, rowWeightedVars

    Cargando paquete requerido: Biobase

    Welcome to Bioconductor

        Vignettes contain introductory material; view with
        'browseVignettes()'. To cite Bioconductor, see
        'citation("Biobase")', and for packages 'citation("pkgname")'.

    Adjuntando el paquete: 'Biobase'

    The following object is masked from 'package:MatrixGenerics':

        rowMedians

    The following objects are masked from 'package:matrixStats':

        anyMissing, rowMedians

For DESeq, we need to supply 3 things in a very specific data structure:
• countData (our counts) • colData (our metadata) • design (the setup of
our experiments/what you want to compare)

Properly structure our data set:

``` r
dds <- DESeqDataSetFromMatrix(countData = counts,
colData = metadata,
design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

Run the analysis:

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

Get the results:

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163035
    ENSG00000000005        NA
    ENSG00000000419  0.176032
    ENSG00000000457  0.961694
    ENSG00000000460  0.815849
    ENSG00000000938        NA

**Note:** padj or adjusted p-value is higher because it accounts for the
multiple-testing issue. I.e., when you ask for 20,000 statistical tests
and the false positive rate is 0.05, you are still getting
`20,000*0.05 = 1,000` false positives. padj scales the p-value based on
the number of genes that we are analyzing.

> Save our results to a .csv:

``` r
write.csv(res, file = "dex_epression_results.csv")
```

## Summary Figure

Now, let’s make a summary figure of our results. A Volcano plot is a
common summary figure that combines log2 fold changes with adjusted
p-values.

``` r
ggplot(res) +
aes(log2FoldChange, padj) +
geom_point()
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-26-1.png)

The y-axis isn’t very useful, since higher p-values are less
significant. Additionally, the data is skewed, interfering with
readability. We also can’t tell easily where the points in our plot that
we care about are located (i.e., fc \>= 2 / fc \<= -2 and p \<= 0.05).

Let’s adjust the plot based on these issues:

``` r
ggplot(res) +
aes(log2FoldChange, -log(padj)) +
geom_point(alpha = 0.3) +
geom_vline(xintercept = c(+2, -2), col = "red") +
geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-27-1.png)

Now, higher y-axis values correspond to greater statistical
significance, and we can identify the boundaries for significant
down-regulation and up-regulation.

By adding colors, we can make it much more clear which quadrants are the
ones we want to look at.

``` r
my_cols <- rep("gray", nrow(res))
my_cols[res$log2FoldChange >= 2] <- "deeppink3"
my_cols[res$log2FoldChange <= -2] <- "deepskyblue3"
my_cols[res$padj > 0.05] <- "gray"
# Note: make sure to put "col = my_cols" in geom_point(), not aes().
ggplot(res) +
aes(log2FoldChange, -log(padj)) +
geom_point(alpha = 0.3, col = my_cols) +
geom_vline(xintercept = c(+2, -2), col = "red") +
geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-28-1.png)

## Adding Annotation Data

Our result table so far only contains the Ensembl gene IDs. However,
alternative gene names and extra annotation are usually required for
informative interpretation of our results. In this section we will add
this necessary annotation data to our results.

We will use one of Bioconductor’s main annotation packages to help with
mapping between various ID schemes. Here we load the AnnotationDbi
package and the annotation data package for humans org.Hs.eg.db.

Install more Bioconductor packages:
BiocManager::install(“AnnotationDbi”)
BiocManager::install(“org.Hs.eg.db”)

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

The later of these is is the organism annotation package (“org”) for
Homo sapiens (“Hs”), organized as an AnnotationDbi database package
(“db”), using Entrez Gene IDs (“eg”) as primary key. To get a list of
all available key types that we can use to map between, use the
columns() function:

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

The main function we will use from the AnnotationDbi package is called
mapIds().

We can use the mapIds() function to add individual columns to our
results table. We provide the row names of our results table as a key,
and specify that keytype = ENSEMBL. The column argument tells the
mapIds() function which information we want.

Map to gene symbols:

``` r
res$symbol <- mapIds(org.Hs.eg.db,
keys = rownames(res), # current IDs
keytype = "ENSEMBL", # current ID format
column = "SYMBOL") # the new format we want to map to
```

    'select()' returned 1:many mapping between keys and columns

Add gene names and entrez IDs as new columns:

``` r
res$genename <- mapIds(org.Hs.eg.db,
keys = rownames(res),
keytype = "ENSEMBL",
column = "GENENAME")
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db,
keys = rownames(res),
keytype = "ENSEMBL",
column = "ENTREZID")
```

    'select()' returned 1:many mapping between keys and columns

Check that all the new columns worked:

``` r
head(res, 1)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 1 row and 9 columns
                     baseMean log2FoldChange     lfcSE      stat    pvalue
                    <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003   747.194      -0.350703  0.168246  -2.08447 0.0371175
                         padj      symbol      genename      entrez
                    <numeric> <character>   <character> <character>
    ENSG00000000003  0.163035      TSPAN6 tetraspanin 6        7105

Save the data set as a .csv:

``` r
write.csv(res, file = "annotated_dex_expression_results")
```
