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

     [1] -0.693307972  0.060111687 -1.013472748  0.080577350  0.007495184
     [6] -0.050944513 -0.524768907 -0.532058494 -1.412467820 -1.347763003

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3

``` r
rnorm(30, mean=3)
```

     [1]  3.89920673 -0.08963297  3.05776707  3.05723808  2.78600236  3.11181335
     [7]  3.02245560  4.06732505  1.82815964  4.05087427  5.24943554  3.43870166
    [13]  4.96957448  4.47451664  3.39587014  2.86040371  3.20859961  2.85703312
    [19]  4.25059427  1.15741343  3.20611044  3.46092297  3.40987585  2.52650318
    [25]  3.66734823  2.84854176  1.78658127  2.67604299  0.97958930  4.05855580

``` r
rnorm(30, mean=-3)
```

     [1] -1.9035154 -1.6624061 -2.4883156 -3.3595690 -2.3169742 -3.4091963
     [7] -3.6971220 -3.1256543 -2.5512259 -3.7698560 -2.7811734 -4.7486129
    [13] -2.9004074 -3.6293840 -3.3892975 -4.6008068 -3.3309188 -4.5494843
    [19] -5.4154657 -3.6745287 -1.7158375 -2.9051405 -4.4862772 -3.3815300
    [25] -3.1697819 -3.5197403 -0.9950287 -5.6993139 -2.9331007 -2.2557440

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean=-3))
x
```

     [1]  3.749330  3.313163  3.831264  3.566897  4.671395  4.494907  3.809313
     [8]  3.436553  3.009599  3.241557  3.028215  4.953198  4.964813  1.684512
    [15]  2.793806  2.430686  2.525901  4.068621  3.106052  4.251453  2.504802
    [22]  2.846019  3.362187  3.319980  3.335006  2.606691  3.795067  4.181216
    [29]  3.988017  3.776331 -3.329613 -1.727256 -2.865754 -2.859365 -1.791526
    [36] -2.458224 -2.135400 -3.729984 -1.435725 -4.069097 -2.031549 -3.427661
    [43] -3.402989 -5.766193 -4.108870 -2.855088 -4.615190 -4.186260 -2.817638
    [50] -1.193993 -4.519816 -1.310331 -2.923398 -1.695753 -5.311429 -2.874260
    [57] -3.025381 -1.992018 -3.479518 -2.273092

``` r
z <- rbind(x, y=rev(x))
z
```

           [,1]      [,2]      [,3]      [,4]      [,5]      [,6]      [,7]
    x  3.749330  3.313163  3.831264  3.566897  4.671395  4.494907  3.809313
    y -2.273092 -3.479518 -1.992018 -3.025381 -2.874260 -5.311429 -1.695753
           [,8]      [,9]     [,10]     [,11]     [,12]     [,13]     [,14]
    x  3.436553  3.009599  3.241557  3.028215  4.953198  4.964813  1.684512
    y -2.923398 -1.310331 -4.519816 -1.193993 -2.817638 -4.186260 -4.615190
          [,15]     [,16]     [,17]     [,18]     [,19]     [,20]     [,21]
    x  2.793806  2.430686  2.525901  4.068621  3.106052  4.251453  2.504802
    y -2.855088 -4.108870 -5.766193 -3.402989 -3.427661 -2.031549 -4.069097
          [,22]     [,23]    [,24]     [,25]     [,26]     [,27]     [,28]
    x  2.846019  3.362187  3.31998  3.335006  2.606691  3.795067  4.181216
    y -1.435725 -3.729984 -2.13540 -2.458224 -1.791526 -2.859365 -2.865754
          [,29]     [,30]     [,31]     [,32]     [,33]     [,34]     [,35]
    x  3.988017  3.776331 -3.329613 -1.727256 -2.865754 -2.859365 -1.791526
    y -1.727256 -3.329613  3.776331  3.988017  4.181216  3.795067  2.606691
          [,36]    [,37]     [,38]     [,39]     [,40]     [,41]     [,42]
    x -2.458224 -2.13540 -3.729984 -1.435725 -4.069097 -2.031549 -3.427661
    y  3.335006  3.31998  3.362187  2.846019  2.504802  4.251453  3.106052
          [,43]     [,44]     [,45]     [,46]     [,47]     [,48]     [,49]
    x -3.402989 -5.766193 -4.108870 -2.855088 -4.615190 -4.186260 -2.817638
    y  4.068621  2.525901  2.430686  2.793806  1.684512  4.964813  4.953198
          [,50]     [,51]     [,52]     [,53]     [,54]     [,55]     [,56]
    x -1.193993 -4.519816 -1.310331 -2.923398 -1.695753 -5.311429 -2.874260
    y  3.028215  3.241557  3.009599  3.436553  3.809313  4.494907  4.671395
          [,57]     [,58]     [,59]     [,60]
    x -3.025381 -1.992018 -3.479518 -2.273092
    y  3.566897  3.831264  3.313163  3.749330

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
    1 -3.075418  2.966126
    2  2.966126 -3.075418

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 61.52307 61.52307
     (between_SS / total_SS =  89.9 %)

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

    K-means clustering with 4 clusters of sizes 9, 30, 13, 8

    Cluster means:
              x         y
    1  2.731204 -4.265544
    2 -3.075418  2.966126
    3  3.712607 -2.749501
    4  2.017382 -2.266143

    Clustering vector:
     [1] 4 1 1 4 3 4 3 3 3 3 1 4 3 1 3 3 3 1 4 4 1 1 3 1 4 3 3 1 3 4 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1]  6.593191 61.523068  9.042457 11.577878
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

     [1] 1218.05387  123.04614  103.82639   88.86623   68.88957   56.76546
     [7]   56.02437   41.36962   31.53663   23.70314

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
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=` height
value.

``` r
grps <- cutree(hc,k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 2 2 2 2 2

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
