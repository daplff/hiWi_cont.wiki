Some parameters found in the global_2D module of the fortran code (listed by their fortran code names), that could potentially be interacted with by the C++ program.

## Physical properties 
* `rho0` - fluid density
* `viscos_val` - viscosity
* `vlx, vly` - domain/medium extent in x and y

## SPHYS specifics
### Physics/simulator
* `coef` - smoothing length coefficient (`h` = `dx`x`coef`), recommended value 1.2
* `dw_min_fric` -minimum depth for friction source term

_init Particles_
* `np` - init number of particles
* `np_b` - init number of bed particles
* `npv` - init number of virtual particles


* `distmin` - minimum distance between open boundary condition particles
* `tol` - newton raphson tolerance (in which part of the algortihm is N-R used?)
* `dt` - initial timestep
* `tmax` - end simulation time
* `hsm_b_max` - smoothing length for bottom particles
* `n0` - maximum number of particles/cell before crashing/aborting simulation
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
* `` -
