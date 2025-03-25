---
title: Pixel Sampling
---



















Eventually, you might want to compute physical observables from the intensity maps and, in general, these physical observables rely on the spatial integration of these maps. The integral of a function $`f(x, y)`$ of the $`(x, \, y)`$ plane can usually be approximated with the following mid-point rule,

```math
\int f(x,y) \, dx \, dy \approx \sum\limits_{i = 1}^{n} f(x_i, y_i) \, \Delta \mathcal{S}_i,
```

with $`\Delta \mathcal{S}_i`$, the surface of the $`i^\mathrm{th}`$ pixel, in which we assume the function $`f(x,y)`$ to be constant. In order for this formulation to be accurate, we then want this assumption to be valid for each pixel of the image. The problem that then arises is that your pixel map needs to resolve simultaneously the star and all the regions of the circumstellar environment.

While the Cartesian geometry with uniform square pixels is nice to visualise things, it is often not adapted for performing such integrals of the image plane. You will indeed need in general a huge number of pixels to resolve every part of your image. As you can see in the [Quick start tutorial](Quick-Start-Tutorial), the cartesian images we produced do not resolve the star and if we were to evaluate the flux in these images, we would miss the associated stellar contribution. If we want to resolve all the parts of the image while keeping the number of pixels reasonable, we then have to rely on non-uniform pixel sampling of the image plane.

## Simple non-uniform pixel samplings (non-adaptive grids)

There are simple non uniform pixel samplings that can be used to fully resolve all components of your object. The most natural one is probably the polar pixel sampling (middle panel in **Figure 1**). It has the advantage of automatically increasing the resolution next to the centre of the image, where the star is. It is also usually there that the variations of specific intensity are the largest. Another example of simple non-uniform pixel sampling is the one based on elliptic geometry (right panel in **Figure 1**). This geometry is also convenient for resolving the inner rim of an inclined circumstellar disc. 

![image_geometry](uploads/9a3043a183e6b7e6b9b181a6a24d4759/image_geometry.png)
**Figure 1.** _Examples of different pixel samplings, (left) cartesian, (middle) polar, (right) elliptic._ 

The `RTSpyce` class requires you to provide the $`(x, \, y)`$ cartesian coordinates for each pixel. If we use a different non-uniform coordinate system $`(u, \, v)`$ to sample our image plane, we then need to provide $`(x(u, \, v), \,  y(u, \, v))`$. The surface of each pixel $`\Delta \mathcal{S}`$ is also required for the estimation of the integral, as shown in the equation above. For the polar geometry (middle panel of **Figure 2**), we have 

```math
x = u \, \cos(v), \quad y = u \, \sin(v), \quad \Delta \mathcal{S} = u \, \Delta u \, \Delta v.
```

For the elliptic geometry (right panel of **Figure 2**), 

```math
x = a \, \cosh(u) \, \cos(v), \quad y = a \, \sinh(u) \, \sin(v), \quad \Delta \mathcal{S} = a^2 \left( \sinh^2(u) + \sin^2(v) \right) \Delta u \, \Delta v.
```

![pixel_geometry](uploads/af5f29a4978e9e88e29380061bd65d11/pixel_geometry.png)
**Figure 2.** _Pixel geometry in Cartesian (left), Polar (middle) and Elliptic (right) sampling._

### Example 

We are going to make polar images of the simple disc model from the [Quick Start Tutorial](Quick-Start-Tutorial). Once the `RTSpyce` class has been initialised, we can create images with different geometries. 
We first compute an inclined $`(n, n)`$ cartesian image, with a field of view $`L = 10 \, r_\mathrm{in}`$:

```python
n = 128
n_half = int(0.5*n)

L = 10*r_in
dx = L/n
incl = 60.  # in degrees
    
x = np.linspace(0.5*dx, 0.5*(L-dx), n_half)  # We only consider x > 0
y = np.linspace(-0.5*(L-dx), 0.5*(L-dx), n)
x, y = np.meshgrid(x, y, indexing="ij")
x = np.ravel(x)
y = np.ravel(y)

cartesian_map = foo.intensity_map(x, y, incl, S, Kext, I_star)
cartesian_map = cartesian_map.reshape(nnu, n_half, n)
cartesian_map = np.concatenate((cartesian_map[:, ::-1, :], cartesian_map), axis=1)
```

We then compute a polar image, with a similar field of view (we set the maximal polar radius $`u_\mathrm{max} = 5 \, r_\mathrm{in}`$). We sample the radial coordinate $`u`$ in a non-uniform way, to resolve all the structures that are present in our image: we use one pixel of size $\Delta u = R_\mathrm{\star}$ to sample our central star. Then we sample logarithmically the radial edges of the pixels to resolve both the inner cavity and the disc. We arbitrarily choose to split evenly the number of points between the disc and the star plus the inner cavity. We sample uniformly the angular coordinate $v$, and make use of the mirror symmetry again to only compute half of the image.

```python
n = 128
L = 5*r_in
n_half = int(n/2)

u_w_1 = np.linspace(0., r_star, 2, endpoint=False)
u_w_2 = np.logspace(mt.log10(r_star), mt.log10(r_in), n_half-2, endpoint=False)
u_w_3 = np.logspace(mt.log10(r_in), mt.log10(L), n_half+1)
u_w = np.concatenate((u_w_1, u_w_2, u_w_3))
u = 0.5 * (u_w[1:] + u_w[:-1])

v_w = np.linspace(-0.5*mt.pi, 0.5*mt.pi, n_half+1) # We only consider x > 0
v = 0.5 * (v_w[1:] + v_w[:-1])
    
x = u[:, None] * np.cos(v[None, :])
y = u[:, None] * np.sin(v[None, :])
    
x = np.ravel(x)
y = np.ravel(y)
    
polar_map = foo.intensity_map(x, y, incl, S, Kext, I_star)
polar_map = polar_map.reshape(nnu, n, n_half)
polar_map = np.concatenate((polar_map, polar_map[:, :, ::-1]), axis=2)
```

For the elliptic sampling, we set the focal point $`a`$ to $r_in$. We sample the $`u`$ coordinate linearly to a value $`u_\mathrm{out}`$ that corresponds to the largest ellipse that can be fit in the field of view $`L`$

```python
u_out = mt.acosh(L/r_in)
u_w = np.linspace(0., u_out, n+1)
u = 0.5 * (u_w[1:] + u_w[:-1])
    
v_w = np.linspace(-0.5*mt.pi, 0.5*mt.pi, n_half+1) # We only consider x > 0
v = 0.5 * (v_w[1:] + v_w[:-1])

x = r_in * np.cosh(u[:, None]) * np.cos(v[None, :])
y = r_in * np.sinh(u[:, None]) * np.sin(v[None, :])
    
x = np.ravel(x)
y = np.ravel(y)

elliptic_map = foo.intensity_map(x, y, incl, S, Kext, I_star)
elliptic_map = elliptic_map.reshape(nnu, n, n_half)
elliptic_map = np.concatenate((elliptic_map, elliptic_map[:, :, ::-1]), axis=2)
```

We plot the three images, at $`\lambda = 10 \, \mathrm{\mu m}`$ (**Figure 3**),

```python
fig, ax = plt.subplots(1, 3, figsize=(15., 5.), layout="constrained")
    
fontsize = 20
cmap = "afmhot"
origin = "lower"
aspect = "equal"
vmin = 1e-30
vmax = 1e-8
    
fig.suptitle(r"$\lambda = {wave:.0e} \, m, \, \tau = {tau:.0e}$".format(wave=wave[1], tau=tau[1]), fontsize=fontsize)
    
ax[0].set_title(r"$\text{Cartesian}$", fontsize=fontsize)	
im1 = ax[0].imshow(cartesian_map[1].T, origin=origin, cmap=cmap, norm=LogNorm(vmin=vmin, vmax=vmax, clip=True), aspect=aspect)
ax[0].set_xlabel(r"$x$", fontsize=fontsize)
ax[0].set_ylabel(r"$y$", fontsize=fontsize)

ax[1].set_title(r"$\text{Polar}$", fontsize=fontsize)	
ax[1].imshow(polar_map[1].T, origin=origin, cmap=cmap, norm=LogNorm(vmin=vmin, vmax=vmax, clip=True), aspect=aspect)
ax[1].set_xlabel(r"$u$", fontsize=fontsize)
ax[1].set_ylabel(r"$v$", fontsize=fontsize)

ax[2].set_title(r"$\text{Elliptic}$", fontsize=fontsize)	
ax[2].imshow(elliptic_map[1].T, origin=origin, cmap=cmap, norm=LogNorm(vmin=vmin, vmax=vmax, clip=True), aspect=aspect)
ax[2].set_xlabel(r"$u$", fontsize=fontsize)
ax[2].set_ylabel(r"$v$", fontsize=fontsize)

fig.colorbar(im1, ax=ax, orientation='vertical', fraction=0.05, pad=0.02)

plt.show()
```

![pixel_sampling](uploads/b14e82da1a2bf4dbf862e5123987d41a/pixel_sampling.png)
**Figure 3.** _Intensity maps of the simple disc model from the [Quick Start Tutorial](Quick-Start-Tutorial), using the cartesian, polar and elliptic pixel samplings._

The star is not present in both the cartesian and the elliptic images. For the polar geometry the star is fully resolved, as expected. The elliptic geometry resolves very well the inner rim of the disc.

## Quadtrees (Adaptive pixel sampling)

_(To be implemented)_

