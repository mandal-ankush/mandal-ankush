# Ankush Mandal

**Computational physicist · CFD and HPC software developer**

I develop finite-volume solvers and parallel software for complex flows, and run them on
supercomputers. I use them to study how planets and stars form, and how black holes shape
their galaxies. I am a postdoctoral researcher at the Leibniz Institute for Astrophysics
Potsdam (AIP).

[Website](https://ankush-mandal.github.io) ·
[Software case studies](https://ankush-mandal.github.io/methods.html) ·
[Publications](https://ankush-mandal.github.io/publications.html) ·
[LinkedIn](https://de.linkedin.com/in/ankush-mandal-201010139)

## Public code

| Project | What it does |
|---|---|
| [Poisson-Solvers](https://github.com/mandal-ankush/Poisson-Solvers) | Parallel 3D Poisson solvers in C and MPI: Runge–Kutta–Legendre relaxation and multigrid |
| [ParallelClumpFind](https://github.com/mandal-ankush/ParallelClumpFind) | Finds dense clumps in 3D data with C and MPI; same result for any number of processes |
| [ClumpAnalysis](https://github.com/mandal-ankush/ClumpAnalysis) | Measures the mass, turbulence, gravity and star formation rate of these clumps, in Python |
| [PLUTO self-gravity module](https://bitbucket.org/mankush/pluto-4.4-self-gravity-patch) | Cartesian self-gravity for the PLUTO code ([paper](https://doi.org/10.3847/1538-4365/aced0a)) |

## Private code

These are modules for the PLUTO code. A public release is planned once the ongoing projects
are complete. Until then, please [get in touch](https://ankush-mandal.github.io/contact.html)
if you would like to test or use one.

| Module | What it does |
|---|---|
| [Spectral–multigrid Poisson solver](https://github.com/mandal-ankush/Spectral-Multigrid-Solver) | Method and results, without the code: self-gravity on spherical and cylindrical grids, tested on up to 4,096 cores ([paper](https://doi.org/10.3847/1538-4365/ae7e7a)) |
| Non-ideal MHD | Ambipolar diffusion and the Hall effect |
| Boris-corrected HLLD solver | Riemann solver for strongly magnetized flows |
| Multifluid dust | Several dust species coupled to gas, with implicit solvers for stiff drag |
| Sink particles | Accreting particles for gravitational collapse below the grid scale |

## Tools

C, Python and MPI on Linux clusters with Slurm; also C++, Fortran, OpenMP and CUDA
