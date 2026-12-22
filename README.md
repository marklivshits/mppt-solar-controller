# Solar MPPT controllers at 25 °C and 50 °C

I compared three maximum power point tracking (MPPT) algorithms in MATLAB/Simulink using a model of a Kyocera KC200GT solar panel and an averaged boost converter.

[Read the report (PDF)](MPPT_Report.pdf) · [Open the comparison script](models/compare_mppt.m) 
## Simulink Models

### Complete MPPT system
![MPPT system](figures/simulink_model.png)

### Single-diode PV module model
![PV panel model](figures/pv_panel_model.png)

## What changed at 50 °C?

At 25 °C, the fixed-voltage controller settled fastest after irradiance dropped from 1,000 to 600 W/m². Its 26.32 V reference was close to the panel’s optimal voltage. At 50 °C, the optimum fell by about 3 V, but the reference stayed the same.

I changed the irradiance at 5 s and kept the cell temperature constant in each run. The table shows average panel power as a percentage of the maximum available power before the change (2.0–4.8 s) and afterwards (7.0–9.8 s).

| Controller | 25 °C, 1,000 W/m² | 25 °C, 600 W/m² | 50 °C, 1,000 W/m² | 50 °C, 600 W/m² |
| --- | ---: | ---: | ---: | ---: |
| Perturb and Observe (P&O) | 100.00% | 100.00% | 100.00% | 100.00% |
| Incremental Conductance (IncCond) | 99.98% | 99.99% | 99.99% | 99.99% |
| Constant Voltage (CV) | 100.00% | 99.92% | 84.19% | **75.76%** |

Tracking efficiencies are rounded to two decimal places. The 50 °C results are model predictions based on the panel’s datasheet. I haven’t tested them on hardware.

[Plots at 25 °C](figures/mppt_25C.png) · [Plots at 50 °C](figures/mppt_50C.png)

## Run the comparison

The model was saved in MATLAB/Simulink R2026b. From the repository root, run these commands in MATLAB with a clean workspace.

```matlab
cd models
compare_mppt
```

The script runs all three controllers at both temperatures with a 5 ms update interval. It prints tracking efficiency, duty-cycle ripple and settling time, and updates the plots in `figures/`.
