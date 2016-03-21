Usually we are adding adata:
* missigness data
* quantitative data

```
X$groups = cut(X$var1,breaks=quantile(X$var1))
table(X$groups)
table(X$groups,X$var1)

library(Hmisc)
X$groups = cut2(X$var1,g=4)


X$new_var=factor(X$var1)
class(X$new_var)
as.numeric(X$new_var)

```