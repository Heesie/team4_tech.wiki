## Week 1

Maandag hebben we ons groepje gevormd en hebben we gebrainstormd over het concept voor ons project. Samen hebben we nagedacht en onderzoek gedaan over wat voor API’s we het beste kunnen gaan toepassen.
Ook individueel hebben we nagedacht over een concept voor ons project. Ik kwam met dit concept. Uiteindelijk zijn we voor een ander concept gegaan, want daar konden we betere API’s voor vinden.

_Bagage Match_

_Doel: Bagage Match helpt reizigers efficiënt inpakken door hun bagage en reisbenodigdheden af te stemmen op hun bestemming, het weer en het type reis. De app biedt slimme suggesties voor licht reizen en duurzame opties, waardoor gebruikers minder stress hebben en bewuster reizen._

_Features: slimme paklijst en weersafhankelijke aanbevelingen_

_API’s: Weer-API (Open Weather, Weather API), Reis data-API (Skyscanner, Google Flights)_

We zijn voor de recepten app gegaan. De gehele omschrijving staat in de productbiografie. Ik heb de vijf lo-fi schermen (look & feel) uitgewerkt.

![Schermen_Project_Tech](https://github.com/user-attachments/assets/14ea1595-5017-42e2-aad3-6690f802dd9c)

In de lessen heb ik zelfstandig gewerkt aan de opdracht van het maken en het werkend krijgen van het aanmeldformulier. Op donderdag heb ik Berry even om hulp gevraagd, omdat ik daarmee vastliep. Berry heeft mij weer goed op weggeholpen en nu kan ik weer verder. Ik heb hier van geleerd dat ik niet moet aarzelen en gewoon om hulp moet vragen als ik vastloop.

## Week 2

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

Daarnaast hadden wij eerst het idee om een scorebord te maken op basis van behaalde punten door het maken van recepten. Berry gaf aan dat dit waarschijnlijk niet in de API staat, wat klopt en daarom hebben wij dit idee laten vallen.

## Week 3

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
