# Basin–battery substitution in solar-powered oasis irrigation

Companion code for the study *Basin–Battery Substitution in Solar-Powered Oasis Irrigation: Hydraulic Feasibility Bounds, Equipment Stress and Multi-Objective Scheduling*.

A solar-powered drip irrigation system has to bridge the few hours in which photovoltaic (PV) power can drive the pump and the many hours a drip network needs to apply the daily volume. The gap can be bridged by stored water (an elevated, gravity-fed basin) or by stored electricity (a battery). This repository contains a single notebook that models such a system for a 2.5 ha date-palm grove in Adrar, Algeria, and quantifies when the basin can replace the battery for pumping.

## What the notebook does

| Block | Content |
|---|---|
| Weather | Downloads hourly NASA POWER records (irradiance, temperature, humidity, wind, pressure) for Adrar, 2019–2023, in local solar time |
| Model | Hourly Penman–Monteith reference evapotranspiration (ASCE standardized day/night form, cross-checked against the FAO-56 hourly and daily equations); crop demand on the shaded fraction of the grove; temperature-derated PV output; variable-speed centrifugal pump (affinity laws) against static lift, well drawdown and pipe friction; battery with reserve; basin with float switch and dead storage; FAO-56 root-zone balance |
| E0 | Verification: pump-map regression values, energy and mass balances, basin boundary cases, closure of the periodic regime, cyclic rainflow invariance |
| E1 | Daily scheduling with three objectives (service deficit, battery life from cyclic rainflow counting, pump wear index) on four explanatory days; MOPSO, MOPSO with trigger-matched restarts, MOEHO, a stagnation-triggered PSO–EHO hybrid, NSGA-II and a rule-based controller; hypervolume, IGD, rank-sum tests with Holm correction |
| E2 | Basin size × battery size sweep on a summer day, including a configuration without pump battery; runs stop once the low-deficit end of the front stops improving |
| E3 | Sensitivity to the degradation parameters |
| E4 | Measured computational cost |
| E5 | Linear lower bounds over whole years: one-day basin requirement for PV-only pumping, and minimum pump battery against basin capacity under daily replenishment and under soil water carry-over |
| E6 | Mixed-integer daily model with an on/off pump and minimum flow: storage requirements under discrete operation |
| E7 | Sensitivity of the storage requirements to PV size, static lift and drip-network capacity |
| E8 | Replay of each year's design day in the detailed simulator, with and without pump battery |
| E9 | Exchange rate between basin and battery along the frontiers |

All tables (LaTeX bodies), figures and a `results.json` file are written to the results folder.

## Running

The notebook is designed for Google Colab (CPU runtime). A full run takes roughly 2 hours; set `QUICK = True` in the first code cell for a smoke test of a few minutes. Outside Colab it runs with Python 3.10+ and the packages in `requirements.txt`; working files are written under the current directory.

Weather data are downloaded from the NASA POWER API (https://power.larc.nasa.gov/) on first use and cached locally.

## Citation

Please cite the archived release of this repository (see `CITATION.cff`) and the associated article once published.

## License

MIT License (see `LICENSE`). NASA POWER data are subject to NASA's data use terms.
