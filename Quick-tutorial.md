The __sensiPhy__ package provides simple functions to perform sensitivity analysis
in phylogenetic comparative methods. It uses several simulation methods to 
estimate the impact of different types of uncertainty on PGLS models:  

(i) Sampling uncertainty (sample size; influential species and clades)  
(ii) Phylogenetic uncertainty    
(iii) Data uncertainty (intraspecific variation and measurement error)  

sensiPhy functions use a common syntax that combines the type of uncertainty and the type of model: 
*uncertainty.type_phylm* (for linear regressions) or *uncertainty.type_phyglm* (for logistic regressions).   
Mandatory arguments of sensiPhy functions include: `function(formula , data, phy, ...)`

The following examples describes the basic usage of __sensiPhy__ functions. 

Loading the package and data 
```{r}
set.seed(12345)
library(sensiPhy)

### Loading data:
data(alien)
data(primates) # se ?alien & ?primates for details about the data.
```

## 1.Sampling uncertainty:

#### Sensitivity analysis for sampling size:

The `samp_phylm` function performs analyses of sensitivity to species sampling by 
randomly removing species and detecting the effects on parameter estimates in 
a phylogenetic linear regression.  

* Additional arguments:   
__breaks:__ A vector containing the percentages of species to remove  
__times:__ The number of times species are randomly deleted for each break  

```{r samp_analysis, echo=T, cache=T, warning=FALSE}
# run analysis:
samp <- samp_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                   data = alien$data)

# You can change the number of repetitions and break intervals:
samp2 <- samp_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                    data = alien$data, times = 100, breaks = c(0.1, 0.2, 0.3, 0.4))
# You can change the phylogenetic model:
samp <- samp_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                   data = alien$data, model = "kappa")

# Check results:
summary(samp)
# Visual diagnostics
sensi_plot(samp2)
# You can specify which graph and parameter ("slope" or "intercept") to print: 
sensi_plot(samp2, graphs = 1)
sensi_plot(samp2, param = "intercept")
```

Output from `sensi_plot(samp2)`  
![Imgur](http://i.imgur.com/4ic4TxJ.jpg)

#### Sensitivity analysis for influential species:

The function `influ_phylm` performs leave-one-out deletion analyis for 
phylogenetic linear regression, and detects influential species.

```{r influ_analysis, echo=T, cache=T, warning=FALSE}
# run analysis:
influ <- influ_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                     data = alien$data)
# To check summary results:
summary(influ)
# Most influential speciesL
influ$influential.species
# Visual diagnostics
sensi_plot(influ)
```

Output from `sensi_plot(influ)`  
![Imgur](http://i.imgur.com/nQ8UBGL.jpg)

#### Sensitivity analysis for influential clades (Primates data):
The function `clade_phylm` estimate the impact on model estimates of 
phylogenetic linear regression after removing clades from the analysis.

* Additional arguments:   
__clade.col:__ The name of a column in the provided data frame with clades 
specification (a character vector with clade names).  
__n.species:__ Minimum number of species in the clade in order to include this
clade in the leave-one-out deletion analyis. Default is 5.  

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
![clade](http://i.imgur.com/Z2deuUh.jpg)

## 2.Phylogenetic uncertainty:

The function `tree_phylm` performs Phylogenetic linear regression evaluating 
uncertainty in trees topology.

* Additional arguments:   
__times:__ Number of times to repeat the analysis with n different trees picked
randomly in the multiPhylo file. If NULL, times = 2

#### Sensitivity analysis for phylogenetic trees:
```{r tree_analysis, echo=T, cache=T, warning=FALSE}
# This analysis needs a multiphylo file:
class(alien$phy)
alien$phy
# run PGLS accounting for phylogenetic uncertain:
tree <- tree_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy, 
                   data = alien$data, times = 100)
# To check summary results:
summary(tree)
# Visual diagnostics
sensi_plot(tree)
```

Output from `sensi_plot(tree)`   
![tree](http://i.imgur.com/Wa1TnSL.jpg)

## 3.Data uncertainty:

The function `intra_phylm` performs Phylogenetic linear regression evaluating
intraspecific variability. 

* Additional arguments:   
__Vy:__ Name of the column containing the standard deviation or the standard 
error of the response variable. When information is not available for one taxon,
the value can be 0 or NA.  
__Vx:__ Name of the column containing the standard deviation or the standard 
error of the predictor variable. When information is not available for one taxon,
the value can be 0 or NA  
__x.transf:__ Transformation for the response variable (e.g. log or sqrt). Please 
use this argument instead of transforming data in the formula directly.  
__y.transf:__ Transformation for the predictor variable (e.g. log or sqrt). Please 
use this argument instead of transforming data in the formula directly.  
__distrib:__ A character string indicating which distribution to use to generate
a random value for the response and/or predictor variables. Default is normal
distribution: "normal" (function rnorm). Uniform distribution: "uniform" (runif)
Warning: we recommend to use normal distribution with Vx or Vy = standard 
deviation of the mean.      
__times:__ Number of times to repeat the analysis with n different trees picked
randomly in the multiPhylo file. If NULL, times = 2   

#### Sensitivity analysis for intraspecific variation and measurement error:
```{r intra_analysis, echo=T, cache=T, warning=FALSE}
# run PGLS accounting for intraspecific variation:
intra <- intra_phylm(gestaLen ~ adultMass, phy = alien$phy[[1]], 
                     data = alien$data, Vy = "SD_gesta", Vx = "SD_mass",
                     times = 500, x.transf = log, y.transf = log)
# To check summary results:
summary(intra)
# Visual diagnostics
sensi_plot(intra)
```

Output from `sensi_plot(intra)`   
![intra](http://i.imgur.com/VvzU2kC.jpg)
