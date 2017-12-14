## Sensitivity analysis for sampling size:

The `samp` method performs analyses of sensitivity to species sampling by 
randomly removing species from the dataset and detecting the effects on parameter estimates.

### 1. samp_phylm: Phylogenetic Linear regression:

* Additional arguments:   
__breaks:__ A vector containing the percentages of species to remove  
__n.sim:__ The number of times species are randomly deleted for each break  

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
sensi_plot(samp3)

# You can specify which graph and parameter ("slope" or "intercept") to print: 
sensi_plot(samp2, graphs = 1)
sensi_plot(samp2, param = "intercept")
sensi_plot(samp2, graphs = 2, param = "estimate")
```

`sensi_plot(samp)`  
![image](https://user-images.githubusercontent.com/9639481/28751940-5cd9c000-7514-11e7-9f1e-f5465afcee1b.png)

`sensi_plot(samp2, graphs = 1)`  
![image](https://user-images.githubusercontent.com/9639481/28751949-7532a144-7514-11e7-80cc-7f79d11448c1.png)

### 2. samp_physig: Phylogenetic signal (k or lambda):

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

### 3. samp_continuous() and samp_discrete: Trait Evolution Continous and Discrete Characters
#### Continuous characters
``` r
# Load data:
data("primates")

# Model trait evolution
adultMass<-primates$data$adultMass
names(adultMass)<-rownames(primates$data)
samp_cont<-samp_continuous(data = adultMass,phy = primates$phy[[1]],
model = "OU",n.sim=25,breaks=seq(.05,.2,.05),n.cores = 2, track = TRUE)
# Print summary statistics for the transitions rates, aic-values and (if applicable) 
# optimisation parameter
summary(samp_cont)
# Visual diagnostics
sensi_plot(samp_cont)
```
`sensi_plot(samp_cont)`
![image](https://user-images.githubusercontent.com/6351295/33663133-043c15e8-da8f-11e7-9d39-f0125fdab2db.png)


#### Discrete characters
``` r
# Load data:
data("primates")

# Create a binary trait factor 
adultMass_binary<-ifelse(primates$data$adultMass > 7350, "big", "small")
adultMass_binary<-as.factor(as.factor(adultMass_binary))
names(adultMass_binary)<-rownames(primates$data)

# Model trait evolution
samp_binary <- samp_discrete(data = adultMass_binary,phy = primates$phy[[1]], n.sim=25,
    breaks = seq(.1,.3,.1),model = "ARD", transform = "lambda", n.cores = 2,
    track = TRUE)

# Print summary statistics for the transitions rates, aic-values and (if applicable) 
# optimisation parameter
summary(samp_binary)
# Visual diagnostics
sensi_plot(samp_binary)
```
`sensi_plot(samp_binary)`

![image](https://user-images.githubusercontent.com/9639481/33976217-77d8ea68-e0e7-11e7-98f2-2f5731908902.png)
