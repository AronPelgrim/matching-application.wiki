## Scope
Scope in JavaScript verwijst naar de huidige context van code, die de toegankelijkheid van variabelen voor JavaScript bepaalt. De twee soorten bereik zijn **__lokaal en globaal__**. Globale variabelen zijn variabelen die buiten een blok worden gedeclareerd en lokale variabelen zijn variabelen die binnen een blok worden gedeclareerd.

```javascript
// Initialiseer een globale variable
var species = "human";

function transform() {
  // Initialiseer een locale, function-scoped variable
  var species = "werewolf";
  console.log(species);
}
```


De nieuwe trefwoorden **__let en const__** hebben een blokscope. Dit betekent dat er een nieuw, lokale scope wordt gemaakt van elk type blok, inclusief functies, if-statements en for en while-loops.