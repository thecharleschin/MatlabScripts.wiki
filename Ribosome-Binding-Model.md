Description of the Ribosome Binding Model


## Initial Ribosome Binding Model
Matlab file - [GillespieRibosome.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieRibosome.m)



## Steady State Ribosome Binding Model
Matlab file - [GillespieRibosomeSS.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieRibosomeSS.m)

Same as above, but the simulation is done at steady state. As such, tspan is much longer, and the beginning time points are removed from any analysis. 


## Local Rebinding Steady State Ribosome Binding Model
Matlab file - [GillespieRibosomeSSRebind.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieRibosomeSSRebind.m)

Same as above, but the model includes a rebinding term where Ribosomes recently unbound from decayed mRNAs have a chance to rebind to local mRNA molecules.