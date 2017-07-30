## Introduction to sensiPhy  
### Sensitivity Analysis for Comparative Methods

The __sensiPhy__ package provides simple functions to perform sensitivity analysis
in phylogenetic comparative methods. It uses several simulation methods to 
estimate the impact of different types of uncertainty on Phylogenetic comparative methods:  

(i) Species Sampling uncertainty (sample size; influential species and clades)  
(ii) Phylogenetic uncertainty    
(iii) Data uncertainty (intraspecific variation and measurement error)  

#### Functions for sensitivity analysis   

sensiPhy functions use a common syntax that combines the type of uncertainty and the type of analysis:  
* *xxx_phylm* (for linear regressions) 
* *xxx_phyglm* (for logistic regressions)
* *xxx_physig* (for phylogenetic signal) 

where "xxx" can be one of the 5 sensiPhy methods (see Figure below):   
 * **Species sampling uncertainty:** `influ`; `clade`; `samp`;  
 * **Phylogenetic uncertainty:** `tree`  
 * **Data uncertainty:** `intra`  

**sensiPhy** workflow & functions

![image](https://user-images.githubusercontent.com/9639481/28752952-354d11ce-752b-11e7-8ad9-20f96c57cdfe.png)


#### Additional functions  
 **Function** | Description  
----------- | ----------- | 
match_dataphy | Match data and phylogeny based on model formula | 
miss.phylo.d | Calculates the phylogenetic signal for missing data |

The following examples describes the basic usage of __sensiPhy__ functions. 

## Examples:

Loading the package and data 
``` r
set.seed(1234)
library(sensiPhy)

### Loading data:
data(alien)
data(primates) # see ?alien & ?primates for details about the data.
```

## 1.Sampling uncertainty

## 1.1 Sensitivity analysis for sampling size:

The `samp`method performs analyses of sensitivity to species sampling by 
randomly removing species and detecting the effects on parameter estimates.

* Additional arguments:   
__breaks:__ A vector containing the percentages of species to remove  
__n.sim:__ The number of times species are randomly deleted for each break  

### 1.1.1 samp_phylm: Phylogenetic Linear regression:

``` r
# run analysis:
samp <- samp_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                   data = alien$data, n.sim = 50)

# You can change the number of repetitions and break intervals:
samp2 <- samp_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]],
                    data = alien$data, n.sim = 100, breaks = c(0.1, 0.2, 0.3, 0.4))
# You can change the phylogenetic model:
samp3 <- samp_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                   data = alien$data, model = "kappa")

# Check results:
summary(samp)
# Visual diagnostics
sensi_plot(samp)
sensi_plot(samp2)

# You can specify which graph and parameter ("slope" or "intercept") to print: 
sensi_plot(samp2, graphs = 1)
sensi_plot(samp2, param = "intercept")
sensi_plot(samp2, graphs = 2, param = "slope")
```

`sensi_plot(samp)`  
![image](https://user-images.githubusercontent.com/9639481/28751940-5cd9c000-7514-11e7-9f1e-f5465afcee1b.png)

`sensi_plot(samp2, graphs = 1)`  
![image](https://user-images.githubusercontent.com/9639481/28751949-7532a144-7514-11e7-80cc-7f79d11448c1.png)

### 1.1.2 samp_physig: Phylogenetic signal (k or lambda):

* Additional arguments:   
  __trait.col:__ The name of a column in the provided data frame with trait to
be analyzed (e.g. "Body_mass").  
  __method:__ Method to compute phylogenetic signal: can be "K" or "lambda".

``` r
# Logtransform data
alien.data$logMass <- log(alien.data$adultMass) 

# Run sensitivity analysis:
samp <- samp_physig(trait.col = "logMass", data = alien.data, n.sim = 30, phy = alien.phy[[1]])
# You can change the method used to estimate signal:
samp2 <- samp_physig(trait.col = "logMass", data = alien.data, n.sim = 30,
                    phy = alien.phy[[1]], method = "lambda")

# Check results:
summary(samp)
# Visual diagnostics
sensi_plot(samp)
sensi_plot(samp2)
sensi_plot(samp, graphs = 1)
```

`sensi_plot(samp)`  
![image](https://user-images.githubusercontent.com/9639481/28752002-57349494-7515-11e7-8e75-c080d2f5f003.png)


## 1.2 Sensitivity analysis for influential species:

The `influ` method performs leave-one-out deletion analyis 
and detects influential species on parameter estimates.

### 1.2.1 influ_phylm(): Phylogenetic linear regression

``` r
# run analysis:
influ <- influ_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy[[1]], 
                     data = alien$data)
# To check summary results:
summary(influ)
# Most influential species
influ$influential.species
# Visual diagnostics
sensi_plot(influ)

# Check most influential species on the original regression plot:
sensi_plot(influ, graphs = 2)  
```


`sensi_plot(influ)`  
![image](https://user-images.githubusercontent.com/9639481/28752851-819f60b0-7529-11e7-8896-56e412bc9d0e.png)

`sensi_plot(influ, graphs = 2)`  
![image](https://user-images.githubusercontent.com/9639481/28752858-964fd9f4-7529-11e7-9aee-08841d6dea85.png)


### 1.2.2 influ_physig(): Phylogenetic signal

``` r
# Logtransform data
alien.data$logMass <- log(alien.data$adultMass) 
# Run sensitivity analysis:
influ <- influ_physig("logMass", data = alien.data, phy = alien.phy[[1]])
# You can change the method used to estimate signal:
influ2 <- influ_physig("logMass", data = alien.data, phy = alien.phy[[1]], method = "lambda")

# To check summary results:
summary(influ)
# Most influential speciesL
influ$influential.species
# Visual diagnostics
sensi_plot(influ)
sensi_plot(influ2)
# You can specify which graph to print: 
sensi_plot(influ, graphs = 1)
sensi_plot(influ2, graphs = 1)
```

`sensi_plot(influ)`  
![image](https://user-images.githubusercontent.com/9639481/28753232-7e01ffbe-7531-11e7-95d7-b7dbc078a00a.png)

`sensi_plot(influ, graphs = 1)`  
![image](https://user-images.githubusercontent.com/9639481/28753233-8f305f60-7531-11e7-9bf4-5cceee509fff.png)


## 1.3 Sensitivity analysis for influential clades (Primates data):
The `clade` method can be used to estimate and test the influence of 
specific clades on parameter estimates.


### 1.3.1 clade_phylm(): Phylogenetic linear regression

* Additional arguments:   
__clade.col:__ The name of a column in the provided data frame with clades 
specification (a character vector with clade names).  
__n.species:__ Minimum number of species in the clade in order to include this
clade in the leave-one-out deletion analysis. Default is 5.    
__n.sim:__ The number of repetition for the randomization test  


``` r
# run analysis:
clade <- clade_phylm(log(sexMaturity) ~ log(adultMass), phy = primates$phy[[1]],
                     data = primates$data, clade.col = "family")
# To check summary results and most influential clades:
summary(clade)
# Visual diagnostics for clade removal:
sensi_plot(clade, "Cercopithecidae")
sensi_plot(clade, "Cebidae")
```

`sensi_plot(clade, "Cercopithecidae")`  
![image](https://user-images.githubusercontent.com/9639481/28753196-7e941e18-7530-11e7-8a2c-e3d5ed1a79be.png)

`sensi_plot(clade, "Cebidae")`  
![image](https://user-images.githubusercontent.com/9639481/28753200-8fa6596e-7530-11e7-91d6-8a33ec428a70.png)

### 1.3.2 clade_physig(): Phylogenetic siganl

``` r
# Logtransform data
alien.data$logMass <- log(alien.data$adultMass) 
# Run sensitivity analysis:
clade <- clade_physig(trait.col = "logMass", data = alien.data, n.sim = 100,
                      phy = alien.phy[[1]], clade.col = "family", method = "K")
summary(clade)
sensi_plot(clade, "Bovidae")
sensi_plot(clade, "Sciuridae")
```

`sensi_plot(clade, "Bovidae")`
![image](https://user-images.githubusercontent.com/9639481/28753252-0d0b53d6-7532-11e7-9f7d-324a45592940.png)

`sensi_plot(clade, "Sciuridae")`
![image](https://user-images.githubusercontent.com/9639481/28753254-239e8b5e-7532-11e7-8202-64dc9f2f1eab.png)

## 2.Phylogenetic uncertainty:

The `tree` method performs sensitivity analysis for uncertainty in 
phylogenetic trees topology.

* Additional arguments:   
__n.tree:__ Number of times to repeat the analysis with n different trees picked
randomly in the multiPhylo file.

### 2.1 tree_phylm: `tree` method for phylogenetic linear regression
``` r
# This analysis needs a multiphylo file:
class(alien$phy)
alien$phy
# run PGLS accounting for phylogenetic uncertain:
tree <- tree_phylm(log(gestaLen) ~ log(adultMass), phy = alien$phy, 
                   data = alien$data, n.tree = 30)
# To check summary results:
summary(tree)
# Visual diagnostics
sensi_plot(tree)
```

`sensi_plot(tree)`  
![image](https://user-images.githubusercontent.com/9639481/28753276-9212cb0e-7532-11e7-9079-e4def194cccd.png)

### 2.1.2 tree_physig(): `tree` method for phylogenetic signal

``` r
# Load data:
data(alien)
# Logtransform data
alien.data$logMass <- log(alien.data$adultMass) 
# Run sensitivity analysis:
tree <- tree_physig(trait.col = "logMass", data = alien.data, phy = alien.phy)
summary(tree)
sensi_plot(tree)
sensi_plot(tree, graphs = 1)
sensi_plot(tree, graphs = 2)
```

`sensi_plot(tree)`  
![image](https://user-images.githubusercontent.com/9639481/28753310-3a721a20-7533-11e7-92ac-7fe90bece9e6.png)


## 3.Data uncertainty:

The function `intra_phylm` performs Phylogenetic linear regression evaluating
intraspecific variability. 


### 3.1 Sensitivity analysis for intraspecific variation and measurement error:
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
__n.intra:__ Number of times to repeat the analysis with n different trees picked
randomly in the multiPhylo file. If NULL, times = 2   

### 3.1.1 intra_phylm: Phylogenetic linear regression

``` r
# run PGLS accounting for intraspecific variation:
intra <- intra_phylm(gestaLen ~ adultMass, phy = alien$phy[[1]], 
                     data = alien$data, Vy = "SD_gesta", Vx = "SD_mass",
                     n.intra = 100, x.transf = log, y.transf = log)
# To check summary results:
summary(intra)
# Visual diagnostics
sensi_plot(intra)
```

`sensi_plot(intra)`  
![image](https://user-images.githubusercontent.com/9639481/28753303-15b82742-7533-11e7-85e9-aec0c73d2833.png)


### 3.1.1 intra_phylm: Phylogenetic linear regression

* Additional arguments:   
  __V__: Name of the column containing the standard deviation or the standard 
error of the trait variable. When information is not available for one taxon,
the value can be 0 or NA. 

``` r
data(alien)
# Run sensitivity analysis:
intra <- intra_physig(trait.col = "gestaLen", V = "SD_gesta" , data = alien.data, 
                      phy = alien.phy[[1]], n.intra = 100)
summary(intra)
sensi_plot(intra)
sensi_plot(intra, graphs = 1)
sensi_plot(intra, graphs = 2)
```

`sensi_plot(intra)`
![image](https://user-images.githubusercontent.com/9639481/28753573-8f05205c-7536-11e7-918f-7a0d2d009175.png)

