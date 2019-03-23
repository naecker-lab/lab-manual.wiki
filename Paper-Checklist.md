Before a new draft of a manuscript is circulated or submitted, the following tasks should be performed.

- Make sure all unit tests are passing.
- Run `make clean-all` and then `make` to ensure paper compiles from raw data and code.
- Check that all references are updated (eg working papers that have now been published).
- Proofreading for grammar and spelling.
- Make sure all table and figure references are defined and correct.
- Make sure all factual claims in text match tables/figures or are otherwise supported.
- Make sure all figures print clearly in black-and-white.
- Check any mathematical/logical claims made in the paper are correct and documented.

Paper style guidelines:

- References to tables and figures should be capitalized. (Eg, "See Table 2" instead of "See table 2".) References to equations are *not* capitalized.
- Use the Oxford comma.
- Citations should be of the form Smith and Jones (2010), unless inside a parenthetical (Smith and Jones, 2010). Using the `natbib` LaTeX package, these can be accomplished with `\citet` and `\citep`, respectively.
- The paper title, sections, and subsections should have every world capitalized. Labels on graphs and tables, as well as the axes and headers, should have only the first word capitalized.

## References

- [LangCog Lab Paper Submission Checklist](http://babieslearninglanguage.blogspot.com/2017/01/paper-submission-checklist.html)