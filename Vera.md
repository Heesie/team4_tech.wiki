## Week 3

Maandag hebben we ons groepje gevormd en hebben we gebrainstormd over het concept voor ons project. Samen hebben we nagedacht en onderzoek gedaan over wat voor API’s we het beste kunnen gaan toepassen.
Ook individueel hebben we nagedacht over een concept voor ons project. Ik kwam met dit concept. Uiteindelijk zijn we voor een ander concept gegaan, want daar konden we betere API’s voor vinden.

_Bagage Match_

_Doel: Bagage Match helpt reizigers efficiënt inpakken door hun bagage en reisbenodigdheden af te stemmen op hun bestemming, het weer en het type reis. De app biedt slimme suggesties voor licht reizen en duurzame opties, waardoor gebruikers minder stress hebben en bewuster reizen._

_Features: slimme paklijst en weersafhankelijke aanbevelingen_

_API’s: Weer-API (Open Weather, Weather API), Reis data-API (Skyscanner, Google Flights)_

We zijn voor de recepten app gegaan. De gehele omschrijving staat in de productbiografie. Ik heb de vijf lo-fi schermen (look & feel) uitgewerkt.

![Schermen_Project_Tech](https://github.com/user-attachments/assets/14ea1595-5017-42e2-aad3-6690f802dd9c)

In de lessen heb ik zelfstandig gewerkt aan de opdracht van het maken en het werkend krijgen van het aanmeldformulier. Op donderdag heb ik Berry even om hulp gevraagd, omdat ik daarmee vastliep. Berry heeft mij weer goed op weggeholpen en nu kan ik weer verder. Ik heb hier van geleerd dat ik niet moet aarzelen en gewoon om hulp moet vragen als ik vastloop.

## Week 4

Tijdens deze week heb ik mij beziggehouden met verschillende onderdelen van het project. Als eerste heb ik in de les op maandag gewerkt aan het begrijpen en het toepassen van een loading state, die belangrijk is voor het verbeteren van de gebruikerservaring wanneer de data wordt geladen. Ik probeerde de loader in beeld te krijgen, maar dat lukte niet. Ik heb het eerst zelf geprobeerd op te lossen, maar uiteindelijk heb ik hulp aan Berry gevraagd en hij ontdekte dat er een hoofdletter ontbrak in ‘classList’. Dit liet mij inzien hoe belangrijk het is om op details te letten.

Thuis ben ik hiermee verder gegaan en heb ik een loader gemaakt in EJS/CSS en verbonden met de API van TheMealDB doormiddel van JS. Als je op de button klikt met ‘Ontdek een maaltijd’ krijg je na de loader allemaal recepten te zien afkomstig van die API. Ik heb de API nu in de code gezet, maar als de API een sleutel nodig heeft, is dit niet de juiste manier. In dat geval zou je de sleutel in een .env bestand moeten opslaan, zodat deze niet zichtbaar is op GitHub en niet door anderen kan worden misbruikt. Hierbij realiseerde ik mij dat het belangrijk is om gevoelige informatie, zoals API-sleutels, niet direct in de code te plaatsen.

<img width="1466" alt="Scherm­afbeelding 2025-03-06 om 22 48 10" src="https://github.com/user-attachments/assets/2203b4c7-861a-41e7-88e0-62b6f8743cc5" />
<img width="1470" alt="Scherm­afbeelding 2025-03-06 om 22 48 13" src="https://github.com/user-attachments/assets/abd0dbe9-0f53-4569-acac-94f0a26f448b" />

Voor nu laat ik het uitwerken van de API met loading state voor wat het is, maar dit gaan wij zeker gebruiken in onze website/app. De API die ik nu heb gebruikt is niet degene die wij gaan gebruiken. Uiteindelijk hebben wij als team gekozen voor de Tasty API. Deze hebben wij gekozen, omdat deze API de meeste mogelijkheden geeft voor de functionaliteiten die wij in onze website/app willen gaan toepassen.

Naast de technische aspecten heb ik mij ook verdiept in het visuele ontwerp van het product. Ik heb een mood board gemaakt met daarin de visuele elementen die wij willen gaan gebruiken. Deze visuele elementen zijn ideaal voor een recepten app, met zachte pastelkleuren die niet voor te veel afleiding zorgen. Het gebruik van Helvetica en Avenir zorgt voor een makkelijk leesbare tekst, waardoor de recepten goed te volgen zijn.

![Mood board Project Tech - Moodboard](https://github.com/user-attachments/assets/3ab5c501-d380-463c-82a1-c8c903b23e7e)

De schermen hebben wij als groep uitgewerkt in Figma om een overzicht te krijgen van de flow met alle functionaliteiten die wij in de schermen willen hebben in onze website/app. Vanaf vrijdag gaan wij beginnen met het coderen van de schermen in HTML en CSS. De schermen hebben wij verdeeld en ik ga mij focussen op de schermen voor het inloggen/aanmelden.

<img width="828" alt="Scherm­afbeelding 2025-03-06 om 22 15 53" src="https://github.com/user-attachments/assets/65292d0c-8050-4ada-afba-d195a80aff99" />

### Feedback gesprek

Tijdens het feedback gesprek heb ik gevraagd om validatie van het mood board, specifiek of het goed aansluit bij de doelgroep en het gebruiksgemak. Berry en het andere team gaven aan dat het mood board goed past bij onze doelgroep: de bewuste kok. Deze doelgroep richt zich op duurzame keuzes en de gekozen kleuren sluiten hier goed bij aan. Berry bevestigde ook dat de typografie een goede keuze is, omdat deze zorgt voor een overzichtelijke en duidelijke weergave van recepten zonder te veel afleiding. Dit draagt bij aan een rustige sfeer, wat belangrijk is bij het volgen van een recept.

## Week 5

Deze week heb ik mij niet gericht op de stijl van de app, omdat Louise dit verder oppakt. Mijn focus lag op de registratie- en inlog functionaliteiten van de app, met extra aandacht voor validatie en beveiliging.

Ik heb nagedacht over welke gegevens essentieel zijn voor registratie en inlog. Na overleg ben ik tot de conclusie gekomen dat alleen een volledige naam, e-mail en wachtwoord nodig zijn, en dat we verder geen extra informatie hoeven te verzamelen. Dit doen we omdat we de privacy van de gebruiker willen beschermen en onnodige gegevensverzameling willen vermijden.

Ik begon met het maken van twee eenvoudige pagina’s voor het inloggen en registreren in EJS, met wat styling door middel van CSS. Ik had alleen een probleem bij het maken van de inlogpagina: na het klikken op de button ‘Log in’ gebeurde er niks. Ik had al alle mogelijke oplossingen geprobeerd die Perplexity voorstelde, maar niets werkte. Uiteindelijk heb ik het in de les aan Danny gevraagd. Het bleek dat het niet mogelijk was om opnieuw naar dezelfde pagina te sturen, waardoor de knop nergens naartoe leidde. Na het toevoegen van res.send('Inloggen succesvol!'); werkte het uiteindelijk.

<img width="1459" alt="Scherm­afbeelding 2025-03-16 om 20 41 00" src="https://github.com/user-attachments/assets/e55d9877-774f-42b3-96da-0802d7689dde" />
<img width="1460" alt="Scherm­afbeelding 2025-03-16 om 20 40 50" src="https://github.com/user-attachments/assets/c6737d26-139a-4bc9-b141-bbc9a5383184" />

Daarna heb ik XSS (https://jsxss.com/en/index.html) toegevoegd om alle invoervelden te reinigen en te controleren. Dit voorkomt XSS-aanvallen en zorgt ervoor dat de app veilig blijft, wat het vertrouwen van de gebruiker versterkt.

Daarnaast heb ik validator.js (https://github.com/validatorjs/validator.js) gebruikt om e-mailadressen en wachtwoorden (of ze wel overeen komen) te controleren en wachtwoorden extra te valideren. Voor wachtwoorden heb ik regels ingesteld: minimaal 8 tekens, minstens één hoofdletter en één cijfer. Dit maakt de wachtwoorden sterker en verbetert de algehele beveiliging van de app.

<img width="1894" alt="Scherm­afbeelding 2025-03-16 om 15 27 51" src="https://github.com/user-attachments/assets/4153d413-86ef-4e95-aadf-e1ae22aca656" />
<img width="1123" alt="Scherm­afbeelding 2025-03-16 om 20 33 01" src="https://github.com/user-attachments/assets/3f9b8df2-a663-47ad-abc3-11b08447bd7b" />

Vervolgens heb ik de registratie gekoppeld aan MongoDB om de gegevens op te slaan en dubbele accounts te voorkomen. Wachtwoorden worden gehasht met bcrypt.js (https://github.com/dcodeIO/bcrypt.js), zodat ze nooit als gewone tekst worden opgeslagen. Bij het inloggen wordt het ingevoerde wachtwoord vergeleken met de gehashte versie in de database om zo veilig in te loggen.

<img width="908" alt="Scherm­afbeelding 2025-03-16 om 20 40 02" src="https://github.com/user-attachments/assets/a55f0387-e808-4359-832e-d0737b0ac86c" />

### Feedback gesprek

Tijdens het feedback gesprek heb ik gevraagd hoe ik de gebruikerservaring bij het registreren en inloggen kon verbeteren. Een idee was om een knop toe te voegen waarmee de gebruiker een willekeurige gebruikersnaam kan genereren. Zo hoeft de gebruiker niet meer zijn/haar volledige naam in te vullen, want Berry wees erop dat het vragen van een volledige naam privacygevoelig kan zijn. Nog een tip was om bovenaan de pagina de foutmelding(en) weer te geven, zodat de gebruiker meteen ziet wat er misgaat. En in plaats van twee keer om het wachtwoord te vragen, zou ik een oog-icoontje kunnen toevoegen waarmee de gebruiker het wachtwoord kan inzien wanneer dat nodig is.

## Week 6

Deze week heb ik mij gericht op het verwerken van de feedback die ik heb gekregen over het verbeteren van de gebruikerservaring bij het registreren en inloggen, samen met het gebruiken van sessies in de app.

Tijdens het testen van het registratieformulier viel mij op dat bij een ongeldig wachtwoord de gebruikersnaam en het e-mailadres werden verwijderd. Het idee om dit aan te passen kwam dus niet vanuit het feedback gesprek, maar iets wat ik zelf hinderlijk vond. Daarom heb ik ervoor gezorgd dat deze gegevens behouden blijven bij foutmeldingen, zodat gebruikers niet alles opnieuw hoeven in te vullen. Ik heb de tip om bovenaan de pagina de foutmelding(en) weer te geven hierin verwerkt.

<img width="1215" alt="Scherm%C2%ADafbeelding%202025-03-23%20om%2018 42 55" src="https://github.com/user-attachments/assets/deda9142-1e5c-4056-b260-95a66cca94eb" />

Daarna ben ik verder gegaan met de functie om een willekeurige gebruikersnaam te genereren. De gebruiker kan nu een willekeurige gebruikersnaam laten genereren door op de knop te klikken. Alleen moet ik dit nog verbeteren door de gebruikersnaam op de server te genereren in plaats van client-side (met JavaScript in de browser) want ik las https://goeiezaak.com/blog/vergelijking-van-server-side-tagging-met-andere-taggingmethoden/ dat dit beter zou moeten zijn. Ik zou later deze functie nog willen uitbreiden met het genereren van unieke gebruikersnamen door deze package te gebruiken: https://www.npmjs.com/package/unique-username-generator.

<img width="424" alt="Scherm%C2%ADafbeelding%202025-03-23%20om%2018 44 05" src="https://github.com/user-attachments/assets/91f5a687-00c1-4639-bd36-01c5fbda28e5" />
<img width="1122" alt="Scherm%C2%ADafbeelding%202025-03-19%20om%2019 42 47" src="https://github.com/user-attachments/assets/3e56917c-66a7-4d41-9a47-fb38ae83aaae" />

Voor nu laat ik het even hierbij voor het verbeteren van de gebruikerservaring bij het registreren en inloggen. De tip om een oog-icoontje toe te voegen waarmee de gebruiker het wachtwoord kan inzien, laat ik voor nu ook even voor wat het is en als ik later tijd over heb, pak ik dit op.

Het gebruik van sessies https://expressjs.com/en/resources/middleware/session.html in de app is mij gelukt. De informatie over de sessies krijg ik in de console.log. Hieronder staat een voorbeeld van de sessie van de gebruiker ‘user850’. Er staat dat de gebruiker ‘user850’ succesvol is ingelogd en dat de gegevens ‘userId’, ‘username’ en ‘email’ zijn opgeslagen in de sessie.

<img width="955" alt="Scherm%C2%ADafbeelding%202025-03-23%20om%2019 21 05" src="https://github.com/user-attachments/assets/25b8afd1-80c1-4b10-8e08-dfa9a1dd0dac" />

De vervaldatum heb ik toegevoegd doormiddel van cookie. In de cookie staat ‘httpOnly: true’ zorgt ervoor dat de sessie cookie alleen toegankelijk is via HTTP(S) requests en niet via JavaScript in de browser. ‘secure: process.env.NODE_ENV === 'production'’ zorgt ervoor dat de sessie cookie alleen via HTTPS kan worden verstuurd, en alleen als de applicatie in productie draait. ‘maxAge: 1000 * 60 * 60 * 24’ stelt de vervaldatum van de sessie cookie in wat betekent dat de sessie een vervaldatum heeft van 24 uur en daarna moet de gebruiker opnieuw inloggen.

<img width="807" alt="Scherm%C2%ADafbeelding%202025-03-23%20om%2019 27 32" src="https://github.com/user-attachments/assets/d8452138-6bf6-4d83-a733-78950d84403a" />

Ik heb de account pagina toegevoegd en hierin kan de gebruiker zijn/haar gebruikersnaam en e-mailadres zien. Deze gegevens heb ik op de pagina kunnen plaatsen doormiddel van de sessie waarin de gegevens zijn opgeslagen. Onderaan de pagina kan de gebruiker op ‘Log out’ klikken en dan wordt de sessie beëindigd.

<img width="975" alt="Scherm%C2%ADafbeelding%202025-03-23%20om%2019 43 42" src="https://github.com/user-attachments/assets/c5b54529-7341-436f-9d23-8585b1e8cac1" />

Als de gebruiker nog niet is ingelogd kan hij/zij ook niet op de account pagina komen. Dit heb ik gedaan met authMiddleware. In eerste instantie werkte dit niet zoals verwacht, omdat ook niet-ingelogde gebruikers toegang hadden tot de account pagina. Na onderzoek ontdekte ik dat elke bezoeker automatisch een sessie krijgt, ook als hij/zij niet is ingelogd. Daarom moest ik dus ook ‘!req.session.userId’ toevoegen. Door deze extra controle toe te voegen, zorgde ik ervoor dat alleen ingelogde gebruikers de account pagina kunnen bezoeken.

<img width="814" alt="Scherm%C2%ADafbeelding%202025-03-23%20om%2019 48 48" src="https://github.com/user-attachments/assets/bca45fcf-8528-4fb0-ab72-77c6250c4802" />

### Feedback gesprek

Helaas heb ik deze week geen feedback gesprek gehad, want ik was ziek.

## Week 7

Deze week ben ik bezig geweest met het personaliseren van de app om de gebruikerservaring te verbeteren. Een van de dingen die ik heb toegevoegd is het kunnen zien van de gebruikersnaam rechtsboven in de navigatie. Als de gebruiker nog niet is ingelogd staat er ‘Account’ en zodra de gebruiker is ingelogd komt daar de gebruikersnaam te staan.

<img width="695" alt="Scherm%C2%ADafbeelding%202025-03-30%20om%2018 25 58" src="https://github.com/user-attachments/assets/d71e314c-87ae-4380-b645-155d856974e9" />
<img width="809" alt="Scherm­afbeelding 2025-03-30 om 19 46 22" src="https://github.com/user-attachments/assets/582c8d46-93d8-4256-9f7e-6349be7f44e0" />

Deze code controleert of de username beschikbaar is, wat betekent dat de gebruiker is ingelogd. Als dat het geval is, wordt de gebruikersnaam als link naar de account pagina weergegeven. Als de gebruiker niet is ingelogd, verschijnt er ‘Account’ en dat is de link naar de inlogpagina. Dit maakt de navigatie altijd relevant.

Om ervoor te zorgen dat de gebruikersgegevens beschikbaar zijn voor de views, heb ik de volgende middleware toegevoegd aan de server. De gebruikersnaam en e-mailadres worden uit de sessie gehaald en zijn beschikbaar voor alle views van de app.

<img width="714" alt="Scherm%C2%ADafbeelding%202025-03-30%20om%2018 29 43" src="https://github.com/user-attachments/assets/c35e2d13-b757-4ebe-aa22-025ed2e186ba" />

Ook ben ik bezig geweest met dat de gebruiker recepten kan toevoegen tot zijn/haar favorieten. De favoriete recepten worden dan bewaard, zelfs wanneer de gebruiker de app sluit en later opnieuw inlogt.

<img width="1470" alt="Scherm%C2%ADafbeelding%202025-03-30%20om%2019 56 31" src="https://github.com/user-attachments/assets/03fe2eac-9d5d-4353-a664-7751438fb469" />

De favoriete recepten van de gebruiker worden opgeslagen in MongoDB, in de ‘users’ collectie. Het recept-ID wordt toegevoegd aan de ‘likes’ array, waardoor de favorieten aan het gebruikersprofiel worden gekoppeld en bewaard blijven. Gebruikers kunnen favorieten ook weer verwijderen, en deze wijzigingen worden dan weer gesynchroniseerd met de database.

<img width="904" alt="Scherm%C2%ADafbeelding%202025-03-30%20om%2019 48 27" src="https://github.com/user-attachments/assets/e461a39a-e94c-4b8f-96b6-12470320f7c6" />

De gebruikers-ID wordt opgeslagen in de sessie, en met behulp van authMiddleware wordt gecontroleerd of de gebruiker is ingelogd. Als de gebruiker niet is ingelogd, wordt hij/zij doorgestuurd naar de inlogpagina.

Op dit moment werkt het toevoegen van een recept aan de favorieten wel als de gebruiker is ingelogd, maar niet als de gebruiker nog niet is ingelogd. Ik weet niet precies waar de fout zit, dus ga ik dit tijdens het feedback gesprek aan Berry vragen.

### Feedback gesprek

Er was deze week niet echt een feedback gesprek, maar ik ben toch even naar Berry gegaan om mijn vragen te stellen. Ik vroeg hem of ik bij het toevoegen aan favorieten in plaats van de section die hier beneden staat een form moest gebruiken. Dat werd mij aangeraden en dat dit ook zou werken voor het laten werken van het doorsturen naar de inlogpagina.

<img width="1075" alt="Scherm%C2%ADafbeelding%202025-04-03%20om%2019 33 41" src="https://github.com/user-attachments/assets/01943f91-b85e-42d0-ba8d-9c60160c9042" />

## Week 8

Deze week ben ik dus verder gegaan met het toevoegen van favorieten, want in het feed back gesprek zei Berry dat ik een form moest gebruiken in plaats van een section. Je klikt op de submit knop en dan wordt het formulier verstuurd. Dit werkt veel beter en dan hoef ik ook geen extra code in de client-side te plaatsen.

<img width="803" alt="Scherm%C2%ADafbeelding%202025-04-03%20om%2019 29 37" src="https://github.com/user-attachments/assets/5de8e5da-8fa7-4b24-89ed-1914c0d57f59" />

<img width="586" alt="Scherm%C2%ADafbeelding%202025-04-02%20om%2021 43 30" src="https://github.com/user-attachments/assets/5766d73f-db25-46f7-8570-6bbb7e9445f9" />

Hierna ben ik verder gegaan met het ordenen van de server en hierbij het consistent blijven in het gebruik van taal. Eerst heette onze database const receptenCollection = db.collection('recepten'); en dit heb ik gewijzigd door recipesCollection = db.collection('recipes');. Zo hoef je ze ook niet bij elke function aan te roepen en dat scheelt weer regels code.

<img width="328" alt="Scherm%C2%ADafbeelding%202025-04-03%20om%2019 38 15" src="https://github.com/user-attachments/assets/352ab512-97dc-4e4c-afe5-8aaf71a54d89" />


