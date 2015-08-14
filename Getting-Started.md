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
Note: on Windows there is currently a bug in RStudio that it doesn't know what editor to open with `file.edit` is called (which is what moduleName does). This will return an error:

    ```r
    Error in editor(file = file, title = title) : 
    argument "name" is missing, with no default 
    ```
You can just browse to the file and open it manually.

## Module development checklist

### Metadata

- [ ] are module metadata fully and correctly specified (module description, authorship and citation info, parameters and inputs/outputs, etc.)?
- [ ] `citation` should specify how to cite the module, or if published, the paper that describes the module.
- [ ] module object dependencies: use `moduleDiagram` and `objectDiagram` to confirm how data objects are passed among modules.

### Event types

- [ ] are all event types defined in `doEvent`?
- [ ] use `sim$function(sim)` to access event functions
- [ ] use `sim$object` to access simulation data objects
- [ ] use *e.g.*, `sim[[globals(sim)$objectName]]` to access variable-named objects

### Event functions

- [ ] use unique function names to reduce the risk of another module overwriting your functions. *E.g.*, use `moduleNameFunction()` instead of `function()`.
- [ ] using `sim$function` notation is not required for the definition of event functions

### Documentation, etc.

- [ ] have you provided useful (meaningful) documentation in the module's `.Rmd` file and `README`?
- [ ] have you built (`knit`ted) the `.Rmd` file to generate a `.pdf` or `.html` version?
- [ ] have you specified the terms under which your module code can be reused and/or modified? Add a license!