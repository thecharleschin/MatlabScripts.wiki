Description of the Ribosome Binding Model


## Initial Ribosome Binding Model
Matlab file - [GillespieRibosome.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieRibosome.m)

### Model Description
A system contains some number of Genes. These genes are capable of bursting on and off according to rate constants kON and kOFF, respectively. When in the on state, mRNA is produced at rate alpha. mRNA will have ribosomes bind at rate kB from a large, shared pool of ribosomes. mRNA does not decay over the course of the simulation time (100 minutes). Ribosome leakage is incorporated as a small kUb rate where bound ribosomes unbind from the mRNA molecules.

## Steady State Ribosome Binding Model
Matlab file - [GillespieRibosomeSS.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieRibosomeSS.m)

Same as above, but the simulation is done at steady state. As such, tspan is much longer, and the beginning time points are removed from any analysis. mRNA decay is introduced in this model such that steady state can actually be reached. When an mRNA molecule decays the ribosomes which were bound are returned to the ribosome pool.


## Local Rebinding Steady State Ribosome Binding Model
Matlab file - [GillespieRibosomeSSRebind.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieRibosomeSSRebind.m)

Same as above, but the model includes a rebinding term where Ribosomes recently unbound from decayed mRNAs have a chance to rebind to local mRNA molecules. When an mRNA molecule decays, the ribosomes which were bound to that molecule are placed into a local pool. This local pool is unique to each individual gene, such that mRNA produced from a particular gene place ribosomes into their particular local pool. Ribosomes in the local pool have a chance of returning to the shared ribosome pool and a chance to rebind to another mRNA produced from the gene.