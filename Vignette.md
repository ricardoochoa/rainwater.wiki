rainwater Vignette
================
Ricardo Ochoa, Socorro Roman, Emiliano Sosa

In this vignette we will assume that you have successfully installed the
*rainwater* package. If you have not, please visit the *rainwater*
[quick start guide](https://github.com/ricardoochoa/rainwater/wiki).

# Libraries

In the following examples, we will use the rainwater package and a few
additional packages for plotting (*ggplot2*) and for data processing
(*tidyr* and *dplyr*).

``` r
library(rainwater)
library(ggplot2)
library(tidyr)
```

## Data

You can load your own precipitation data. In this example we will use
one of the package data frames for Palembang City, Indonesia.

``` r
data(palembang)
```

The first lines of the *palembang* data frame looks like this:

| month | day | PRCP_mm | date       |
|------:|----:|--------:|:-----------|
|     1 |   1 |   0.000 | 2020-01-01 |
|     1 |   2 |   0.000 | 2020-01-02 |
|     1 |   3 |   1.016 | 2020-01-03 |
|     1 |   4 |   0.000 | 2020-01-04 |
|     1 |   5 |   7.874 | 2020-01-05 |
|     1 |   6 |   2.032 | 2020-01-06 |

Let’s explore the data. We will start with a plot of daily
precipitation.

``` r
ggplot(data = palembang, aes(x = date, y = PRCP_mm)) +
  geom_path(col = "darkcyan") +
  xlab(NULL) + ylab("precipitation [mm]") +
  labs(title = "Daily precipitation in Palembang, Indonesia", 
       caption = "Source: Data retrieved from NOAA Integrated Surface Station Database, 2020.")
```

![](Vignette_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

We can also make a monthly summary.

``` r
ggplot(data = aggregate(PRCP_mm~month, FUN = sum, data = palembang), 
       aes(x = month, y = PRCP_mm)) +
  geom_bar(fill = "darkcyan", stat = "identity") +
  xlab(NULL) + ylab("precipitation [mm]") +
  scale_x_continuous(breaks = 1:12, labels = month.abb) +
  labs(title = "Monthly precipitation in Palembang, Indonesia", 
       caption = "Source: Data retrieved from NOAA Integrated Surface Station Database, 2020.")
```

![](Vignette_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

## Evaluate the system potential

In this example, we will estimate the rainwater harvesting potential for
a housing unit in Palembang. We will consider that the catchment area is
80 square meters, that the water storage capacity is 1200 liters, and
that 15% of the water is lost during the filtration process (i.e. filter
coefficient is 0.85).

``` r
r <- rhp(p = palembang$PRCP_mm,     # mm
         users = 3.7,               # persons
         use = 150,                 # liters / person / day
         filter.coefficient = 0.85, # dimensionless
         area = 80,                 # square meters
         tank.size = 1200           # liters
         ) 
```

Summarize the results.

``` r
s <- summarize_rh(r, "2020")
```

Next, we will take a look at the graphical summary. As can be seen from
the plot, most of the water demand can be solved with rainwater.

``` r
temp <- 
  gather(data = s$monthly_summary[c("month", "supply", "demand")], 
         key = variable, 
         value = value,
         supply, demand)

ggplot(data=temp, aes(x = month, y = value, colour = variable)) +
  geom_path() +  geom_point() +
  xlab(NULL) + ylim(0, max(temp$value)) +
  scale_color_manual(values = c("black", "darkcyan"), name = "") +
  scale_x_continuous(breaks = 1:12, labels = month.abb) +
  ylab("water volume [L]") +
    labs(title = "Water demand vs rainwater supply", 
       caption = "Source: Data retrieved from NOAA Integrated Surface Station Database, 2020.")
```

![](Vignette_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

Next, we will print the percentage of the water demand can be covered
with rain:

``` r
s$rain_percentage
```

    ## [1] "43 %"

Now let’s find the total rainwater usage in liters in the given year:

``` r
s$rain_volume
```

    ## [1] "87,136  L/year"

Now we will repeat all calculations for different tank capacities. We
will try 600, 1000, 2000, 3000, and 4000 liters. For this calculation we
will use the *rho* function (rainwater harvesting optimization).

``` r
R <- rho(p = palembang$PRCP_mm, area = 100, tank.size = c(600, 1000, 2000, 3000, 4000, 5000, 6000))
S <- summarize_rh(R)
```

Please note that the *summarize_rh* function works with outputs from
*rhp* or *rho* as well. The difference is that that the output from
*rhp* is a list (including a monthly summary, an annual self-sufficiency
percentage, and an annual volume of rainwater); while the output from
*rho* is a data frame with the self-sufficiency percentage for each tank
size provided. The output from S looks like this:

| tank.size | supply | demand | percentage |
|----------:|-------:|-------:|-----------:|
|       600 |  54735 |  73200 |         75 |
|      1000 |  61468 |  73200 |         84 |
|      2000 |  69711 |  73200 |         95 |
|      3000 |  71968 |  73200 |         98 |
|      4000 |  72968 |  73200 |        100 |
|      5000 |  73200 |  73200 |        100 |
|      6000 |  73200 |  73200 |        100 |

As can be seen from the table, a tank with a capacity higher than 3000
liters results in nearly full self-sufficiency (\>98%). A tank with 6000
liters or higher capacity would result in increased costs with no
additional benefits.

Finally, we can plot the results to explain the optimal tank capacity.

``` r
ggplot(data = S, aes(x = tank.size, y = percentage)) +
  geom_line(colour = "darkcyan") +
  geom_point(colour = "darkcyan") + 
  xlab("tank capacity [L]") +
  ylab("self-sufficiency [%]") +
  labs(title = "Annual self-sufficiency vs tank capacity", 
       caption = "Source: Data retrieved from NOAA Integrated Surface Station Database, 2020.")
```

![](Vignette_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->
