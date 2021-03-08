## My Git Commands

_Na het zien van de repo's over Git heb ik een lijst opgesteld met de commands die ik waarschijnlijk het meest ga gebruiken._

`git init` = Om van je local-repo een git-repo te maken. 

`git clone` = Om een git-repo te clonen naar een local-repo.

`git pull `= Om de gekoppelde files van GitHub de kopiëren naar je local-repo.
  
`git add .` = Om alle files te 'stagen'.

`git status` = Om te zien in welke fases te files staan. 
 
`git commit` = Om de toegevoegde files te 'commiten' met een comment.
 
`git push` = Om de files definitief naar GitHub te pushen. 

`git branche` = Om onder andere een branche aan te maken in je GitHub. 

`git log` = Om de geschiedenis van je 'commits' te zien. 

## Git Strategie 

_Voor het dagelijkse gebruik van Git zal ik me houden aan de vier basis-stappen._

1. `git pull`
1. `git add .` 
1. `git commit "yourComment"` (belangrijk om duidelijk git commits te schrijven / git log) 
1. `git push`

**En dat steeds weer opnieuw.**

***

Het komt ook is voor dat je iets anders wil doen zoals; het 'clonen' van een repo of het aanmaken van een nieuwe branch 
wat zeker van toepassing is, maar niet in mijn dagelijkse git strategie hoort. 

git-commands die ook bij de strategie horen maar niet altijd van toepassing zijn: 

* `git status `
* `git log `
* `git checkout `

git-commands die vaak een enkele keer nodig zijn: 

* `git init `
* `git clone`

### Issues & Pull Requests

Issues & Pull Requests ga ik zeker gebruiken, maar ik denk dat ik dit het liefst doe via GitHub in plaats van Git via de terminal. 
Ik vind dit overzichtelijker en visueel beter om te beheren. 


## Ask yourself upon completion:

How does the app **instance work**?
 
_"Instances are the basic building blocks of App Engine, providing all the resources needed to successfully host your application. At any given time, your application can be running on one or many instances with requests being spread across all of them."_ 

What makes it possible you can do things like **app.get** or **app.listen**?

Wat het mogelijk maakt is je server in mijn geval de express.js. Because the app.get() is a function that routes the HTTP GET Requests to the path which is being specified with the specified callback functions (/index.html).

What are the **req** and **res** **parameters**?

`req` = is an object containing information about the HTTP request that raised the event.

`res` = In response to `req`, you use `res` to send back the desired HTTP response.

## Resources 

- [Git Tips](https://github.com/git-tips/tips) | GitHub, hemanth
- [Git Flight Rules](https://github.com/k88hudson/git-flight-rules/) Github, RichardLitt
- [App instance](https://cloud.google.com/appengine/docs/standard/java/how-instances-are-managed) | Google Cloud
- [app.get](https://www.geeksforgeeks.org/express-js-app-get-request-function/#:~:text=The%20app.,the%20middleware%20to%20your%20application.) | GeeksforGeeks (2020)
- [req, res and parameters](https://stackoverflow.com/questions/4696283/what-are-res-and-req-parameters-in-express-functions#:~:text=3%20Answers&text=req%20is%20an%20object%20containing,parameters%20can%20be%20named%20anything.) | Stackoverflow (2011)




