# MASH-MACRO

## Biting & EIR
* Because mosquitoes are not tracked individually (they exist as an integer value) we need to be able to calculate the EIR at any integer day t (in the future we must generalize to any real time t, perhaps based on some diurnal forcing; see the cosHaz functions developed by Bobby and Dave).
* After calculation of the EIR, the total bites is EIR * nHumans = totalEIR. Then, based on an individual's biting propensity (kappa?) we redistribute bites. 
    * ```nHumans = 5
      totalEIR = 50
      allKappas =  c(1,1.5,2,1,1.25)
      bitesOnHumans = table(sample(x = nHumans,size = totalEIR,replace = TRUE,prob = allKappas))```
* But how to calculate EIR? For RM model (diff eqn formula) it should be equal to V*(frac infected mosy) = EIR.
    * Vectorial Capacity (V): <a href="https://www.codecogs.com/eqnedit.php?latex=V=\frac{ma^{2}e^{-gn}}{g}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?V=\frac{ma^{2}e^{-gn}}{g}" title="V=\frac{ma^{2}e^{-gn}}{g}" /></a>
    * Fraction of infected mosquitoes: <a href="https://www.codecogs.com/eqnedit.php?latex=\frac{c}{1&plus;a(\frac{c}{g})}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{c}{1&plus;a(\frac{c}{g})}" title="\frac{c}{1+a(\frac{c}{g})}" /></a> here c is the human to mosquito transmission efficiency.
    * Remember, EIR is just potentially infectious bites on a person/unit time. The FOI on a human would be b*EIR. Of course given an EIR, our "b" for the ABM is now a potentially complex formula given by the PATHOGEN model chosen by the user. In PfSI it matches up to this.

### Population Level Models and PfLOME
* To get PfLOME working with MACRO (ABM for humans, population model for mosquitoes), each human just needs to expose a vector `kappaStrains` or something giving the relative infectiousness of each strain to mosquito. From here we can go one of two ways:
    * Pathogen transmission as movement: from the pathogen side of things, they exist on a bipartite network. In this case the humans have `nHumans` nodes and the mosquitoes only have 1 node because its a population level model. THIS IDEA NEEDS MORE DEVELOPMENT.
    * As distribution over strains in mosquito reservoir: this method simple, if we have infectiousness to mosquitoes over all strains in human population, we then know the distribution of strains in mosquitoes EIP days later. Sample from this to redistribute to people. In this  case we will have an EIRi for each strain (basically take total EIR then multiply by vector of frequencies). From there use the sampling above to distribute bites.