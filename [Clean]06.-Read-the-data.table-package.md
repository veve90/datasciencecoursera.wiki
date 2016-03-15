* much faster than data frames for subsettings, merging...

```
library(data.table)
tables()


DT[2,]
DT[DT$y=a,]
DT[c(2,3)]
DT[,list(mean(x),sum(z))]
DT[,table(y)]
DT[,w=z*2]
DT[,m:={tmp <- (x+y);log2(tmp+5)}]
DT[,a:=x>0]
DT[,b:mean(x+w), by=a]

# count the number of times , grouped by the x variable
DT[, .N,by=x]

# set key
setkey(DT,x)
DT['a'] ==> filter by key


# you can read faster the data if you read it with a data frame
# you have to be careful about copying




```