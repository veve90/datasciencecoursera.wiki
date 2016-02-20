# Reading/Write Tabular data
* read.data / write.data ==> one of the most common
* read.table/ write.table ==>read/write tabular data
* read.csv/ write.csv ==>< read/write tabular data
* readLines/ writeLines ==> read/Write any type of files
* dget/dput ==> read/write R objects 
     * dumping and dputing
     * text formats that has a bit more metadata , for example classess of the columns ..
     * y <- data.frame(a=1,b=2)
     * dput(y)
     * dput(y,"file.R")
     * dget("file.R")
     * dump(c(a,b),"fileToDump.R") ==> like dput just in better :D
* unserialize/werialize ==> read single R objects into R

# Reading/Writing large tables
* read the help page from read.table
* make a rought calculation of how much memory I need
     * X = number of rows * number of columns * 8(bytes if numeric types) = 1.34 GB
     * rule of thumb : consider 2*X ==> 3 GB
* set comment.char = ""
* use the  colCalsses argument ==> read.table("fileName.csv",colClasses="numeric")
      * a smarter way to do it
      * initial <- read.table("fileName.csv",nrows=10)
      * classes <- sapply(initial, class)
      * allData <- read.table("fileName.csv",colClasses = classes)

# Connections ==> like connections to database / create, close
* files
* gzfile
* url
