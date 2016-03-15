```
library(jsonlite)
jsonData <- fromJSON("http://...")
names(jsonData)
jsonData$owner$repos


myJSON <- toJSON(iris,pretty=TRUE)
myData <- fromJSON(myJSON)
head(myData)
cat(myJSON)

```