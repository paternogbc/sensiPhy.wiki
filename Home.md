# sensiC    


An R package for sensitive analysis in comparative methods.
---

Considering the phylogenetic relationships among species is crucial when it comes to analyze distributions and traits. Phylogenetic comparative methods have thus become central in ecology and evolution analyses. However, like any model, comparative analyses are subject to uncertainty.
Sample size and quality of available data can strongly affect model estimates. Does the relationships still hold when the amount of available data changes? Are there any points that influence the regressions more than others? Phylogenies used in comparative methods also come with a degree uncertainty that should be accounted for. How does phylogenetic uncertainty affect model estimates in phylogenetic linear regressions? Finally, in analyses considering species characteristics, intraspecific variation is a source of variation rarely accounted for. How does intraspecific variation influence model results?
`sensiC` allows you evaluate the robustness of comparative analyses. The functions implemented in `sensiC` provide diagnostics for phylogenetic generalized least squares (pGLS) by various simulations methods: data removal, leave-one-out deletion, random sampling of phylogenies and data. A graphical output with several plots for model diagnostic is provided for each function in the package.