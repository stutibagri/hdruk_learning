
# nightingale <img src="man/figures/logo.png" width="120" align="right" />

The aim of this project is to build a package that makes it easier to use and visualise Florence Nightingale's data on mortality during the Crimean War. 

This code is licensed under the MIT license, details of which can be found in the license section of the project repository. 

``` r
# It's important to first load the package, so that functions are available
library(nightingale)

The package contains two main functions:

# Display a static barplot illustrating the mortality data
show_barplot()

# Display an interactive shiny application
show_shiny_app()
```
> The `--rm` flag means that the container will be removed immediately after you stop it (you might still want to delete the container *image*, though) and `-p` (short for `--expose`) means that port 3838 from the container will be exposed and reachable from the outside.

## Acknowledgement

The package uses data and draws inspiration from https://www.datawrapper.de/blog/recreating-nightingale-rose-chart.
