The software in encapsulated in the `RTSpyce` that can be simply called as follows,

```python
foo = RTSpyce(r, theta)
```

Here `foo` is an instance of the `RTSpyce` class. The instance is initialised with the circumstellar grid.

The class contains several methods that allows you to independently perform all the operations listed in **Figure blabla**. However, you can call the master method that would directly compute the intensity map

```python

```
The following table summarises the differents inputs/ouputs (I/O) for the class:

| I/O | Description | Symbol | Data type (shape)
| ----------- | ----------- | ----------- | ----------- |
| I | x coordinate of the pixels | $`x`$ | 1D-ndarray ($`n`$)
| I | y coordinate of the pixels | $`y`$ | 1D-ndarray ($`n`$)
| I | radial coordinates of the vertices of the CS grid | $`r`$ | 1D-ndarray ($`n_r`$)
| I | azimutal coordinates of the vertices of the CS grid | $`\Theta`$ | 1D-ndarray ($`n_\Theta`$)
| I | extinction coefficient at the vertices of the CS grid | $`\kappa_\nu^\mathrm{ext}`$ | 3D-ndarray ($`n_\nu, \, n_r \, n_\Theta`$)
| I | source function at the vertices of the CS grid | $`S_\nu`$ | 3D-ndarray ($`n_\nu, \, n_r, \, n_\Theta`$)
| I | image plane inclination (deg) | $`i`$ | float
| I | stellar emerging intensity | $`I_{\nu, \, \mathrm{\star}}`$ | 1D-ndarray ($`n_\nu`$)
| O | specific intensity map | $`I_{\nu}`$ | 2D-ndarray ($`n_\nu, \, n`$)