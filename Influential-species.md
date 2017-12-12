## Sensitivity analysis of influential species:

The `influ` method performs leave-one-out deletion analyis 
and detects influential species on parameter estimates.

### 1. influ_phylm(): Phylogenetic linear regression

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


### 2. influ_physig(): Phylogenetic signal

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


### 3. influ_continuous() and influ_discrete: Trait Evolution Continuous and Discrete Characters
#### Continuous characters
``` r
# Load data:
data("primates")
# Model trait evolution accounting for influential species
adultMass<-primates$data$adultMass
names(adultMass)<-rownames(primates$data)
# Model trait evolution accounting for influential species
influ_cont<-influ_continuous(data = adultMass,phy = primates$phy[[1]],
model = "OU",cutoff = 2,n.cores = 2,track = TRUE)
# Print summary statistics for the transitions rates, aic-values and (if applicable) 
# optimisation parameter
summary(influ_cont)
# Visual diagnostics
sensi_plot(influ_cont)
```
`sensi_plot(influ_cont)`
![image](https://user-images.githubusercontent.com/6351295/33662194-3d7d8fb6-da8b-11e7-9c03-3ea4fc160de4.png)

`# Plot only one graph:
sensi_plot(influ_cont,graphs="sigsq")`


Red vertical lines represent the mean value across all single-species deletions, blue lines represent the median. Different evolutionary models from `fitContinuous` can be used: `BM`,`OU`,
`EB`, `trend`, `lambda`, `kappa`, `delta` and `drift`.

#### Discrete characters

``` r
# Load data:
data("primates")

# Create a binary trait factor 
adultMass_binary<-ifelse(primates$data$adultMass > 7350, "big", "small")
adultMass_binary<-as.factor(as.factor(adultMass_binary))
names(adultMass_binary)<-rownames(primates$data)

# Model trait evolution accounting for influential species - symmetric model
influ_binary <- influ_discrete(data = adultMass_binary, phy = primates$phy[[1]],
model = "SYM", transform = "none", cutoff = 2, n.cores = 2, track = TRUE)

# Print summary statistics for the transition rates, aic-values and 
# (if applicable) optimisation parameter
summary(influ_binary)

# Visual diagnostics - in symmetrical model q12 and q21 are, as expected, 
# exactly the same 
sensi_plot(influ_binary)
```
`sensi_plot(influ_binary)`
![image](https://user-images.githubusercontent.com/6351295/33662104-eec09c42-da8a-11e7-9c28-f1cf8a34aeb9.png)

Different character models from `fitDiscrete` can be fit by changing the `model` argument.
These include `ER` (equal-rates), `SYM` (symmetric), `ARD` (all-rates-different) 
and `meristic` (stepwise fashion). Similarly, all transformations to the phylogenetic tree 
from `fitDiscrete` can be used: `none`, `EB`, `lambda`, `kappa` and `delta`.