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

### 3. tree_continuous() and tree_discrete: `tree` method for trait evolution of continous and discrete characters
#### Continuous characters

``` r
# Load data:
data("primates")
# Model trait evolution accounting for phylogenetic uncertainty
adultMass<-primates$data$adultMass
names(adultMass)<-rownames(primates$data)
tree_cont<-tree_continuous(data = adultMass,phy = primates$phy,
model = "OU",n.tree=30,n.cores = 2,track = TRUE)
# Print summary statistics for the transitions rates, aic-values and (if applicable) 
# optimisation parameter
summary(tree_cont)
## Visual diagnostics
sensi_plot(tree_cont,graphs="sigsq")
sensi_plot(tree_cont,graphs="optpar")
```
`sensi_plot(tree_cont)`
![image](https://user-images.githubusercontent.com/6351295/33663813-b8e5d34c-da91-11e7-92ba-86106360b602.png)

#### Discrete characters
``` r
# Load data:
data("primates")
# Create a binary trait factor 
adultMass_binary<-ifelse(primates$data$adultMass > 7350, "big", "small")
adultMass_binary<-as.factor(as.factor(adultMass_binary))
names(adultMass_binary)<-rownames(primates$data)
# Model trait evolution accounting for phylogenetic uncertainty
tree_binary<-tree_discrete(data = adultMass_binary,phy = primates$phy,
model = "ARD",transform = "none",n.tree = 30,n.cores = 2,track = TRUE)
# Print summary statistics for the transitions rates, aic-values and (if applicable) 
# optimisation parameter
summary(tree_binary)
## Visual diagnostics
sensi_plot(tree_binary,graphs="q12")
sensi_plot(tree_binary,graphs="q21")
```
`sensi_plot(tree_binary)`
![image](https://user-images.githubusercontent.com/6351295/33664732-f08e07d0-da94-11e7-94a3-08daf268a8a1.png)

``` r
# Use a different evolutionary model or transformation (e.g. Pagel's lambda)
tree_binary_lambda<-tree_discrete(data = adultMass_binary,phy = primates$phy,
model = "SYM",transform = "lambda",n.tree = 30,n.cores = 2,track = TRUE)
summary(tree_binary_lambda)
```
`sensi_plot(tree_binary_lambda)`
![image](https://user-images.githubusercontent.com/6351295/33664877-673ce798-da95-11e7-9e66-fe10f9fb701a.png)