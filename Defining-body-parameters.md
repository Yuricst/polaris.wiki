For defining parameters of bodies in the solar system, the NAIF integer ID are passed as inputs to relevant functions.
The full list of NAIF ID's is found at: https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/FORTRAN/req/naif_ids.html

### Gravitational parameter and semi-major axis
The gravitational parameter GM, in km^3/s^2, is called by the function `get_gm()`. For example, the following code returns the GM values of the Earth (NAIF ID "399") and the Moon (NAIF ID "301"): 
```python
import polaris.SolarSystemConstants as sscs
gms = sscs.get_gm("399", "301")
print(gms)
# [398600.435436096, 4902.800066163796]
```
The GM data come from the de431.tpc SPICE kernel, which is embedded inside `polaris/SolarSystemConstants/_get_gm.py`. The de431.tpc kernel can be found at: https://naif.jpl.nasa.gov/pub/naif/generic_kernels/pck/

Similarly, the semi-major axis may be accessed by the function `get_semiMajorAxes()`. Again, for the Earth-Moon case, 
```python
semiMajorAxes = sscs.get_semiMajorAxes("399", "301")
print(semiMajorAxes)
# [149600000.0, 384400.0]
```

### Define CR3BP parameter
The R3BP module includes a method for defining parameters when considering trajectories in the CR3BP. This is also called using NAIF ID's of relevant bodies. For example, to define parameters of the Earth-Moon system, 
```python
import polaris.R3BP as r3bp
param_earth_moon = r3bp.get_cr3bp_param('399','301')
```
The function `get_cr3bp_param()` returns the object `param_earth_moon` with entries 
```
    param_earth_moon.mu       # CR3BP mass parameter
    param_earth_moon.lstar    # canonical length-scale, km
    param_earth_moon.tstar    # canonical time-scale, sec
    param_earth_moon.mstar    # canonical value of GM, km**3/sec**2
    param_earth_moon.m2_soi   # sphere-of-influence of second body in a two-body sense
```
The semi-major axes information are taken from the NASA planetary factsheets: https://nssdc.gsfc.nasa.gov/planetary/factsheet/