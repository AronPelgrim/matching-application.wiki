## Hoisting
De globale uitvoeringscontext in JavaScript kent twee fasen: creatie en uitvoering. Tijdens de aanmaakfase verplaatst de JavaScript-engine de variabelen en functieverklaringen naar de bovenkant van de code. Dit concept staat bekend als hoisting.

Variabele hoisting betekent dat de JavaScript-engine de variabeledeclaraties naar de bovenkant van het script verplaatst. In het volgende voorbeeld wordt de countervariabele gedeclareerd en wordt de waarde ervan op 1 ingesteld.

```javascript
console.log(counter);
var counter = 1;
```

De eerste regel code veroorzaakt geen fout omdat de JavaScript-engine de variabeledeclaratie naar de bovenkant van het script verplaatst. Eigenlijk leest de JavaScript-engine de code als volgt.

```javascript
var counter;

console.log(counter);
counter = 1;
```