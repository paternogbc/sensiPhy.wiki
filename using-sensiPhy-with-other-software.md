``` r
# 1. PGLS regression ----
### prepare dataset for caper pgls:
library(caper)
library(phytools)
library(phylolm)

# selected variables from dataset:
alien.data <- alien.data[c("gestaLen", "adultMass")]

# create variable with species names:
alien.data$sp <- rownames(alien.data)

# caper
# prepare comparative dataset:
comp.dat <- comparative.data(data = alien.data, phy = alien.phy[[1]], 
                             names.col = "sp")
# check comparative dataset:
print(comp.dat)

### Run PGLS analysis (full model)
# using caper
fit.caper <- pgls(log(gestaLen)~ log(adultMass), comp.dat, lambda="ML")
coef(fit.caper)

# using phylolm:
fit.3 <- phylolm(log(gestaLen)~ log(adultMass), comp.dat$data, comp.dat$phy, model = "lambda")
coef(fit.3)

### run sensitivity analysis with sensiPhy (influential species):
library(sensiPhy)
# run analysis:
influ <- influ_phylm(log(gestaLen) ~ log(adultMass), phy = comp.dat$phy, data = comp.dat$data)
# check full model estimates:
influ$full.model.estimates
# test for influential species:
summary(influ)

# 2. phylogenetic signal:-------------------------------------------------------
library(picante)
library(phytools)

### Estimate phylogenetic signal:
# using picante
phylosignal(log(comp.dat$data$adultMass), comp.dat$phy, reps = 1000)

# using phytools:
phytools::phylosig(x = log(comp.dat$data$adultMass), tree = comp.dat$phy, nsim = 1000,
                   method = "K", test = T)

### run sensitivity analysis with sensiPhy (influential species):
library(sensiPhy)
# Load data:
data(alien)
# Logtransform data
comp.dat$data$logMass <- log(comp.dat$data$adultMass) 
# Run sensitivity analysis:
influ <- influ_physig("logMass", data = comp.dat$data, phy = comp.dat$phy, method = "K")
# check full model estimates:
influ$full.data.estimates
# check for influential species:
summary(influ)
```