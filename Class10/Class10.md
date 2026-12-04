# Class10 - Halloween Mini Project
Kaitlyn McElhern

## Importing Candy Data

``` r
url <- "https://raw.githubusercontent.com/fivethirtyeight/data/master/candy-power-ranking/candy-data.csv"
candy = read.csv(url, row.names = 1)
```

> Q1. How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

There are 85 different types of candy

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

There are 38 fruity candy types

## What is your favorite candy?

> Q3. What is your favorite candy in the dataset and what is it’s
> winpercent value?

``` r
candy["Reese's Peanut Butter cup", ]$winpercent
```

    [1] 84.18029

My favorite candy is Reese’s peanut butter cups and it’s winpercent
value is 84.18029%

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

``` r
sapply(candy, class)
```

           chocolate           fruity          caramel   peanutyalmondy 
           "integer"        "integer"        "integer"        "integer" 
              nougat crispedricewafer             hard              bar 
           "integer"        "integer"        "integer"        "integer" 
            pluribus     sugarpercent     pricepercent       winpercent 
           "integer"        "numeric"        "numeric"        "numeric" 

The sugar percent, price percent, and winpercent are on a different
scale to the majority of the other columns because they contain
continuous numerical values between 0 and 1 whereas the other variables
are binary (coded as 0 or 1).

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

A zero would mean that the candy does not contain chocolate, a one would
mean the candy does contain chocolate.

``` r
library(ggplot2)
```

> Q8. Plot a histogram of winpercent values

``` r
hist(candy$winpercent)
```

![](Class10_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

The distribution is not symmetrical. The values are not evenly
distributed around the center. Most of the values lie to the left of the
center.

> Q10. Is the center of the distribution above or below 50%?

``` r
median(candy$winpercent)
```

    [1] 47.82975

The center of the distribution is below 50% (sits around 47%)

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
mean(candy$winpercent[as.logical(candy$chocolate)])
```

    [1] 60.92153

``` r
mean(candy$winpercent[as.logical(candy$fruity)])
```

    [1] 44.11974

The chocolate candy is higher ranked than the fruit candy.

> Q12. Is this difference statistically significant?

``` r
t.test(candy$winpercent[as.logical(candy$chocolate)],
  candy$winpercent[as.logical(candy$fruity)])
```

        Welch Two Sample t-test

    data:  candy$winpercent[as.logical(candy$chocolate)] and candy$winpercent[as.logical(candy$fruity)]
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

It is stastically significant because the p-value is less than 0.05.

## Overall Candy Rankings

``` r
head(candy[order(candy$winpercent, decreasing = FALSE), ])
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
    Root Beer Barrels          0      0       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
    Root Beer Barrels                 0    1   0        1        0.732        0.069
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744
    Root Beer Barrels    29.70369

> Q13. What are the five least liked candy types in this set?

The five least favorite candies are Nik L Nip, Boston Baked Beans,
Chiclets, Super Bubble and Jawbusters

``` r
head(candy[order(candy$winpercent, decreasing = TRUE), ])
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
    Reese's pieces                    1      0       0              1      0
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
    Reese's pieces                           0    0   0        1        0.406
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378
    Reese's pieces                   0.651   73.43499

> Q14. What are the top 5 all time favorite candy types out of this set?

The five favorite candies are Reese’s Peanut Butter cup, Reese’s
Miniatures, Twix, Kit Kat and Snickers

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
ggplot(candy) + 
  aes(x = winpercent, y = rownames(candy)) +
  geom_col() +
  geom_col() +
  theme(axis.text.y = element_text(size = 5))
```

![](Class10_files/figure-commonmark/unnamed-chunk-16-1.png)

> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
ggplot(candy) +
  aes(x = winpercent, y = reorder(rownames(candy), winpercent)) +
  geom_col() +
  theme(axis.text.y = element_text(size = 5))
```

![](Class10_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "pink"
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  theme(axis.text.y = element_text(size = 5))
```

![](Class10_files/figure-commonmark/unnamed-chunk-18-1.png)

> Q17. What is the worst ranked chocolate candy?

The worst ranked chocolate candy is Sixlets

> Q18. What is the best ranked fruity candy?

The best ranked fruity candy is Starburst

## Taking a look at pricepoint

``` r
library("ggrepel")
```

``` r
# How about a plot of price vs win
ggplot(candy) +
  aes(winpercent, pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 10)
```

![](Class10_files/figure-commonmark/unnamed-chunk-20-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

``` r
candy$value <- candy$winpercent / candy$pricepercent
head(candy[order(-candy$value), c("winpercent", "pricepercent", "value")], n = 5)
```

                         winpercent pricepercent     value
    Tootsie Roll Midgies   45.73675        0.011 4157.8862
    Pixie Sticks           37.72234        0.023 1640.1016
    Fruit Chews            43.08892        0.034 1267.3212
    Dum Dums               39.46056        0.034 1160.6045
    Strawberry bon bons    34.57899        0.058  596.1895

The candy type highest ranked is tootsie roll midgies

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head(candy[ord, c("pricepercent", "winpercent")], n = 5)
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

Nik L Nip is the least popular

## Exploring the correlation structure

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](Class10_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

Fruity and chocolate

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

I think the variables that will have the largest loadings in PC1 will be
chocolate, fruity, bar, winpercent, and price point.

## PCA

``` r
pca <- prcomp(candy[, 1:12], scale. = TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
plot(pca$x[, 1:2])
```

![](Class10_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
plot(pca$x[,1:2], col=my_cols, pch=16)
```

![](Class10_files/figure-commonmark/unnamed-chunk-27-1.png)

``` r
my_data <- cbind(candy, pca$x[,1:3])
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](Class10_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
library(ggrepel)

p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space",
       subtitle="Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption="Data from 538")
```

![](Class10_files/figure-commonmark/unnamed-chunk-30-1.png)

``` r
library(plotly)
```

    Attaching package: 'plotly'

    The following object is masked from 'package:ggplot2':

        last_plot

    The following object is masked from 'package:stats':

        filter

    The following object is masked from 'package:graphics':

        layout

``` r
p
```

![](Class10_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
ggplot(pca$rotation) +
  aes(x = reorder(rownames(pca$rotation), PC1), y = PC1) +
  geom_col() +
  coord_flip()
```

![](Class10_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously

The original variables that load strongly and positively onto PC1 are
fruity, hard, and pluribus. This makes sense because many fruity candies
are hard candies and are often packaged together in bags containing
multiple pieces. We saw this previously in the correlation plot.

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

These analyses suggest that chocolate-based candies with additional
ingredients like caramel and nuts tend to be more popular.

## PCA from Scratch on mystery data

``` r
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](Class10_files/figure-commonmark/unnamed-chunk-35-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

I cannot tell what the mystery data represents. It looks like some sort
of cup.

``` r
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

``` r
# Step 2: Eigen decomposition of the covariance matrix
ans <- eigen(cij)

eigenval <- ans$values   # variance captured by each PC
eigenvec <- ans$vectors  # the new axes (principal components)

# How much variance does each PC capture?
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

83.49% is captured by the first two PCAs. This seems sufficient for a
meaningful 2D representation of a 3D object because the two components
retain most of the variation in the original data.

``` r
# Step 3: Project data onto the top 2 eigenvectors
scores <- as.matrix(m) %*% eigenvec[, 1:2]

# Set some colnames for easier plotting
colnames(scores) <- c("PC1", "PC2")
```

``` r
ggplot(as.data.frame(scores)) +
  aes(x = PC1, y = PC2) +
  geom_point()
```

![](Class10_files/figure-commonmark/unnamed-chunk-39-1.png)

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

It looks like the mystery data set is a tea pot. PCA was able to recover
a recognizable 2D view because the first two principal components
captured 83.49% of the total variance, preserving most of the structure
of the original 3D data. However, reducing the data from 3D to 2D
results in the loss of the third dimension (PC3), which accounts for
16.51% of the variance.

``` r
# Verify with prcomp() - note no scaling needed here
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](Class10_files/figure-commonmark/unnamed-chunk-41-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

Yes, the results from prcomp() should match the manual eigen
decomposition in terms of the principal components and the amount of
variance explained. However, the scores may differ in sign because
eigenvectors can point in either direction while representing the same
principal component.
