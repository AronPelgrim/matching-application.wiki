# Linters
## ESLint
De populariteit van ESLint is hoog. Een groot deel ervan komt voort uit het flexibele karakter van ESLint. ESLint laat je niet alleen zijn geavanceerde linting-regels aanpassen en integreren met belangrijke code-editors, maar het laat je ook gemakkelijk verschillende plug-ins aan toe voegen. Je kan de parser-opties specificeren en ook kiezen welke JS-taalstandaard u tijdens het linting-proces wilt ondersteunen. Dit betekent dat je je scripts niet alleen controleert aan de hand van de standaard ECMAScript 5-syntaxis, maar u kunt dit ook doen aan de hand van de JSX-, ECMAScript 6- en ECMAScript 7-syntaxis.

## JSHint
Oorspronkelijk was dit een community-gestuurd project om een ​​meer configureerbare versie van JSLint te maken. Met JSHint kan je alle linting-opties aanpassen en de configuratie afzonderlijk opslaan. Deze optie maakt van JSHint een veelzijdige linter, omdat het gemakkelijk kan worden hergebruikt voor projecten van elke omvang. Het kan worden gebruikt om vanilla JavaScript te linten, en het heeft ook uitgebreide ondersteuning voor veel JS-libraries zoals Node.js, Mocha, jQuery en Mootools.

## JSLint
JSLint is een betrouwbare JavaScript-linting-tool die JSON-tekst en JavaScript-broncode kan verwerken. Het wordt ook geleverd met een configuratie die de best practices van JS volgt. Hoewel JSLint nogal wat opties heeft waaruit u kunt kiezen, kan je er geen aangepaste regels aan toevoegen of functies uitschakelen.

## JSCS
Het doel van JSCS, is om ontwikkelaars een middel te bieden om zich aan een bepaalde coderingsstijlgidste houden. Het verschilt ook van andere linting-tools omdat het niets doet, tenzij de gebruiker het opdracht geeft om een ​​preset te gebruiken. Met JSCS kan je je eigen aangepaste configuratie maken, maar het heeft ook verschillende voorinstellingen van projecten zoals voorinstellingen voor coderingsstijlen van Google of Wikimedia. Het ondersteunt ook aangepaste rapporteurs en lost je opmaakfouten automatisch op, zodat je ze niet steeds één voor één hoeft te controleren.

## Conclusie
Omdat ik nog geen ervaring heb met linters, volg ik de menigte en kies ik voor ESlint. Het is bij dit project belangrijk dat je je eigen regels kan instellen bij gebruik. Dat kan met ESlint perfect. Bij een volgend project zou ik best kiezen voor een andere linter, omdat iedere linter waarschijnlijk zijn voordelen heeft.

## Mijn gebruik van ESlint
Om zowel ESlint als Prettier te installeren, heb ik de tutorial van Wes Bos gekeken en deze uitgevoerd. Deze werd ook aangeraden in de github repo van project Tech en hij bevalt goed.

### Welke stappen heb ik gevolgd?
1. Ik ben begonnen met het installeren van ESlint als extensie.
2. Ik heb een ```.eslintrc``` file aangemaakt.
3. Ik heb de volgende command uigevoerd om de juiste packages te installeren. 
```
npx install-peerdeps --dev eslint-config-wesbos
```
4. In de ```.eslintrc``` file heb ik een aantal regels code gezet om gebruik te maken van de setup van Wes bos. 
```json
{
  "extends": [
    "wesbos"
  ]
}
```
5. Vervolgens wil ik een aantal regels customizen, en dat heb ik gedaan door dit in de ```.eslintrc``` toe te voegen. Ik heb bijvoorbeeld de regel no-console uitgeschakeld en no-unused-vars voor ESlint. Ik gebruik de console.log namelijk wel en niet alleen voor debuggen en ik declareer ook een aantal variabelen die ik daarna niet gebruik. Door daar 0 te zetten geeft ESlint me geen error en ook geen warning. Verder heb ik nog wat regels voor prettier aangepast.
```json
{
  "extends": [
    "wesbos"
  ],
  "rules": {
    "no-console": 0,
    "no-unused-vars": 0,
    "prettier/prettier": [
      "error",
      {
        "singleQuote": true,
        "printWidth": 120,
        "tabWidth": 5
      }
    ]
  }
}
```
6. Om ervoor te zorgen dat VS code het linten en formatten voor mij gaat doen, moet ik nog een paar regels code in de ```settings.json``` zetten. 
```json
{
    "launch": {
        "configurations": [],
        "compounds": []
    },
    "editor.formatOnSave": true,
    "eslint.alwaysShowStatus": true,
    "editor.codeActionsOnSave": {
        "source.fixAll": true
    },
}
```

### Hoe werkt het in mijn VScode?
Nadat ik alle stappen had  gevolgd werkt zowel prettier als ESlint top, ik krijg een foutmeldingen en waarschuwingen als ik iets verkeerd doe in de code en als ik de code niet netjes schrijf. Op het moment dat ik het bestand save wordt dit gefixt. 

**Deze code:**

![Knipsel](https://user-images.githubusercontent.com/74137185/114020954-6ef15180-9870-11eb-8fc2-68a16ed9c6ff.JPG)

**Wordt dus dit op het moment dat ik het bestand save.**

![Knipsel2](https://user-images.githubusercontent.com/74137185/114020958-6f89e800-9870-11eb-8fca-201f01e00574.JPG)

## Bronnen
* Oskow, K. (2020, 17 november). Top 10 Front-end Linting Tools for Web Development. Geraadpleegd op 10 maart 2021, van https://www.uplers.com/blog/top-10-front-end-linting-tools-web-development/
* Wes Bos. (2019, 12 maart). ESLint + Prettier + VS Code — The Perfect Setup [Video]. YouTube. https://www.youtube.com/watch?v=lHAeK8t94as
* W. (z.d.). wesbos/eslint-config-wesbos. GitHub. Geraadpleegd op 8 april 2021, van https://github.com/wesbos/eslint-config-wesbos
