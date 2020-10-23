For defining parameters of bodies in the solar system, the NAIF integer ID are passed as inputs to relevant functions.
The full list of NAIF ID's is found at: https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/FORTRAN/req/naif_ids.html

### Gravitational parameter and semi-major axis
The gravitational parameter GM, in km^3/s^2, is called by the function ```get_gm()```. For example, the following code returns the GM values of the Earth (NAIF ID "399") and the Moon (NAIF ID "301"): 
```python
import polaris.SolarSystemConstants as sscs

gms = sscs.get_gm("399", "301")
print(gms)
# [398600.435436096, 4902.800066163796]
```

Similarly, the semi-major axis may be accessed by the function ```get_semiMajorAxes()```. Again, for the Earth-Moon case, 
```python
semiMajorAxes = sscs.get_semiMajorAxes("399", "301")
print(semiMajorAxes)
# [149600000.0, 384400.0]
```

