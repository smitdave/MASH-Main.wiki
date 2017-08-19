# Developer Notes

## External Pointers
* Rcpp XPtr behavior: is it possible to print how many memory cells are freed up when an XPtr is deleted (finalizer called, garbage collected, C++ object deleted...we hope)?

## Environments
* Write a function for MASHcpp::HashMap that should be assigned to live in the `private$storage` and finds all values in that environment and applies a function across them (should do a check that the function does not return anything?). This is how we will do `eapply` without output across these things until I figure out the C code.