# Rainwater harvesting potential estimation with R

This package was developed to assist in the planning and design stages of rain harvesting systems. Its objective is to serve as support in the technical analysis and basic calculations of rain harvesting systems.

# Installation
You can install the package via `devtools`. 
```r
# library(devtools)
# install_github("ricardoochoa/rainwater")
```

# Loading
Once the rainwater package is installed, just call the package.
```r
library(rainwater)
```

# Data
You can load your own precipitation data. In this example, we will use one of the package data frames for Palembang City, Indonesia.

```r
data(palembang)
head(Palembang)
```

Let’s explore the data:
```r
plot(x = palembang$date, y = palembang$PRCP_mm, 
     type ="l", main = "Precipitation in Palembang (2020)", 
     xlab = "", ylab = "Precipitation [mm]", col = "darkcyan") 
```




