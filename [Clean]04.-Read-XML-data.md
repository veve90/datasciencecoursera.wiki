```
fileURL <- "http://....xml"
doc <- xmlTreeParse(fileURL,useInternal=TRUE)
rootNode <- xmlRoot(doc)
xmlName(rootNode)


names(rootNode)

rootNode[[1]]
rootNode[[1]][[1]]
xmlSApply(rootNode,xmlValue)
xmlSApply(rootNode,"//name",xmlValue)
xmlSApply(rootNode,"//price",xmlValue)


doc <- htmlTreeParse(fileHTMLURL,useInternal=TRUE)
scores <- xmlSApply(rootNode,"//li[@class='score']",xmlValue)

```