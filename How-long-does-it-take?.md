Although most functions implemented in sensiPhy run considerably fast (less them 1 min), it is important to be aware that some functions might take a long time to run. This is more likely when analyzing models with a high number of species (>1000) or repetitions and when interacting two types of uncertainty. To keep track of the time while running functions, we recommend users to set the argument `“track = TRUE”` which prints a progress bar and give a good idea of how long the analysis will take before it finishes. Some examples of elapsed time are presented below for reference:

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
influ_phylm| 1000 |  ~ 43 sec 
 

