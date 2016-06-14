
The sensiPhy package provides simple functions to perform sensitivity analysis in phylogenetic comparative methods. It uses several simulation methods to estimate the impact of different types of uncertainty on PGLS models: 
* (i) Sampling uncertainty (sample size; influential species and clades)  
* (ii) Phylogenetic uncertainty    
* (iii) Data uncertainty (intraspecific variation and measurement error)  

sensiPhy function use a common syntax that combines the type of uncertainty and the type of model: 
`uncertainty.type_phylm` (for linear regressions) or `uncertainty.type_phyglm` (for logistic regressions). 
Mandatory arguments of sensiPhy functions include: `function(formula , data, phy, ...)`

The following examples describes the basic usage of `sensiPhy` functions. 

Loading the package and data 
```{r}
set.seed(12345)
library(sensiPhy)

### Loading data:
data(alien)
data(primates) # se ?alien & ?primates for details about the data.
```

## 1.Sampling uncertainty:

#### Analysis of sensitivite to sampling size:
```{r samp_analysis, echo=T, cache=T, warning=FALSE}
# run sampling effort analysis:
samp <- samp_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data,
                   track = F)

# You can change the number of repetitions and break intervals:
samp2 <- samp_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data,
                    times = 100, breaks = c(0.1, 0.2, 0.3, 0.4), track = F)
# To check summary results:
summary(samp)
# Visual diagnostics
sensi_plot(samp2)
# You can specify which graph and parameter ("slope" or "intercept") will be printed: 
sensi_plot(samp2, graphs = 1)
sensi_plot(samp2, param = "intercept")
```

Output from `sensi_plot(samp2)`
![Imgur](http://i.imgur.com/F7Ar991.jpg)

#### Analysis of sensitivite to influential species:

```{r influ_analysis, echo=T, cache=T, warning=FALSE}
# run analysis:
influ <- influ_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], 
                     data = alien$data, track = F)
# To check summary results:
summary(influ)
# Most influential speciesL
influ$influential.species
# Visual diagnostics
sensi_plot(influ)
```

Output from `sensi_plot(influ)`
![Imgur](http://i.imgur.com/IGYGu0I.jpg)

#### Analysis of sensitivite to influential clades (Primates data):

```{r clade_analysis, echo=T, cache=T, warning=FALSE}
# run analysis:
clade <- clade_phylm(log(sexMaturity) ~ log(adultMass), phy = primates$phy[[1]],
                     data = primates$data, clade.col = "family", track = F)
# To check summary results and most influential clades:
summary(clade)
# Visual diagnostics for clade removal:
sensi_plot(clade, "Cercopithecidae")
sensi_plot(clade, "Cebidae")
```

Output from `sensi_plot(clade, "Cebidae")` 
![Imgur](http://i.imgur.com/OzNJaur.jpg)

## 2.Phylogenetic uncertainty:

#### Analysis of sensitivite to phylogenetic trees:
```{r tree_analysis, echo=T, cache=T, warning=FALSE}
# This analysis needs a multiphylo file:
class(alien$phy)
alien$phy
# run PGLS accounting for phylogenetic uncertain:
tree <- tree_phylm(log(mass) ~ log(gesta), phy = alien$phy, data = alien$data,
                   times = 100, track = F)
# To check summary results:
summary(tree)
# Visual diagnostics
sensi_plot(tree)
```
Output from `sensi_plot(tree)` 
![Imgur](http://i.imgur.com/cDhpvpA.jpg)

## 3.Data uncertainty:

#### Analysis of sensitivite to intraspecific variation and measurement error:
```{r intra_analysis, echo=T, cache=T, warning=FALSE}
# run PGLS accounting for intraspecific variation:
intra <- intra_phylm(mass ~ gesta, phy = alien$phy[[1]], data = alien$data,
                Vy = "SD_mass", Vx = "SD_gesta", times = 100, track = F)

# To check summary results:
summary(intra)
# Visual diagnostics
sensi_plot(intra)
```
Output from `sensi_plot(intra)` 
![Imgur](http://i.imgur.com/8DHZxRx.jpg)
