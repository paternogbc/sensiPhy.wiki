Although most functions implemented in sensiPhy are reasonably fast (runtime less them 1 min), it is important to be aware that some functions might take a long time to run. This is more likely when analyzing models with a high number of species (>1000) or number of repetitions, and also when interacting two types of uncertainties (e.g. functions: `tree_clade` and `tree_samp`). To keep track of the time while running functions, we recommend users to set the argument `“track = TRUE”` which prints a progress bar and gives a good idea of how long the analysis will take before it finishes. As an indication, some examples of elapsed time on a standard desktop computer [Linux, Intel i7, 2.7GHz, 12GB ram] are presented below:

**Analyses with single uncertainty**: `tree_phylm`

function | N species | N trees | time 
----|-----|-----|----
tree_phylm| 100 | 30 | ~ 2 sec 
tree_phylm| 100 | 100 | ~ 5 sec 

**Analyses with single uncertainty**: `clade_phylm`

function | N species | N sim | time 
----|-----|-----|----
clade_phylm| 100 | 100 | ~ 7 sec 
clade_phylm| 100 | 300 | ~ 31 sec 
clade_phylm| 100 | 500 | ~ 61 sec 

**Analyses with single uncertainty**: `samp_phylm`

function | N species | N sim | time 
----|-----|-----|----
samp_phylm| 100 | 100 | ~ 11 sec 
samp_phylm| 100 | 300 | ~ 25 sec 
samp_phylm| 100 | 500 | ~ 43 sec 
samp_phylm| 500 | 100 | ~ 22 sec 
samp_phylm| 1000 | 100 | ~ 35 sec 

**Analyses with single uncertainty**: `influ_phylm`

function | N species | time 
----|-----|-----
influ_phylm| 100 | ~ 4 sec 
influ_phylm| 500 |  ~ 43 sec 
influ_phylm| 1000 |  ~ 148 sec 
 

