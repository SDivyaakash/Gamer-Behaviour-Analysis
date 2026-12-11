# Gamer Behaviour Analysis

An R Shiny dashboard for exploring online gaming behavior and estimating
addiction risk using a Random Forest classifier.

## Run locally

```r
shiny::runApp()
```

The app automatically loads `online_gaming_behavior_dataset.csv` from the
project directory. A CSV can also be uploaded from the dashboard.

## Required R packages

- shiny
- bslib
- ggplot2
- corrplot
- randomForest
