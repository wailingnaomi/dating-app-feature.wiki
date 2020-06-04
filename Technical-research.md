## Linters
Linter analyseert automatisch de code op errors. Het verteld vervolgens wat voor error het is, programmatisch of stilistisch. Het is belangrijk dat je een linter gebruikt omdat dit errors verminderd en je code kwaliteit verbeterd. 

Zelf heb ik tijdens het opzetten van mijn code editor ESLint geïnstalleerd als extension. ESLint is zeer handig en kan ik iedereen aanraden. 

## Code editor
Tijdens de hele opleiding heb ik een paar keer veranderd van code editors, vanwege een nieuwe macbook of het resetten van m'n macbook. Ik begon eerst met _sublime_, voor een beginner erg fijn. Daarna wilde ik _brackets_ proberen, maar vond het niet zo handig met de live server en de folders/files openen. Ik heb een tijdje op _Atom_ gezeten, maar op een of andere manier beviel het mij ook niet. Een paar maanden geleden hoorde ik over VSCode en begon ik deze ook te gebruiken. Fijn om te gebruiken met meerdere folders/files en extensions zijn makkelijk te vinden/installeren. 

### Color Theme
Normaal had ik de dark theme, maar het werd verwarrend met de kleuren. Nu ben ik overgegaan naar dark+ en is het wat meer overzichtelijker geworden. 

### Extensions
Een aantal extensions die ik heb geïnstalleerd tijdens het opzetten van VSCode
* Babel ES6/ES7: verbeterd de syntax
* Beautify: maakt de code mooi, zet de code op z'n plek
* ESLint: analyseert de code op errors
* Live Server: een hulpmiddel om lokaal live te coderen 
* Live Share: een hulpmiddel om iemand uit te nodigen die in mijn editor kan coderen
* Mithril Emmet: zodat ik makkelijk met `! tab` een HTML pagina kan opzetten

## Template engines
Ik heb twee template engines gedaan, handlebars en ejs. Allebei heb ik een tutorial gevolgd op youtube en vond ik het toch handiger om met ejs te werken. Ik vind backend al moeilijk, dus ejs leek me wel handiger aangezien ze ook in de examples worden gebruikt. De notatie van ejs vond ik zelf ook wat duidelijker dan handlebars.

Handlebars gebruikt namelijk {{}}, bijvoorbeeld `<h1> Welkom {{name}} </h1>`, maar ejs gebruikt <% %>, bijvoorbeeld `<h1> Welkom <%= data.name %> </h1>` om je code op te halen vanuit je server of database.

## NPM packages
Ik heb een aantal packages geïnstalleerd voor mijn feature:
* `body-parser`: met body-parser haal ik informatie uit mijn formulier
* `dotenv`: dit is een bestand om gevoelige informatie in op te slaan
* `ejs`: de template engine waarmee ik werk
* `express`: de server waar op ik de applicatie draai
* `mongodb`: mongodb is de database die ik gebruik om gegevens op te slaan
* `multer`: multer zorgt ervoor dat ik files kan uploaden in mijn formulier
* `nodemon`: nodemon zorgt ervoor dat mijn server automatisch opstart wanneer ik iets verander in mijn editor

## Bronnen
* Bellairs, R. (2019, 19 maart). What Is Lint Code? And Why Is Linting Important? Geraadpleegd op 4 juni 2020, van https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important
* Fayock, C. (2019, 9 oktober). What is linting and how can it save you time? Geraadpleegd op 4 juni 2020, van https://www.freecodecamp.org/news/what-is-linting-and-how-can-it-save-you-time/
* E [Accime]. (2020). Express Handlebars [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/playlist?list=PLurIMwd6GdCi3ssXNAcjZ2l5mYaTfYPhf
* WalkThroughCode. (2017). Intro to EJS - Overview - 1 [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=IqpfBGsALqc&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt