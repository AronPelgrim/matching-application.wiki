## Context
Context is altijd de waarde van het trefwoord 'this'. Dit is een verwijzing naar het object dat de momenteel uitgevoerde code 'bezit' of de functie waar deze naar wordt gekeken. Daarom heeft dit sleutelwoord verschillende waarden, afhankelijk van waar het wordt gebruikt. De waarde van 'this' hangt af van het object waarop de functie wordt uitgevoerd of aangeroepen.

In dit voorbeeld wordt de functie globaal gedefinieerd en onder een object gebruikt. De waarde van dit sleutelwoord hangt af van de functie die wordt aangeroepen, niet waar de functie is gedefinieerd.

```javascript
function func () {
    return this;
}

var obj = {
    method: func
};
```