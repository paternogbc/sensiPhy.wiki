## Background
The supplementary function `miss.phylo.d` tests if there is a phylogenetic signal in missing data, using the D framework developed in Fritz & Purvis (2010). A phylogenetic signal in missing data can bias comparative analyses, because it means that absence of data points is not independent of the phylogeny. This function can help alert users to this problem, suggesting that more balanced data collection would be required.

The function calculates D statistic for missing data.
Missingness is recoded into a binary variable (1 = missing, 0 = non missing). 

## Example:
``` r
library(sensiPhy)
#> Loading required package: ape
#> Loading required package: phylolm
#> Loading required package: ggplot2
# Load caper:
library(caper)
#> Loading required package: MASS
#> Loading required package: mvtnorm
# Load data
data(alien)
knitr::kable(head(alien.data))
```

|                           | family            |  adultMass|  gestaLen|  homeRange|    SD\_mass|  SD\_gesta|  SD\_range|
|---------------------------|:------------------|----------:|---------:|----------:|-----------:|----------:|----------:|
| Tachyglossus\_aculeatus   | Tachyglossidae    |   4020.767|    28.375|  0.9991117|  1218.29240|   4.199500|  0.7922419|
| Ornithorhynchus\_anatinus | Ornithorhynchidae |   1458.208|    15.000|  0.1120000|   180.81779|   2.160000|  0.0430000|
| Ondatra\_zibethicus       | Cricetidae        |   1135.014|    27.100|  0.0044500|   388.17479|   3.333300|  0.0000000|
| Mesocricetus\_auratus     | Cricetidae        |     97.125|    15.500|         NA|    12.52913|   0.496000|         NA|
| Castor\_canadensis        | Castoridae        |  18085.634|   110.000|         NA|  2875.61581|  13.090000|         NA|
| Myocastor\_coypus         | Myocastoridae     |   6135.768|   131.737|  0.0376000|   546.08335|   3.425162|  0.0156771|

``` r
data <- alien.data
phy = alien.phy[[1]]

# Test phylogenetic signal for missing data:
homeNAsig <- miss.phylo.d(data, phy, binvar = homeRange)
#> [1] "Percentage of missing data in traits:"
#>    family adultMass  gestaLen homeRange   SD_mass  SD_gesta  SD_range 
#>      0.00      2.13      9.57     44.68      2.13      9.57     44.68
print(homeNAsig)
#> 
#> Calculation of D statistic for the phylogenetic structure of a binary variable
#> 
#>   Data :  data
#>   Binary variable :  homeRange
#>   Counts of states:  0 = 52
#>                      1 = 42
#>   Phylogeny :  phy
#>   Number of permutations :  1000
#> 
#> Estimated D :  0.9375462
#> Probability of E(D) resulting from no (random) phylogenetic structure :  0.305
#> Probability of E(D) resulting from Brownian phylogenetic structure    :  0.001
plot(homeNAsig)
```

![](http://i.imgur.com/QD7JCZD.png)

``` r

massNAsig <- miss.phylo.d(data, phy, binvar = adultMass)
#> [1] "Percentage of missing data in traits:"
#>    family adultMass  gestaLen homeRange   SD_mass  SD_gesta  SD_range 
#>      0.00      2.13      9.57     44.68      2.13      9.57     44.68
print(massNAsig)
#> 
#> Calculation of D statistic for the phylogenetic structure of a binary variable
#> 
#>   Data :  data
#>   Binary variable :  adultMass
#>   Counts of states:  0 = 92
#>                      1 = 2
#>   Phylogeny :  phy
#>   Number of permutations :  1000
#> 
#> Estimated D :  0.9044767
#> Probability of E(D) resulting from no (random) phylogenetic structure :  0.381
#> Probability of E(D) resulting from Brownian phylogenetic structure    :  0.258
plot(massNAsig)
```

![](http://i.imgur.com/8uHV6yo.png)