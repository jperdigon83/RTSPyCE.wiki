---
title: Image Geometries
---



Enventually, you might want to compute physical observables from the intensity maps and, in general, these physical observables rely on the spatial integration of these maps. In its simplest form, integrals of a function $`f(x, y)`$ can be approximated with the following mid-point rule,

```math
\int f(x,y) \, dx \, dy \approx \sum\limits_{i = 1}^{n} f(x_i, y_i) \, \Delta \mathcal{S}_i,
```

with $`\Delta \mathcal{S}_i`$, the surface of the pixel, in which we assume the function $`f(x,y)`$ to be constant. 

In order for this formulation to be accurate, we then want this assumption to be valid for each pixel of the image. The problem that then arises is that your map needs to resolve simultaneously the star and all regions of the circumstellar environments.

While the cartesian geometry with uniform size square pixels is nice to visualise things, it is often not adapted for computing physical observables because you will need in general a huge number of pixels to resolve every part of your image. For instance, in the **Quick start tutorial**, we can see that the star is not resolved and if we were to integrate this image, we would miss the stellar contribution. 

We then need to switch to non-uniform pixel sampling, if we want to resolve all parts of the image while keeping the number of pixels reasonable. 

## Simple non-uniform, non-adaptive geometries

There are simple geometries that can be used to fully resolve all components of your objet. One of the most natural one is the polar geometry since it automatically increases the resolution towards the center of the image, where the star is. The elliptic geometry is also convenient, to resolve the inner rim of circumstellar discs. Both the polar and elliptic geometries are illustrated in **Figure 2.**.


![image_geometry](uploads/9a3043a183e6b7e6b9b181a6a24d4759/image_geometry.png)

![pixel_geometry](uploads/bb7d111cf4c76edc54b814e676cafee7/pixel_geometry.png)
**Figure 2.** _Examples of different geometries, (left) Cartesian, (middle) polar, (right) elliptic._ 

The `RTSpyce` requires the $`(x, \, y)`$ Cartesian coordinates. If we use a different coordinate system $`(u, \, v)`$ to sample our image plane, we then need to perform a change of variables. For For the polar geometry,

```math
x = u \, \cos(v), \quad y = u \, \sin(v), \quad \Delta \mathcal{S} = u \, \Delta u \, \Delta v.
```

For the elliptic geometry, 

```math
x = a \, \cosh(u) \, \cos(v), \quad y = a \, \sinh(u) \, \sin(v), \quad \Delta \mathcal{S} = a^2 \left( \sinh^2(u) \, \cos^2(v) + \cosh^2(u) \, \sin^2(v) \right) \Delta u \, \Delta v.
```

## Quadrees 

_(work in progress)_

## Tutorial

We are going to make polar images of the simple disc model from the **Quick start tutorial**.