# Developer Notes

## External Pointers (including RcppR6)
* Rcpp XPtr behavior: is it possible to print how many memory cells are freed up when an XPtr is deleted (finalizer called, garbage collected, C++ object deleted...we hope)?
* Any time you want to have a RcppR6 object live inside of a R6 object as a field, you have to do it upon initialization, NOT in the class definition (ie; the definition of `R6ClassGenerator`). If you mess up and do that, then all instantiations of the class will point to the same RcppR6 object. Instead, do it in the constructor.

## Environments
* Write a function for MASHcpp::HashMap that should be assigned to live in the `private$storage` and finds all values in that environment and applies a function across them (should do a check that the function does not return anything?). This is how we will do `eapply` without output across these things until I figure out the C code.