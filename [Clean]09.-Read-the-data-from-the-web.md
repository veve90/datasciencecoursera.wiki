```
con = url("string url..")
readLines(con)


library(httr)
html2 = GET(url)
content2 = content(html2,as="TEXT")
parsedHTML = htmlParse(content2,asText=TRUE)
xpathSApply(parsedHTML ,"//title",xmlValue)


pg2 = GET("url..",authentificate("user","pass"))
pg2
names(pg2)


google = handle("http://google.com")
pg1 = GET(handle=googlepath="/",)

````
