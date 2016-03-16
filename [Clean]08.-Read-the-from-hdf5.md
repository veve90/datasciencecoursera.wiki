Can be used to optimize read and write from/to file.


```
df <- data.frame(1L:5L,seq(0,1,length.out=5),c("&","a","vc","dsq","dsq",stringsAsFactors=FALSE))
h5write(df,"exqample.h5","df")
h5ls("exqample.h5")


h5read("data","datasetName/subdataset")

h5write(c(11,12,13),"exqample.h5","foo/A",index=list(1:3,1))


```