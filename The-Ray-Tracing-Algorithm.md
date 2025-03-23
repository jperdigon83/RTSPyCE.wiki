The algorithm can essentially be divided into three mains steps:

1. For each pixel of coordinate $`\boldsymbol{r}_0`$, the software computes the $n_I$ intersections (red dots in Fig. 1) between the associated ray ($`\boldsymbol{r}(s) = \boldsymbol{r}_0 - s \, \hat{r}`$) and the circumstellar (CS) grid. 

2. At these intersections, the values of the source function and the extinction coefficient of the CS matter are estimated by linear interpolation of the values of adjacent vertices (black crosses in Fig. 1) of the CS grid. 

3. The specific intensity inside each pixel $`I_\nu\left(x, \, y, \, \hat{r}\right)`$ is evaluated by a numerical integration of the radiative transfer equation along the ray. This integration is performed with the assumption that both the source function $S_\nu$ and the optical depth $\tau(s)$ are linear between two consecutive intersections. 

![rt_fig](uploads/5553f4a6f3c4194d8d8e2cfc5bc873b2/rt_fig.png)
**Figure 1.** _Representation of a ray intersecting the circumstellar grid._

![rt_spyce_diagram](uploads/ed4902bebfa48729f737484366d64f90/rt_spyce_diagram.png)