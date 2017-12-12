Install CRAN version (recommended):
``` r
install.packages("sensiPhy")
```

Install development version from github (for experienced users): 
``` r
devtools::install_github("paternogbc/sensiPhy")
```

Loading the package and data 
``` r
set.seed(1234)
library(sensiPhy)

### Loading data:
data(alien)
data(primates) # see ?alien & ?primates for details about the data.
```