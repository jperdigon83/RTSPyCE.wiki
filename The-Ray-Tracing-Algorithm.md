In this page, we give some details on the ray tracing algorithm that is being used to compute images. The algorithm can essentially be divided into four main consecutive steps:

1. For each pixel of coordinate $`\boldsymbol{r}_0`$, the software computes the $`n_I`$ intersections (red dots in **Figure 1**) between the associated ray ($`\boldsymbol{r}(s) = \boldsymbol{r}_0 - s \, \hat{r}`$) and the circumstellar (CS) grid. 

2. At each intersection, the values of the source function $`S_\nu`$ and the extinction coefficient $`\kappa_\nu^\mathrm{ext}`$ of the CS matter are estimated by a linear interpolation of the values of adjacent vertices (black crosses in **Figure 1**) of the CS grid. 

3. The optical depth $`\tau_\nu(s)`$ along each ray is then estimated numerically with the assumption that extinction varies linearly between two consecutive intersections.

4. The specific intensity inside each pixel $`I_\nu\left(x, \, y, \, \hat{r}\right)`$ is finally evaluated by a numerical integration of the radiative transfer equation along the ray. This integration is performed with the assumption that the source function $S_\nu$ is linear with respect to the optical depth $\tau(s)$, between two consecutive intersections. 

![rt_fig](uploads/5553f4a6f3c4194d8d8e2cfc5bc873b2/rt_fig.png)
**Figure 1.** _Representation of a ray intersecting the circumstellar grid._

These four steps, with their dependencies are summarised in the diagram displayed in **Figure 2**.

![rt_spyce_diagram](uploads/fa3be422523965beac5568be8fbc5763/rt_spyce_diagram.png)
**Figure 2.** _Schematic representation of the ray tracing algorithm. The top boxes correspond to the inputs of the algorithm while the bottom box display the main output. The parenthesis indicates the shape of each variable container, with $`n`$, the number of pixels, $`n_\nu`$, the number of frequencies and $`n_I`$ the number of intersections._