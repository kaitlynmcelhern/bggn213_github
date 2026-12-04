# Class 7: Machine Learning 1
Kaitlyn McElhern

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods

## K-means clustering

The main function in “base R” for K-means clustering is called
`kmeans()`.

Before going to deep let’s make up some data to cluster where we know
what the answer should be. For this we can use the `rnorm()` function

``` r
rnorm(10)
```

     [1]  0.47612912 -0.30468295 -0.36394361 -0.54564451  0.30348400 -0.13964936
     [7] -0.37161408 -0.80484831 -1.18453621 -0.06438395

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3

``` r
rnorm(30, mean=3)
```

     [1] 1.333141 3.291290 3.748551 2.411074 2.517489 3.301264 3.354370 4.466065
     [9] 2.998153 2.507523 3.248061 3.175406 3.706205 3.274745 2.866666 4.969412
    [17] 3.110067 2.483545 1.529781 1.805670 3.299551 4.245299 3.417075 2.230787
    [25] 3.958519 3.959588 2.800101 2.503093 3.632446 4.471887

``` r
rnorm(30, mean=-3)
```

     [1] -4.056807 -4.414044 -3.673788 -2.616452 -3.809691 -1.586826 -3.933471
     [8] -4.955156 -2.706527 -1.659464 -1.075510 -3.021366 -3.773077 -3.913227
    [15] -3.596387 -1.944307 -2.819489 -3.185633 -2.184201 -1.936172 -1.214091
    [22] -3.708876 -2.315108 -2.034923 -1.796401 -2.228791 -3.453877 -3.993591
    [29] -2.334255 -4.210101

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean=-3))
x
```

     [1]  2.7582922  3.1455708  3.1269466  4.9945832  3.6156458  1.4551232
     [7]  1.0930869  4.8814308  1.7324732  3.3296979  2.2493636  2.1529877
    [13]  0.6876468  3.7168971  3.2603762  4.6910651  1.8666384  3.6472407
    [19]  3.3556871  2.8690592  1.9956860  5.3605584  3.7053283  2.9656057
    [25]  2.4768899  2.5596063  1.9049879  4.6158639  1.7934953  2.3824768
    [31] -2.5109375 -3.4192403 -2.8638950 -2.8957653 -2.7286596 -3.4263590
    [37] -1.6694847 -1.7936797 -2.3149622 -2.7158523 -3.6797218 -2.0554645
    [43] -3.8187783 -3.8967220 -2.3805347 -3.4870741 -2.5077191 -3.0283440
    [49] -1.7871145 -4.8915325 -2.8503882 -1.8087678 -4.0542244 -4.7860790
    [55] -3.0505956 -2.0913535 -2.2438200 -3.5595227 -3.3206547 -2.2376965

``` r
z <- rbind(x, y=rev(x))
z
```

           [,1]      [,2]      [,3]      [,4]      [,5]      [,6]      [,7]
    x  2.758292  3.145571  3.126947  4.994583  3.615646  1.455123  1.093087
    y -2.237696 -3.320655 -3.559523 -2.243820 -2.091354 -3.050596 -4.786079
           [,8]      [,9]     [,10]     [,11]     [,12]      [,13]     [,14]
    x  4.881431  1.732473  3.329698  2.249364  2.152988  0.6876468  3.716897
    y -4.054224 -1.808768 -2.850388 -4.891533 -1.787115 -3.0283440 -2.507719
          [,15]     [,16]     [,17]     [,18]     [,19]     [,20]     [,21]
    x  3.260376  4.691065  1.866638  3.647241  3.355687  2.869059  1.995686
    y -3.487074 -2.380535 -3.896722 -3.818778 -2.055464 -3.679722 -2.715852
          [,22]     [,23]     [,24]     [,25]     [,26]     [,27]     [,28]
    x  5.360558  3.705328  2.965606  2.476890  2.559606  1.904988  4.615864
    y -2.314962 -1.793680 -1.669485 -3.426359 -2.728660 -2.895765 -2.863895
          [,29]     [,30]     [,31]     [,32]     [,33]     [,34]     [,35]
    x  1.793495  2.382477 -2.510938 -3.419240 -2.863895 -2.895765 -2.728660
    y -3.419240 -2.510938  2.382477  1.793495  4.615864  1.904988  2.559606
          [,36]     [,37]     [,38]     [,39]     [,40]     [,41]     [,42]
    x -3.426359 -1.669485 -1.793680 -2.314962 -2.715852 -3.679722 -2.055464
    y  2.476890  2.965606  3.705328  5.360558  1.995686  2.869059  3.355687
          [,43]     [,44]     [,45]     [,46]     [,47]      [,48]     [,49]
    x -3.818778 -3.896722 -2.380535 -3.487074 -2.507719 -3.0283440 -1.787115
    y  3.647241  1.866638  4.691065  3.260376  3.716897  0.6876468  2.152988
          [,50]     [,51]     [,52]     [,53]     [,54]     [,55]     [,56]
    x -4.891533 -2.850388 -1.808768 -4.054224 -4.786079 -3.050596 -2.091354
    y  2.249364  3.329698  1.732473  4.881431  1.093087  1.455123  3.615646
          [,57]     [,58]     [,59]     [,60]
    x -2.243820 -3.559523 -3.320655 -2.237696
    y  4.994583  3.126947  3.145571  2.758292

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean=-3))
z <- cbind(x, y=rev(x))
plot(z)
```

![](Class07_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
k <- kmeans(z, centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -3.021346  3.111806
    2  3.111806 -3.021346

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 62.47775 62.47775
     (between_SS / total_SS =  90.0 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e.the “clustering
> vector” aka membership vector)

``` r
k$size
```

    [1] 30 30

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. Make a results figure showing our data colored by cluster
> membership and bonus points add the cluster centers in a different
> color

``` r
plot(z, col=c("black", "red"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-10-1.png)

This is recycling the data, is not adding cluster centers in different
colors

``` r
plot(z, col=k$cluster)
points(k$centers, col='green', pch=15)
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

Now our clusters are separated by color!

> Q. Run K-means again and cluster into 4 groups and show the results
> figure as above.

``` r
k4 <-kmeans(z, centers=4)
k4
```

    K-means clustering with 4 clusters of sizes 3, 18, 30, 9

    Cluster means:
              x         y
    1  4.405565 -5.220878
    2  2.689513 -2.420675
    3 -3.021346  3.111806
    4  3.525140 -3.489512

    Clustering vector:
     [1] 2 4 4 2 2 2 2 1 2 2 4 2 2 2 2 2 1 4 4 2 2 2 4 4 2 1 2 2 4 4 3 3 3 3 3 3 3 3
    [39] 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3

    Within cluster sum of squares by cluster:
    [1]  1.365272 22.194029 62.477752  6.168499
     (between_SS / total_SS =  92.6 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col=k4$cluster)
points(k4$centers, col='green', pch=15)
```

![](Class07_files/figure-commonmark/unnamed-chunk-13-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
  cat(i, "\n")
  kmeans(z, centers = i)
  ans <- c(ans,i)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
ans
```

     [1]  1  2  3  4  5  6  7  8  9 10

``` r
ans <- NULL

for(i in 1:10) {
  cat(i, "\n")
  k <- kmeans(z, centers = i)
  ans <- c(ans,k$tot.withinss)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
ans
```

     [1] 1253.42235  124.95550   97.26764   92.20555   78.32281   50.53435
     [7]   46.96224   32.28130   29.59529   26.66702

``` r
plot(ans, typ="o")
```

![](Class07_files/figure-commonmark/unnamed-chunk-18-1.png)

## Hierarchical Clustering

The main function for Hierarchical Clustering in base R is called
`hclust()`.

This function does not take our “raw” data directly for clustering
rather you must provide it with a “distance matrix” computed from your
data.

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

``` r
plot(hc)
abline(h=8, col='red')
```

![](Class07_files/figure-commonmark/unnamed-chunk-19-1.png)

We can “cut” our tree at a given height to yield groupings
(i.e. clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=` height
value.

``` r
grps <- cutree(hc,k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our Hierarchical
> Clustering results:

``` r
plot(z, col=grps)
```

![](Class07_files/figure-commonmark/unnamed-chunk-22-1.png)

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
x <- read.csv(url, row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

``` r
head(x,6)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-27-1.png)

A plot that is somewhat useful is a pairs plot: If a point lies on the
diagonal it means that two values are equal

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-28-1.png)

For a heatmap we can use the **pheatmap** package and install it with
`install.package('pheatmap)`

``` r
library(pheatmap)

pheatmap(x)
```

![](Class07_files/figure-commonmark/unnamed-chunk-29-1.png)

## PCA to the rescue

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

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure

``` r
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x), color=rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()+
  scale_color_manual(values = c('orange', 'red', 'blue', 'darkgreen'))
```

![](Class07_files/figure-commonmark/unnamed-chunk-35-1.png)

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c('orange', 'red', 'blue', 'darkgreen'))
```

![](Class07_files/figure-commonmark/unnamed-chunk-36-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1.

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-38-1.png)

Generate a similar “loadings” plot for PC2

``` r
ggplot(pca$rotation) +
  aes(PC2, row.names(pca$rotation)) +
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-39-1.png)
