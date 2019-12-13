
# Git how-to
- Learn about pull, push, add, commit, etc
	- If merge conflict, the editor that pops up is vim <3
	- So learn vim as well; the built-in tutorial takes 30 min
- Learn how branches work in git [Git - Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

# Workflow
- Create an issue if there’s a question/bug (can directly create from code, too). Or pick an issue to work on (assign yourself to it)
![28055A40-D115-4B03-9D3D-81004AE0DEA8](https://user-images.githubusercontent.com/8374573/70835705-e1ad0280-1dcb-11ea-946c-ababdca01c0a.png)
- Fetch & merge from the master branch every time before you start working on your branch
- Don’t forget to write tests for new code and write documentation.
- When you’re done, commit and push to the remote.
	- Write issue number so that the issue closes, like “changes for issue \#41” 
- Check 
	- For debugging: check locally `devtools::check(remote = TRUE)`
	- Check on [Travis CI - Test and Deploy with Confidence](https://travis-ci.com) and see if build passes.
	- Review test coverage at codecov.io for the new code
- If you completed an issue on GitHub, submit a pull request, so that the changes get to be merged to the master branch
	- Informative pull request title/message: add issue number, like `#14`
	- Xiaoying will merge those pull requests at the weekly meeting

![0FFC5FD2-B8AC-4D9C-A81A-21FFDA04CADB](https://user-images.githubusercontent.com/8374573/70835704-e1146c00-1dcb-11ea-866e-42d12be0d175.png)




# Working on a package
- The basics: [Writing an R package from scratch](https://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/) 
	- A longer intro, also part of a book:  [Introduction](http://r-pkgs.had.co.nz/intro.html) 
- It’s important to reload the package every time you make changes to the packages source code, so reload with `Ctrl/Cmd + Shift + L` or `devtools::load_all()`
- To fix some dependency complaints and to update documentation to the `NAMESPACE` file, do `devtools::document()`

## Writing unit tests
- Also remember to review or complete the documentation for the code you work on. R package documentation convention: [Object documentation · R packages](http://r-pkgs.had.co.nz/man.html)
- Examples of unit tests
	- [tidybayes/tests/testthat at master · mjskay/tidybayes · GitHub](https://github.com/mjskay/tidybayes/tree/master/tests/testthat)
	- [productplots/test-division.r at master · hadley/productplots · GitHub](https://github.com/hadley/productplots/blob/master/tests/testthat/test-division.r)

# How ggplot custom geoms works
- Custom geom examples
	-  [Extending ggplot2](https://cran.r-project.org/web/packages/ggplot2/vignettes/extending-ggplot2.html) 
	 - [tidyverse/ggplot2](https://github.com/tidyverse/ggplot2/wiki/Creating-a-new-geom) 
	 - [https://github.com/eclarke/ggbeeswarm](https://github.com/eclarke/ggbeeswarm) 
	 - [Distribution + interval plots (eye plots, half-eye plots, CCDF barplots, etc) for samples (ggplot stat) — stat_sample_slabinterval • tidybayes](http://mjskay.github.io/tidybayes/reference/stat_sample_slabinterval.html)
