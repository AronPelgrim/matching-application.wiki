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
8. Ik heb het nieuwe IP adres van Heroku gewhitelist in MongoDB.

## Wat ging er fout?
Wat mij nooit is gelukt, is het linken van mijn Git aan Heroku door middel van de CLI. Dit gedeelte heb ik wel geprobeerd, maar mijn app is met deze methode nooit succesvol gedeployed. Na dit meerdere malen geprobeerd te hebben kwam ik er dus achter dat je de Git repository ook handmatig kan linken, door je URL in de Heroku settings te plaatsen, in de Heroku interface. Dit werkte dus wel want de app is succesvol gedeployed. Het voordeel van deze methode is dat de app automatisch wordt geupdate, op het moment dat er eventuele updates zijn, zonder dit te hoeven pushen naar Heroku.

## Bronnen
* Jonny Kalambay. (2018, 21 juli). Deploy your first App with Heroku and Node.js [Video]. YouTube. https://www.youtube.com/watch?v=MxfxiR8TVNU
* Getting Started on Heroku with Node.js | Heroku Dev Center. (z.d.). Heroku. Geraadpleegd op 8 april 2021, van https://devcenter.heroku.com/articles/getting-started-with-nodejs
