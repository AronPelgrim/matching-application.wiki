## Command Line Interface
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


### Bronnen
Suh, J. (2015, 12 februari). Terminal/Bash Command-Line Shortcuts with Aliases. Geraadpleegd op 10 maart 2021, van https://jonsuh.com/blog/bash-command-line-shortcuts/