# LaTeX

Go here to install LaTeX on your computer: https://www.latex-project.org/get/

You will need to install both the LaTeX language itself and an editor to write and compile .tex files.
The standard Mac and Windows packages include both those things plus some other related tools in one big installation.

"Bible" for getting started: https://tobi.oetiker.ch/lshort/lshort.pdf

Several packages that allow you to make posters: http://tex.stackexchange.com/questions/341/how-to-create-posters-using-latex

May be helpful for making a page of a LaTeX document landscape: http://tex.stackexchange.com/questions/337/how-to-change-certain-pages-into-landscape-portrait-mode

When making a poster or paper that reports regression results, it is best to output the raw tex file of the regression to a specified location, and then use the `\input` command to add that table to the main file.  Details here: https://web.science.mq.edu.au/~rdale/resources/writingnotes/latexstruct.html

## Bibliographies

To add properly formatted citations and a bibliography, we use the [BibTex](http://www.bibtex.org/) system. Here is a [getting started guide](https://www.andy-roberts.net/writing/latex/bibliographies), and here is the [natbib package](http://merkel.texture.rocks/Latex/natbib.php), which has some useful functionality such as more flexible inline citation styles.

You don't have to type up the info (author, title, etc) for each bib entry by hand.  Rather, find the paper online and you will usually see some kind of link or button to download a citation in the BibTex format.  Simply copy the entry to the `.bib` file for the paper/project, and you are good to go.