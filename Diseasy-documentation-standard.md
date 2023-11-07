The `diseasy` documentation describes best practices for different types of documentation: Roxygen, in-line and super-documentation.

# Roxygen documentation
The `diseasy` roxygen documentation is heavily inspired by the [mlr3 R6 documentation standard](https://github.com/mlr-org/mlr3/wiki/Roxygen-R6-Guide).

This documentation should be generated using "templates" where possible to ensure uniform expression of the documentation.

The exact method for using templates is currently under development.

# in-line documentation
Code within `diseasy` should adhere to "clean code" principles.

That is, function and variable names should be meaningful such that in-line documentation can describe what the code *does* not what the variables and functions *are*.

While the Tidyverse Style Guide specifically states code comments should be used "to explain the 'why' not the 'what' or 'how'", following the above will reduce the amount of comments in your code.
However, the things that *still* need commenting may require insight provided by explaining the 'what' or 'how'.

# super-documentation
The `diseasy` package should come with an abundance of vignettes showcasing the use of the package rather than relying on the Roxygen documentation alone to teach the user how the package works.