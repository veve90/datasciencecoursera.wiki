```
install.packages("RMySQL")

connection <- dbConnect(MySQL(),user="fds",host="dqssdfs")
data <- dbGetQuery(connection ,"show databases;")
dbDisconnect(connection)



connection <- dbConnect(MySQL(),user="fds",host="dqssdfs",db="database_name")
data <- dbListTables(connection)
dbListFields(connection ,"table_name")
dbGetQuery(connection ,"SELECt count(*) FROM table_name;")
dbReadTable(connection,"table_name")


query <- dbSendQuery(connection, "SELECT ...WHERE ...")
data <- fetch(query)
data <- fetch(query,n=10)
dbClearResult(query)

dbDisconnect(connection)

```