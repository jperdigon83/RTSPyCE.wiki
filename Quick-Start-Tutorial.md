_Note: This example is a tutorial about what can be achieved with the software. You can learn about more elaborate models in the `examples` directory. It also contains the following tutorial._

## A simple disc model

We will compute the intensity map of a circumstellar disc, extending from the radius $`r_\mathrm{in} > R_\mathrm{\star}`$ to the radius $`r_\mathrm{out}`$. We assume that the disc emits as a blackbody at temperature  $`T`$,

```math
S_\nu = B_\nu(T).
```

We also assume the temperature to follow a power law dependence,

```math
T = T_\mathrm{in} \, \left(\frac{R}{r_\mathrm{in}}\right)^\alpha,
```

where $`R`$ is the distance from the polar axis and $`T_\mathrm{in}`$ is the temperature at the base of the disc. 

For extinction, we will use the same form as for the density of discs that are hydrostatically supported in the vertical direction,

```math
\kappa_\nu^\mathrm{ext} = \kappa_{\nu, \mathrm{in}}^\mathrm{ext} \left(\frac{R}{r_\mathrm{in}}\right)^\beta \exp{\left(-\frac{1}{2} \left(\frac{z}{H}\right)^2\right)},
```

with $`H`$ and $`\kappa_{\nu, \mathrm{in}}^\mathrm{ext}`$, the disc scale height and the extinction coefficient at the base of the disc, respectively. 

We can relate $`\kappa_{\nu, \mathrm{in}}^\mathrm{ext}`$ to $`\tau_\nu`$, the optical depth integrated in the disc midplane,

```math
\tau_\nu = \int \limits_{r_\mathrm{in}}^{r_\mathrm{out}} \kappa_\nu^\mathrm{ext}\left(R, \, z=0\right) \, dR,
```

```math
\kappa_{\nu, \mathrm{in}}^\mathrm{ext} = 
\begin{cases}
\frac{\tau_\nu}{r_\mathrm{in} \, \ln{\left(\frac{r_\mathrm{out}}{r_\mathrm{in}}\right)}}, & \text{if } \beta = -1, \\

\frac{\tau_\nu \left(\beta + 1 \right)}{r_\mathrm{in} \left( \left( \frac{r_\mathrm{out}}{r_\mathrm{in}} \right)^{\beta + 1} - 1 \right)}, & \text{else.}
\end{cases}
````

For the disc scale height, we also use a power law,

```math
H = H_\mathrm{in} \left(\frac{R}{r_\mathrm{in}}\right)^\gamma,
```

with $`H_\mathrm{in}`$, the disc scale height at the base of the disc. 

## Numerical implementation

For our model, we will need to import the following modules,

```python
import numpy as np
import math as mt
import matplotlib.pyplot as plt
	
from rtspyce import RTSpyce
from planck import planck_function_freq
import constants as ct
```

The first thing we need to do is to define the circumstellar grid. To simulate the inner disc cavity between $`R_\mathrm{\star}`$ and $`r_\mathrm{in}`$, we use two radial points at $`r = R_\mathrm{\star}`$ and $`r = r_\mathrm{in} - \Delta r`$. Note that the analytical discontinuity in density is approximated by a linear variation between $`r = r_\mathrm{in} - \Delta r`$ and $`r = r_\mathrm{in}`$. 

We then logarithmically sample the radial points after $`r_\mathrm{in}`$. The co-latitude grid points are sampled according to an $`\arccos`$ function, in order to increase the angular resolution near the disc midplane.

```python
r_star = 1.  # In solar radii
r_in = 100.
r_out = 1000. * r_in

nr, ntheta = 128, 128

r_cavity = np.linspace(r_star, r_in - 1e-5, 2)
r_disc = np.logspace(mt.log10(r_in), mt.log10(r_out), nr)
r = np.concatenate((r_cavity, r_disc))
    
theta = np.arccos(np.linspace(1., 0., ntheta))
```	

We define the temperature and the source function. We also define the vector containing the frequencies at which we want to evaluate the intensity map.

```python
nnu = 4
wave = np.logspace(-6, -3, nnu)  # From 1 micron to 1000 microns 
nu = ct.c / wave

R = r[:, None] * np.sin(theta[None, :])  # Equatorial radius
z = r[:, None] * np.cos(theta[None, :])  # Vertical coordinate

T_in = 1300.  # Dust inner temperature
alpha = -0.5  # radial exponent of the temperature

T = np.empty_like(R)
T[:, 1:] = T_in * (R[:, 1:]/r_star)**alpha
T[:, 0] = T[:, 1]  # For the polar axis (R/r_star diverges at the pole for alpha < 0)
T[:2, :] = 0.  # For the inner cavity

S = planck_function_freq(nu, T)
```

We define the extinction coefficient with the help of a vector $\tau_\nu$ that contains the optical depth integrated in the disc midplane, for each frequency.

```python
tau = np.logspace(4., 1., nnu)  # from 10 000 at 1 microns to 10 at 1000 microns
beta = -3.5
gamma = 1.3
H_in = 5.  # in solar radii
	
if beta != -1.:

    pow_K = pow_n + 1.
    K_in = pow_K * tau / (r_in * ((r_out/r_in)**pow_K - 1.))
		
else:

    K_in = tau / (r_in * mt.log(r_out/r_in))
		
H = H_in * (R/r_in)**gamma
	
Kext = np.empty_like(S)
Kext[:, :, 1:] = K_in[:, None, None] * (R[None, :, 1:]/r_in)**pow_n * np.exp(-0.5 * (z[None, :, 1:]/H[None, :, 1:])**2)
Kext[:, :, 0] = Kext[:, :, 1]  # For the polar axis
Kext[:, :2, :] = 0.  # For the inner cavity
```

For the stellar radiation, we use a simple blackbody relation,

```python
T_star = 5750.
I_star = planck_function_freq(nu, T_star)
```
	
We will compute a $(n \times n)$ cartesian distribution of pixels, with a field of view of $L$. Because the circumstellar matter is axis-symmetric around the pole, the distribution is symmetric with respect to the $y$ axis of the image plane, we then only need to compute half of the distribution $(n/2, \, n)$.

```python
n = 128
n_half = int(0.5*n)
	
L = 3 * r_in
dx = L/n
incl = 60.  # in degrees
    
x = np.linspace(0.5*dx, 0.5*(L-dx), n_half)  # We only consider x > 0
y = np.linspace(-0.5*(L-dx), 0.5*(L-dx), n)
x, y = np.meshgrid(x, y, indexing="ij")
x = np.ravel(x)
y = np.ravel(y)
```
	
We now have all the ingredients. The `RTSpyce` class is initialised with the arrays `r` and `theta` that contain the grid vertices. We can then call the `intensity_map` method to compute and retreive the intensity distribution inside each pixel. We then reshape it in the form of an image $(n_\nu, \, n/2, \, n)$. Finally we copy and concatenate the distribution to obtain the full image of shape $(n_\nu, \, n, \, n)$,

```python
foo = RTSpyce(r, theta)

intensity_map = foo.intensity_map(x, y, incl, S, Kext, I_star)
intensity_map = intensity_map.reshape(nnu, int(0.5*n), n)
intensity_map = np.concatenate((intensity_map[:, ::-1, :], intensity_map), axis=1)
```

We can now visualise our results:

```python
fig, ax = plt.subplots(1, nnu, figsize=(nnu*4., 4.), layout="constrained")
    
fontsize = 20
extent = (-0.5*L, 0.5*L, -0.5*L, 0.5*L)
cmap = "afmhot"

for k in range(nnu):

    ax[k].set_title(r"$\tau = {tau:.0e}, \lambda = {wave:.0e} \, \mu m$".format(wave=wave[k], tau=tau[k]))
		
    ax[k].imshow(intensity_map[k].T, origin="lower", extent=extent, cmap=cmap)

fig.supxlabel(r"$x \, \mathrm{[R_\odot]}$", fontsize=fontsize)
fig.supylabel(r"$y \, \mathrm{[R_\odot]}$", fontsize=fontsize)

plt.show()
```

If everything went well, you should get the following plots (for 3 inclinations $`i = 20, \, 60, \, \text{and} \, 80 \, \mathrm{deg}`$, respectively)

![simple_disc_incl_20](uploads/8e235186931e028c2d0a49874c1c60c1/simple_disc_incl_20.png)

![simple_disc_incl_60](uploads/7510bf6dd5c95c14b386f995cb01cbac/simple_disc_incl_60.png)

![simple_disc_incl_80](uploads/5f495b633549fbb3435e1631d7c8d290/simple_disc_incl_80.png)