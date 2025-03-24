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
x = a \, \cosh(u) \, \cos(v), \quad y = a \, \sinh(u) \, \sin(v), \quad \Delta \mathcal{S} = a^2 \left( \sinh^2(u) \, \cos^2(v) + \cosh^2(u) \, \sin^2(v) \right) \Delta u \, \Delta v.
```

![pixel_geometry](uploads/af5f29a4978e9e88e29380061bd65d11/pixel_geometry.png)
**Figure 2.** _Pixel geometry in Cartesian (left), Polar (middle) and Elliptic (right) sampling._

### Example 

We are going to make polar images of the simple disc model from the [Quick Start Tutorial](Quick-Start-Tutorial).

## Quadtrees (Adaptive pixel sampling)

_(To be implemented)_

