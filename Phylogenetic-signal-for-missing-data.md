The function `miss.phylo.d` Calculates D statistic (Fritz & Purvis 2010), 
a measure of phylogenetic signal, for missing data. Missingness is recoded into
a binary variable (1=missing, 0=non missing). 

```{r miss.phylo , echo=T, cache=T, warning=FALSE}
# Load caper:
library(caper)
# Load data
data(alien)
knitr::kable(head(alien.data))
data <- alien.data
phy = alien.phy[[1]]

# Test phylogenetic signal for missing data:
homeNAsig <- miss.phylo.d(data, phy, binvar = homeRange)
print(homeNAsig)
plot(homeNAsig)

massNAsig <- miss.phylo.d(data, phy, binvar = adultMass)
print(massNAsig)
plot(massNAsig)
```
![](http://i.imgur.com/Qk2Xa5M.png)