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

     [1]  1.27256759  0.89849351 -1.42989395  0.48595417 -0.33728348 -0.03280453
     [7] -0.36310559  1.92653365  1.22245753 -0.82737575

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3

``` r
rnorm(30, mean=3)
```

     [1] 3.5391150 4.9507930 3.6670945 1.6789252 3.2244231 2.5875539 2.0845192
     [8] 2.9037667 2.3127275 1.4001250 2.9486079 1.4434953 2.3331936 3.8992228
    [15] 1.8672216 1.4849528 1.8361033 2.1036954 0.7221748 3.9146035 2.2716595
    [22] 3.4903616 2.7333713 1.8531316 2.3184806 2.1718487 2.8935524 2.2161757
    [29] 1.5022121 2.5555621

``` r
rnorm(30, mean=-3)
```

     [1] -4.2938922 -3.9259242 -2.8914251 -5.1592824 -1.1533939 -4.0595428
     [7] -2.3750854 -4.9609526 -3.1153278 -2.4244742 -3.3057416 -3.6090291
    [13] -2.1343629 -3.5817742 -1.5397412 -2.5218139 -2.9533596 -3.0422978
    [19] -0.7515843 -2.5339404 -1.8653375 -2.3454205 -3.8001524 -2.8338522
    [25] -3.2344848 -2.7411831 -1.4357621 -4.8246740 -1.7933638 -3.7418034

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean=-3))
x
```

     [1]  1.342191  2.635068  4.048827  3.511369  2.752311  4.994764  5.000258
     [8]  3.373332  2.563217  4.624040  1.886007  2.992510  2.331151  2.613557
    [15]  5.711107  4.148788  1.950948  2.439308  2.684289  3.355975  3.594092
    [22]  4.971955  3.357552  2.155681  2.701695  3.880697  5.235537  4.237060
    [29]  4.243386  1.149552 -3.200190 -1.152509 -2.486587 -2.779657 -1.215653
    [36] -4.231016 -3.549059 -3.797038 -4.156025 -2.981175 -3.388056 -2.395986
    [43] -2.817937 -2.347637 -2.579464 -3.733952 -1.400215 -3.823569 -3.820786
    [50] -3.324160 -3.736442 -3.088901 -3.580429 -4.480205 -2.571597 -4.274763
    [57] -3.332268 -3.771447 -2.068808 -2.700623

``` r
z <- rbind(x, y=rev(x))
z
```

           [,1]      [,2]      [,3]      [,4]      [,5]      [,6]      [,7]
    x  1.342191  2.635068  4.048827  3.511369  2.752311  4.994764  5.000258
    y -2.700623 -2.068808 -3.771447 -3.332268 -4.274763 -2.571597 -4.480205
           [,8]      [,9]     [,10]     [,11]     [,12]     [,13]     [,14]
    x  3.373332  2.563217  4.624040  1.886007  2.992510  2.331151  2.613557
    y -3.580429 -3.088901 -3.736442 -3.324160 -3.820786 -3.823569 -1.400215
          [,15]     [,16]     [,17]     [,18]     [,19]     [,20]     [,21]
    x  5.711107  4.148788  1.950948  2.439308  2.684289  3.355975  3.594092
    y -3.733952 -2.579464 -2.347637 -2.817937 -2.395986 -3.388056 -2.981175
          [,22]     [,23]     [,24]     [,25]     [,26]     [,27]     [,28]
    x  4.971955  3.357552  2.155681  2.701695  3.880697  5.235537  4.237060
    y -4.156025 -3.797038 -3.549059 -4.231016 -1.215653 -2.779657 -2.486587
          [,29]     [,30]     [,31]     [,32]     [,33]     [,34]     [,35]
    x  4.243386  1.149552 -3.200190 -1.152509 -2.486587 -2.779657 -1.215653
    y -1.152509 -3.200190  1.149552  4.243386  4.237060  5.235537  3.880697
          [,36]     [,37]     [,38]     [,39]     [,40]     [,41]     [,42]
    x -4.231016 -3.549059 -3.797038 -4.156025 -2.981175 -3.388056 -2.395986
    y  2.701695  2.155681  3.357552  4.971955  3.594092  3.355975  2.684289
          [,43]     [,44]     [,45]     [,46]     [,47]     [,48]     [,49]
    x -2.817937 -2.347637 -2.579464 -3.733952 -1.400215 -3.823569 -3.820786
    y  2.439308  1.950948  4.148788  5.711107  2.613557  2.331151  2.992510
          [,50]     [,51]     [,52]     [,53]     [,54]     [,55]     [,56]
    x -3.324160 -3.736442 -3.088901 -3.580429 -4.480205 -2.571597 -4.274763
    y  1.886007  4.624040  2.563217  3.373332  5.000258  4.994764  2.752311
          [,57]     [,58]     [,59]     [,60]
    x -3.332268 -3.771447 -2.068808 -2.700623
    y  3.511369  4.048827  2.635068  1.342191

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
    1 -2.722477  2.762075
    2  2.762075 -2.722477

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 57.45793 57.45793
     (between_SS / total_SS =  88.7 %)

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

    K-means clustering with 4 clusters of sizes 12, 14, 16, 18

    Cluster means:
              x         y
    1  2.134939 -2.015947
    2 -3.468530  2.201618
    3 -2.069682  3.252474
    4  3.180165 -3.193497

    Clustering vector:
     [1] 1 1 1 4 1 4 1 4 1 4 1 4 1 4 1 4 1 4 1 4 4 4 4 1 4 4 4 4 4 4 3 2 2 3 2 3 2 3
    [39] 2 2 3 2 3 3 2 3 3 2 2 3 3 3 2 3 3 3 2 2 2 3

    Within cluster sum of squares by cluster:
    [1] 16.78496 16.53437 18.06754 22.82330
     (between_SS / total_SS =  92.7 %)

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

     [1] 1017.32511  114.91586   97.06618   74.21017   56.72444   51.60271
     [7]   49.30093   45.02643   33.65593   27.42531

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
