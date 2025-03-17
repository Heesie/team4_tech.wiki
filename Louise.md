
Individueel

Week 1 

- Met week 1 zijn we begonnen. Vorige week zijn we als groep bezig gegeaan met het brainstormen van een goed concept. We hadden daarbij de juiste API’s nodig en natuurlijk ook een goed concept, waarbij we de technische eisen het best in kunnen verwerken.
- Ik heb wat concepten uitgewerkt. Maar naar overleg zijn die concepten het allebei niet geworden. Omdat we er niet genoeg api’s aan konden koppelen.

<img width="563" alt="bla" src="https://github.com/user-attachments/assets/293117ab-eae6-421f-8b5a-273b3108cd87" />

- We hebben gekozen voor een beter alternatief. Dat alternatief heb ik beter geconceptualieerd. Ik heb de doelgroep, de interacties, gebruikers belangen, de technische analyse en de jobsotries omschreven. Doordat ik dit persoonlij heb uitgewerkt heb ik nu een beter beeld van het concept van ons team. Andere uit mijn team hebben zich op de andere dingen gefocus. Zoals het schetsen van de look & feel, de api onderzoeken en het concept duidelijk verbeelden.

- Deze week was ik persoonlijk ook bezig met het maken van de formulieren en het opslaan van de data. Dat ging nog stug. Ik kwam er achter dat ik achterliep. In de les heb ik mijn inhaal slag gemaakt en ben ik weer terug op het pad. Berry had mij persooonlijk geholpen, omdat ik even de mis in ging met mijn bestanden en code. Ik was de draad kwijt.


Week 2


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


Week 3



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


