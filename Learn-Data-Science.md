* [Tidyverse](https://www.tidyverse.org/): The tidyverse is an opinionated collection of R packages designed for data science. All packages share an underlying design philosophy, grammar, and data structures.
* [R for Data Science Book](https://r4ds.had.co.nz/): Free book on how to use tidyverse for data science by the authors of Tidyverse.
* Conda: Conda is a package and environment manager that is by far the easiest way to handle installing most of the tools we want to use in bioinformatics. See tutorials [here](https://astrobiomike.github.io/unix/conda-intro) and [here](https://towardsdatascience.com/a-guide-to-conda-environments-bc6180fc533).
* **Managing large datasets in R:**
  * DO NOT use data.frame
  * Use data.table or vroom/tibble from tidyverse. 
  * Save table object as .Rds file to avoid parsing in the future. 
  * Good overview here: https://stackoverflow.com/a/1728422/1515117 & https://cran.r-project.org/web/packages/data.table/vignettes/datatable-intro.html