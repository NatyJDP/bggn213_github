# Class 19: Pertussis Mini_Project
Nataly A. Galvis-Barrera

- [Background](#background)
- [Case numbers from the CDC](#case-numbers-from-the-cdc)
- [CMI-PB](#cmi-pb)
- [Side-Note: working with dates](#side-note-working-with-dates)
- [Joining multiple tables](#joining-multiple-tables)
- [Focus on IgG only](#focus-on-igg-only)

## Background

Pertussis (a. k. a. whooping cough) is a lung infection caused by the
bacteria *B. Pertussis*.

Anyone of any age can become infected but it is most dangerous for
infants under 1 year old.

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
```

``` r
baseplot <- ggplot(cdc)+
  aes(Year, Cases) +
  geom_line() +
  geom_vline(xintercept = 1946, color = "blue") 
  
baseplot
```

![](class19_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
baseplot +
  geom_vline(xintercept = 1995, color = "red")
```

![](class19_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

``` r
baseplot +
  geom_vline(xintercept = 1992, color = "red")+
  geom_vline(xintercept = 1978, color = "darkgreen", lty=2) +
  geom_vline(xintercept = 1998, color = "purple") + # my birthday
  geom_vline(xintercept = 2005, color = "orange")
```

![](class19_files/figure-commonmark/unnamed-chunk-5-1.png)

Reported pertussis cases were still relatively low in 1992. By the time
the Tdap booster was introduced in 2005, they had risen. Cases dropped
over the next two years and then started rising again.

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

After the acellular pertussis vaccine was introduced, reported cases
increased overall, with some years higher than others. The pertussis
field has several hypotheses for the resurgence of pertussis including
(in no particular order):

1.  more snesitive PCR-based testing,
2.  vaccination hesitancy,
3.  bacterial evolution (escape from vaccine immunity),
4.  **waning of immunity** in adolescents originally primed as infants
    with the newer aP vaccine as compared to the older wP vaccine.

**N.B. The key question for the field** <u>why does aP induced
protection wane faster than wP induced protection. What is missing and
how can we add it back?</u>

## CMI-PB

The CMI-PB project aims to help answer this big questio by making data
about the immune response to Pertussis booster (PB) shots available.

The project website returns data via a JSON format API that we can read
with the help of the **jsonlite** package.

I can install the package with `install.packages("jsonlite")`

``` r
library(jsonlite)
subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject",
                     simplifyVector = TRUE)
head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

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

## Side-Note: working with dates

``` r
library(lubridate)

today()
```

    [1] "2026-12-05"

``` r
today() - mdy("04-29-1998")
```

    Time difference of 10447 days

How old is Barry?

``` r
today() - dmy("22-06-1978")
```

    Time difference of 17698 days

``` r
time_length( today() - ymd("1998-04-29"),  "years")
```

    [1] 28.60233

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

``` r
library(dplyr)

subject$age <- today() - ymd(subject$year_of_birth)

ap <- subject |> filter(infancy_vac == "aP")
round(summary(time_length(ap$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

``` r
wp <- subject |> filter(infancy_vac == "wP")
round(summary(time_length(wp$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

The average age was about 38 years for the wP group and 29 years for the
aP group. It seems like the wP group was significantly older.

> Q8. Determine the age of all individuals at time of boost?

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

I calculated the age at the time of the booster for each subject. The
first six ages were 30.70, 51.07, 33.77, 28.66, 25.66, and 28.77 years.

> Q9. With the help of a faceted boxplot or histogram (see below):

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill = as.factor(infancy_vac)) +
  geom_histogram(show.legend = FALSE) +
  facet_wrap(vars(infancy_vac), nrow = 2) +
  xlab("Age in years")
```

![](class19_files/figure-commonmark/unnamed-chunk-16-1.png)

> … do you think these two groups are significantly different?

``` r
x <- t.test(time_length(wp$age, "years"),
            time_length(ap$age, "years"))
x$p.value
```

    [1] 2.372101e-23

The two age distributions overlap, but the wP group is generally older
and has a wider age range. The t-test confirms that the mean ages differ
a lot

## Joining multiple tables

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen",
                     simplifyVector = TRUE)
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
`subject` and `specimen`tables together.

``` r
library(dplyr)

meta <- inner_join(subject, specimen)

head(meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 14948 days           1
    2    1986-01-01    2016-09-12 2020_dataset 14948 days           2
    3    1986-01-01    2016-09-12 2020_dataset 14948 days           3
    4    1986-01-01    2016-09-12 2020_dataset 14948 days           4
    5    1986-01-01    2016-09-12 2020_dataset 14948 days           5
    6    1986-01-01    2016-09-12 2020_dataset 14948 days           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer",
                     simplifyVector = TRUE)
abdata <- inner_join(meta, titer)
dim(abdata)
```

    [1] 61956    21

``` r
head(abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 14948 days           1
    2    1986-01-01    2016-09-12 2020_dataset 14948 days           1
    3    1986-01-01    2016-09-12 2020_dataset 14948 days           1
    4    1986-01-01    2016-09-12 2020_dataset 14948 days           1
    5    1986-01-01    2016-09-12 2020_dataset 14948 days           1
    6    1986-01-01    2016-09-12 2020_dataset 14948 days           1
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                           -3                             0         Blood
    5                           -3                             0         Blood
    6                           -3                             0         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgE               FALSE   Total 1110.21154       2.493425 UG/ML
    2     1     IgE               FALSE   Total 2708.91616       2.493425 IU/ML
    3     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    4     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    5     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    6     1     IgE                TRUE     ACT    0.10000       1.000000 IU/ML
      lower_limit_of_detection
    1                 2.096133
    2                29.170000
    3                 0.530000
    4                 6.205949
    5                 4.679535
    6                 2.816431

> Q12. How many isotyptes are in the dataset?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q12. for submission

``` r
table(abdata$dataset)
```

    2020_dataset 2021_dataset 2022_dataset 2023_dataset 
           31520         8085         7301        15050 

The most recent dataset, 2023_dataset, has 15,050 rows. It has more rows
than the 2021 and 2022 datasets, and fewer than the 2020 dataset.

> Q. How many antigens are in the dataset?

``` r
table(abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> Q. Make a quick boxplot of MFI_normalized vs antigen

``` r
ggplot(abdata) +
  aes( MFI_normalised, antigen) +
  geom_boxplot() 
```

![](class19_files/figure-commonmark/unnamed-chunk-25-1.png)

## Focus on IgG only

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
igg <- abdata |>
  filter(isotype == "IgG")
```

``` r
ggplot(igg) +
  aes( MFI_normalised, antigen) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q. Is there any obvious difference between aP and wP folks?

``` r
ggplot(igg) +
  aes( MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-28-1.png)

There is no clear difference at this level of detail:

``` r
ggplot(igg) +
  aes( MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(infancy_vac), nrow=2)
```

![](class19_files/figure-commonmark/unnamed-chunk-29-1.png)

what about over time - we can facet by visit:

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes( MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow=2) +
  xlim(c(0,75))
```

![](class19_files/figure-commonmark/unnamed-chunk-30-1.png)

**Note:**IgG levels went up for FIM2/3, PT, FHA, PRN, DT, and TT because
they are all included in the booster. FIM2/3 showed the clearest
increase. OVA was the control, and its levels stayed about the same in
the first eight visits.

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like.

Below I picked a “control” antigen (“OVA”, that is not in our vaccines)
and a clear antigen of interest (“FIM2/3”, one of the key virulence
factors produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("OVA", "PT", "FIM2/3", "FHA")) |>
  ggplot() +
    aes( MFI_normalised, antigen, col=infancy_vac) +
    geom_boxplot() +
    xlim(c(0,45)) + 
    facet_wrap(vars(visit)) 
```

![](class19_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% 1:8) |>
  ggplot() +
  aes(x = MFI_normalised, y = antigen, col = infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](class19_files/figure-commonmark/unnamed-chunk-32-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

OVA levels stayed about the same. FIM2/3 IgG levels increased in both
groups, reached their highest median at visit 7, and started to drop at
visit 8. PT, FHA, and PRN also increased because they are part of the
Tdap booster.

> Q17. Do you see any clear difference in aP vs. wP responses?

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
  labs(title="IgG PT levels over time",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](class19_files/figure-commonmark/unnamed-chunk-33-1.png)

The aP and wP groups showed similar patterns for FIM2/3 and OVA. For PT,
both groups peaked around day 14, and the wP group generally had higher
IgG levels after the booster. Individual responses still overlapped.

> Q. Add a tren line with `geom_smooth()` for both aP and wP subjects?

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
    geom_smooth(infancy_vac) +
  labs(title="IgG PT levels over time",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
url <- "https://www.cmi-pb.org/api/v5_1/pbmc_gene_expression?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE)
ssrna <- inner_join(rna, meta)
```

``` r
ggplot(ssrna) +
  aes(visit, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](class19_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
  aes(planned_day_relative_to_boost, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](class19_files/figure-commonmark/unnamed-chunk-37-1.png)

IGHG1 expression peaked around day 7 after the booster and dropped by
day 14.

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

IGHG1 expression peaked first, around day 7 after the booster. IgG
levels against PT peaked around day 14. Antibodies take time to build up
in the blood and can stay elevated after RNA levels drop.
