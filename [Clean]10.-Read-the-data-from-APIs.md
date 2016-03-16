```
myapp = oauth_app("twitter",key="consumer key", secret="consumer secret")
sig = sign_oauth1.0(myapp,token="your token",token_secret="your secret token")
homeTL = GET("http://...",sig)



```