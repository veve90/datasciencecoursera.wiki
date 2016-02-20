**Source of notes:** https://www.coursera.org/learn/r-programming

# History
* R is an implementation of the S language
* S was created at the Bell Labs
* The basic ideea is that people can start using the language without having to know how to program
* in 1995 R become free 
* in 2000 we had the first stable verion of R
* in 2013 the version 3.0.2 was released


## R
* is a free software
* runs on almost every platform
* active mailing lists: R-help, R-devel, stackoverflow
* CRAN ==> the archive network for R packages
* base system ==> there are fundamental packages
* recommanded packages ==> commenly used packages
* there are about 4000 packages (not controlled, uploaded by users)


## R notes
* comment #
* assignements ->
* print print(x) or x
* sequence from 1 to 20 1:20

### R Atomic Classes
* character
* numeric (double precision real numbers)
* integer ==> 1L
* complex
* logical (true/false)

### R Objects
* All objects can have attributes ==> function attributes()
   * name
         * x <-1:3
         * names(x) <- c("1 name","2 name","3 name")
         * names(x)
         * y <- matrix(1:4,nrow=2,ncol=2)
         * dimnames(y) <- list (c("a","b"),c("c","d"))
   * dimension (matrice, array)
   * length
   * other attributes
* Vector ==> use the vector(type of object, length of vector) function
    * x <- c(0.1,0.3)
    * x <- 2:35
    * x <- vector("numeric",10)
    * if we do something like x <- c(1.7,"a") everything will be converted into strings because vectors can have only one type of objects
    * convert vector:  as.numeric(x), as.chacter(x), as.logical(x), as.complex(x)
    * single braquets when displayed
* Lists ==> as vectors just that we can have different kind of objects, double braquets
   * x <- list(1,2,3)
* Matrices ==> Vectors with a dimension attribute
   * x <- matrix(nrow=2,ncol=3)
   * dim(x)
   * attributes(x)
   * y <-1:4
   * z <-10:13
   * cbind(y,z)
   * rbind(y,y)
* Factors ==> used for categorical data without or with order example (female, male)
   * lm()
   * glm()
   * x <- factors(c("yes","no","yes","yes","yes")) ==> we will have the levels attribute
   * x <- factors(c("yes","no","yes","yes","yes"), levels("yes","no")) ==> important to explicity tell R when yes will be the explicit baseline level
* Data Frames
   * usually store tabular data
   * save lists
   * each line has the same length but each column can have different types
   * attributes: row.names
   * usually created by read.csv(), read.table()
   * x <- data.frame(first_column=1:4,second_column=(T,F,T,T))
   * nrow(x)
   * ncol(x)

   

## R special characters
* Inf ==> infinity
* NaN ==> Not a number ==> is.nana()
* Na ==>  missing value ==> is.na()

