# Defining body parameters

For defining parameters of bodies in the solar system, the NAIF integer ID are passed as inputs to relevant functions.
For the full list of NAIF ID's, refer to: https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/FORTRAN/req/naif_ids.html

### Gravitational parameter
The gravitational parameter GM, in km**3/s**2, is called by the function ```get_gm()```. For example, the following code returns the GM values of the Earth (NAIF ID "399") and the Moon (NAIF ID "301"): 
```
import polaris.SolarSystemConstants as sscs

gms = sscs.get_gm("399", "301")
print(gms)
# [398600.435436096, 4902.800066163796]
```