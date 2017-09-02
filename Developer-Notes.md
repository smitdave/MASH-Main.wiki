# Developer Notes

## Package Development
* After making a new package, before doing anything, delete NAMESPACE and run: `roxygen2::roxygenize('.', roclets=c('rd', 'collate', 'namespace'))` to force roxygen2 to overwrite existing NAMESPACE and manage that file from here on out.
* Stuff Hadley doesn't cover in the book: http://kbroman.org/pkg_primer/

## External Pointers (including RcppR6)
* Rcpp XPtr behavior: is it possible to print how many memory cells are freed up when an XPtr is deleted (finalizer called, garbage collected, C++ object deleted...we hope)?
* Any time you want to have a RcppR6 object live inside of a R6 object as a field, you have to do it upon initialization, NOT in the class definition (ie; the definition of `R6ClassGenerator`). If you mess up and do that, then all instantiations of the class will point to the same RcppR6 object. Instead, do it in the constructor.

## Environments
* Write a function for MASHcpp::HashMap that should be assigned to live in the `private$storage` and finds all values in that environment and applies a function across them (should do a check that the function does not return anything?). This is how we will do `eapply` without output across these things until I figure out the C code.
* WRT above note, it appears Defn.h is not an exported header (check Makefiles for r-source code to confirm); then I should do something like the Rcpp people here: http://dirk.eddelbuettel.com/code/rcpp/html/Environment_8h_source.html, especially `find()` which calls `Rf_eval()`; seems to line up with `do_eapply` from the envir.c source code.