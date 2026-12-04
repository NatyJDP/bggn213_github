# Class 15: Using AWS Instances
Nataly A. Galvis-Barrera

nano: a very basic text editor pwd:print working directory ls:list files
and directory cd:change directory rm:remove (i.e. delete) cp: copy files
or dirs `cp SOURCE DESTINATION` mv: move files or dirs
`mv SOURCE DESTINATION` less: view files (scrollable) q (quit/exit)

    KEY=/c/Users/natal/Downloads/bggn213_big.pem
    SERVER=ubuntu@ec2-35-94-134-226.us-west-2.compute.amazonaws.com

    ssh -i $KEY $SERVER
    scp -i $KEY $SERVER:/home/ubuntu/work/results.txt

> Q1.What does the star character accomplish in gunzip \*.faa.gz command
> here? Ask Barry, or your class neighbor, if you are not sure!

It unzips all of the sequences instead of just one at a time.

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

**Side note:** we can know this with:`grep -c ">" mouse.1.protein.faa`,
to count in every file: `grep -c ">" *n.faa`

blastp -query mm-first.fa -db zebrafish.1.protein.faa blastp -query
mm-first.fa -db zebrafish.1.protein.faa -outfmt 6

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

The first 11 lines of `mouse.1.protein.faa` are displayed in the
terminal instead of being saved to a file.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

Adds the output to the end of `mm-first.fa` without replacing its
content.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

I would use `grep -c ">" mm-second.fa` taking into account that `^`
indicates the start of a line, and `>` indicates the start of a sequence
in FASTA.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim( "results.txt" , header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
nrow(res)
```

    [1] 52447

There are 52,447 alignments in total.

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram() +
  labs(x = "Bit score", y = "Number of alignments")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

Most bit scores are between about 150 and 300, and there are not many
very high or very low scores alignments. The six number summary
statistics are:

The minimum = 26.2 The first quartile = 184 The median = 225 The mean =
223.3 The third quartile = 266 The maximum = 897

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x = bitscore, y = pident)) +
  geom_point()
```

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

**Side note:** Each point represents one alignment. The plot lets you
compare its bit score with its percent identity.

There is a positive relationship, but it is not straightforward
Alignments with similar percent identity can have different bit scores
because bit scores also depend on alignment length.

> Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point() +
  geom_smooth(method = "lm")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

Bit score shows a clearer positive relationship with percent identity
multiplied by alignment length.

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
res_nonzero <- subset(res, evalue > 0) #Thi excludes E-values reported as zero because -log(0) is infinite

ggplot(res_nonzero, aes(x = pident * length, y = -log(evalue))) +
  geom_point() +
  geom_smooth(method = "lm")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)

Using the negative log makes very small E-values easier to compare.
Smaller E-values appear higher on the plot.
