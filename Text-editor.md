## Color Themes
Om in VS Code een kleurthema te krijgen moet je het volgende doen; ``` File > Preferences > Color Theme ```. Vervolgens krijg je een lijst te zien met verschillende kleurthema's. Ook kan je een thema van de marketplace krijgen. Je installeert deze en start je VS Code opnieuw op, waarna het nieuwe thema beschikbaar zal zijn. Je kunt naar thema's zoeken in het zoekvak Extensies ``` (Ctrl + Shift + X) ``` met behulp van het filter ``` @category: "themes". ``` U kunt uw actieve kleurenthema aanpassen met de ``` workbench.colorCustomizations ``` en ``` editor.tokenColorCustomizations ```. Gebruik ``` editor.tokenColorCustomizations ``` in uw gebruikersinstellingen settings.json-bestand om de syntax highlighting colors van de editor af te stemmen. Ik heb na een aantal color themes uitgeprobeerd te hebben, heb ik besloten om de Ocean Space color theme te kiezen. Ik vind hierbij dat de achtergrondkleuren niet te veel opvallen en lekker donker zijn, wat ik juist prettig vind. De kleuren van de syntax zijn dan wel weer iets feller en zijn beter te onderscheiden dan het standaard thema.
![Naamloos](https://user-images.githubusercontent.com/74137185/113997029-0dbd8400-9858-11eb-9162-c62f880cac7a.png)

## User and Workspace 
User Settings: Instellingen die wereldwijd van toepassing zijn op elk exemplaar van VS Code dat je opent.
Workspace Settings: Instellingen die zijn opgeslagen in jou Workspace en alleen van toepassing zijn wanneer de werkruimte is geopend.
Om deze settings te maken moet je het volgende doen; ``` File > Preferences > Settings ```. Elke instelling kan worden bewerkt door een checkbox, een input of een drop-down list. Bewerk de tekst of selecteer de optie die je wilt wijzigen in de gewenste instellingen. Als standaard toont VS Code de Settings editor, maar u kunt nog steeds het onderliggende settings.json-bestand bewerken door de Open Settings (JSON) command te gebruiken of door je default settings editor te wijzigen met de instelling workbench.settings.editor. Voor windows is deze zo te bereiken ``` %APPDATA%\Code\User\settings.json ```.

## Market place
Om mijn text editor (VSC) te optimaliseren heb ik gekeken naar een aantal goede extensies op de marketplace. Een aantal extensies die ik heb geinstalleerd zijn een live server om direct resultaat van de code te zien, Git Lens om informatie van je commits naar Git in de code te kunnen bekijken en een Material Icon Theme zodat de juiste icoontjes bij m'n files worden geplaatst voor overzicht. Ook heb ik de EJS language support geinstalleerd waarmee je met shortcuts, EJS code snippets kan maken, erg handig als je nieuw bent met deze taal.

![Knipsel](https://user-images.githubusercontent.com/74137185/110656953-bb3d6900-81c0-11eb-8def-0bd622824ae8.JPG)

## Bronnen
* Microsoft. (2016, 14 april). Visual Studio Code Themes. Geraadpleegd op 10 maart 2021, van https://code.visualstudio.com/docs/getstarted/themes
* Microsoft. (2016b, 14 april). Visual Studio Code User and Workspace Settings. Geraadpleegd op 10 maart 2021, van https://code.visualstudio.com/docs/getstarted/settings
* Visual Studio Marketplace. (z.d.). Geraadpleegd op 10 maart 2021, van https://marketplace.visualstudio.com/
