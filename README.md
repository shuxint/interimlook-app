# interimlook Shiny Dashboard

An interactive R Shiny dashboard for comparing group sequential interim monitoring designs, built on the [interimlook](https://github.com/shuxint/interimlook) R package.

**Live demo:** [01a21a81-fdf4-30de-7b81-b01cc2a6b4c0.share.connect.posit.cloud](https://01a21a81-fdf4-30de-7b81-b01cc2a6b4c0.share.connect.posit.cloud/)

[![interimlook dashboard: design comparison table and cumulative alpha spending plot](screenshots/design-explorer.png)](https://01a21a81-fdf4-30de-7b81-b01cc2a6b4c0.share.connect.posit.cloud/)

## Features

| Tab | What it shows |
| --- | --- |
| Design Explorer | Boundaries, nominal p-values, and alpha spent at each look for O'Brien-Fleming, Pocock, and unadjusted nominal testing, with cumulative alpha and efficacy boundary plots |
| Operating Characteristics | Analytical rejection probability, expected information, and cumulative rejection by look under a chosen drift |
| Monte Carlo Validation | Simulated rejection probability with Monte Carlo SE and confidence interval, compared against the analytical result |
| Methodology | Short notes on alpha spending and why repeated unadjusted testing inflates Type I error |

Inputs: one-sided alpha, information fractions, alpha-spending method, drift, number of simulations, and random seed.

## Run locally

```r
install.packages(c("shiny", "remotes"))
remotes::install_github("shuxint/interimlook")
shiny::runApp(".")
```

## Deployment

Deployed on Posit Connect Cloud from this repository. `manifest.json` lists the R packages; regenerate it after changing dependencies:

```r
rsconnect::writeManifest(appFiles = "app.R", appPrimaryDoc = "app.R")
```

## Maintainer

Shuxin Tang ([hydralynette@gmail.com](mailto:hydralynette@gmail.com))
