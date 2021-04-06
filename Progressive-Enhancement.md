# Progressive Enhancement 
## Wat is het?
Progressive Enhancement (PE) is een strategie die je kan inzetten voor webdesign. De kern van deze strategie, is het bouwen van websites met een sterke basis. Op deze manier heeft elke gebruiker, met elke browser of internetverbinding, toegang tot de basisinhoud en alle functionaliteiten van een webpagina. Er is dan ook een verbeterde versie van deze webpagina, die beschikbaar is voor gebruikers met betere browsersoftware of een snellere verbinding. Hoever deze verbeterde versie wordt uitgebreid maakt dus in principe niks uit, als die sterke basis maar aanwezig is. Zo hangen er geen functionaliteiten af van die verbeterde versie.

## Waarom wordt het gebruikt?
Er zijn meerdere voordelen te noemen van het gebruik van PE. Zoals ik al zei richt je je met PE op een sterke fundering. Je kan er zo voor zorgen dat je complexe functionaliteiten kan bouwen, zonder dat je je zorgen hoeft te maken over de basis. Als je die sterke basis overslaat en je maakt een complexe fucntionaliteit, kan je er later bijvoorbeeld achter komen dat deze niet op alle browsers werkt. Doordat je dit soort ongein niet zo snel zal tegenkomen als je PE gebruikt, wordt de onderhoud van de website een stuk beter.

## Wat zijn de verschillende lagen?
> 01. HTML

De eerste laag is schone, semantisch correcte HTML. Hierbij worden de juiste HTML tags gebruikt voor de juiste content en wordt er gezorgd dat alle inhoud wordt ingeladen via normale hyperlinks, zodat alle inhoud die moet worden ingeladen, ook werkt als de CSS en JavaScript uit staat. Deze laag moet dus zorgen voor de sterke basis. Zoals onderin de afbeelding wordt laten zien als voorbeeld, je taart kan er fantastisch uitzien maar zonder goede basis ben je nergens.

![Knipsel](https://user-images.githubusercontent.com/74137185/113738633-5d3c6c80-96ff-11eb-9579-fb10f274a6ea.JPG)

> 02. CSS

De tweede laag is CSS. Hiermee kan de visuele weergave van de inhoud van een website worden aangepast en verbeterd. De scheiding van websites in de drie lagen betekent dat de webontwerpen toegankelijk en bruikbaar moeten zijn voor iedere browser. Het is ook mogelijk om inhoud toe te voegen via CSS, maar dit is dus geen goede gewoonte omdat je je hiermee niet aan PE houdt. Een uitzondering is als deze inhoud niet essentieel is voor het HTML-document en bijvoorbeeld wordt gebruikt als styling. Zoals onderin de afbeelding wordt laten zien, kan je met CSS een extra laag aan de taart toevoegen, bestaande uit de opmaak.

![Knipsel2](https://user-images.githubusercontent.com/74137185/113738876-907efb80-96ff-11eb-9b34-325b0150c137.JPG)

> 03. JavaScript

De derde laag is JavaScript. Hiermee kan het gedrag van de websites worden bepaald en aangepast, waardoor er een verbeterde gebruikservaring kan worden geboden. Hierdoor kunnen dus complexe functionaliteiten worden toegevoegd aan een website, als extra laag op die sterke basis. In de afbeelding onderin wordt dit ook laten zien. Door het gedrag van de kaarsen wordt er extra functionaliteit toegevoegd aan de taart.

![Knipsel3](https://user-images.githubusercontent.com/74137185/113738927-9a086380-96ff-11eb-809d-8ae2f7d2a846.JPG)

## Hoe heb ik het toegepast?
Ik heb geprobeerd zo goed mogelijk de PE strategie in te zetten in het individuele project. Om te beginnen bewaar ik de drie lagen in gescheiden documenten. Ik heb eerst gekeken hoe ik de HTML goed zou kunnen opbouwen, zodat de website goed zou werken als ik de CSS en JavaScript zou weghalen. Dat heb ik gedaan door de HTML semantisch correct op te bouwen, zoals ik in het voorbeeld laat zien. 

```html
        <main id="index">
            <section>
                <h1>Nummer toevoegen</h1>
                <form method="POST" action="/index">
                    <input type="text" id="title" name="title" placeholder="Titel" required />
                    <input type="text" id="artist" name="artist" placeholder="Artiest" required />
                    <input type="text" id="genre" name="genre" placeholder="Genre" required />
                    <input type="submit" value="Toevoegen" />
                </form>
            </section>
        </main>
```

Door hier goed op te letten en dit toe te passen in alle HTML doucementen is het me gelukt om een sterke basis te vormen. Bij deze basis heb ik een laag CSS toegevoegd om de vormgeving te verbeteren. Verder heb ik geen JavaScript toegevoegd. Dit maakt in principe niet uit omdat dit dus niet noodzaklijk is voor de bruikbaarheid van de website. 

## Wat had ik beter kunnen doen?
Ook in het team project heb ik geprobeerd zo goed mogelijk de PE strategie in te zetten. Dit is over het alegemeen ook goed gelukt, behalve dat er één functionaliteit is toegevoegd die niet meer werkt op het moment dat de JavaScript wordt uitgezet. Namelijk de like button. Deze hoort namelijk over te schakelen naar "dislike" of "like" (afhankelijk van de status) als feedback naar de gebruiker zoals in de afbeeldingen is te zien. 

![Knipsel](https://user-images.githubusercontent.com/74137185/113758209-dfcf2700-9713-11eb-8c21-3310e08245c5.JPG)
![Knipsel2](https://user-images.githubusercontent.com/74137185/113758213-dfcf2700-9713-11eb-800a-841334d8e195.JPG)

Dat gebeurt in een ```if statement``` met deze code.

```JavaScript
likeButton.textContent = 'unlike';

likeButton.textContent = 'like';
```

Dit zouden we in het vervolg beter moeten oplossen met bijvoorbeeld een ```POST``` naar een andere pagina. Naast deze ene functionaliteit is ook in het team project de PE goed gelukt.

## Bronnen
* freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
* Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
* February 11, B. W. C. O. (2018, 19 november). Progressive Enhancement 101: Overview and Best Practices. WebFX Blog. https://www.webfx.com/blog/web-design/progressive-enhancement/
* Tse, T. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Shopify. https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care
* (2017). [Illustratie Progressive Enhancement]. What is Progressive Enhancement and Why Should You Care? Geraadpleegd van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care