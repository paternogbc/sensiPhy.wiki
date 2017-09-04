## Sensitivity analysis for influential clades (Primates data):

The `clade` method can be used to estimate and test the influence of 
specific clades on parameter estimates.

### 1. clade_phylm(): Phylogenetic linear regression

* Additional arguments:   
__clade.col:__ The name of a column in the provided data frame with clades 
specification (a character vector with clade names).  
__n.species:__ Minimum number of species in the clade in order to include this
clade in the leave-one-out deletion analysis. Default is 5.    
__n.sim:__ The number of repetitions for the randomization test  


``` r
data(primates)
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

### 2. clade_physig(): Phylogenetic signal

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
