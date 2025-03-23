---
title: The RT Spyce class
---

The software in encapsulated in the `RTSpyce` that can be simply called as follows:

```python
foo = RTSpyce(r, theta)
```

Here `foo` is an instance of the `RTSpyce` class. The instance is initialised with the circumstellar grid.

The class contains several methods that allows you to independently perform all the operations presented in **Figure blabla**, to have more control on what to update when modelling an object:

```python
s, r_s, theta_s, idx_star = foo.intersections_with_grid(x, y, incl)

S_s, Kext_s = foo.interpolation_along_rays(r_s, theta_s, S, Kext)

dtau_s, tau_s = foo.tau_along_rays(s, Kext_s)

intensity_map = foo.integration_along_rays(dtau_s, tau_s, S_s, Kext_s, idx_star, I_star)
```

You can however call directly a master method that would directly sequentially perform all these tasks for you:

```python
intensity_map = foo.intensity_map(x, y, incl, S, Kext, I_star)
```

The following table summarises the different inputs/outputs (I/O) for the class:

| I/O | Description | Symbol | Data type (shape)
| ----------- | ----------- | ----------- | ----------- |
| I | x coordinate of the pixels | $`x`$ | 1D-ndarray ($`n`$)
| I | y coordinate of the pixels | $`y`$ | 1D-ndarray ($`n`$)
| I | radial coordinate of the vertices of the CS grid | $`r`$ | 1D-ndarray ($`n_r`$)
| I | co-latitude coordinate of the vertices of the CS grid | $`\Theta`$ | 1D-ndarray ($`n_\Theta`$)
| I | extinction coefficient at the vertices of the CS grid | $`\kappa_\nu^\mathrm{ext}`$ | 3D-ndarray ($`n_\nu, \, n_r, \, n_\Theta`$)
| I | source function at the vertices of the CS grid | $`S_\nu`$ | 3D-ndarray ($`n_\nu, \, n_r, \, n_\Theta`$)
| I | image plane inclination (deg) | $`i`$ | float
| I | stellar emerging intensity | $`I_{\nu, \, \mathrm{\star}}`$ | 1D-ndarray ($`n_\nu`$)
| O | specific intensity map | $`I_{\nu}`$ | 2D-ndarray ($`n_\nu, \, n`$)

## Some comments about the user inputs

### The circumstellar (CS) grid 

The CS grid uses the spherical coordinates system. The user must specify the radius $`r`$ and the co-latitude angle $`\Theta`$ of each vertices of the grid (see **Figure 1**). 

Currently, the software only accepts axis-symmetric grids (around the pole at $`\Theta = 0`$), with an equatorial symmetry (at $`\Theta = \frac{\pi}{2}`$). Consequently, you must provide a $`\Theta`$ vector that spans from $`\Theta = 0`$ to $`\Theta = \frac{\pi}{2}`$. Also note that the grid should start at the stellar surface, in the radial direction. The program will assume the fist value of $`r`$ to be the stellar radius. 

Also note that the software only accepts regular grids (not adaptive grids like quadtrees for instance). You can however sample each coordinate non-uniformly to fit your own needs, e.g logarithmically-spaced vertices for the radial direction. 

_Note: The choice of units is left to the user, and  must be consistent across all inputs. For example, if you choose to specify the radial distances of the CSE grid in stellar radius (which is a good idea by the way), do not forget to express the extinction coefficient $`\kappa_\nu^\mathrm{ext}`$ in $`R_\mathrm{\star}^{-1}`$ and the $x$ and $y$ pixels coordinates in $`R_\mathrm{\star}`$._

### Optical properties of the circumstellar matter

You must provide the source function $`S_\nu`$ and the extinction coefficient $`\kappa_\nu^\mathrm{ext}`$ for each vertices of the CS grid and each frequency. Along with the main `RTSpyce` class, we also provide two modules `gas` and `dust` to help you to compute the continuum source function and extinction coefficient for a wide variety of dust and gas.

### The image plane

The software only accepts two 1D-array array, for the $`x`$ and $`y`$ coordinate of each pixel, respectively. The reason of this is to be able to compute the specific intensity map of any pixel distribution **(link)**. Because of the axis-symmetric symmetry, only the inclination $`i`$ is required to define the orientation of image plane.

### The stellar intensity 

At its current state, the software only accept a single central spherical source that emits an isotropic radiation. The user must then only specify the stellar specific intensity $`I_{\nu, \mathrm{\star}}`$, for each frequency. The `planck` module implements the blackbody radiations $`B_\nu(T)`$ or $`B_\lambda(T)`$