# Deployment
Music Matching is nu zo goed als klaar. Hij werkt goed op mijn localhost, maar iemand anders kan het nog niet uittesten. Daarom is de volgende stap het deployen van de app. Op advies van Danny ga ik dit doen met [Heroku](http://www.heroku.com/developers). Deze service schijnt namelijk goed te gebruiken zijn voor mensen die nog geen ervaring hebben met het deployen van apps.

## Hoe heb ik dit gedaan?
1. Ik heb me geregistreerd bij Heroku.
2. Ik heb een nieuwe app gecreëerd in Heroku.
3. Ik heb Heroku geinstalleerd via de CLI.
4. Ik heb ingelogd met mijn Heroku account via de CLI.
5. Ik heb Git gelinkt met Heroku door handmatig de Git repository link in de Heroku settings te zetten.
6. Ik heb een Procfile aangemaakt met "web: node index.js" als instructie aan Heroku om mijn app op te starten.
7. In mijn indexs.js heb ik "process.env.PORT" bij de PORT gezet voor het PORT nummer dat Heroku geeft.

## Wat ging er fout?

