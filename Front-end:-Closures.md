## Closures
Een closure is een concept in JavaScript waarbij een innerlijke functie toegang heeft tot de variabelen van de buitenste, insluitende functie (een scope chain). Een closure heeft drie scope chains; Het heeft toegang tot de variabelen van zijn eigen scope, gedefinieerd tussen de accolades. 
Het heeft toegang tot de variabelen van de buitenste functie. Ook heeft het toegang tot de globale variabelen. 

Hieronder is een voorbeeld van closure te zien waarbij de functie genaamd inner, toegang heeft tot zijn eigen ```var a```, maar ook tot ```var b``` van de functie daarbuiten.
```javascript
function outer() {
   var b = 10;

   function inner() {
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```

In JavaScript zijn closures het voornaamste concept dat wordt gebruikt om gegevensprivacy mogelijk te maken. Wanneer je closures gebruikt voor gegevensprivacy, vallen de ingesloten variabelen alleen binnen de scope van de bevattende (buitenste) functie.

### Bronnen
Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 9 maart 2021, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

Elliott, E. (2020, 26 augustus). Master the JavaScript Interview: What is a Closure? Geraadpleegd op 9 maart 2021, van https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36