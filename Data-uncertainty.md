The `intra` method performs Sensitivity analysis for intraspecific variation and measurement error

### 1 intra_phylm(): `intra` method for phylogenetic linear regression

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


### 2 intra_physig(): `intra` method for phylogenetic signal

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

