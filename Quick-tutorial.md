
The sensiPhy package provides simple functions to perform sensitivity analysis in phylogenetic comparative methods. It uses several simulation methods to estimate the impact of different types of uncertainty on PGLS models: 
* (i) Sampling uncertainty (sample size; influential species and clades)  
* (ii) Phylogenetic uncertainty    
* (iii) Data uncertainty (intraspecific variation and measurement error)  

sensiPhy function use a common syntax that combines the type of uncertainty and the type of model: 
`uncertainty.type_phylm` (for linear regressions) or `uncertainty.type_phyglm` (for logistic regressions). Mandatory arguments of sensiPhy functions: `function(formula , data, phy, ...)`

The following code describes basic usage of the main `sensiPhy` functions. Examples for linear and logistic regressions. 

Loading the package and data 
```{r}
set.seed(12345)
library(sensiPhy)

### Loading data:
data(alien)
data(primates) # se ?alien & ?primates for details about the data.
```

## Sampling uncertainty:

#### Analysis of sensitivite to sampling size:
```{r samp_analysis, echo=T, cache=T, warning=FALSE}
# run sampling effort analysis:
samp <- samp_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data, track = F)

# You can change the number of repetitions and break intervals:
samp2 <- samp_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data,
                    times = 100, breaks = c(0.1, 0.2, 0.3), track = F)
# To check summary results:
summary(samp)
# Visual diagnostics
sensi_plot(samp2)
# You can specify which graph and parameter ("slope" or "intercept") will be printed: 
sensi_plot(samp2, graphs = 1)
sensi_plot(samp2, param = "intercept")
```

Output from `sensi_plot(samp2)`
![Imgur](http://i.imgur.com/eQbYlT5.png)

#### Analysis of sensitivite to influential species:

```{r influ_analysis, echo=T, cache=T, warning=FALSE}
# run analysis:
influ <- influ_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data, track = F)
# To check summary results:
summary(influ)
# Most influential speciesL
influ$influential.species
# Visual diagnostics
sensi_plot(influ)
```

Output from `sensi_plot(influ)`

#### Analysis of sensitivite to influential clades (Primates data):

```{r clade_analysis, echo=T, cache=T, warning=FALSE}
# run analysis:
clade <- clade_phylm(log(sexMaturity) ~ log(adultMass), phy = primates$phy[[1]], data = primates$data,
                     clade.col = "family", track = F)
# To check summary results and most influential clades:
summary(clade)
# Visual diagnostics for clade removal:
sensi_plot(clade, "Cercopithecidae")
sensi_plot(clade, "Cebidae")
```

Output from `sensi_plot(clade, "Cebidae")` 

