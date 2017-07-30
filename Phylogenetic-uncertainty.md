The `tree` method performs sensitivity analysis to estimate the influence of 
phylogenetic uncertainty on parameter estimates.

* Additional arguments:   
__n.tree:__ Number of times to repeat the analysis with n different trees picked
randomly in the multiPhylo file.

### 1. tree_phylm: `tree` method for phylogenetic linear regression
``` r
# Load data
data(alien)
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

### 2. tree_physig(): `tree` method for phylogenetic signal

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
