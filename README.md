# Dry Merger Chemical Evolution Model

This project investigates how dry mergers affect the relationship between stellar $[\mathrm{Mg}/\mathrm{Fe}]$ and star-formation timescale in quiescent galaxies.

The script uses the **VICE** chemical-evolution package to model a primary galaxy and progressively added minor-merger components. It runs parameter sweeps, combines the resulting stellar populations, calculates light-weighted chemical abundances and measures the star-formation timescale as $t_{80}-t_{20}$.

## Features

* Parallel execution of chemical-evolution models
* Configurable rise–fall infall histories
* Progressive 10:1 minor-merger scenarios
* Light-weighted $[\mathrm{Mg}/\mathrm{Fe}]$ calculations
* CSV output and publication-style figures
* Cached model outputs to avoid unnecessary reruns

## Requirements

* Python 3
* NumPy
* Matplotlib
* VICE

## Running the analysis

Set `BASE_DIR` to the directory in which VICE model outputs should be stored, then run:

```bash
python changing_n_events.py
```

The script produces a CSV table and figures showing how the number of merger events changes the ($[\mathrm{Mg}/\mathrm{Fe}]$)–star-formation-timescale relation.

## Research context

This analysis formed part of a computational astrophysics research project on whether observed stellar abundance patterns can uniquely constrain galaxy formation histories.
