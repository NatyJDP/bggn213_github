# Class 07: Machine Learning 1
Nataly A. Galvis-Barrera

## Background

Today we’ll explore some unsupervised machine learning methods that are
very popular in bioinformatics, including clustering (big groups of
data) and dimensionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going too deep, let’s make up some data to cluster where we know
what the answer should be. For this, we can use the `rnom()`function

``` r
rnorm(10)
```

     [1] -0.5047642  0.7025043  0.7554785 -0.7903475 -0.3235349  0.2555640
     [7] -1.0738489  0.2943806 -0.3596257 -1.4258222

``` r
hist(rnorm(10000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 taken from a normal distribution,
> and another centered at -3:

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean=-3))

z <- cbind(x=x, y=rev(x))
z
```

                  x         y
     [1,]  3.651485 -2.437280
     [2,]  3.092300 -3.099864
     [3,]  1.079096 -2.447660
     [4,]  3.522196 -2.359592
     [5,]  1.936141 -2.352065
     [6,]  2.981964 -1.257790
     [7,]  4.738122 -3.025079
     [8,]  1.304674 -2.472851
     [9,]  3.123622 -3.400538
    [10,]  2.224221 -2.667075
    [11,]  2.376044 -2.133029
    [12,]  3.150056 -2.514208
    [13,]  3.072051 -1.932308
    [14,]  3.301474 -3.566942
    [15,]  2.444614 -4.561733
    [16,]  3.025351 -2.176594
    [17,]  2.027785 -3.508977
    [18,]  2.089045 -5.085914
    [19,]  3.981919 -2.712356
    [20,]  4.523627 -3.610641
    [21,]  3.597520 -3.059626
    [22,]  2.898861 -3.780826
    [23,]  1.685128 -4.517189
    [24,]  2.115970 -2.854239
    [25,]  3.893723 -3.017959
    [26,]  2.324895 -1.353684
    [27,]  5.145159 -2.160122
    [28,]  2.095136 -2.006356
    [29,]  5.026499 -2.102894
    [30,]  1.659023 -3.545328
    [31,] -3.545328  1.659023
    [32,] -2.102894  5.026499
    [33,] -2.006356  2.095136
    [34,] -2.160122  5.145159
    [35,] -1.353684  2.324895
    [36,] -3.017959  3.893723
    [37,] -2.854239  2.115970
    [38,] -4.517189  1.685128
    [39,] -3.780826  2.898861
    [40,] -3.059626  3.597520
    [41,] -3.610641  4.523627
    [42,] -2.712356  3.981919
    [43,] -5.085914  2.089045
    [44,] -3.508977  2.027785
    [45,] -2.176594  3.025351
    [46,] -4.561733  2.444614
    [47,] -3.566942  3.301474
    [48,] -1.932308  3.072051
    [49,] -2.514208  3.150056
    [50,] -2.133029  2.376044
    [51,] -2.667075  2.224221
    [52,] -3.400538  3.123622
    [53,] -2.472851  1.304674
    [54,] -3.025079  4.738122
    [55,] -1.257790  2.981964
    [56,] -2.352065  1.936141
    [57,] -2.359592  3.522196
    [58,] -2.447660  1.079096
    [59,] -3.099864  3.092300
    [60,] -2.437280  3.651485

``` r
plot(z)
```

![](class07_files/figure-commonmark/unnamed-chunk-3-1.png)

**side note**:You have 2 required arguments, “x” and the centers (K in
kmeans, trying to fin the best partition of the data, it takes the
number of points you wrote in “centers” and clusters the data around
that, and then it repeats).

``` r
k <- kmeans(z,centers =2)
```

By saving it in k, we can use “\$” to get any of the elements the
function prints.

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector” a.k.a. “membership vector” or “cluster”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. Make a results figure showing our data colored by cluster
> membership and for bonus points add the cluster centers in a different
> color.

- pch = colo character
- cex= centers size

``` r
#plot(z, col=c("blue", "magenta"))- with this it still recycles
#plot(z, col=c(1,2))- this does the same, numbers are colors
#but we want it colored by cluster:

plot(z, col=k$cluster)
points(k$centers, col="blue", pch=15, cex=2)
```

![](class07_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q. Run k-means again and cluster into 4 grps and show the results
> figure as above.

``` r
m <- kmeans(z, 5)
```

``` r
plot(z, col=m$cluster)
points(m$centers, col="green")
```

![](class07_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10

for(RUN LOADS OF TIME) { RUN MY THING FOR THIS TIME

Here I used ans as an empty vector to storage our results

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i, "\n")
  k <- kmeans(z, centers=i)
  ans <- c(ans, k$tot.withinss) # this is the sum of the square distance
}
```

``` r
ans
```

     [1] 1120.50542  113.52656   89.97809   66.42963   70.71225   47.16379
     [7]   65.76335   29.46935   25.46787   19.99480

``` r
plot(ans, type="o")
```

![](class07_files/figure-commonmark/unnamed-chunk-11-1.png)

**side note**: we’re looking for the “scree” number, where it
stabilizes.

## Hierarchial Clustering

The main function for Hierarchial Clustering in base R is called
`hclust()`.

This function does not take our “raw” data for clustering rather you
must provide it with a “distance/similarity/closeness matrix” computed
from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

There is a scpecific plot method for hclust results:

``` r
plot(hc)
abline(h=8, col="red")
```

![](class07_files/figure-commonmark/unnamed-chunk-13-1.png)

We can “cut” our three at a given height to yield groupings
(i.e. clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a give `h=` height
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z`colored by our Hierarchical
> Clustering results:

``` r
plot(z, col=grps)
```

![](class07_files/figure-commonmark/unnamed-chunk-16-1.png)

## Principal Component Analysis (PCA)

Here we play with some silly data on the unhealthy eating habits of
folks from the UK.

### Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
x
```

                         X England Wales Scotland N.Ireland
    1               Cheese     105   103      103        66
    2        Carcass_meat      245   227      242       267
    3          Other_meat      685   803      750       586
    4                 Fish     147   160      122        93
    5       Fats_and_oils      193   235      184       209
    6               Sugars     156   175      147       139
    7      Fresh_potatoes      720   874      566      1033
    8           Fresh_Veg      253   265      171       143
    9           Other_Veg      488   570      418       355
    10 Processed_potatoes      198   203      220       187
    11      Processed_Veg      360   365      337       334
    12        Fresh_fruit     1102  1137      957       674
    13            Cereals     1472  1582     1462      1494
    14           Beverages      57    73       53        47
    15        Soft_drinks     1374  1256     1572      1506
    16   Alcoholic_drinks      375   475      458       135
    17      Confectionery       54    64       62        41

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
```

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-19-1.png)

A plot that is somewhat useful is a pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-20-1.png)

Another plot is the heatmap, we can use **pheatmap** package and install
it with `install.packages("pheatmap")`:

``` r
library(pheatmap)

pheatmap(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

## PCA to the rescue:

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
t(x)
```

              Cheese Carcass_meat  Other_meat  Fish Fats_and_oils  Sugars
    England      105           245         685  147            193    156
    Wales        103           227         803  160            235    175
    Scotland     103           242         750  122            184    147
    N.Ireland     66           267         586   93            209    139
              Fresh_potatoes  Fresh_Veg  Other_Veg  Processed_potatoes 
    England               720        253        488                 198
    Wales                 874        265        570                 203
    Scotland              566        171        418                 220
    N.Ireland            1033        143        355                 187
              Processed_Veg  Fresh_fruit  Cereals  Beverages Soft_drinks 
    England              360         1102     1472        57         1374
    Wales                365         1137     1582        73         1256
    Scotland             337          957     1462        53         1572
    N.Ireland            334          674     1494        47         1506
              Alcoholic_drinks  Confectionery 
    England                 375             54
    Wales                   475             64
    Scotland                458             62
    N.Ireland               135             41

``` r
pca <- prcomp(t(x))
```

We can see how well or PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red","blue", "darkgreen"))
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)

Finally, let’s plot the “variable loadings” i.e. how the original
variables contribute to the PC1.

**side note**: how each variable contributes to the new axis.

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation))+
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-27-1.png)
