# Analysis strategy
These are my suggestions for fitting the correlation functions. Of course, we don't need to all use the same scheme so long as the scheme is self-consistent/not ad-hoc.

## Prior setting

The priors for the ground state energy and wave function overlaps can be determined by the effective mass and effective wave function plots, respectively. 

1. **Ground state energy**: `(plateau_mean, 10 *plateau_sdev)`
2. **PS wave function overlaps**: `(0, 10 *plateau_mean)`
3. **SS wave function overlaps**: `(plateau_mean, plateau_mean)`

Notice that we only use `plateau_sdev` when determining the gs energy.

We will use the pion mass to set the priors for the excited state energy splittings. We use a log-normal prior such that the exponentiated prior is centered at `2 mpi` but extends down `1 mpi`. The pion mass can be estimated from the ensemble name, eg, 

```python
ensemble = 'a12m310'

hbar_c = 197.3269602 # MeV-fm
mpi_phys = float(ensemble[4:7]) # MeV
a_phys = float(ensemble[1:3]) / 100 # fm
mpi_latt = mpi_phys *a_phys / hbar_c # = 0.167...