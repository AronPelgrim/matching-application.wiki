## Context
Context is altijd de waarde van het trefwoord **'this'**. Dit is een verwijzing naar het object dat de momenteel uitgevoerde code bezit of de functie waar deze naar wordt gekeken. Daarom heeft dit sleutelwoord verschillende waarden, afhankelijk van waar het wordt gebruikt. De waarde van 'this' hangt af van het object waarop de functie wordt uitgevoerd of aangeroepen.

```javascript
var person = {
  firstName: "Aron",
  lastName : "Pelgrim",
  id     : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

De omgeving (of scope) waarin een regel wordt uitgevoerd, staat bekend als de execution context. De JavaScript-runtime houdt een stapel van deze execution contexts bij, en de execution context die bovenaan deze stack aanwezig is, is degene die momenteel wordt uitgevoerd. Het object waarnaar dit verwijst, verandert elke keer dat de execution context wordt gewijzigd.

Als standaard is de execution context van een execution, globaal. Wat betekent dat als een code wordt uitgevoerd als onderdeel van een eenvoudige functieaanroep, dit verwijst naar een globaal object.

```javascript
function foo () {
	console.log("Simple function call");
	console.log(this === window); 
}

foo();	//Geeft 'true' weer op console
console.log(this === window) //Geeft 'true' weer op console
```

### Bronnen
JavaScript this. (z.d.). Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_this.asp

Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Geraadpleegd op 9 maart 2021, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

P. (2020, 4 mei). Understanding the “this” Keyword in JavaScript - Better Programming. Geraadpleegd op 9 maart 2021, van https://betterprogramming.pub/understanding-the-this-keyword-in-javascript-cb76d4c7c5e8
