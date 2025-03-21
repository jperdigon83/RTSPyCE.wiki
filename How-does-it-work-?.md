![rt_fig](uploads/fb014555c2fbd6138d0ff97caf1f885e/rt_fig.png)
**Figure 1.** _Representation of a ray intersecting the circumstellar grid._

The ray-tracing algorithm can be essentially divided into four distinct steps:

1. For each pixel of coordinate $`\boldsymbol{r}_0`$, the software computes the $n_I$ intersections (red dots in **Figure 1**) between the associated ray ($`\boldsymbol{r}(s) = \boldsymbol{r}_0 - s \, \hat{r}`$) and the circumstellar (CS) grid. 

2. At these intersections, the values of the source function and the extinction coefficient of the CS matter are estimated by linear interpolation of the values of adjacent vertices (black crosses in **Figure 1**) of the CS grid. 

3. The optical depth along each ray $`\tau_\nu`$ is computed by numerical integration of the extinction coefficient, assuming the extinction varies linearly between two consecutive intersections.

4. The specific intensity inside each pixel $`I_\nu\left(x, \, y, \, \hat{r}\right)`$ is evaluated by a numerical integration of the radiative transfer equation along the ray. This integration is performed with the assumption that both the source function $`S_\nu`$ is linear with respect to optical depth $`\tau_\nu`$, between two consecutive intersections. 

The flow chart in **Figure 2** show the different inputs/outputs and the dependencies of each steps.

![rt_spyce_diagram](uploads/9ced0ca1eae61716a40e8251fe22c2b8/rt_spyce_diagram.png)
**Figure 2.** _Flow chart of the ray tracing algorithm._
