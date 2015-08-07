# Prerequisites

1. Install [R (version >=3.1.0)](https://cran.rstudio.com/).
2. (optional) Install [Rstudio](http://www.rstudio.com/products/rstudio/download).

# Installation

1. Install the `SpaDES` package:

    ```r
    install.packages("devtools")
    devtools::install_github("PredictiveEcology/SpaDES")
    ```

2. Install the optional `fastshp` package. This requires OS development tools (e.g., [Rtools](https://cran.r-project.org/bin/windows/Rtools/) for Windows).

    ```r
    install.packages("fastshp", repos="http://rforge.net", type="source")
    ```

# Getting Started with `SpaDES`

Load the `SpaDES` package in your R session using `library(SpaDES)`.

## Using pre-existing modules

1. Browse locally available modules:

    ```r
    openModules("/path/to/my/modules") # opens all modules in a directory
    openModules("/path/to/my/modules", "moduleName") # opens only the named module
    ```

2. Browse modules at https://github.com/PredictiveEcology/SpaDES-modules
3. Download modules for use:

    ```r
    downloadModule("moduleName", path = "/path/to/my/modules")
    openModules("/path/to/my/modules", "moduleName")
    ```

## Creating new modules

1. Create an empty module template:

    ```r
    newModule("moduleName", path = "/path/to/my/modules")
    ```