# Rainwater harvesting potential estimation with R
## rainwater package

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
You can load your own precipitation data. In this example we will use one of the package data frames for Palembang City, Indonesia.

```r
data(palembang)
head(Palembang)
```

