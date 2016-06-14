#### Sensitivity analysis for sampling size:

The `samp_phylm` performs analyses of sensitivity to species sampling by 
randomly removing species and detecting the effects on parameter estimates in 
a phylogenetic linear regression.

Additional arguments:
__breaks:__ A vector containing the percentages of species to remove.
__times:__ The number of times species are randomly deleted for each break.

```{r samp_analysis, echo=T, cache=T, warning=FALSE}
# run sampling effort analysis:
samp <- samp_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data,
                   track = F)

# You can change the number of repetitions and break intervals:
samp2 <- samp_phylm(log(mass) ~ log(gesta), phy = alien$phy[[1]], data = alien$data,
                    times = 100, breaks = c(0.1, 0.2, 0.3, 0.4), track = F)
# To check summary results:
summary(samp)
# Visual diagnostics
sensi_plot(samp2)
# You can specify which graph and parameter ("slope" or "intercept") will be printed: 
sensi_plot(samp2, graphs = 1)
sensi_plot(samp2, param = "intercept")
```