Repositories for research projects should have the following structure:

```
├── Makefile           <- Makefile with commands like `make data` or `make paper`
├── README.md          <- Contains any info a new person would need to replicate paper/slides output.
├── .gitignore         <- Files for git to ignore, including .Rhistory, .DS_Store, and LaTex aux files.
├── project.Rproj      <- R Project file
├── data/
│   ├── raw            <- The original, immutable data dump.
│   ├── clean          <- Cleaned data resulting from data cleaning R script. Should not be version controlled.
├── src/               <- R code for data processing and estimation of models.
├── logs/              <- Output from R scripts or LaTeX builds.  Should not be version controlled.
├── paper/             <- Rmd and/or LaTeX files for generating the manuscript.
├── slides/            <- Rmd and/or LaTeX files for generating presentation slides.
```

Adapted from [here](https://drivendata.github.io/cookiecutter-data-science/).