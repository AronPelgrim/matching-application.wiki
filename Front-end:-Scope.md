## Scope
Scope in JavaScript verwijst naar de huidige context van code, die de toegankelijkheid van variabelen voor JavaScript bepaalt. De twee soorten bereik zijn **lokaal en globaal**. Globale variabelen zijn variabelen die buiten een blok worden gedeclareerd en lokale variabelen zijn variabelen die binnen een blok worden gedeclareerd.

```javascript
// Initialiseer een globale variable
var soort = "mens";

function transformeer() {
  // Initialiseer een locale, function-scoped variable
  var soort = "weerwolf";
  console.log(soort);
}
```

De nieuwe trefwoorden **let en const** hebben een blokscope. Dit betekent dat er een nieuwe, lokale scope wordt gemaakt van elk type blok, inclusief functies, if-statements en for en while-loops.

```javascript
var volleMaan = true;

// Initialiseer een globale variable
let soort = "mens";

if (volleMaan) {
  // Initialiseer een, blok-scoped variable
  let soort = "weerwolf";
  console.log(`Het is volle maan, de soort: ${soort}.`);
}

console.log(`Het is volle maan, de soort: ${soort}.`);
```
```
Het is volle maan, de soort: weerwolf.
Het is volle maan, de soort: mens.
```

Een interessante eigenschap van scopes is dat ze kunnen worden genest. In het volgende voorbeeld maakt de function groet () een bereik aan, en binnen een if voorwaarde codeblok maakt een ander bereik aan.

```javascript
function groet() {
  // "groet" function-scope
  const bericht = 'Hallo!';

  if (true) {
    // "if" code blok-scope
    const berichtAntwoord = 'Doei!';
    console.log(bericht);
  }

  console.log(berichtAntwoord); 
}

groet();
```
```
Hallo!
ReferenceError
```

### Bronnen
Rascia, T. (2021, 3 maart). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd op 9 maart 2021, van https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#difference-between-var,-let,-and-const

Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Geraadpleegd op 9 maart 2021, van https://dmitripavlutin.com/javascript-scope/