The funcion `match_dataphy` combines phylogeny and data to ensure that tips in phylogeny match data
and that observations with missing values are removed.

> This function uses all variables provided in the 'formula' to match data and phylogeny. To avoid cropping the full dataset, 'match_dataphy' searches for NA values only on variables provided by formula. Missing values on other variables, not included in 'formula', will not be removed from data.

``` r
library(sensiPhy)
data(alien)

# Original dataset
alien.data
# original phylogeny
alien.phy
# Match data and phy based on model formula:
comp.data <- match_dataphy(gestaLen ~ homeRange, data = alien$data, alien$phy[[1]])
comp.data
# With a `multiphylo` tree:
comp.data2 <- match_dataphy(homeRange ~ homeRange, data = alien$data, alien$phy)
comp.data2
# Check combined data:
comp.data$data
# Check phy:
plot(comp.data$phy)
# See species dropped from phy or data:
comp.data$dropped

```
