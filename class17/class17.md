# class17
Nataly A. Galvis-Barrera

## Section 1

> Q1: What are those 4 candidate SNPs?

rs12936231, rs8067378, rs9303277, and rs7216389

> Q2: What three genes do these variants overlap or effect?

ZPBP2, GSDMB, and ORMDL3

> Q3: What is the location of rs8067378 and what are the different
> alleles for rs8067378?

chr17:39895095

> Q4: Name at least 3 downstream genes for rs8067378?

GSDMB, ORMDL3, and GSDMA

> Q5: What proportion of the Mexican Ancestry in Los Angeles sample
> population (MXL) are homozygous for the asthma associated SNP (G\|G)?

After downloading the CSV file from ensembl from
<https://jun2026.archive.ensembl.org/Homo_sapiens/Variation/Sample?r=17:39894595-39895595;v=rs8067378;vdb=variation;vf=959672880#373531_tablePanel>:

``` r
mxl <- read.csv("373531-SampleGenotypes-Homo_sapiens_Variation_Sample_rs8067378.csv")
head(mxl)
```

      Sample..Male.Female.Unknown. Genotype..forward.strand. Population.s. Father
    1                  NA19648 (F)                       A|A ALL, AMR, MXL      -
    2                  NA19649 (M)                       G|G ALL, AMR, MXL      -
    3                  NA19651 (F)                       A|A ALL, AMR, MXL      -
    4                  NA19652 (M)                       G|G ALL, AMR, MXL      -
    5                  NA19654 (F)                       G|G ALL, AMR, MXL      -
    6                  NA19655 (M)                       A|G ALL, AMR, MXL      -
      Mother
    1      -
    2      -
    3      -
    4      -
    5      -
    6      -

``` r
table(mxl$Genotype..forward.strand.)
```

    A|A A|G G|A G|G 
     22  21  12   9 

``` r
table(mxl$Genotype..forward.strand.)/nrow(mxl)*100
```

        A|A     A|G     G|A     G|G 
    34.3750 32.8125 18.7500 14.0625 

approx. 14%

> Q6. Back on the ENSEMBLE page, use the “search for a sample” field
> above to find the particular sample HG00109. This is a male from the
> GBR population group. What is the genotype for this sample?

Checking the ENSEMBLE page I found that the Sample HG00109 has the G\|G
genotype at rs8067378, meaning it is homozygous for the G allele.

**Aditional practice exercise:**

``` r
gbr <- read.csv("373522-SampleGenotypes-Homo_sapiens_Variation_Sample_rs8067378.csv")
head(gbr)
```

      Sample..Male.Female.Unknown. Genotype..forward.strand. Population.s. Father
    1                  HG00096 (M)                       A|A ALL, EUR, GBR      -
    2                  HG00097 (F)                       G|A ALL, EUR, GBR      -
    3                  HG00099 (F)                       G|G ALL, EUR, GBR      -
    4                  HG00100 (F)                       A|A ALL, EUR, GBR      -
    5                  HG00101 (M)                       A|A ALL, EUR, GBR      -
    6                  HG00102 (F)                       A|A ALL, EUR, GBR      -
      Mother
    1      -
    2      -
    3      -
    4      -
    5      -
    6      -

Find proportion G\|G to see if there’s a population in which this
variant is more common:

``` r
round(table(gbr$Genotype..forward.strand.)/nrow(gbr)*100, 2
      )
```

      A|A   A|G   G|A   G|G 
    25.27 18.68 26.37 29.67 

## Section 2

> Q7: How many sequences are there in the first file? What is the file
> size and format of the data?

3863 sequences size: 759.7 KB format: fastqsanger

> Q8: What is the GC content and sequence length of the second fastq
> file?

GC content: 54% sequence length:50-75

> Q9: How about per base sequence quality? Does any base have a mean
> quality score below 20?

No base position has a mean quality score below 20. All median quality
scores remain above 20, so trimming is not needed.

## Section 3

> Q10:Where are most the accepted hits located?

In the chromosome 17 (hg19), the accepted reads cluster mainly around
the ORMDL3 and PSMD3 gene regions.

> Q11: Following Q10, is there any interesting gene around that area?

Yes, ORMDL3 is in this region. This gene is relevant because we want to
know how its expression relates to the rs8067378 genotype.

> Q12: Cufflinks again produces multiple output files that you can
> inspect from your right-hand side galaxy history. From the “gene
> expression” output, what is the FPKM for the ORMDL3 gene? What are the
> other genes with above zero FPKM values?

FPKM for ORMDL3: 136853 Genes with above zero FPKM values: PSMD3, GSDMA,
GSDMB, ZPBP2
