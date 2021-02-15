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
* Aanvulling op profiel met informatie over een persoon, die pas bij een match kan worden gezien.
* Een feature om te liken of te disliken.
* Een lijst met matches die naar keuze gesorteerd kunnen worden.

## Wireframe
![IMG_20210206_105054](https://user-images.githubusercontent.com/74137185/107115017-0551c880-686a-11eb-905e-433da41361b5.jpg)
![IMG_20210206_102301](https://user-images.githubusercontent.com/74137185/107115011-0125ab00-686a-11eb-8aa6-3abe3ebbc3b7.jpg)

# Week 2
## Git strategy
### Handige commands
Een nieuwe handige command die ik ga gebruiken is git diff die stelt je in staat om veranderingen in de working directory te vergelijken met een eerder gecommitteerde versie. Dit kan alleen niet als er al wijzigingen zijn gestaged. Als dit het geval is kan ik git diff --staged gebruiken. Git pull is iets wat ik heb moeten gebruiken. Ik wilde mijn repository hetzelfde maken als mijn lokale versie. Ik heb vervolgens mijn repository gecloned naar mijn lokale  versie. In het vervolg kan ik beter git pull gebruiken om te voorkomen dat lokale bestanden verloren gaan. 

### Commit messages
Een goede commit message is noodzakelijk om te laten zien waarom er een verandering is gemaakt. Ik bij een ingewikkelde verandering zal ik een commit een korte duidelijke titel geven, met een body waarin er een uitgebreide beschrijving wordt gegeven. Als ik het in één regel duidelijk kan maken in ongeveer 50 karakters, zal ik de body ook weg laten. Een goede regel die ik zal gebruiken is om de zin "
Indien toegepast, zal deze commit" denkbeeldig voor de commit message te zetten. 
