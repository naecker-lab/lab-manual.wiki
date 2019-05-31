# Getting Started in R

- Install R: <https://www.r-project.org/>. This will install the R language itself as well as a program for writing and running R code. (This is called an IDE for Integrated Development Environment.) The standard IDE that gets installed is also called R, confusingly.
- Instead of using the default IDE, I recommend [installing RStudio](https://www.rstudio.com/products/RStudio/) and writing/running all your code from there.
- Here is a [nice video introducing R](https://www.youtube.com/watch?v=6S9r_YbqHy8) for programmers coming from other languages.

# Guides

- The RStudio folks have put together [a nice getting started page](https://support.rstudio.com/hc/en-us/articles/201141096-Getting-Started-with-R).
- Data Carpentry has put together a number of R courses:
   + [R for Social Scientists course](https://datacarpentry.org/r-socialsci/)
   + [R for Reproducible Scientific Analysis](http://swcarpentry.github.io/r-novice-gapminder/)
   + [Programming with R](http://swcarpentry.github.io/r-novice-inflammation/)

# Coding Style

We'll generally follow the [Tidyverse style guide](https://style.tidyverse.org/) when writing R code.  Some key suggestions:

*Comment code liberally*. Each script should have a description of what the script is supposed to accomplish at the top. Functions should have a description of their inputs and desired outputs. 

*Use whitespace to make code more human-readable.* Mathematical operators should have padding on either side (ie `x < 1` instead of `x<1`).  Commas separating arguments to functions should have trailing spaces (ie `func(x, y)` instead of `func(x,y)`.  Lists should use extra padding so that they are visually aligned, eg:

```
short_thing                 = 1
longer_thing_here           = 2
super_long_thing_right_here = 3
```

# Packages

In addition to base R, you can add what are called packages to your code to get access to useful functions or data that other people have written. The following packages are very useful:

- ggplot2
- dplyr
- stringr
- texreg

# Helpful links for using Shiny

- Shiny Cheat Sheet: http://shiny.rstudio.com/images/shiny-cheatsheet.pdf
- Shiny Tutorial: https://shiny.rstudio.com/tutorial/
- Example of Reactivity: https://github.com/rstudio/shiny-examples/blob/master/003-reactivity/app.R

# Package Development

- [RStudio Conference 2018 talks](https://www.rstudio.com/resources/videos/rstudioconf-2018-talks/#packages)
- [James Curley: R Package Tutorial](https://github.com/jalapic/RPackage)
- [Hillary Parker: Writing an R package from scratch](https://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/)
- [Saurav Kaushik: How I created a package in R & published it on CRAN / GitHub (and you can too)](https://www.analyticsvidhya.com/blog/2017/03/create-packages-r-cran-github)
- [Jeff Leek: Developing R Packages](https://github.com/jtleek/rpackages)
- [Hadley Wickham: R Packages (book)](http://r-pkgs.had.co.nz/)
- [RStudio Package Cheatsheet](https://www.rstudio.com/wp-content/uploads/2015/03/devtools-cheatsheet.pdf)

