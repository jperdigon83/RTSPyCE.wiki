---
title: The RTSPyCE class
---




The software in encapsulated in the `RTSpyce` that can be simply called as follows:

```python
foo = RTSpyce(r, theta)
```

Here `foo` is an instance of the `RTSpyce` class. The instance is initialised with the circumstellar (CS) grid.

The class contains several methods that allows you to independently perform independently each step of the [ray tracing algorithm](The-Ray-Tracing-Algorithm). This allows you to have more control on what to update when modelling an object:

```python
s, r_s, theta_s, idx_star = foo.intersections_with_grid(x, y, incl)

S_s, Kext_s = foo.interpolation_along_rays(r_s, theta_s, S, Kext)

dtau_s, tau_s = foo.tau_along_rays(s, Kext_s)

intensity_map = foo.integration_along_rays(dtau_s, tau_s, S_s, Kext_s, idx_star, I_star)
```

If you are not interested however in this level of control, you can instead directly call the following master method, that will directly sequentially perform all these tasks for you:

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

## Some additional information about the inputs

### The circumstellar grid 

- The CS grid uses the spherical coordinates system. The user must specify the radius $`r`$ and the co-latitude angle $`\Theta`$ for each vertices of the grid (see **Figure 1** of the [ray tracing algorithm](The-Ray-Tracing-Algorithm) page). 

- Currently, the software only accepts axis-symmetric grids (around the pole), with an equatorial symmetry. Consequently, you must provide a $`\Theta`$ vector that spans from $`\Theta = 0`$ to $`\Theta = \frac{\pi}{2}`$. 

- The grid should start at the stellar surface. The program will assume the fist value of $`r`$ to be the stellar radius. 

- The software only accepts regular grids (not adaptive grids like quadtrees for instance). You can however sample each coordinate non-uniformly to fit your own needs, e.g logarithmically-spaced vertices for the radial direction. 

_Note: The choice of units is left to the user and must be consistent across all inputs. For example, if you choose to specify the radial distances of the CS grid in solar radius (which is a good idea by the way), do not forget to express the extinction coefficient $`\kappa_\nu^\mathrm{ext}`$ in $`R_\mathrm{\odot}^{-1}`$ and the $x$ and $y$ pixels coordinates in $`R_\mathrm{\odot}`$, in order to obtain a specific intensity in S.I units._

### Physical properties of the circumstellar matter

- You must provide the source function $`S_\nu`$ and the extinction coefficient $`\kappa_\nu^\mathrm{ext}`$ for each vertices of the CS grid and each frequency $`\nu`$.

- Along with the main `RTSpyce` class, we also provide two modules, called `gas` and `dust`. The contains functions that will help you to compute the continuum source function and extinction coefficient for a wide variety of dust and gas. _**(Documentation to come)**_

### The image plane

- The software only accepts two 1D-array array, for the $`x`$ and $`y`$ coordinate of each pixel, respectively. The main reason for this is for you to be able to compute the specific intensity map of any pixel distribution. This becomes quite handy if you are interested in optimising the pixel sampling of your image plane (see the [pixel sampling](Pixel-Sampling) page)

- Because of the axis-symmetric symmetry, only the inclination $`i`$ is required to define the orientation of image plane.

- The axis-symmetry around the pole also induces a mirror symmetry of the image plane with respect to the $`y`$ axis. You should take advantage of this and only compute half of the image.

### The stellar intensity 

- At its current state, the software only accept a single central spherical source that emits an isotropic radiation. The user must then only specify the stellar specific intensity $`I_{\nu, \mathrm{\star}}`$, for each frequency. 

- The `planck` module implements the blackbody radiations $`B_\nu(T)`$ or $`B_\lambda(T)`$. We are also working on a `stellar_radiation` module for you to be able to use stellar atmosphere models. _**(The module is working but I'm not satisfied yet with its interface, so use it cautiously)**_