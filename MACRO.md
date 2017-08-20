# MASH-MACRO

## Biting & EIR
* Because mosquitoes are not tracked individually (they exist as an integer value) we need to be able to calculate the EIR at any integer day t (in the future we must generalize to any real time t, perhaps based on some diurnal forcing; see the cosHaz functions developed by Bobby and Dave).
* After calculation of the EIR, the total bites is EIR * nHumans = totalEIR. Then, based on an individual's biting propensity (kappa?) we redistribute bites. 
    * ```nHumans = 5
      totalEIR = 50
      allKappas =  c(1,1.5,2,1,1.25)
      bitesOnHumans = table(sample(x = nHumans,size = totalEIR,replace = TRUE,prob = allKappas))```