# Coral bleaching in the Florida Keys

[Open the interactive map](https://belladai36.github.io/florida-keys-coral-bleaching/)

The map compares observed bleaching and survey-level model predictions.
Each panel can display a different layer or year. Open markers in the
history chart indicate the illustrative 2027 scenario.

## Rebuild the map

Install the R package `jsonlite`, then run this command from the repository root:

```sh
Rscript map-source/05_interactive_map.R map-source/survey_predictions.csv index.html
```

The resulting HTML embeds the survey data and coastline and can run offline.

## Project files

- `map-source/` contains the map template, R builder, and the survey-level inputs used by the map.
- `analysis/` contains the modeling, validation, and plotting scripts. Some scripts require processed field and satellite inputs or logger records that are not included here.
- `report/` contains the LaTeX report and the figures it references. Compile from that directory.
