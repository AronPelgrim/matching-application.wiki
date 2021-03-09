## Scope
Scope in JavaScript verwijst naar de huidige context van code, die de toegankelijkheid van variabelen voor JavaScript bepaalt. De twee soorten bereik zijn **lokaal en globaal**. Globale variabelen zijn variabelen die buiten een blok worden gedeclareerd en lokale variabelen zijn variabelen die binnen een blok worden gedeclareerd.

```javascript
// Initialiseer een globale variable
var species = "human";

function transform() {
  // Initialiseer een locale, function-scoped variable
  var species = "werewolf";
  console.log(species);
}
```

De nieuwe trefwoorden **let en const** hebben een blokscope. Dit betekent dat er een nieuwe, lokale scope wordt gemaakt van elk type blok, inclusief functies, if-statements en for en while-loops.

```javascript
var fullMoon = true;

// Initialiseer een globale variable
let species = "human";

if (fullMoon) {
  // Initialiseer een, blok-scoped variable
  let species = "werewolf";
  console.log(`It is a full moon. Lupin is currently a ${species}.`);
}

console.log(`It is not a full moon. Lupin is currently a ${species}.`);
```
```
It is a full moon. Lupin is currently a werewolf.
It is not a full moon. Lupin is currently a human.
```

Een interessante eigenschap van scopes is dat ze kunnen worden genest. In het volgende voorbeeld maakt de function run () een bereik aan, en binnen een if voorwaarde codeblok maakt een ander bereik aan.

```javascript
function run() {
  // "run" function-scope
  const message = 'Run, Forrest, Run!';

  if (true) {
    // "if" code blok-scope
    const friend = 'Bubba';
    console.log(message);
  }

  console.log(friend); 
}

run();
```
```
Run, Forrest, Run!
ReferenceError
```

### Bronnen
Rascia, T. (2021, 3 maart). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd op 9 maart 2021, van https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#difference-between-var,-let,-and-const

Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Geraadpleegd op 9 maart 2021, van https://dmitripavlutin.com/javascript-scope/