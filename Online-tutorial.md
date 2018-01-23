## Introduction to sensiPhy  
The __sensiPhy__ package provides simple functions to perform sensitivity analyses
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
* *xxx_continuous* (for continuous trait evolution)
* *xxx_discrete* (for discrete trait evolution)

where "xxx" can be one of the 5 sensiPhy methods (see Figure below):   
 * **Species sampling uncertainty:** `influ`; `clade`; `samp`;  
 * **Phylogenetic uncertainty:** `tree`  
 * **Data uncertainty:** `intra`  

**sensiPhy** workflow & functions

![figure 1](https://user-images.githubusercontent.com/9639481/33969747-261ccaec-e0c3-11e7-828f-9131e1463d22.png)


#### Additional functions  
 **Function** | Description  
----------- | ----------- | 
[match_dataphy](https://github.com/paternogbc/sensiPhy/wiki/Combine-data-and-phylogeny) | Match data and phylogeny based on model formula | 
[miss.phylo.d](https://github.com/paternogbc/sensiPhy/wiki/Phylogenetic-signal-for-missing-data) | Calculates the phylogenetic signal for missing data |
[tree.bd](https://github.com/paternogbc/sensiPhy/wiki/Diversification-rate) | Tree diversification and speciation with phylogenetic uncertainty |

*** 

## Get started:
The following links provide a quick tutorial to **sensiPhy** functions and their basic usage.

  * [[Sampling uncertainty]]
    * [[Influential species]]
    * [[Influential clades]]
    * [[Sample size]]
  * [[Phylogenetic uncertainty]]
  * [[Data uncertainty]]
  * [[Interacting uncertainties]]

## Useful information:

  * [[How long does it take?]]
  * [[Using sensiPhy to analyse results from other packages]]