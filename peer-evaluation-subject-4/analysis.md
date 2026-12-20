Subject 4: Latency and capacity estimation for a network connection from
asymmetric measurements
================
Ruxandra Iliescu
2026-12-15

# Parsing the log file (liglab2)

``` r
log <- readLines("liglab2.log")
length(log)
```

    ## [1] 44413

``` r
pattern <- "^\\[([0-9.]+)\\] ([0-9]+) bytes from ([^ ]+) \\(([0-9.]+)\\): icmp_seq=[0-9]+ ttl=[0-9]+ time=([0-9.]+) ms$"
ok <- grepl(pattern, log)
sum(!ok)
```

    ## [1] 377

``` r
head(log[!ok])
```

    ## [1] "[1421761684.770828] 21 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60"
    ## [2] "[1421761706.146320] 9 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60" 
    ## [3] "[1421761748.647974] 9 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60" 
    ## [4] "[1421761788.500516] 9 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60" 
    ## [5] "[1421761805.331125] 18 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60"
    ## [6] "[1421761817.308839] 18 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60"

There are 377 lines which are not complete, but some may be usable if
they contain the `timestamp`, `message size`, and `time`.

``` r
incomplete <- log[!ok]
has_timestamp <- grepl("^\\[[0-9.]+\\]", incomplete)
has_size      <- grepl("[0-9]+ bytes", incomplete)
has_time      <- grepl("time=[0-9.]+ ms", incomplete)
usable <- incomplete[has_timestamp & has_size & has_time]
length(usable)
```

    ## [1] 0

``` r
head(usable)
```

    ## character(0)

An important field is missing, so these data points must be removed from
further analysis. We now have 44036 observations from the first dataset
(liglab2).

``` r
data <- log[ok]
length(data)
```

    ## [1] 44036

``` r
head(data)
```

    ## [1] "[1421761682.052172] 665 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60 time=22.5 ms" 
    ## [2] "[1421761682.277315] 1373 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60 time=21.2 ms"
    ## [3] "[1421761682.502054] 262 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60 time=21.2 ms" 
    ## [4] "[1421761682.729257] 1107 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60 time=23.3 ms"
    ## [5] "[1421761682.934648] 1128 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60 time=1.41 ms"
    ## [6] "[1421761683.160397] 489 bytes from lig-publig.imag.fr (129.88.11.7): icmp_seq=1 ttl=60 time=21.9 ms"

``` r
df <- data.frame(
  timestamp = as.numeric(sub(pattern, "\\1", data)),
  size      = as.integer(sub(pattern, "\\2", data)),
  time       = as.numeric(sub(pattern, "\\5", data))
)
```

Check that the head of the dataframe matches the lines printed by
`head(data)`

``` r
head(df)
```

    ##    timestamp size  time
    ## 1 1421761682  665 22.50
    ## 2 1421761682 1373 21.20
    ## 3 1421761683  262 21.20
    ## 4 1421761683 1107 23.30
    ## 5 1421761683 1128  1.41
    ## 6 1421761683  489 21.90

Check that `timestamp` is a floating-point value.

``` r
typeof(df$timestamp)
```

    ## [1] "double"

``` r
print(head(df$timestamp), digits = 16)
```

    ## [1] 1421761682.052172 1421761682.277315 1421761682.502054 1421761682.729257
    ## [5] 1421761682.934648 1421761683.160397

Add a readable date format as a new column in the dataframe.

``` r
df$date <- as.POSIXct(df$timestamp, origin = "1970-01-01", tz = "UTC")
head(df)
```

    ##    timestamp size  time                date
    ## 1 1421761682  665 22.50 2015-01-20 13:48:02
    ## 2 1421761682 1373 21.20 2015-01-20 13:48:02
    ## 3 1421761683  262 21.20 2015-01-20 13:48:02
    ## 4 1421761683 1107 23.30 2015-01-20 13:48:02
    ## 5 1421761683 1128  1.41 2015-01-20 13:48:02
    ## 6 1421761683  489 21.90 2015-01-20 13:48:03

# 1. Plot the time evolution of transmission time, if useful at different moments in time and/or on different time scales, in order to evaluate the temporal stability of the phenomenon. Can the variations be explained solely by message size?

``` r
range(df$date)
```

    ## [1] "2015-01-20 13:48:02 UTC" "2015-01-20 16:26:26 UTC"

``` r
diff(range(df$date))
```

    ## Time difference of 2.640219 hours

Create a helper function to plot any time window

``` r
library(ggplot2)
plot_window <- function(start, duration_s) {
  w <- subset(df, date >= start & date < start + duration_s)
  ggplot(w, aes(date, time)) +
    geom_point(size = 0.4, alpha = 0.5) +
    labs(x = "Timestamp", y = "Time (ms)")
}
```

Plot for the entire period. This is an example of a bad visualization
method :)

``` r
t0 <- min(df$date)
plot_window(t0, 9600)
```

![](analysis_files/figure-gfm/unnamed-chunk-12-1.png)<!-- -->

Plot for the first 10 minutes (not better). I want to try out two ideas:
group the observations and try to visualize them that way (+ some
descriptive statistics), and also visualize the observations on the log
scale, because there are big differences in the measured time, which
leads to that thick band of data points near 0 ms and some even going up
to 200+ ms.

``` r
plot_window(t0, 600)
```

![](analysis_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

In the log scale, equal ratios take equal space (e.g., the distance from
1 to 10 ms is the same as from 10 to 100 ms;
log(1)-log(10)=log(1/10)=log(10/100)=log(10)-log(100)).

``` r
plot_window(t0, 9600) + scale_y_log10()
```

![](analysis_files/figure-gfm/unnamed-chunk-14-1.png)<!-- -->

Visually, there seems to be temporal stability of the phenomenon, even
though the range of values of transmission time is large. Computing some
descriptive statistics of the dataset:

``` r
summary(df$time)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   1.000   1.270   1.440   5.137   2.310 276.000

So, the sample mean is the 86% quantile of the empirical distribution
(i.e., the probability that a data point is less than the sample mean is
86%).

``` r
sample_mean <- mean(df$time)
ecdf(df$time)(sample_mean)
```

    ## [1] 0.8626805

``` r
hist(df$time)
```

![](analysis_files/figure-gfm/unnamed-chunk-17-1.png)<!-- -->

``` r
range(df$size)
```

    ## [1]   24 2007

In the previous log-scale plot (timestamp on x-axis and transmission
time on y-axis), I claimed that the phenomenon might be temporally
stable. However, because many points overlap, I want to perform some
summaries by grouping observations at different time scales.

``` r
library(dplyr)
```

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

``` r
summarise_by <- function(bin_s) {
  df |>
    mutate(bin = as.POSIXct(floor(timestamp / bin_s) * bin_s,
                            origin = "1970-01-01", tz = "UTC")) |>
    group_by(bin) |>
    summarise(n = n(), p10 = quantile(time, 0.10), med = median(time),
              mean = mean(time), p90 = quantile(time, 0.90)) |>
    mutate(bin_s = bin_s)
}

plot_summary <- function(s) {
  ggplot(s, aes(bin)) +
    geom_ribbon(aes(ymin = p10, ymax = p90), fill = "grey80") +
    geom_line(aes(y = med, colour = "median")) +
    geom_line(aes(y = mean, colour = "mean")) +
    scale_y_log10() +
    labs(x = "Time (UTC)", y = "Transmission time (ms, log scale)", colour = NULL)
}
```

## 1-minute summary plot

``` r
plot_summary(summarise_by(60))
```

![](analysis_files/figure-gfm/unnamed-chunk-20-1.png)<!-- -->

## 5-minute summary plot

``` r
plot_summary(summarise_by(300))
```

![](analysis_files/figure-gfm/unnamed-chunk-21-1.png)<!-- -->

Based on these plots, the phenomenon no longer looks temporally stable
(i.e., there is small variability in transmission time across the time
series). The first plot (before any groupings) looked “temporally
stable” because the range of values of the transmission time did not
increase across the time series.

## Can the variations be explained solely by message size?

In order to check this, I am going to look at the transmission time
across the time series at constant size, for different sizes.

``` r
summary(df$size)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##      24     499     989    1000    1499    2007

``` r
hist(df$size)
```

![](analysis_files/figure-gfm/unnamed-chunk-23-1.png)<!-- -->

``` r
bands <- df |>
  mutate(band = case_when(between(size, 100, 150)   ~ "100-150 bytes",
                          between(size, 1000, 1050) ~ "1000-1050 bytes",
                          between(size, 1800, 1850) ~ "1800-1850 bytes")) |>
  filter(!is.na(band)) |>
  mutate(band = factor(band, levels = c("100-150 bytes", "1000-1050 bytes",
                                        "1800-1850 bytes")))

ggplot(bands, aes(date, time)) +
  geom_point(size = 0.5, alpha = 0.4) +
  facet_wrap(~ band, ncol = 1) +
  scale_y_log10() +
  labs(x = "Time (UTC)", y = "Transmission time (ms, log scale)")
```

![](analysis_files/figure-gfm/unnamed-chunk-24-1.png)<!-- -->

I checked only for 3 bins of message sizes, but even in this case, the
variability in transmission time cannot be solely explained by the
message size.

# 2. Plot the transmission time as a function of message size. You should observe a “disruption”, a size starting from which the variability changes qualitatively. Estimate this time graphically, in order to treat the two classes of message size separately.

``` r
p_size <- ggplot(df, aes(size, time)) +
  geom_point(size = 0.4, alpha = 0.1) +
  labs(x = "Message size (bytes)", y = "Transmission time (ms)")

p_size + coord_cartesian(ylim = c(0, quantile(df$time, 0.95)))
```

![](analysis_files/figure-gfm/unnamed-chunk-25-1.png)<!-- -->

``` r
p_size + scale_y_log10()
```

![](analysis_files/figure-gfm/unnamed-chunk-25-2.png)<!-- -->

IQR measures width of the middle 50% of pings: - up to 1480 bytes ~0.15
ms - above 1480 bytes ~0.20 ms

``` r
by_size <- df |>
  mutate(size_bin = 20 * floor(size / 20) + 10) |>  # put pings in 20-byte groups, labelled by midpoint
  group_by(size_bin) |>
  summarise(min = min(time), median = median(time),
            mean = mean(time), IQR = IQR(time))

ggplot(by_size, aes(size_bin, IQR)) +
  geom_point() +
  labs(x = "Message size (bytes)", y = "IQR of transmission time (ms)")
```

![](analysis_files/figure-gfm/unnamed-chunk-26-1.png)<!-- -->

95th percentile - up to 1480 bytes: 95% of pings are faster than ~20
ms - above 1480 bytes: 95% of pings are faster than ~60-80 ms

The standard deviation plot shows the typical distance from the mean,
including extremes.

``` r
by_size_tail <- df |>
  mutate(size_bin = 20 * floor(size / 20) + 10) |>
  group_by(size_bin) |>
  summarise(sd = sd(time), p95 = quantile(time, 0.95))

ggplot(by_size_tail, aes(size_bin, p95)) +
  geom_point() +
  labs(x = "Message size (bytes)", y = "95th percentile of transmission time (ms)")
```

![](analysis_files/figure-gfm/unnamed-chunk-27-1.png)<!-- -->

``` r
ggplot(by_size_tail, aes(size_bin, sd)) +
  geom_point() +
  labs(x = "Message size (bytes)", y = "Standard deviation (ms)")
```

![](analysis_files/figure-gfm/unnamed-chunk-27-2.png)<!-- -->

# 3. Perform a linear regression for each class and estimate the corresponding values of L and C. Superpose the result of this regression onto the preceding plot.
