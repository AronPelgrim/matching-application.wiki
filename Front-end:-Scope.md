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

Een interessante eigenschap van scopes is dat ze kunnen worden genest. In het volgende voorbeeld maakt de functie run () een bereik aan, en binnen een if voorwaarde codeblok maakt een ander bereik aan.

```javascript
function run() {
  // "run" function scope
  const message = 'Run, Forrest, Run!';

  if (true) {
    // "if" code block scope
    const friend = 'Bubba';
    console.log(message); // 'Run, Forrest, Run!'
  }

  console.log(friend); // throws ReferenceError
}

run();
```