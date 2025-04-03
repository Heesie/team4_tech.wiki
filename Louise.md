
Individueel

## Week 1 

- Met week 1 zijn we begonnen. Vorige week zijn we als groep bezig gegeaan met het brainstormen van een goed concept. We hadden daarbij de juiste API’s nodig en natuurlijk ook een goed concept, waarbij we de technische eisen het best in kunnen verwerken.
- Ik heb wat concepten uitgewerkt. Maar naar overleg zijn die concepten het allebei niet geworden. Omdat we er niet genoeg api’s aan konden koppelen.

<img width="563" alt="bla" src="https://github.com/user-attachments/assets/293117ab-eae6-421f-8b5a-273b3108cd87" />

- We hebben gekozen voor een beter alternatief. Dat alternatief heb ik beter geconceptualieerd. Ik heb de doelgroep, de interacties, gebruikers belangen, de technische analyse en de jobsotries omschreven. Doordat ik dit persoonlij heb uitgewerkt heb ik nu een beter beeld van het concept van ons team. Andere uit mijn team hebben zich op de andere dingen gefocus. Zoals het schetsen van de look & feel, de api onderzoeken en het concept duidelijk verbeelden.

- Deze week was ik persoonlijk ook bezig met het maken van de formulieren en het opslaan van de data. Dat ging nog stug. Ik kwam er achter dat ik achterliep. In de les heb ik mijn inhaal slag gemaakt en ben ik weer terug op het pad. Berry had mij persooonlijk geholpen, omdat ik even de mis in ging met mijn bestanden en code. Ik was de draad kwijt.


## Week 2


Groeps -> 
In week 2 hebben we besproken wat we gaan doen met onze GitHub strategie. We hebben overlegd dat iedereen een eigen branche maakt of dat we voor elke nieuw element een nieuwe branche gaan aanmaken. Als we de branches gaan mergen dan sturen we een bericht naar elkaar, zodat het goed gaat verlopen. 
We hebben voor week 2 ook een planning gemaakt Dit staat in de gezamenlijke product biografie. Er zijn wat schermen geschetst.


individueel -> 
In deze week ben ik aan de slag ge gaan met het pull requesten en eigen branches aanmaken en daar in te werken. Het ging wat even stroef maar uiteindelijk was het me gelukt. Nu weet ik GitHub te begrijpen door middel van het gebruiken van de branche en pull request etc. 

In de les heb ik een functie opgepakt die wij als team moeten gebruiken voor ons project. Namelijk de filter functie. Ik was daar mee aan de slag gegaan. Dat is mij gelukt. Heb wat svg’s gebruikt van internet en het filter functie wat mooier gemaakt met css. De filter functie is een klein filter functietje. Ik heb dit gedaan zodat ik het begrijp, en zodat ik het later uitgebreider kan uitwerken voor onze server. 
<img width="678" alt="Scherm­afbeelding 2025-03-07 om 10 08 48" src="https://github.com/user-attachments/assets/8a014ac6-3a47-452f-9b66-be7a349a727e" />

Bij het maken van de opdrachten ben ik wel te
gen een paar dingen aangelopen. Json package en ejs was nog niet geïnstalleerd in ons project. Dat heb ik eventjes gedaan. En toen kreeg ik de server aan de praat. Wel deed mijn javascript het niet. Dat komt omdat ik document.queryselector gebruikte. De filter functie had ik gemaakt in een ejs bestand. De javascript code reageerder daar niet goed op met document.queryselector. Dus heb ik de code javascript in het ejs bestand gezet
<img width="506" alt="Scherm­afbeelding 2025-03-07 om 10 03 46" src="https://github.com/user-attachments/assets/00387180-1dcf-4e1f-874f-2329e2e63b04" />


## Week 3



<img width="616" alt="Scherm­afbeelding 2025-03-17 om 12 20 03" src="https://github.com/user-attachments/assets/2520d70f-28c7-48cf-a36b-a8e52620b645" />

In week 3 ben ik begonnen met het verder uitwerken van de API en het ophalen van de belangrijkste gegevens. Ik wilde ervoor zorgen dat de data correct werd weergegeven, maar liep tegen wat problemen aan. Tijdens het testen kreeg ik constant imports te zien in plaats van require, terwijl we dat laatste in de les hebben geleerd. Ik ben benieuwd waarom import wordt voorgesteld.

Vraag aan Berry: Hoezo wordt import gebruikt?


import dotenv from 'dotenv'; // Laad .env variabelen
dotenv.config();
import express from 'express';
import fetch from 'node-fetch';

const app = express();
Zelfde vraag geldt voor auto-complete – kan dit ook anders?

Daarnaast ben ik bezig geweest met het uploaden van afbeeldingen. Hiervoor heb ik een public/data/uploads/ map aangemaakt en Multer gebruikt om bestanden op te slaan.

const multer = require('multer');
const upload = multer({ dest: './public/data/uploads/' });

app.post('/stats', upload.single('uploaded_file'), function (req, res) {
   console.log(req.file, req.body);
});

<img width="616" alt="Scherm­afbeelding 2025-03-17 om 12 20 03" src="https://github.com/user-attachments/assets/fb93e144-a8db-4960-907a-666ea3a7f72b" />


Qua styling heb ik verder gewerkt aan de opmaak van de pagina’s. Op dit moment staan alle stijlen nog in de .ejs bestanden, maar waarschijnlijk gaan we later overstappen naar een apart stylesheet. Ook ben ik begonnen met het maken van de loader en footer van de app. Voor de Recept Finder heb ik een stukje code geschreven waarmee de geselecteerde informatie van de gebruiker wordt opgehaald. In de console-log wordt vervolgens de juiste data weergegeven.

## Week 4

In week 4 ben ik verder gegaan met het vormgeven van de frontend van mijn project. Ik heb verschillende animaties toegevoegd voor de visuele vormgeving van de website. Zo heb ik een tomaat rustig laten stuiteren als een introductieelement. De tomaat komt kort in beeld en stelt zich voor met een welkom. Daarnaast heb ik een prullenbak die trilt voor een melding. Dit komt voort uit een functie waarbij je ingrediënten die je wilt weggooien kunt gebruiken voor recepten. (update : de animatie gebruik ik niet meer voor de website)

De animatie voor de tomaat heb ik gecreëerd met de onderstaande CSS:
<img width="629" alt="Scherm­afbeelding 2025-03-24 om 13 24 50" src="https://github.com/user-attachments/assets/c77ad24e-b944-4c5c-9e56-71e6ce8e436d" />
<img width="211" alt="Scherm­afbeelding 2025-03-24 om 13 25 02" src="https://github.com/user-attachments/assets/71c76182-619d-455a-8403-ed33ae31c857" />

<img width="281" alt="Scherm­afbeelding 2025-03-24 om 13 25 14" src="https://github.com/user-attachments/assets/90fcacaf-27f8-451f-b71a-d7045ecd0899" />
<img width="287" alt="Scherm­afbeelding 2025-03-24 om 13 25 44" src="https://github.com/user-attachments/assets/7993a05a-311d-4236-bfdc-7753231d8429" />


Daarnaast heb ik de ingrediënten wat vormgegeven door een like-functie toe te voegen. met de animatie als je op het hartje klikt, wordt de schaal van het hartje groter. De beschrijving van het recept heb ik ingekort, zodat er nu slechts drie regels tekst worden weergegeven. Dit doe je met de CSS regel webkit-line-clamp: 3;, die ik ook kan aanpassen naar andere aantallen regels.

<img width="614" alt="Scherm­afbeelding 2025-03-24 om 13 26 34" src="https://github.com/user-attachments/assets/43d3a7ed-858a-49a5-a470-ff64ac177e6d" />
<img width="382" alt="Scherm­afbeelding 2025-03-24 om 13 27 10" src="https://github.com/user-attachments/assets/0156ba65-5a89-4725-95f3-c34fb5f61b4f" />


Verder heb ik logo’s ontworpen voor zowel desktop- als mobiele weergave. Afhankelijk van de schermgrootte wordt het juiste logo weergegeven, door gebruik te maken van responsieve technieken. 
<img width="772" alt="Scherm­afbeelding 2025-03-24 om 13 28 39" src="https://github.com/user-attachments/assets/f7d7d65d-674e-41bb-8b4a-d785eee43068" />

<img width="431" alt="Scherm­afbeelding 2025-03-24 om 13 29 15" src="https://github.com/user-attachments/assets/7d27b023-5b86-4f77-a220-40df7dd98ce3" />

Ik heb ook een nieuwe beginpagina gemaakt en deze responsive gemaakt met behulp van de @media query. Hierbij heb ik enkele afbeeldingen toegevoegd om de pagina visueel aantrekkelijker te maken.

In de komende week ga ik verder met het vormgeven van de pagina’s.
<img width="1436" alt="Scherm­afbeelding 2025-03-24 om 13 30 24" src="https://github.com/user-attachments/assets/9a0e521a-4fbe-4427-8d77-2768e64bac07" />


## Week 5
Ik ben aan de slag gegaan met het responsive maken van de header, waarin de navigatiebalk zich bevindt. Voor mobiele schermen verschijnt er nu een menu-icoon (hamburger menu) waarmee gebruikers het navigatiemenu kunnen openen en sluiten. Op desktop wordt de volledige menubalk standaard weergegeven.

Om dit te realiseren, heb ik in de CSS gebruik gemaakt van media queries om de weergave aan te passen op basis van de schermgrootte. Daarnaast heb ik in JavaScript een functie toegevoegd om het mobiele menu in en uit te klappen wanneer erop geklikt wordt. Hierdoor blijft de navigatie intuïtief en gebruiksvriendelijk, ongeacht het apparaat dat wordt gebruikt.
<img width="387" alt="Scherm­afbeelding 2025-03-31 om 20 42 01" src="https://github.com/user-attachments/assets/850d0bfc-fbde-4aad-aa58-6446c6fc5a1d" />
<img width="1438" alt="Scherm­afbeelding 2025-03-31 om 20 42 11" src="https://github.com/user-attachments/assets/3e92081a-a7e1-4e7e-82bc-5c3ecc2d76ab" />





## Week 6

In week 5 heb ik de laatste puntjes op de i gezet bij de vormgeving van de website. Een belangrijk onderdeel hiervan was het volledig responsive maken van de interface.
<img width="295" alt="Scherm­afbeelding 2025-03-31 om 20 24 36" src="https://github.com/user-attachments/assets/d00d9922-6c62-462f-8d18-5a16749bb867" />


Mijn focus lag vooral op het optimaliseren van het responsive design en het afronden van de de recept website. Daarnaast heb ik custom properties aangemaakt om de code overzichtelijk en efficiënt te houden. Dit heb ik handmatig aangepast in de CSS, waarbij ik standaardinstellingen heb gemaakt voor border shadows, radius, kleuren en achtergrondkleuren van bepaalde elementen. Hierdoor is de code beter te onderhouden en consistent in styling.
<img width="287" alt="Scherm­afbeelding 2025-03-31 om 20 27 58" src="https://github.com/user-attachments/assets/e657cf79-546f-4814-a9cc-fe5a636e17e4" />


De afgelopen weken heb ik vooral in de CSS gewerkt om de styling te optimaliseren. Daarnaast hebben we besloten het logo aan te passen naar Cook Buddy, omdat de focus van de website ligt op het matchen van recepten. <img width="125" alt="Scherm­afbeelding 2025-03-31 om 19 32 41" src="https://github.com/user-attachments/assets/302e052c-7956-4571-bb88-ab1415b30eec" />
<img width="177" alt="Scherm­afbeelding 2025-03-31 om 19 32 19" src="https://github.com/user-attachments/assets/1c788432-1dfc-4bf4-90b3-773e01a2fffc" />



Verder heb ik een notificatie functie toegevoegd: wanneer een gebruiker een recept liket, ontvangt hij of zij een melding waarin staat dat het recept is toegevoegd aan de favorieten.
<img width="633" alt="Scherm­afbeelding 2025-03-24 om 13 27 30" src="https://github.com/user-attachments/assets/687ce2b8-0e14-4ac8-9d66-acd52c4419d5" />



Door alles om te zetten naar custom properties heb ik gezorgd voor een consistente en efficiënte codeflow, waardoor toekomstige aanpassingen eenvoudiger zijn.


## Week 7
In de laatste weken heb ik de puntjes op de i gezet en de website verder uitgewerkt. Een van de belangrijkste toevoegingen was dark mode, waarmee gebruikers tussen een lichte en donkere modus kunnen wisselen voor een betere gebruikservaring.


<img width="395" alt="Scherm­afbeelding 2025-03-31 om 20 18 08" src="https://github.com/user-attachments/assets/ba123e76-8060-418c-9fde-5f5e3838e1c4" />

Daarnaast heb ik opnieuw gewerkt aan het verbeteren van de responsiviteit van de website. Voor de mobiele versie heb ik een summary-element gebruikt om content overzichtelijk in te klappen. Op de desktopversie heb ik een automatisch uitklapbare summary toegevoegd met behulp van een stukje code dat ik via ChatGPT heb gekregen. Dit zorgt ervoor dat de content intuïtiever en gebruiksvriendelijker wordt gepresenteerd op verschillende apparaten.
<img width="297" alt="Scherm­afbeelding 2025-03-31 om 19 36 22" src="https://github.com/user-attachments/assets/04181b7a-7780-4a8a-92f9-2e7215936635" />
<img width="1141" alt="Scherm­afbeelding 2025-03-31 om 19 36 33" src="https://github.com/user-attachments/assets/f4100acc-b37a-4072-8b13-88c43117ee29" />

Een groot deel van mijn tijd deze week heb ik besteed aan het opschonen van de CSS-bestanden. De structuur was chaotisch: er stonden verwijzingen naar elementen die niet meer bestonden en de opmaak was rommelig. Ik heb overbodige regels verwijderd, de code beter geordend en ervoor gezorgd dat alles efficiënter is opgebouwd. Ik ben begonnen met het maken van css bestanden voor elk ejs. Dit ga ik wel in de laatste week veranderen. Ik ga namelijk de styles in de html zelf zetten. Maar eerst begon ik met het ontleden van de css.Zo kreeg ik overzicht van de styles.  Door deze verbeteringen is de website niet alleen visueel consistenter en prettiger in gebruik, maar ook technisch beter georganiseerd en gemakkelijker uit te breiden in de toekomst.

<img width="204" alt="Scherm­afbeelding 2025-03-31 om 20 19 09" src="https://github.com/user-attachments/assets/4ae11ff3-4ee2-4553-a4b2-0a70b0e4619a" />


Laatste les vandaag heb ik gewerkt aan het notificatiesysteem voor het liken van recepten en de gebruikerservaring bij het inloggen en registreren verbeterd.

Notificatie bij het liken zonder account:
Op dit moment moet een gebruiker ingelogd zijn om een recept te kunnen liken. Als iemand zonder account op de like-knop drukt, wordt hij direct doorgestuurd naar de loginpagina. Dit werkte al goed, maar ik wilde ook een duidelijke feedbackmelding geven aan de gebruiker. Daarom heb ik in de functie authMiddleware een stukje code toegevoegd dat een notificatie toont wanneer iemand probeert te liken zonder ingelogd te zijn. In server.js heb ik een extra regel toegevoegd om dit te ondersteunen. Daarnaast heb ik in het script van de /login-server een notificatie toegevoegd die verschijnt op de loginpagina.
<img width="555" alt="Scherm­afbeelding 2025-04-03 om 16 31 45" src="https://github.com/user-attachments/assets/2e216d97-e203-4c5d-9fbc-7e126c22c8b6" />



Aanpassing van de grid op de liked-pagina:
Ik heb ook de layout van de liked-pagina verbeterd. Hiervoor heb ik meerdere @media-queries toegevoegd, zodat de grid zich netjes aanpast aan verschillende schermformaten. Dit zorgt ervoor dat de recepten op zowel grote als kleine schermen overzichtelijk blijven en netjes onder elkaar verschijnen wanneer het scherm kleiner wordt.
<img width="880" alt="Scherm­afbeelding 2025-04-03 om 16 37 50" src="https://github.com/user-attachments/assets/d37efd58-063b-4b54-bc60-94752f2081dd" />
<img width="337" alt="Scherm­afbeelding 2025-04-03 om 16 38 13" src="https://github.com/user-attachments/assets/bc1e64ea-322d-44f5-af9f-001ab6342189" />


Probleem bij het registreren:
Tijdens het testen kwam ik een probleem tegen. Wanneer een gebruiker een nieuw account aanmaakt, wordt hij automatisch doorgestuurd naar de loginpagina. Maar op dat moment krijgt hij direct de melding: "You need to be logged in to like this recipe." terwijl hij zich net heeft geregistreerd en nog niet eens iets heeft geliket. Dit is verwarrend, omdat de melding niet relevant is voor het registratieproces.
<img width="284" alt="Scherm­afbeelding 2025-04-03 om 16 38 52" src="https://github.com/user-attachments/assets/4215ace2-cbbf-46e6-927a-179b3fcc6aca" />


Oplossing (voor nu):
Ik heb verschillende manieren geprobeerd om dit probleem op te lossen, maar vanwege tijdgebrek heb ik besloten de functie voorlopig zo te laten. Dit betekent dat een nieuwe gebruiker na registratie nog steeds die melding krijgt. Op een later moment kan ik dit verder onderzoeken en verbeteren, bijvoorbeeld door een onderscheid te maken tussen een login- en registratiemelding.
Ook heb ik de nieuwe chat functie vormgegeven met de kleuren van het stijlblad

<img width="477" alt="Scherm­afbeelding 2025-04-03 om 17 23 15" src="https://github.com/user-attachments/assets/2bbd3283-6431-49d1-9b97-2cfe4900dbe1" />
