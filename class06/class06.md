# Class 06: R functions
Nataly A. Galvis-Barrera (PID: A69046123)

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers:

when you add the “=0” if I don’t have something in y it will take it as
zero

``` r
add <- function (x, y=0) {
  x + y 
}
```

we can test it out

``` r
add(1,100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like our `y` input above).

What if I wanted to run our our `add()` function on three inputs?

``` r
add <- function (x, y=0, z=0) {
  x + y + z
}
```

``` r
add (1, 100, 10)
```

    [1] 111

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

**side note**: R has the ability to taake any number of inputs that you
don’t have to spell out like our `x`, `y`, and `z` via `...` called
“dots” or “elipses” input argument.

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

``` r
add <- function (x, y=0, z=0) {
  ans <- x + y + z
  x
  return(ans)
}
```

``` r
add (1, 100, 10)
```

    [1] 111

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 8

Let’s make a random di-nucleotide sequence

``` r
sample(c("A", "C", "G", "T"), size=2)
```

    [1] "A" "T"

**side note**: We cannot use a size larger than the elements we have
it’s like a bag with things, “if you take them all back you don’t put
the back”, that’s why we would need to use the replace argument:

``` r
sample(c("A", "C", "G", "T"), size=5, replace=T)
```

    [1] "C" "G" "T" "A" "G"

This is our working “snipet” of code that does what we want so lets make
it a function.

``` r
generate_dna <- function(seqlength = 25) {
  sample(c("A", "C", "G", "T"), size=seqlength, replace=T)

}
```

``` r
generate_dna(6)
```

    [1] "C" "T" "C" "C" "T" "G"

``` r
x <- generate_dna(6)
x
```

    [1] "C" "T" "G" "A" "A" "A"

### Optional format switch (as FASTA)

At the minute our lovely function returns sequences like this “T” “C”
“C” “A” “A” “A” i.e. a multi element character vector with one
nucleotide per element of the vector.

We may want it to look like this “TCCAAA”, which will likely be more
useful.

A base R function that might help us here is `paste()`

**side note**: If I need help with something you can use the “?” and the
word you need, in this case “paste”

``` r
paste(x, collapse="")
```

    [1] "CTGAAA"

Whole code:

``` r
generate_dna <- function(seqlength = 25) {
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=T)
  ans <- paste(n, collapse="")
  
  return(ans)
}
```

``` r
generate_dna(6)
```

    [1] "TTGCCC"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seqlength = 25, fasta= TRUE) {
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=T)
  cat("Hello...")
  if(fasta){
    cat("... is it me your looking for...")
   n <-  paste(n, collapse="")
  }
   n <-  "I can see it in your eyes"
   
  return(n)
}
```

``` r
x <- generate_dna(6, fasta=F)
```

    Hello...

``` r
x
```

    [1] "I can see it in your eyes"

We want FASTA format like the rest of the world uses

> len6 AGTCAT

``` r
generate_dna <- function(seqlength = 25, fasta= TRUE) {
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=T)

  if(fasta){
    id <- paste(">len", seqlength, sep="")  
    n <-  paste(n, collapse="")
   
    cat(id, n, sep = "\n")
   
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    TTAGCC

> Q. write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format?

``` r
aa <- c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                   "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
```

``` r
generate_protein <- function(seqlength = 25, fasta= TRUE) {
  aa <- c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                   "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
  p <- sample(aa, size=seqlength, replace=T)

  if(fasta){
    id <- paste(">len", seqlength, sep="")  
    p <-  paste(p, collapse="")
   
    cat(id, p, sep = "\n")
   
  }
  return(p)
}
```

``` r
x <- generate_protein()
```

    >len25
    PGSCYQMALWCKWLVVQCQSTLAPK

> Q. Use our new `generate_protein()` function to make a series of
> random protein sequences ranging from 6 to to 13 amino acids in length

``` for
  x <- generate_protein(i)
}
```

Another very R specific way to do this is with the `sapply()`function:

``` r
x <- sapply(6:13, generate_protein)
```

    >len6
    DHYQSA
    >len7
    LYSVPSM
    >len8
    TFAGKSCV
    >len9
    LHVEMETPG
    >len10
    SYPFYNIFQI
    >len11
    PREYMIEREGF
    >len12
    QRNQVDAEMWYV
    >len13
    VQQHRIDWKKADN

> Q. Are these sequences unique in nature?. To test this we will BLASTp
> all of them against the NR database

| Length | %cov | %Ide   | Unique |
|--------|------|--------|--------|
| 6      | 100% | 100%   | NO     |
| 7      | 100% | 100%   | NO     |
| 8      | 100% | 100%   | NO     |
| 9      | 100% | 88.89% | YES    |
| 10     | 80%  | 100%   | YES    |
| 11     | 91%  | 76.92% | YES    |
| 12     | 60%  | 100%   | YES    |
| 13     | 93%  | 71.43% | YES    |

**Connection to immunology** : MHC molecules present short peptides from
proteins to T cells for recognition. MHC class I molecules usually carry
peptides that are 8–10 amino acids long, and we generated sequences with
similar lengths. Using BLASTp, we found exact matches for the shorter
sequences but not for the longer ones. This makes sense because more
possible amino acid combinations exist as length increases, making an
exact match less likely. The connection is that T cells recognize these
short protein fragments rather than whole proteins, so the amino acid
sequence of a peptide matters for recognition. However, not finding an
exact match in BLASTp does not mean that a peptide will cause an immune
response.
