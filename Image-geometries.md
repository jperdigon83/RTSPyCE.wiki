---
title: Image Geometries
---




Eventually, you might want to compute physical observables from the intensity maps and, in general, these physical observables rely on the spatial integration of these maps. In its simplest form, the integral of a function $`f(x, y)`$ of the $`(x, \, y)`$ plane can be approximated with the following mid-point rule,

```math
\int f(x,y) \, dx \, dy \approx \sum\limits_{i = 1}^{n} f(x_i, y_i) \, \Delta \mathcal{S}_i,
```

with $`\Delta \mathcal{S}_i`$, the surface of the $`i^\mathrm{th}`$ pixel, in which we assume the function $`f(x,y)`$ to be constant. 

In order for this formulation to be accurate, we then want this assumption to be valid for each pixel of the image. The problem that then arises is that your pixel map needs to resolve simultaneously the star and all the regions of the circumstellar environment.

While the Cartesian geometry with uniform square pixels is nice to visualise things, it is often not adapted for performing integrals of the image plane, because you will need in general a huge number of pixels to resolve every part of your image. For instance, in the **Quick start tutorial**, you can see that the star is not resolved and if you were to evaluate the flux in these images, you would miss the stellar contribution. 
If we want to resolve all the parts of the image while keeping the number of pixels reasonable, we then have to use a non-uniform pixel sampling of the image plane.

## Non-uniform and non-adaptive pixel sampling

There are simple non uniform pixel sampling that can be used to fully resolve all components of your object. The most natural one is probably the **polar sampling**. It automatically increases the resolution towards the centre of the image, where the star is. The sampling based on elliptic geometry is also convenient, to resolve the inner rim of an inclined circumstellar discs. Both the polar and elliptic pixel samplings are illustrated in **Figure 1.**.

![image_geometry](uploads/9a3043a183e6b7e6b9b181a6a24d4759/image_geometry.png)
**Figure 1.** _Examples of different pixel samplings, (left) Cartesian, (middle) Polar, (right) Elliptic._ 

The `RTSpyce` classes requires you to provide the $`(x, \, y)`$ Cartesian coordinates for each pixel. If we use a different non-uniform coordinate system $`(u, \, v)`$ to sample our image plane, we then need to provide $`(x(u, \, v), \,  y(u, \, v))`$. For the polar geometry (see **Figure 2)**,

```math
x = u \, \cos(v), \quad y = u \, \sin(v), \quad \Delta \mathcal{S} = u \, \Delta u \, \Delta v.
```

For the elliptic geometry, 

```math
x = a \, \cosh(u) \, \cos(v), \quad y = a \, \sinh(u) \, \sin(v), \quad \Delta \mathcal{S} = a^2 \left( \sinh^2(u) \, \cos^2(v) + \cosh^2(u) \, \sin^2(v) \right) \Delta u \, \Delta v.
```

The $`\Delta \mathcal{S}`$ is also required for the estimation of the integral, as shown in the equation above.

![pixel_geometry](uploads/bb7d111cf4c76edc54b814e676cafee7/pixel_geometry.png)
**Figure 2.** _Pixel geometry in Cartesian (left), Polar (middle) and Elliptic (right) sampling._

### Example 

We are going to make polar images of the simple disc model from the **Quick start tutorial**.

## Quadrees (Adaptive pixel sampling)

_(To be implemented)_

