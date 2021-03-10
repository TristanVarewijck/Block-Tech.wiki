## Cheat-Sheet for writing clean code

Het maakt de computer niet uit hoe je code is geschreven als het maar werkt. Maar mensen die geïnteresseerd zijn in jouw code ,omdat je er samen aan werkt of het is Open Source moeten het ook kunnen lezen. Hier kunnen we voor zorgen door het schrijven van 
**'Clean code JavaScript'** 

In dit document zal ik meerdere onderwerpen aan kaarten over hoe je clean code kan schrijven en zal ik een aantal voorbeelden laten zien. 
Er zijn natuurlijk meer manieren maar dit zijn de manieren die ik begrijp en heb toegepast. De voorbeelden komen uit mijn eigen code. 

## Variables
De namen van je variables zijn heel belangrijk. Het moeten namelijk duidelijke en leesbare variables zijn. 

**Not to do:** 

<img alt="varNietDoen" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/var-nietDoen.png" width="600">

**To do:** 

<img alt="varDoen" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/var-doen.png" width="600">
 
Jij weet misschien wat `const fB` betekent maar buitenstaanders kunnen dit niet weten. 

## Linting
Doormiddel van Linters kan je onenigheden uit je code verwijderen zoals: spaces, of "" in plaats van '' maar ook het goed gebruik van const en let. Het zijn dingen die je code toch beter en logischer maken. 

**Before:**

<img alt="beforeLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/lintingBefore.png" width="500">
 
**After:**
 
<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/lintingAfter.png" width="500">

## Formatting
Door je code te 'formatten' zorg je er eigenlijk voor dat je code netjes word gemaakt, doordat spaces en ruimte tussen stukken code worden gefixed na het 'formatten' is je code beter geordend en beter leesbaar. 

**Before:**

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/noFormat.png" width="500">

**After:**

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/yesFormat.png" width="500">

## Comments
Om je code goed over te brengen is het belangrijk dat je op tijd inspringt met 'comments'. Comments maken het veel makkelijker om stukken code te begrijpen. Een comment hoeft niet lang te zijn als het maar duidelijk maakt waar het stuk code over gaat en wat het dient. 

**Not to do:** 

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/noComment.png" width="600">

**To do:**

<img alt="afterLinting" src="hhttps://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/yesComment.png" width="600">

## Avoid positional markers
Een aanvulling voor het toevoegen van comments is dat je ze niet gebruikt om secties in je code te maken 1 regel is genoeg om het begrijpbaar te maken. Als je, je code 'clean' houd is het al begrijpbaar je hoeft je comments niet uitgebreid of heel opvallend te maken! 

**Not to do:**

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/avoidthis.png" width="700"> 

**To do:** 

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/dothis.png" width="600">

## Function names should say what they do
Aangezien een functie iets in gang zet is het belangrijk om de functie naam dit te laten omschrijven zo krijg je een idee van wat de function doet en is het minder moeilijk te begrijpen. 

De volgende functie laat een filter scherm verdwijnen. 

**Not to do:** 

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/nogoodfiltername.png" width="600">

**To do:**

<img alt="afterLinting" src="https://github.com/TristanVarewijck/Block-Tech/blob/master/images/wiki/goodfiltername.png" width="600">


## Resource

- [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript#formatting) | GitHub, ryanmcdermott 

