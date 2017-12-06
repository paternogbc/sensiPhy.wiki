## Background
The funcion `tree_bd`estimates diversification and speciation rates evaluating uncertainty in tree topology.
It estimates net diversification rate using \code{\link[geiger]{bd.ms}} (Magallon and Sanderson (2000) method) 
or speciation rate using \code{\link[geiger]{bd.km}} (Kendall-Moran method) for `n` trees, randomly picked from a `multiPhylo` file.


## Examples:
### 1. To estimate diversification rate with Magallon and Sanderson method
``` r
library(sensiPhy)
# Load data:
data("primates")
# Run analysis
fit.ms <- tree_bd(phy = primates.phy, n.tree = 30, method = "ms")
# Check results
knitr::kable(summary(fit.ms))
# Plot data
sensi_plot(fit.ms)
```
![image](https://user-images.githubusercontent.com/6351295/33658219-2ea70e86-da7c-11e7-98d3-39a519933003.png)

### 2. To estimate speciation rate Kendall-Moran method
``` r
# Load data:
data("primates")
# Run analysis
fit.km <- tree_bd(phy = primates.phy, n.tree = 30, method = "km")
# Check results
knitr::kable(summary(fit.km))
# Plot data
sensi_plot(fit.km)
```


