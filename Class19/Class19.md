# Class 19: Pertussis Mini_Project
Kaitlyn McElhern

## Background

Pertussis (whooping cough) is a highly contagious respiratory disease
caused by the bacterium *Bordetella pertussis*. It is characterized by
severe coughing fits that can last for weeks and can be particularly
dangerous for infants and young children. Vaccination has significantly
reduced the incidence of pertussis, but outbreaks still occur,
especially in areas with low vaccination coverage.

## Case numbers from the CDC

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line. See example below.

``` r
library(readr)
cdc <- read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
head(cdc)
```

    # A tibble: 6 × 3
       Year  Cases Status   
      <dbl>  <dbl> <chr>    
    1  1922 107473 Finalized
    2  1923 164191 Finalized
    3  1924 165418 Finalized
    4  1925 152003 Finalized
    5  1926 202210 Finalized
    6  1927 181411 Finalized

``` r
library(ggplot2)
baseplot <- ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() +
  labs(title = "Pertussis Cases Over Time") +
  scale_y_continuous(labels = scales::label_comma())+
  geom_vline(xintercept = 1946, linetype = "dashed", color = "red")
baseplot
```

![](Class19_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

``` r
library(ggplot2)
baseplot + geom_vline(xintercept = 1992, linetype = "solid", color = "blue") + 
  geom_vline(xintercept = 2005, linetype = "solid", color = "green") +
  geom_vline(xintercept = 1990, linetype = "solid", color = "purple") +
  geom_vline(xintercept=2002, linetype='solid', color="pink")
```

![](Class19_files/figure-commonmark/unnamed-chunk-3-1.png)

I notice that there are significant decreases in case numbers following
the introduction of the vaccines and booster shots. The lines indicate
that after the introduction of the DTaP vaccine in 1992 and the Tdap
booster in 2005, there is a noticeable decline in pertussis cases,
suggesting that these interventions were effective in controlling the
spread of the disease.

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

There was a slow increase in the number of pertussis cases after the
introduction of the aP vaccine in 1992. This could be due to several
factors, including waning immunity over time, changes in the pathogen
itself, or variations in vaccination coverage. It’s possible that while
the aP vaccine was effective initially, its protection may diminish over
time, leading to increased susceptibility in the population.
Additionally, if vaccination rates were not high enough, it could have
allowed for outbreaks to occur. 1. More sensitive PCR-based testing, 2.
Vaccination hesistancy 3. Bacterial evolution (genetic changes in the
bacteria that may allow it to evade the immune response triggered by the
vaccine).

**N.B. Key Question for the field**:

<u>Why does aP induced protection wane faster than wP induced
protection? What is missing and how can we add it back?</u>

## CMI-PB

The CMI-PB project aims to help answer this big question by making data
about the immune response to Pertussis booster (PB) shots available.

The project website returns data via a JSON format API that we an read
with the help of the **jsonlite** package.

I can install this package with `install.package("jsonlite")`

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", simplifyVector = TRUE)

head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

There are 87 aP and 85 wP infancy vaccinated subjects in the dataset

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

There are 112 female and 60 male

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

## Side-note: working with dates

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
today()
```

    [1] "2026-12-04"

``` r
today() - mdy("01-12-2002")
```

    Time difference of 9092 days

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

``` r
library(lubridate)
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
subject$age <- today() - ymd(subject$year_of_birth)

wp <- subject |> filter(infancy_vac == "wP")
round( summary( time_length( wp$age, "years" ) ) )
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

Average age is 36

``` r
ap <- subject |> filter(infancy_vac == "aP")
round( summary( time_length( ap$age, "years" ) ) )
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

Average age is 29

``` r
t.test( time_length( ap$age, "years" ),
        time_length( wp$age, "years" ) )
```

        Welch Two Sample t-test

    data:  time_length(ap$age, "years") and time_length(wp$age, "years")
    t = -12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     -10.094058  -7.407351
    sample estimates:
    mean of x mean of y 
     28.81937  37.57008 

They are significantly different because the p-value \< 2.2e-16

> Q8. Determine the age of all individuals at time of boost?

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

``` r
age_at_boost
```

      [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481 35.84942 34.14921
      [9] 20.56400 34.56263 30.65845 34.56263 19.56194 23.61944 27.61944 29.56331
     [17] 36.69815 19.65777 22.73511 35.65777 33.65914 31.65777 25.73580 24.70089
     [25] 28.70089 33.73580 19.73443 34.73511 19.73443 28.73648 27.73443 19.81109
     [33] 26.77344 33.81246 25.77413 19.81109 18.85010 19.81109 31.81109 22.81177
     [41] 31.84942 19.84942 18.85010 18.85010 19.90691 18.85010 20.90897 19.04449
     [49] 20.04381 19.90691 19.90691 19.00616 19.00616 20.04381 20.04381 20.07940
     [57] 21.08145 20.07940 20.07940 20.07940 32.26557 25.90007 23.90144 25.90007
     [65] 28.91992 42.92129 47.07461 47.07461 29.07324 21.07324 21.07324 28.15058
     [73] 24.15058 24.15058 21.14990 21.14990 31.20876 26.20671 32.20808 27.20876
     [81] 26.20671 21.20739 20.26557 22.26420 19.32375 21.32238 19.32375 19.32375
     [89] 22.41752 20.41889 21.41821 19.47707 23.47707 20.47639 21.47570 19.47707
     [97] 35.90965 28.73648 22.68309 20.83231 18.83368 18.83368 27.68241 32.68172
    [105] 27.68241 25.68378 23.68241 26.73785 32.73648 24.73648 25.79603 25.79603
    [113] 25.79603 31.79466 19.83299 21.91102 27.90965 24.06297 23.90965 27.12115
    [121] 22.12183 23.12115 26.17933 22.17933 29.17728 29.23477 26.23682 28.29295
    [129] 31.29363 26.29432 24.35044 27.35113 25.40999 32.41068 27.56194 27.41136
    [137] 24.50650 22.56263 29.56057 21.69473 26.69678 31.90691 19.90691 23.90691
    [145] 20.90623 31.00616 23.00616 35.00616 32.00548 32.00548 31.04449 28.12047
    [153] 25.11978 26.11910 26.19302 22.19302 26.19302 23.19507 29.19370 27.32923
    [161] 30.32717 24.55852 30.55715 32.55852 30.55715 22.67488 26.67488 32.67625
    [169] 20.67625 31.75086 20.86516 36.06297

These are the ages of all of the individuals at the time of the boost.

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class19_files/figure-commonmark/unnamed-chunk-14-1.png)

``` r
x <- t.test(time_length( wp$age, "years" ),
       time_length( ap$age, "years" ))

x$p.value
```

    [1] 2.372101e-23

These groups are significantly different. It is obvious with the
histogram and the actual t test.

## Joining multiple tables

``` r
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE)

head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

To make sense of all this data and be able to ask questions that use
data from multiple database tables I need to “merge” or “join” the
`subject` and `specimen` tables together.

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
library(dplyr)
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age
    1 14947 days
    2 14947 days
    3 14947 days
    4 14947 days
    5 14947 days
    6 14947 days

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = T)

abdata <- inner_join(meta, titer)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    21

``` r
head(abdata)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           1          1                           -3
    3           1          1                           -3
    4           1          1                           -3
    5           1          1                           -3
    6           1          1                           -3
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             0         Blood     1          wP         Female
    5                             0         Blood     1          wP         Female
    6                             0         Blood     1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age isotype is_antigen_specific antigen        MFI MFI_normalised
    1 14947 days     IgE               FALSE   Total 1110.21154       2.493425
    2 14947 days     IgE               FALSE   Total 2708.91616       2.493425
    3 14947 days     IgG                TRUE      PT   68.56614       3.736992
    4 14947 days     IgG                TRUE     PRN  332.12718       2.602350
    5 14947 days     IgG                TRUE     FHA 1887.12263      34.050956
    6 14947 days     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection
    1 UG/ML                 2.096133
    2 IU/ML                29.170000
    3 IU/ML                 0.530000
    4 IU/ML                 6.205949
    5 IU/ML                 4.679535
    6 IU/ML                 2.816431

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

Above are how many entries we have for each isotype.

> Q. How many different antigens?

``` r
table(abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> Q. Make a quick boxplot of MFI_normalized vs. antigen

``` r
ggplot(abdata)+
  aes(MFI_normalised, antigen)+
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-22-1.png)

## Focus on IgG only

``` r
igg <- abdata |> filter(isotype == "IgG")
```

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q. Is there any obvious differences between aP and wP folks?

There is no clear difference at this level of detail for aP and wP

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-25-1.png)

What about over time - we can facet by `visit`:

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() + 
    xlim(c(0,45)) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 17 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-26-1.png)

FIM2/3, PT, FHA, and PRN appear to show changes in IgG antibody levels
over time. These are all components of the aP vaccine. The changes may
reflect the development and subsequent waning of vaccine-induced
antibody responses. Because immunity from the aP vaccine decreases over
time, booster vaccinations (Tdap) are needed to help restore protective
antibody levels. These changes suggest that antibody recognition of
specific vaccine antigens varies over time.

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("PT", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x=MFI_normalised, 
        y=antigen,
        col= infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow=2) 
```

![](Class19_files/figure-commonmark/unnamed-chunk-27-1.png)

I chose PT and OVA for my two specific antigens for analysis.

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of PT and why?

PT shows an increase in IgG antibody levels over time, particularly at
later visits. In contrast, OVA antibody levels remain relatively low and
stable throughout the visits because OVA is not a component of the
pertussis vaccine. Other pertussis antigens, such as FHA, PRN, and
FIM2/3, may follow a similar pattern to PT because they are also vaccine
components and can stimulate antigen-specific antibody responses
following vaccination or booster exposure

> Q17. Do you see any clear difference in aP vs. wP responses?

There are some differences in IgG antibody responses between the aP and
wP groups, but no dramatic separation between the two groups. Both
groups show changes in antibody levels against PT over time, while OVA
remains relatively low and stable.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_files/figure-commonmark/unnamed-chunk-28-1.png)

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

``` r
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm)

``` r
ggplot(ssrna) +
  aes(visit, tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ggplot(ssrna |>
         filter(planned_day_relative_to_boost < 100)) +
  aes(planned_day_relative_to_boost, tpm, group = subject_id,  col = infancy_vac) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-32-1.png)

Gene expression appears to peak approximately 7 days after the planned
booster vaccination. This suggests that the gene is most highly
expressed during the early immune response following vaccination.
Expression then generally decreases over time, although there is
considerable variation between individuals.

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

The patterns do not peak at the same time. Gene expression peaks
earlier, approximately 7 days after the booster, while antibody levels
increase later. This is because gene expression occurs as part of the
early immune response to vaccination, whereas antibody production
requires activation and differentiation of B cells into
antibody-producing plasma cells. Therefore, gene expression peaks before
antibody levels.
