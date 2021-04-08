# MVC
## Wat is het?
MVC is een afkorting voor Model, View en Controller. Het is een architectuur dat kan worden gebruikt voor software development. Zonder MVC zou je alle code onderdelen van een applicatie in één document schrijven. Dit is niet bepaald handig omdat dat ene document wordt zo onoverzichtelijk wordt dat de onderhoudbaarheid, testbaarheid en schaalbaarheid van de applicatie een stuk vermindert. Met MVC is het dus mogelijk om de verschillende onderdelen van een applicatie te scheiden. Het Model slaat data en de bijbehorende gegevens op en beheert het. De Views zijn de onderdelen die de user interface van een applicatie weergeven. De Controller verbindt het Model en de Views. De Controller gebruikt namelijk de input van de views en gebruikt dit om een aanvraag te maken naar het Model en het Model geeft die data. De controller neemt die data van het Model en stuurt het naar de Views zodat de gebruiker het kan zien.

## Hoe heb ik het gebruikt?
Zoals ik al zei, zonder MVC zou je alle code onderdelen van een applicatie in één document schrijven. Omdat ik aan het begin van het project nog weinig kennis had van MVC, was dit wel hoe het er bij mij aan toe ging. De meeste code stond in mijn ```index.js``` zoals hieronder.
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
const PORT = 3000;
const ejs = require('ejs');
const mongoose = require('mongoose');
require('dotenv/config');
const Nummers = require('./models/nummers');
app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());
app.use(express.static('public'));
app.set('views', './views/pages');
app.set('view engine', 'ejs');
app.get('', (req, res) => {
        res.render('index.ejs');
});
app.get('/matching', (req, res) => {
        res.render('matching.ejs');
});
app.post('/index', (req, res) => {
        const nummer = new Nummers(req.body);
        nummer.save().then((result) => {
                res.redirect('/');
        });
});
app.get('/alleNummers', (req, res) => {
        Nummers.find()
                .then((result) => {
                        res.send(result);
                })
                .catch((err) => {
                        console.log(err);
                });
});
app.use((req, res) => {
        res.status(404).send('Sorry, deze pagina bestaat niet');
});
mongoose.connect(
        process.env.DB_CONNECTION,
        { useNewUrlParser: true, useUnifiedTopology: true },
        () => console.log('connected to db'),
        app.listen(PORT)
);
```

Zoals je kan zien is dit heel onoverzichtelijk, daarom heb ik MVC toegepast. Ik heb een ```views``` map aangemaakt met alle EJS pagina's, ik heb een map ```models``` aangemaakt met daarin het modelschema van de nummers. Verder heb ik als Controller de map ```routes``` aangemaakt met de benodigde code. Je zou dit nog verder kunnen scheiden door de routes van de Controller te scheiden, maar mijn code was niet zodanig groot dat dit nodig was.

![Knipsel](https://user-images.githubusercontent.com/74137185/114035462-681e0b00-987f-11eb-9728-f552c404e449.JPG)

Door deze scheiding is mijn ```index.js``` een stuk overzichtelijker en kan je de app makkelijker vergroten. In het onderstaande voorbeeld is mijn app bijvoorbeeld al een stuk uitgebreider dan de bovenstaade code.

```javascript
const express = require('express');

const app = express();
const PORT = process.env.PORT || 3000;
const ejs = require('ejs');
const mongoose = require('mongoose');

const router = require('./routes/routes');
require('dotenv/config');

// Gebruik van static files map public
app.use(express.static('public'));

// Laat de juiste view route zien
app.set('views', './views/pages');
// Gebruik van EJS
app.set('view engine', 'ejs');

// Gebruik router van router.js bestand
app.use(router);

// Database connectie
mongoose.connect(
     process.env.DB_CONNECTION,
     { useNewUrlParser: true, useUnifiedTopology: true },
     () => console.log('connected to db'),
     app.listen(PORT)
);

```

## Bronnen
* Solution, S. (2018, 4 juni). Why MVC Architecture? - Socratic Solution. Medium. https://medium.com/@socraticsol/why-mvc-architecture-e833e28e0c76