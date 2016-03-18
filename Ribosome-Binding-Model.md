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

##Local Ribosome with Bound Pool
Matlab file - [GillespieSingleBoundRPool.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieSingleBoundRPool.m)

A change from the previous model, such that ribosomes can occupy one of three pools, a global pool, a free pool (near ribosomes but not bound), and a bound pool. mRNA only affects the movement of ribosomes into the bound pool. protein production is a function of bound ribosomes.
### Note
This model does not show the effects desired (relationship between transcriptional and translational burst size)

## Local ribosome with only one bound ribosome pool
Matlab file - [GillespieSingleRebindPool.m](https://github.com/thecharleschin/MatlabScripts/blob/master/GillespieSingleRebindPool.m)

A simplification of the above model, where all the multigene functionality have been removed, and only a single gene bursts on and off. Additionally, Ribosomes occupy one of two states, an unbound, global state, and a bound state. The rate of entering the bound state is a function of the number of mRNA produced by the system. Additionally, the rate of protein production is a function of the bound ribosome population as well as the number of mRNA. The mRNA dependence also have a power relationship associated with it, as an attempt to increase in the relationship between the mRNA burst size and the protein burst size.
