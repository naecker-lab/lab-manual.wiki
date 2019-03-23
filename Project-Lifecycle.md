## 1. Design

Design of an experimental project will typically be done by creating the instrument in either [[oTree]] or Qualtrics. If using oTree, the design should be version controlled, either as part of the project repo or as a submodule.

Power calculations should be performed using the `power` package in R.

## 2. IRB Protocol

The project must be covered under an IRB protocol before data collection is completed.  The DigEx Lab will soon have an IRB blanket protocol that should cover all typical experiments in the lab.

## 3. Preregistration

All projects should be preregistered before data collection. This can be done with the [AEA registry](https://www.socialscienceregistry.org/) or by creating an [Open Science Framework](https://osf.io/) project.

## 4. Data collection

Data collection may be done in a physical lab space, or on [Amazon Mechanical Turk](https://www.mturk.com/).  To publish experiments to mTurk, you can use the [mTurkR package](https://cran.r-project.org/web/packages/MTurkR/MTurkR.pdf).

## 5. Analysis and Writing

Before beginning the analysis process, make sure the project directory is properly version controlled and [organized](https://github.com/naecker-lab/lab-manual/wiki/Repository-Structure).  

The analysis should be performed entirely by version-controlled scripts that go from raw data to the final output.  This process should be controlled by a Makefile.  The typical steps are as follows:

- Clean the data, going from raw .csv files to a single R data file containing multiple well-organized data frames. For an experimental project, there will typically be the following data frames:

   + A data frame at the participant level, which contains participant demographics, session info, etc.
   + A data frame at the response level, where each row is a single response to a single choice problem by a single participant.
   + A data frame that describes each choice problem in the experiment (eg where each line is a single budget set they were selecting from).

- Perform any estimation of models, especially ones that are computationally intensive or are used in both the slides and the paper.

- There should then be one or more [R Markdown](https://rmarkdown.rstudio.com/) scripts that contain the text of the paper slides, as well as the code to produce the final graphics and tables. 

- Bibliography management should be done with [Bibtex](http://www.bibtex.org/).

### References

- [LangCog Lab Onboarding Guide](http://babieslearninglanguage.blogspot.com/2017/01/onboarding.html)