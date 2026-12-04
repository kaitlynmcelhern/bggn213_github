# Class06: R Functions
Kaitlyn McElhern 200062964

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers

``` r
add <- function(x,y=0) {
  x + y 
}
```

We can test it out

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

What if I wanted to run `ad()` function on three inputs?

``` r
add <- function(x,y=0, z=0) {
   x + y + z
}
```

``` r
add(1,100,1)
```

    [1] 102

**Side note**: R has the ability to take any number of inputs that you
don’t have to spell out like our `x`, `y` and `z` via `...` called
“dots” or “elipses” input argument.

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

``` r
add <- function(...) {
  sum(...)
}
add(1, 2, 3, -4)
```

    [1] 2

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 4

Let’s make a random di-nucleotide sequence

``` r
sample(c("A", "C", "G", "T"), size=5, replace=TRUE)
```

    [1] "G" "A" "A" "C" "T"

This is our working “snipet” of code that does what we want so lets make
it a function.

``` r
generate_dna <- function(seqlength=25) {
  sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "T" "C" "C" "T" "G" "A"

``` r
x <- generate_dna(6)
x
```

    [1] "C" "C" "G" "A" "A" "C"

### Optional format as switch

At the minute our lovely function returns sequences like this “T” “A”
“T” “C” “C” “G” i.e. a multi element character vector with one
nucleotide per element of the vector.

We may want it to look like this “TATCCG”, which will likely be more
useful.

A base R function that might help us here is `paste()`

``` r
paste(x, collapse='')
```

    [1] "CCGAAC"

``` r
generate_dna <- function(seqlength=25) {
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
  paste(n,collapse='') }
```

``` r
generate_dna()
```

    [1] "CTAGTTAATAAACTTCACGTCCCCG"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument …

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
 
   n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
   cat("Hello...")
   if(fasta){ 
     cat("...is it me your looking for...")
     n <-paste(n,collapse="") 
   }
   return(n)
}
```

``` r
x <-generate_dna(6, fasta=TRUE)
```

    Hello......is it me your looking for...

``` r
x <-generate_dna(6, fasta=FALSE)
```

    Hello...

We want FASTA format like the rest of the world uses

“\>len6 AGTCAT”

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
 
   n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
 
   if(fasta){ 
     id <- paste(">len", seqlength, sep="")
     n <-paste(n,collapse="") 
     
     cat(id, n, sep="\n")
   }
   return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    TTCATG

> Q. Write a function called ‘generate_protein()’ that makes random
> peptide sequences of a user specified length in FASTA format

``` r
  generate_protein <- function(seqlength=25, fasta=TRUE) {
   
    n <- sample(c("A", "R", "N", "D", "C", "Q", "E", "G", 
                "H", "I", "L", "K", "M", "F", "P", "S", 
                "T", "W", "Y", "V"),
    size= seqlength, replace=TRUE)
 
   if(fasta){ 
     id <- paste(">len", seqlength, sep="")
     n <-paste(n,collapse="") 
     
     cat(id, n, sep="\n")
   } 
   return(n)
}
```

``` r
x <- generate_protein()
```

    >len25
    FLIDFQIGSVFSTYHFKEHYVFRRY

> Q. Use our new ‘generate_protein()’ function to make a series of
> random protein sequences ranging from 6 to 13 amino acids in length

``` r
x <- generate_protein(6)
```

    >len6
    MVFGRL

``` r
x <- generate_protein(7)
```

    >len7
    MAAMTAR

``` r
x <- generate_protein(8)
```

    >len8
    MCNQHIKM

``` r
x <- generate_protein(9)
```

    >len9
    FFSIPVWAG

``` r
x <- generate_protein(10)
```

    >len10
    YPHMSGKVTF

``` r
x <- generate_protein(11)
```

    >len11
    RCWQPGNSGLK

``` r
x <- generate_protein(12)
```

    >len12
    MYHANIESSHNC

``` r
x <- generate_protein(13)
```

    >len13
    IAEMYQYDWTSKS

Another very R specific way to do this is with the ‘sapply()’ function:

``` r
sapply(6:13, generate_protein)
```

    >len6
    CFKTAA
    >len7
    RMCVIFN
    >len8
    EFCSRRHM
    >len9
    LCRGTMIEY
    >len10
    ELLCHQMCFE
    >len11
    CPFDVVNVSYG
    >len12
    YFEQQVQPAQCH
    >len13
    ETTPGEQPVQRAF

    [1] "CFKTAA"        "RMCVIFN"       "EFCSRRHM"      "LCRGTMIEY"    
    [5] "ELLCHQMCFE"    "CPFDVVNVSYG"   "YFEQQVQPAQCH"  "ETTPGEQPVQRAF"

> Q. Are these sequences unique in Nature. To test this we will BLASTp
> all of them against the NR database.

| Length | %Coverage | %Identity | Unique |
|--------|-----------|-----------|--------|
| 6      | 100%      | 100%      | no     |
| 7      | 100%      | 100%      | no     |
| 8      | 100%      | 87.5%     | yes    |
| 9      | 100%      | 88.89%    | yes    |
| 10     | 100%      | 80%       | yes    |
| 11     | 91%       | 80%       | yes    |

Q. Connect your findings to immunology

I think the minimum peptide length is around 8–9 amino acids based on my
Q5 data, because very short random peptides frequently match sequences
in the nr database, whereas longer peptides are more likely to be
unique. If immune cells recognized shorter sequences, it would be more
difficult to distinguish foreign peptides from self-peptides because
short sequences are more likely to occur in many different proteins.
Recognizing longer peptides increases the likelihood that a sequence
will be specific to a pathogen, helping the immune system distinguish
non-self from self.
