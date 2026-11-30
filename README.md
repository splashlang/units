# units
Measurement units and properties

## TODO

Check the conversion factors in `property_units/units.csv`. A unit's value in SI units is
`conversion` × 10^`coefficient`. These look wrong, and have not been changed:

| Unit | Conversion now | Expected |
|---|---|---|
| `l/h` (`L/h`) | 0.36 | 2.778e-7 m³/s |
| `g/d`, `g/24h` | 6.672e-6 | 1.157e-8 kg/s |
| `/min` | 1, marked primary | 1.667e-2 Hz |
| `mo` | 0 | 2,629,800 s (UCUM mean month) |

Other factors may need checking too, e.g. those given as 0 (unknown).
