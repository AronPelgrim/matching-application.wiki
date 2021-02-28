# Week 1
## Documentatie onderzoek
### Version control systems
Een Version Control System is goed om elke versie van bestanden te bewaren. Als je iets fouts doet met een nieuwere versie, kan je altijd een oudere versie terughalen. Centralized Version Control Systems zijn er om alle versies van bestanden in één centrale plek te bewaren, zodat er kan worden samengewerkt, doordat meerdere personen toegang hebben tot deze bestanden. Distributed Version Control Systems nemen de hele repository over, samen met alle versies daarvan. Als er iets gebeurd met de server, kan de gebruiker de gehele repository terug zetten op de server.

### Over Git
Het grootste verschil tussen Git en andere VCS, is dat Git elk stukje data overneemt van de vorige versie van een bestand.Je kan dus met gemak een stukje van bestand bekijken hoe deze een maand geleden eruit zag. Het is dus ook zo dat je over het algemeen alleen maar data bij Git toevoegd, in plaats van dat je data weghaald of verandert. Er zijn drie verschillende soorten staten waarin een bestand in Git kan verkeren, modified, Staged en committed. Modified is een bestand dat is aangepast, maar nog niet is opgeslagen in de database. Staged betekent dat een aangepast bestand is gemarkeerd om opgeslagen te worden in de database. Committed betekend dat de data succesvol is opgeslagen in de database.

### Open source
Wanneer je werkt aan een Open Source project, betekent het dat iedereen vrij is om je project voor elk doel te gebruiken, bestuderen, wijzigen en verspreiden. Dit kan erg voordelig zijn met samenwerkingen, omdat iedereen aan zo'n project kan meewerken. Ook kan er zo gemakkelijk gecontroleerd worden op fouten door een andere partij. Elk Open Source project zou een Open source license, README Contributing guidelines en een Code of conduct moeten bevatten. Dit helpt verwachtingen te communiceren en je rechten te beschermen.

## Job stories
1. Wanneer ik een matching app gebruik, wil ik een notificatie krijgen als ik een match met iemand heb, zodat ik vervolgens kan zien wie diegene is.
2. Wanneer ik iemand online wil leren kennen, wil ik dat dit gebeurt op basis van muzieksmaak en dat er bij een match pas verdere informatie met een foto wordt laten zien, zodat er een grote kans is op een goede connectie.
3. Wannneer ik met iemand ben gematched, wil ik een bericht kunnen sturen, zodat ik kan kijken of er een goede connectie is met de persoon waarmee ik ben gematched.
4. Wannneer ik mijn profiel aan het bewerken ben, wil ik informatie over mijn muzieksmaak in kunnen voeren, zodat ik in een bepaalde genre word geplaatst waarin ik met personen kan matchen.
5. Wanneer ik een matching app gebruik, wil ik personen op een simpele manier een like of dislike kunnen geven, zodat ik in korte tijd veel matches kan krijgen.

Gekozen Job Story: 4.

## Requirements list
* Een profiel met verschillende info van muzieksmaak.
* Plaatsing naar een genre.
* Personen zien met dezelfde genre.
* profiel bewerken met nieuwe info muzieksmaak.

## Wireframe
![iPhone](https://user-images.githubusercontent.com/74137185/107927778-c0b7e280-6f77-11eb-8ede-0eb0dd9342ea.png)
![iPhone – 1](https://user-images.githubusercontent.com/74137185/107927782-c1507900-6f77-11eb-8833-2856d01fd9bd.png)
![iPhone – 2](https://user-images.githubusercontent.com/74137185/107927784-c1e90f80-6f77-11eb-863b-b9283d5f0c27.png)
![iPhone – 3](https://user-images.githubusercontent.com/74137185/107927786-c1e90f80-6f77-11eb-9ace-e06775408fed.png)

# Week 2
## Git strategy
### Handige commands
Een nieuwe handige command die ik ga gebruiken is git diff die stelt je in staat om veranderingen in de working directory te vergelijken met een eerder gecommitteerde versie. Dit kan alleen niet als er al wijzigingen zijn gestaged. Als dit het geval is kan ik git diff --staged gebruiken. Git pull is iets wat ik heb moeten gebruiken. Ik wilde mijn repository hetzelfde maken als mijn lokale versie. Ik heb vervolgens mijn repository gecloned naar mijn lokale  versie. In het vervolg kan ik beter git pull gebruiken om te voorkomen dat lokale bestanden verloren gaan. 

### Commit messages
Een goede commit message is noodzakelijk om te laten zien waarom er een verandering is gemaakt. Ik bij een ingewikkelde verandering zal ik een commit een korte duidelijke titel geven, met een body waarin er een uitgebreide beschrijving wordt gegeven. Als ik het in één regel duidelijk kan maken in ongeveer 50 karakters, zal ik de body ook weg laten. Een goede regel die ik zal gebruiken is om de zin "
Indien toegepast, zal deze commit" denkbeeldig voor de commit message te zetten. 

# Week 3
## Kleurthema
Om in VS Code een kleurthema te krijgen moet je het volgende doen; ``` File > Preferences > Color Theme ```. Vervolgens krijg je een lijst te zien met verschillende kleurthema's. Ook kan je een thema van de marketplace krijgen. Je installeert deze en start je VS Code opnieuw op, waarna het nieuwe thema beschikbaar zal zijn. Je kunt naar thema's zoeken in het zoekvak Extensies ``` (Ctrl + Shift + X) ``` met behulp van het filter ``` @category: "themes". ``` U kunt uw actieve kleurenthema aanpassen met de ``` workbench.colorCustomizations ``` en ``` editor.tokenColorCustomizations ```. Gebruik ``` editor.tokenColorCustomizations ``` in uw gebruikersinstellingen settings.json-bestand om de syntax highlighting colors van de editor af te stemmen.

## User and Workspace 
User Settings: Instellingen die wereldwijd van toepassing zijn op elk exemplaar van VS Code dat u opent.
Workspace Settings: Instellingen die zijn opgeslagen in jou Workspace en alleen van toepassing zijn wanneer de werkruimte is geopend.
Om deze settings te maken moet je het volgende doen; ``` File > Preferences > Settings ```. Elke instelling kan worden bewerkt door een checkbox, een input of een drop-down list. Bewerk de tekst of selecteer de optie die je wilt wijzigen in de gewenste instellingen. Als standaard toont VS Code de Settings editor, maar u kunt nog steeds het onderliggende settings.json-bestand bewerken door de Open Settings (JSON) command te gebruiken of door je default settings editor te wijzigen met de instelling workbench.settings.editor. Voor windows is deze zo te bereiken ``` %APPDATA%\Code\User\settings.json ```.

