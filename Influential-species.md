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
