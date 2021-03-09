## Hoisting
In JavaScript is Hoisting het standaardgedrag waarbij alle declaraties bovenaan het bereik worden verplaatst voordat de code wordt uitgevoerd. In feite geeft het een voordeel, dat ongeacht waar functies en variabelen worden gedeclareerd, ze naar de top van hun bereik worden verplaatst door de JavaScript engine, ongeacht of hun bereik globaal of lokaal is. Het stelt je in staat om functies aan te roepen voordat je ze in de code schrijft. 

De onderstaande code geeft een undefined.
```javascript
console.log(name); // Geeft undefined 
var name = 'Mukul Latiyan';  
```

Dat komt doordat de Javascript engine alleen de declaratie hoist, hieronder wordt duidelijk wat de JavaScript engine leest.
```javascript
var name; 
console.log(name); // Geeft undefined 
name = 'Mukul Latiyan';  
```

Bij functions gebeurt in principe hetzelfde. 
```javascript
function fun(){ 
    console.log(name); 
    var name = 'Mukul Latiyan';  
} 
fun(); // Geeft undefined 
```

De bovenstaande functie wordt gelezen als:
```javascript
function fun(){ 
    var name; 
    console.log(name); 
    name = 'Mukul Latiyan'; 
} 
fun(); // Geeft  undefined 
```

Om deze fout te vermijden, kan je ervoor zorgen dat je de variabele tegelijkertijd declareert en toewijst, voordat je deze gebruikt. Zoals in de onderstaande code wordt gedaan.
```javascript
function fun(){ 
    var name = 'Mukul Latiyan'; 
    console.log(name); // Mukul Latiyan 
} 
fun(); 
```

### Bronnen
GeeksforGeeks. (2020, 8 januari). JavaScript | Hoisting. Geraadpleegd op 9 maart 2021, van https://www.geeksforgeeks.org/javascript-hoisting/