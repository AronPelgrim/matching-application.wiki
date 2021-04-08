## Command Line Interface
### Basis commands
Om bekender te worden met de commands van de CLI, heb ik wat onderzoek gedaan naar wat goede basis commands die eigenlijk iedereen zou moeten kennen.

1. Change Directory
```cd ```

2. Create a New Folder
```mkdir nieuw```

3. Creating New File
```touch filename.html```

4. Moving Files (& Rename)
```mv file.css /bestand``` rename: ```mv index.html about.html```

5. Copying Files
```cp index.html about.html```

### Aliases
Aliases zijn sneltoetsen die goed werken voor eenvoudige opdrachten in de CLI. Je kan een alias instellen om een kortere command te maken. In het onderstaande voorbeeld is te zien hoe je een alias maakt voor de command ```ls -al```.
```
alias ll="ls -al"
```
Om deze alias vervolgens te verwijderen moet je de volgende command gebruiken.
```
unalias ll
```
Het probleem met het instellen van een alias in de CLI is dat het niet permanent is: als je een nieuw venster opent of Terminal herstart, is de alias verdwenen. Om dit op te lossen kan je het volgende doen. Je zet de alias in een file die wordt gelezen als je de terminal opent. 
```
nano ~/.bash_profile
```
En vervolgens zet je deze command in de file.
```
alias ll="ls -al"
```

## Thema

## Bronnen
* Suh, J. (2015, 12 februari). Terminal/Bash Command-Line Shortcuts with Aliases. Geraadpleegd op 10 maart 2021, van https://jonsuh.com/blog/bash-command-line-shortcuts/
* Firdaus, T. (2017, 18 november). 10 Basic Command Lines Every Designers Should Know. Geraadpleegd op 10 maart 2021, van https://www.hongkiat.com/blog/web-designers-essential-command-lines/