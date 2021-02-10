# Template engines 

Voordat ik een template engine ging installeren heb ik eerst onderzocht wat een template engine eigenlijk is en heb ik onderzoek gedaan naar meerdere template engines. Degene die ik heb gekozen heb ik verder uitgelicht.

## Wat is een template engine?  

Een template engine is eigenlijk een soort hulpmiddel met het schrijven voor bijvoorbeeld HTML je kan met een template engine variables maken voor HTML en heb je shortcuts voor code. Als je de template engine heb geheerst is het veel simpel of HTML te maken en later te manipuleren. 

## Onderzoek

De **template engines** die ik heb onderzocht zijn: 
- Handlebars 
- Pug
- EJS
- Mustache 

De twijfel was na het onderzoek nog tussen **Pug** of **EJS**. 

## Pug
 
**pros:**
- Minder code 
- Makkeljke syntax (er verdwijnt vooral syntax)
- Snel te leren

**cons:**
- Is soms beperkt.
- Heeft sommige shortcuts niet waardoor je even meer moeite moet doen. 

## Ejs
 
**pros:**
- Je hebt veel shortcuts.
- Snel te leren want de syntax (elementen) zijn bijna hetzelfde. 
- Je kan grote code (lists, forms) heel klein schrijven. 
 
**cons:** 
- Het is even wennen. 
- Nieuwe tekens

## Conclusie 

Voor dit project neig ik te kiezen voor: EJS

De grootste reden hiervoor is omdat, ik een filter feature gaat maken waar het voor kan komen dat ik lange lists moet maken met opties om uit de kiezen nu heb ik een beetje onderzoek gedaan en gezien dat je lists heel klein kan coderen via EJS hier een voorbeeld: 

 ul <br>
    <% results.forEach(function(result){ %> <br>
        li><%= result %></li <br>
    <%  }); %>
/ul 

Hier staat eigenlijk een lijst met resultaten met hoeveel li items er ook in zouden zitten. 

In de les zal ik nog de mening vragen van de docent of dit wel echt de meest correcte keuze is. 

## Resources

- [What is a template engines? (Jade & EJS)](https://www.youtube.com/watch?v=mDvTWYc4b7g)
- [Handlebars.js](https://www.npmjs.com/package/handlebars)
- [What are the pros and cons of both Jade and EJS for Node.js templating?](https://stackoverflow.com/questions/16513168/what-are-the-pros-and-cons-of-both-jade-and-ejs-for-node-js-templating)
- [NodeJS For Beginners: Getting Started With EJS Templates With Express](https://www.youtube.com/watch?v=VM-2xSaDxJc&t=86s)
- [Jade Template Engine](https://www.tutorialsteacher.com/nodejs/jade-template-engine)