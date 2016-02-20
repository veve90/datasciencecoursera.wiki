# Subsetting  Vectors
* [ ==> substracting vectors
    * x[1:2]
    * x[x > "a"]
    * u <- x > "a" ==> logical vector true/false vector
    * only this type of substracting can be used for getting multiple columns at once


# Subsetting  Lists
* [[ ==> substract from list/data.frame . The result is not necessary a list/data.frame
    * x <- list(foo=1:4,boo=1.6)
    * x[1] ==> a list that contains a sequence from 1 to 4 and that is called foo
    * x[[1]] ==> a qequence from 1 to 4
    * x$bar ==> I get a number
    * x[["bar"]] ==> I get a number
* $ ==> extract from list/data.frame by names. The result it may or may not be of the same class of the original object.
     * cannot be used for computed values x$value


# Subsetting  Matrices
* x <- matrix(1:6,2,3)
* x[1,2]
* x[1,]
* x[,2]
* x[1,2,drop=FALSE] ==> will get a 1 by 1 matrix with the number 
