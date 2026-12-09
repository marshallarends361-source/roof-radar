# Supercell Wx Color Palettes

Custom color tables for [Supercell Wx](https://github.com/dpaulat/supercell-wx).

## Included Palettes

| File | Product | Units | Description |
|------|---------|-------|-------------|
| `ZDR_Supercell.pal` | ZDR | dB | Differential Reflectivity – purple → cyan → yellow → red scale |
| `SW_Supercell.pal` | SW | m/s | Spectrum Width – dark → blue → cyan → green → yellow → red (highlights turbulence) |

## How to use

1. Open Supercell Wx
2. Go to the color table / palette settings
3. Load the desired `.pal` file

Spectrum Width (SW) typically ranges ~0–10+ m/s.  
Low values = smooth flow, high values = turbulence / shear / debris.

## Format

These follow the common GRLevelX / Supercell Wx palette format:

```
Product: <code>
Units: <units>
Step: <step>
Scale: 1
Offset: 0

Color: <value> <R> <G> <B>
...
```

## License

Public domain / CC0 – free to use, modify, and redistribute.
