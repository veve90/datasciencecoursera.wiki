# Reading/Write Tabular data
* read.data / write.data ==> one of the most common
* read.table/ write.table ==>read tabular data
* read.csv/ write.csv ==>< read tabular data
* readLines/ writeLines ==> read any type of files
* dget ==> read R objects 
* unserialize/werialize ==> read single R objects into R

# Reading/Writing large tables
* read the help page from read.table
* make a rought calculation of how much memory I need
* set comment.char = ""
* use the  colCalsses argument ==> read.table("fileName.csv",colClasses="numeric")
      * a smarter way to do it
      * initial <- read.table("fileName.csv",nrows=10)
      * classes <- sapply(initial, class)
      * allData <- read.table("fileName.csv",colClasses = classes)

