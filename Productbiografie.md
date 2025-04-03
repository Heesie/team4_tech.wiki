Welcome to the Cook Buddy! 

![image](https://github.com/user-attachments/assets/013b8e14-97a7-4262-b47b-bb460075f520)

Cook Buddy is een webapplicatie dat gebruikers gerechten laat kiezen die ze dan samen kunnen maken 
met onbekenden of nieuwe vrienden. De website maakt gebruik van NodeJs, MongoDB, Javascript.

# Week 1:

# Fase 1 Oriënteren en begrijpen : 
* Welke producteisen heb je onderzocht? 
* In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept? 
* Welke oplossingen kun je gebruiken in het product? 
* Welke is het meest geschikt en waarom?

## Development plane ##

### strategy plane ###

* Welke belangen van de eindgebruiker heb je verwerkt in het concept? 
* Hoe heb je ze gevalideerd? 
* Welke keuzes heb je gemaakt om het ontwerp functioneel en gebruiksvriendelijk te maken voor de doelgroep?

## brainstorm concept
![image](https://github.com/user-attachments/assets/cbc0515e-9025-4f93-91cd-62a070d059be)


## doelgroep
“Bewuste kokers”

De bewuste koks zijn mensen die graag koken, maar wel op hun eigen manier. De ene keer pakken ze uit met 3 gangen. Maar wanneer ze het druk hebben vinden ze een efficiënte maaltijd ook goed. Ze houden van inspiratie op doen via receptenapps/platformen. Zo kunnen ze doordeweeks efficiënte maaltijden maken en in het weekend lekker uitsloven. 

**Kenmerken ->

- Willen zowel snel als uitgebreid kunnen koken, afhankelijk van de situatie of tijd
- Hechten waarde aan kwaliteiten en tijd
- Zoeken recepten op basis van beschikbare ingrediënten, keukentypes, tijd en moeilijkheidsgraad,
- Willen flexibiliteit, soms makkelijk en snel, soms uitdagend en experimenteel.

**Voorbeelden binnen de doelgroep  ->

- Een student van 18 die op zich zelf woont en doordeweeks simpel kookt.
- Een jongvolwassenen die regelmatig met vriendinnen eet en experimenteert met recepten.
- Een moeder van een gezin van 4 kinderen die liever op drukke schooldagen een simpel gerecht kookt voor de kinderen.

## Scope Plane ##

## Welke interacties zijn er nodig?
Voor de website zijn er verschillende interacties nodig om de gebruikerservaring te versoepelen.

 1. **Zoeken & Filteren**

- Zoek op ingrediënten, keuken, tijd, moeilijkheidsgraad.
- Dynamische filters en **auto-suggestie** tijdens het typen.

 2. **Recepten Bekijken**

- Sla favoriete recepten op.

 3. **Recept Aanpassen**

- Pas porties aan met hoeveelheden personen je eet.

 4. **Boodschappenlijst**

- Genereer automatisch een boodschappenlijst bij het kiezen van een recept.
- Werk de lijst bij en sync met andere apparaten.

 5. **Kookhulp**

- Stel timers in voor kooktijden.
- Volg stapsgewijze instructies en vink stappen af met afvink box.

 6. **Feedback & Beoordelingen**

- Beoordeel recepten en voeg foto’s toe.

 7. **Sociale Interacties**

- Deel recepten en interacteer met de vrienden.

## Structure Plane ##
![image](https://github.com/user-attachments/assets/8a25dfda-6c52-47ff-97c1-754f5f7702da)


# Compententie C Prototypen uitwerken:

## Opdracht: Uitwerken concept

### Bedachte concept

**FOOD matching applicatie**

_Beschrijving van de case_

Het idee is dat je met een paar keuzes uit wilt zoeken wat je vanavond gaat eten. Je kan dan eerst kiezen voor verschillende landen en daarna de keuzes in gerechten maken. Je zou ook door middel van je ingredienten die je thuis hebt een idee voor een gerecht krijgen van het systeem. Zo hoef je niet heel lang na te denken over wat je gaat eten vanavond. De gerechten kan je daarna delen met je vrienden of huisgenoten. Je kan ook checken hoeveel eiwitten en calorieën het eten telt.


**Gebruikerseisen**

* Gebruikers willen makkelijk en snel een gerecht vinden zonder lang te hoeven nadenken
* Willen bepalen of het gezond is of comfort food
* Als er alleen een paar ingrediënten thuis, wat is er dan mogelijk
* Verschillende keukens filteren
* Rekening houden met diversiteit, allergieën

**Eigen eisen**

* Moeten kunnen registreren en inloggen
* Passend gerechten kunnen matchen met de gebruiker
* Inclusief en toegankelijk voor iedereen
* Community zou erin gezet kunnen worden
* Gamification van elementen in de app

**Conceptueel model**

_Technisch analyse_

* De app kan filteren op keukens (Mexicaans, Italiaans, etc) Maar kan ook filteren op voorkeuren zoals “makkelijk en snel”, Gezond, low carb, vegetarisch.
* Gebruiker kan ook een smaakprofiel aanmaken zoals pikant, zuur, zoet en op basis daarvan recepten aanbevelen.
* Dieetwensen filteren: veganistisch, glutenvrij, keto, paleo, allergieën, noten, zuivel, geen suiker i.v.m. diabetes, etc.
* Slimme aanbeveling op basis van "Wat kan ik maken met deze ingrediënten?"
* Gezondheidsscore door de ingrediënten en voedingswaarden te analyseren

**API opties (nog niet definitief)**

1. AI Food Recipe Generator API | Custom Diet | Quick Meals
2. RecipePuppy: Gratis en zonder limieten.
3. FoodData Central: Volledig gratis te gebruiken.
4. TheMealDB: Gratis versie beschikbaar.
5. Spoonacular: Gratis versie beschikbaar met beperkte verzoeken.
6. Edamam: Gratis versie beschikbaar met beperkte verzoeken.
7. Yummly: Gratis versie beschikbaar met beperkte verzoeken.

**Profiel gebruiker**

* Gebruikers zouden ook recepten kunnen opslaan en geschiedenis bijhouden. -	
* Je zou het kunnen afstemmen op het profiel, als ze hun voorkeuren bij het registreren opgeven. De gerechten worden dan beter afgestemd op de gebruiker.
* Recepten delen met vrienden
* Recensies geven op gebruikte recepten 
* Boodschappenlijst toevoegen? Met aankoopgeschiedenis?

**Toegankelijkheid op de app**

* Meer talen op de app, net zoals de keukens.
* Makkelijk te gebruiken, kleurenblindheid palet, schermlezen, spraakbesturing

**Gamification**

* _Uitdagingen en Beloningen_: maak uitdagingen zoals "Kook 3 gezonde maaltijden deze week" of "Probeer een nieuw gerecht uit elke keuken" en beloon gebruikers met punten of badges. Motiveert gebruikers en maakt het leuker.
* Competitie met vrienden: Gebruikers kunnen vrienden uitdagen om bepaalde recepten te maken en resultaten te delen. Dit kan ook geïntegreerd worden in de community door bijvoorbeeld recepten per week te rangschikken op basis van populariteit of gebruikersbeoordelingen.
* _Level-ups_: Gebruikers kunnen ‘levelen’ door recepten uit verschillende keukens of moeilijkere gerechten te proberen. Elk level kan beloningen opleveren, zoals kortingen op ingrediënten of toegang tot exclusieve recepten.

**Elementen die gamification mogelijk maken**

1. Leaderboard en badges: met functies zoals leaderboards (bijvoorbeeld wie de meeste recepten heeft gedeeld of het beste recept heeft gepost) en badges (bijvoorbeeld voor het bereiken van bepaalde doelen zoals het proberen van een nieuw recept) toevoegen.
2. Gebruikers delen recepten, beoordelingen geven, en reageren op recepten van anderen. Dit kan helpen om de betrokkenheid te vergroten.





### Jobstories 

![](https://miro.medium.com/v2/resize:fit:1024/1*CskTbfGB9c3zucAA-p600g.png)
Matchen

**Wanneer** → ik niet veel tijd heb om te koken 

**Wil ik** → snel recepten vinden met de ingrediënten die ik al heb

**Zodat** → ik snel een maaltijd kan mkaen zonder extra boodschappen te doen 

Filteren ****

**Wanneer** → ik nieuwe keukens wil ontdekken 

**Wil ik** → recepten kunnen filteren op keukentypes

**Zodat** → ik diverse smaken kan ervaren en mijn kookkunsten kan uitbreiden  

Liken

**Wanneer** → ik mijn wekelijkse maaltijden plan

**Wil ik** → mijn favoriete recepten opslaan en organiseren 

**Zodat** → ik snel toegang heb tot mijn oude recepten 

Matchen

**Wanneer** → ik enkele ingrediënten mis voor een gekozen recept

**Wil ik** → alternatieve recepten zien die passen bij wat ik al in huis heb

**Zodat** → zodat ik geen extra boodschappen hoef te doen en voedselvoorspilling voorkom


**gamification** 

**Wanneer** → ik vaker nieuwe gerechten probeer, maken,

**Wil ik** → badges en beloningen verdienen voor mijn ontdekkingen,

**Zodat** → ik gemotiveerd blijf om gevarieerd en gezond te eten.

**gamification** 

**Wanneer** → ik wil zien hoe gevarieerd mijn eetpatroon is

**Wil ik** → mijn voortgang kunnen vergelijken met vrienden via een ranglijst,,

**Zodat** → ik gemotiveerd word om nieuwe gerechten te blijven ontdekken.

**gamification** 

**Wanneer** →ik niet weet wat ik vanavond wil eten en snel een keuze wil maken,

**Wil ik** → op een leuke en interactieve manier gerechten ontdekken,

**Zodat** → ik zonder stress en keuzestress een maaltijd kies die bij mijn voorkeuren en ingrediënten past.

**gamification** 

**Wanneer** →ik mezelf wil uitdagen om gevarieerd te eten,

**Wil ik** → een streak kunnen opbouwen door regelmatig nieuwe gerechten te proberen,

**Zodat** → ik een gezonde en diverse eetgewoonte ontwikkel.


**registreren** 

**Wanneer** → ik de app voor het eerst gebruik,

**Wil ik** → snel en eenvoudig een account kunnen aanmaken via e-mail of sociale media,

**Zodat** → ik direct kan beginnen met het ontdekken van gerechten en het verzamelen van punten.


**Gebruikersbelangen** 

De gebruikersbelangen voor het project is belangrijk voor de interface en de funcionaliteit van de website.  

- **Efficientie**: Snelle recepten voor drukke dagen
- **Flexibiliteit**: Keuze tussen eenvoudige of complexe recepten
- **Kwaliteit:** Kwalitatieve ingredienten en recepten
- **Inspiratie**: Nieuwe ideeen en variaties voor maaltijden
- **Gemak**: Recepten op basis van beschikbare ingredienten
- **Tijd**: Recepten die passen bij de beschikbare kooktijd.
- **Moeilijkheidsgraad**: Variatie in complexiteit, van simpel tot uitdagend.
- Account maken: Gebruiker kan account aan maken en recenten recepte terug zien

**Technische analyse**

Voor de technische analyse moeten we met verschillende dingen aan de slag:

- **Zoekalgoritme:** Voor het zoeken van efficiente recepten.
- **filteren en sorteren**: Voor het speciefiek zoeken naar recepten ****
- **Receptenaanbevelingen**: **?**
- **boodschappenlijst:** Met mongodb voor het opslaan van gegevens
- **Gebruikersauthenticaties:** Voor het beheren van gebruikers account of sociale inlogmogelijkheden
- **API intergratie:** Voor het ophalen en weergeven van recepten

### API Onderzoek

**1. Spoonacular API**

Deze API https://spoonacular.com/food-api lijkt erg geschickt voor ons concept, omdat deze goed aansluit bij de functies die we nodig hebben. Er zijn veel functies mogelijk met deze API, van hoeveelheden voedingswaardes in recepten/ingredienten tot recepten gebaseerd op ingredienten die je over hebt als gebruiker. Meer informatie is hier te vinden: https://spoonacular.com/application/frontend/downloads/spoonacular-api-slides.pdf. Deze API heeft een gratis versie beschikbaar alleen met beperkte verzoeken. Ook moet er rekening gehouden worden met de licenses van deze API. Dit is iets waar wij rekening mee moeten houden als we daadwerkelijk deze API gaan gebruiken.
<img width="1060" alt="image" src="https://github.com/user-attachments/assets/c5fe31b4-837d-4aab-98cd-e684681b34f4"/>

**Met de gratis versie van Spoonacular zijn deze functies haalbaar:**
- _Recepten Opslaan en Organiseren:_ Je kunt recepten van verschillende websites opslaan en deze ordenen in gepersonaliseerde online kookboeken. 
- _Voedingsinformatie:_ Krijg gedetailleerde voedingsinformatie en prijsinschattingen voor opgeslagen recepten.

**2. RecipePuppy API**

- De Recipe Puppy API biedt een eenvoudige manier om duizenden recepten te doorzoeken op basis van ingrediënten, titels of een combinatie daarvan. Het werkt als een API, waarmee ontwikkelaars recepten kunnen opvragen uit een database via zoekopdrachten doormideel van JavaScript code. Door een ingrediënt of titel van en recept in te voeren, krijg je direct een lijst met bijpassende recepten. Dit is ideaal voor onze app, omdat gebruikers op basis van één ingrediënt snel een passend recept kunnen vinden, wat de zoekervaring verbetert. https://publicapis.io/recipe-puppy-api 
De API is helemaal gratis en word verwerkt met Javascript code. 

Voorbeeld: 
![image](https://github.com/user-attachments/assets/ba1b2f78-2672-4890-91a8-1cfbf90da388)

**3. TheMealDB API**

**- Deze API biedt de volgende zoek/filter opties:**
- Zoek maaltijden op naam.
- Haal een lijst op van maaltijden die beginnen met een bepaalde letter.
- Filter op hoofdingrediënt, zoals kipfilet.
- Zoek gerechten binnen een specifieke categorie, zoals zeevruchten.
- Haal recepten op uit een bepaalde keuken, zoals de Canadese keuken.

Deze API is volledig gratis te gebruiken met veel handige functies voor onze app. Wat minder aan deze API is dat er maar 304 maaltijden beschikbaar zijn en 575 ingredienten.

**4. Tasty API**

De Tasty API biedt toegang tot een uitgebreide verzameling recepten en kookinstructies.

**- Een aantal functies die deze API biedt die handig zijn voor ons concept:**
- _Recepten zoeken:_ Vind recepten op basis van naam, ingrediënten of tags.
- _Receptdetails ophalen:_ Verkrijg gedetailleerde informatie over een specifiek recept, inclusief ingrediënten, stapsgewijze instructies en voedingswaarden.
- _Beschikbare tags opvragen:_ Krijg een lijst van alle beschikbare tags om recepten te categoriseren of te filteren.
- _Willekeurige recepten ontvangen:_ Laat je inspireren door een willekeurig geselecteerd recept uit de database.



**Een aantal andere API's die ook mogelijkheden bieden:**
- FoodData Central: Volledig gratis te gebruiken.
- Edamam: Gratis versie beschikbaar met beperkte verzoeken.
- Yummly: Gratis versie beschikbaar met beperkte verzoeken.


# Fase 2 Verbeelden en conceptualiseren: 

* Welke belangen van de eindgebruiker heb je verwerkt in het concept? 
* Hoe heb je ze gevalideerd? 
* Welke keuzes heb je gemaakt om het ontwerp functioneel en gebruiksvriendelijk te maken voor de doelgroep?



### Lo-fi schermen (look & feel)

![Schermen_Project_Tech](https://github.com/user-attachments/assets/7509357e-46ee-4bfd-8d19-cc323b248f58)

# Compententie D. Evalueren

* Voldoet je prototype aan de randvoorwaarden die zijn gesteld? (validatie) 
* Hoe heb dit geëvalueerd (test, gebruikersonderzoek)? 
* Welke verbeteringen zou je in een volgende iteratie van het ontwerpproces willen doorvoeren?


# Competentie E. samen ontwerpen

Tijdens de feedbacksessies

* Licht je jouw verslag toe aan je medestudenten (in jouw team) en de docent.
* Stel je jouw feedbackvragen. Bepaal welke feedback bruikbaar is en verwerk dit in het verslag
* Geef je constructieve feedback aan teamleden die bijdraagt aan het verbeteren van het prototype.
* Stel hulpvragen aan je teamleden. Bij welke aspecten van jouw rol heb je hulp nodig?



Vragen feedback - 

- Hoe we de voorkeuren van diëten of we die moeten verwerken bij het registreren of een stappenplan.
- Feedback productbiografie
- Technische libraries in de wiki? Wat wordt daarmee bedoelt
- Zijn de componenten goed  per persoon?
- Is het niet te veel hooi op de vork? Is de gamification te veel of is dat haalbaar? Is het te weinig en moeten we meer?
- kunnen we meerdere api's gebruiken? Sommige maken het makkelijk voor de ene functie en de andere maakt het weer makkelijk voor de andere functie.
- Is er een bepaald verwachting wat betreft ontwerpmethoden voor de gebruikersprofiel? 

# Week 2:

Planning voor aankomende week:

## - feedback verwerken van vorige les

- uitgebreide look and feel, Bijvoorbeeld moodboards, schetsens -> chechk
- Lo-fi/Me-fi Schetsen, alle schermen die we willen (functies uitwerken met schermen) 
- Mappenstructuur= -> Check
- Wat gaan we kiezen op basis van uniekheid voor onze app? (uitwerken)naar onze app? 
- API Definitief kiezen.>
- functies uitwerken + inspiratie - > check

## functies van onze app uitgebreid toegelicht:


1. Beginscherm: dit moet optie geven om de hele app te doorlopen zonder in te loggen
2. Filteropties: Japans, mexicaans, etc. -> glutenvrij, lactosevrij, vegetarisch, etc. -> makkelijk/moeilijk -> (pittigheid)



3. Zoekfunctie: gebruiker kan op basis van trefwoorden een recept vinden. bijvoorbeeld: ingrediënt of burrito



4. Recepten:  gebruiker kan scrollen door verschillende recepten, zodra de gebruiker op recept drukt wordt dit uitgelicht en komt er te staan wat nodig is, hoe lang het koken duurt, aantal punten wat je krijgt zodra het is gekookt, etc.

5. Rankingsysteem:  hier zie je als gebruiker welke rang je bent en heb je de optie voor een leaderboard van je vrienden/medespelers. 

6. Log in: Deze functie komt later tevoorschijn zodra er een recept wordt opgeslagen, of wanneer de gebruiker zijn/haar punten wil opslaan/tonen aan de andere vrienden/medespelers van deze app.

y. Generator: Deze functie is voor gebruikers die nog overige ingred
<img width="262" alt="Scherm­afbeelding 2025-03-05 om 11 31 
iënten in hun koelkast hebben liggen en die daar graag een recept van willen maken.

## Mood board
![Mood board Project Tech - Moodboard](https://github.com/user-attachments/assets/bd1db6f2-21f6-4d15-8768-fdfbb9970e49)


# Week 3:

Planning:

- Gebruiker inloggen maken
- API werkend maken in de website
- de styling van de startpagina en mainscherm
-
Ontwikkelen en Testen

In deze week ligt de focus op het opzetten van de basisfunctionaliteiten van de webapplicatie en het uitvoeren van eerste tests om te valideren of de kernfunctionaliteiten correct werken.

Development Plan

Backend Ontwikkeling

Opzetten van de server met Node.js en Express.

Implementeren van de database met MongoDB.

Basis CRUD-functionaliteiten voor receptenbeheer.

Gebruikersauthenticatie implementeren (registratie, inloggen).

API-koppeling met Spoonacular voor het ophalen van recepten.

Frontend Ontwikkeling

Opzetten van een basisstructuur met HTML, CSS en JavaScript.

Integreren van een zoekbalk en filtersysteem.

Eerste versie van de receptenpagina met dynamische weergave van recepten.

Implementeren van het opslaan van favoriete recepten.


# Week 4:
in week 4 zijn we bezig met het werken aan de volgende verbeteringen en uitbreidingen voor de Cook Buddy webapplicatie.

Backend Verbeteringen: We optimaliseren de databasequeries voor snellere laadtijden en voegen een cache-mechanisme toe voor veelgebruikte recepten. Daarnaast verbeteren we de gebruikersauthenticatie door wachtwoordherstel te integreren en voegen we logging en monitoring toe voor betere foutopsporing.

Frontend Verbeteringen: Op basis van feedback voeren we UI-aanpassingen door, zoals duidelijkere knoppen en een betere lay-out. We implementeren een responsief ontwerp voor zowel desktop als mobiel, voegen animaties toe voor een soepelere gebruikerservaring, en verbeteren de navigatie en gebruikersflow. Ook optimaliseren we de laadtijden door efficiënter gebruik van afbeeldingen en scripts.

Extra Functionaliteiten: We implementeren een dynamische boodschappenlijst waarmee ingrediënten toegevoegd kunnen worden. Ook wordt een beoordelings- en reviewsysteem voor recepten toegevoegd, evenals een gamification-element met badges voor actieve gebruikers en een voortgangssysteem. Sociale functionaliteiten, zoals het delen van recepten en reacties daarop, worden geïntroduceerd, en er wordt een notificatiesysteem toegevoegd voor gepersonaliseerde aanbevelingen en updates.
# Week 5:
Deze week hebben we ons gericht op het implementeren van de registratie- en inlogfunctionaliteiten van de app, met extra aandacht voor validatie en beveiliging. Omdat Louise de stijl verder oppakt, hebben wij ons voornamelijk gefocust op het opzetten van een solide authenticatiesysteem.

We hebben bepaald welke gegevens noodzakelijk zijn voor registratie en inlog: alleen een volledige naam, e-mail en wachtwoord. Dit minimaliseert onnodige gegevensverzameling en beschermt de privacy van gebruikers. Vervolgens hebben we de inlog- en registratiepagina’s in EJS opgezet en gestyled met CSS. Tijdens het testen ondervonden we een probleem waarbij de ‘Log in’-knop niet functioneerde. Na overleg met Danny bleek dat de pagina zichzelf niet kon herladen. Door res.send('Inloggen succesvol!'); toe te voegen, hebben we dit opgelost.

Om de beveiliging te versterken, hebben we XSS-filtering geïmplementeerd en validator.js gebruikt om e-mailadressen en wachtwoorden te controleren. Voor wachtwoorden gelden nu strengere eisen: minimaal 8 tekens, minstens één hoofdletter en één cijfer. De registratie is gekoppeld aan MongoDB, waarbij wachtwoorden worden gehasht met bcrypt.js om de veiligheid te waarborgen.

Tijdens een feedbackgesprek kregen we waardevolle inzichten om de gebruikerservaring te verbeteren. Berry wees erop dat het vragen van een volledige naam privacygevoelig kan zijn. Een mogelijke oplossing is het genereren van een willekeurige gebruikersnaam. Daarnaast werd aangeraden om foutmeldingen duidelijk bovenaan de pagina te tonen en een oog-icoontje toe te voegen voor wachtwoordweergave in plaats van een dubbel invoerveld.

Verder hebben we gewerkt aan het responsive maken van de header en navigatiebalk. Voor mobiele schermen is een hamburger-menu toegevoegd, dat met een JavaScript-functie opent en sluit.

Tot slot hebben we de API-koppeling opgezet en alle endpoints toegevoegd. Met behulp van ChatGPT hebben we gekeken welke endpoints relevant zijn om de website sneller te laten laden. We hebben geprobeerd de API-data te koppelen aan de recepten op het mainscherm, wat gelukt is. De code staat nu nog als Embedded JavaScript in EJS, maar we zijn van plan dit om te zetten naar een los script in het <script>-gedeelte.

# Week 6:
Deze week hebben we ons gefocust op het verbeteren van de filteropties, het responsive design en het optimaliseren van de gebruikerservaring bij registratie en inloggen.

Filters en dataweergave

We hebben de filteropties een betere opmaak gegeven en ze werkend gemaakt. Eerst hebben we onderzocht hoe de recepten in de MongoDB-database zijn opgeslagen en hierop de filters aangepast. We hebben ervoor gezorgd dat gebruikers kunnen zien welke filter is geselecteerd en werken nog aan de opmaak voor het geselecteerde filters-gedeelte.

Responsive design en styling

Om de website volledig responsive te maken, hebben we verschillende aanpassingen doorgevoerd. We hebben een consistent design gecreëerd door custom properties in CSS te gebruiken voor borders, shadows, radius, kleuren en achtergrondkleuren. Dit zorgt voor een efficiëntere en beter onderhoudbare code.

Daarnaast hebben we besloten het logo te wijzigen naar Cook Buddy, om de nadruk te leggen op het matchen van recepten.

Notificaties en gebruikerservaring

We hebben een notificatiefunctie toegevoegd: wanneer een gebruiker een recept liket, krijgt hij/zij een melding dat het recept is toegevoegd aan de favorieten.

Bij het testen van het registratieformulier merkten we op dat bij een ongeldig wachtwoord de ingevoerde naam en het e-mailadres verdwenen. Dit was niet uit feedback voortgekomen, maar iets wat we zelf als storend ervaarden. Daarom hebben we dit aangepast, zodat deze gegevens behouden blijven bij foutmeldingen. Ook hebben we de tip verwerkt om foutmeldingen bovenaan de pagina te tonen.

Verder hebben we een functie toegevoegd waarmee een willekeurige gebruikersnaam gegenereerd kan worden. Momenteel gebeurt dit client-side via JavaScript, maar we willen dit nog aanpassen naar server-side, omdat dit veiliger en efficiënter is. In de toekomst willen we dit uitbreiden met unieke gebruikersnamen via de package unique-username-generator.

Sessies en authenticatie

We hebben sessies geïmplementeerd in de app. Bij het inloggen worden de gebruikersgegevens (userId, username, email) opgeslagen in de sessie. De sessie heeft een vervaldatum van 24 uur en wordt beheerd met cookies. Door ‘httpOnly: true’ en ‘secure: process.env.NODE_ENV === 'production'’ te gebruiken, hebben we de sessiebeveiliging versterkt.

Daarnaast hebben we een accountpagina toegevoegd waar gebruikers hun gebruikersnaam en e-mailadres kunnen zien. Alleen ingelogde gebruikers hebben toegang tot deze pagina, wat we hebben gerealiseerd via authMiddleware. Eerst werkte dit niet correct, omdat alle bezoekers automatisch een sessie kregen. Door de extra controle ‘!req.session.userId’ toe te voegen, hebben we ervoor gezorgd dat alleen ingelogde gebruikers toegang hebben.

Op de accountpagina kan de gebruiker uitloggen, waarbij de sessie wordt beëindigd.

# Week 7

Op donderdag hebben we met groepen teams een eerste test gedaan met de prototype. Hier kwam uit dat er nog wat verbeteringen 
doorgevoerd moeten worden bij de filteropties, account aanmaken en wat opmaak details. Hieronder zie je ons Testplan voor de les.


##Testplan##

Tester 1 Team 2

Navigeren door de website

Opdrachten: 

Vraag 1: Kan je een recept aan je favorieten toevoegen?
Antwoord: ja, dat kon ze door middel van het hartje. Notificatie vond ze nice. 

Vraag 2: Kan je een recept opzoeken?
Antwoord: Ja, de tester kon een recept zoeken. Ze zocht een pasta recept. 

vraag 3: Kan je naar een bepaald recept toe filteren?
Antwoord: Ja, de tester kon filteren. Ze wilde een pasta met kaas. Toen kreeg ze de recepten met kaas te zien.

Vraag 4: Je wilt een account aanmaken, hoe doe je dit?
Antwoord: Account aanmaken lukt wel. De gebruiker maakt nu een account aan. Ze stoorde zich aan het feit dat er eisen waren voor het wachtwoord. 

Note - Bovenaan bij het account maken de eisen weergeven van 8 tekens of hoofdlettergevoelig


Opmaak:

Vraag 1: Wat vind je van de vormgeving?
Antwoord: Vormgeving ziet er goed uit. Simpel en eenvoudig. Leuk dat we gebruik maken van plaatjes. 

Note - Filter bij eerste pagina. Alle afbeeldingen van de recepten moeten er wel hetzelfde uitzien.

Vraag 2: Is het duidelijk waar je op kan klikken/drukken?
Antwoord: Ja, het is duidelijk en consistent. Helder qua kleur. 

Vraag 3: Als je de app opent, wat valt je als eerste op?
Antwoord: Het plaatje valt het eerst op. 









Feedback vragen:

Vraag 1: Is er iets wat je zelf zou veranderen aan onze app?
Antwoord: filter toevoegen op homepage. 

Vraag 2: Zijn er dingen waar je tegenaan bent gelopen in onze app?
Antwoord: zijn er dingen waar je tegenaan bent gelopen in de app,.all recipes knop moet anders.

Vraag 3: missen jullie iets op 
Antwoord: niks

Vraag 4: Zou je liever een pop-up krijgen zodra je een recept liked dat je moet inloggen om te matchen, of zou je liever willen dat dit pas tevoorschijn komt zodra je weg wilt gaan uit de app?
Antwoord: ja dus account aanmaken is daarvoor belangrijk. Omdat je met een andere gebruiker wil kunnen matchen. Tester geeft aan dat we wel een pop-up moeten hebben voor als je een gerecht wil liken.  


Vraag 5: Mist er iets op de cars van de gerechten? main pagina 
antwoord. Ja, misschien de tijd of voor hoeveel personen. Handig voor gebruikers om te weten.


##Tester 2 Team 1##

Navigeren door de website

Opdrachten: 

Vraag 1: Kan je een recept aan je favorieten toevoegen?
Antwoord: ja uitroepteken bij pop-up klopt niet. ondertekst Or find here random recipes
zoekbalk tekst. klopt niet.

Vraag 2: Kan je een recept opzoeken?
Antwoord: Ja, autocorrect zou fijn zijn als je het verkeerd spelt.

vraag 3: Kan je naar een bepaald recept toe filteren?
Antwoord: filterwoord mag duidelijker. Ja

Vraag 4: Je wilt een account aanmaken, hoe doe je dit?
Antwoord: De eisen mogen duidelijker na de eerste poging van wachtwoord maken.





Opmaak:

Vraag 1: Wat vind je van de vormgeving?
Antwoord: opmaak bovenaan de pagina mag leuker. De margin kan verbeteren. Hierarchie kan verbeterd worden. De kleuren zijn leuk, de shadows zijn fijn.


Vraag 2: Is het duidelijk waar je op kan klikken/drukken?
Antwoord: De filter optie mag duidelijker. De dropdown bij de filter komt verrassend. Zou anders kunnen.

Vraag 3: Als je de app opent, wat valt je als eerste op?
Antwoord: De illustratie valt op. De inconsistentie bij de balkjes vallen op bij all recipes en zoekveld.



Feedback vragen:

Vraag 1: Is er iets wat je zelf zou veranderen aan onze app?
Antwoord: misschien een optie met vegetarisch.
 
Vraag 2: Zijn er dingen waar je tegenaan bent gelopen in onze app?
Antwoord: De taco bij het dropdown menu was gek. De filter dropdown was onverwachts

Vraag 3: Missen jullie iets?
Antwoord: Nee, ik heb er verder niks aan toe te voegen.

Vraag 4: Zou je liever een pop-up krijgen zodra je een recept liked dat je moet inloggen om te matchen, of zou je liever willen dat dit pas tevoorschijn komt zodra je weg wilt gaan uit de app?
Antwoord: Dat als je op je favorieten klikt dat je eerst moet inloggen.


Vraag 5: Mist er iets op de cards van de gerechten op de main pagina?
Antwoord: Nee.

Belangrijkste inzichten
Favorieten: Pop-up bevat foutief uitroepteken.
Zoekfunctie: Autocorrect gewenst.
Filters: Woorden en dropdown duidelijker maken.
Account: Wachtwoordeisen bij registratie duidelijker tonen.
Vormgeving: Marges, hiërarchie en klikbare elementen verbeteren.
Extra: Vegetarische filter en login vóór liken toevoegen.

# Week 8

In de laatste week zijn we bezig geweest met het afronden van de website door belangrijke verbeteringen aan de gebruikerservaring en technische structuur aan te brengen. We hebben de dark mode geïmplementeerd, waardoor gebruikers nu tussen een lichte en donkere modus kunnen schakelen. Daarnaast hebben we de responsiviteit verder geoptimaliseerd, met gebruik van het summary-element voor mobiele apparaten en een automatisch uitklapbare versie voor desktop.

Verder hebben we de CSS-bestanden opgeschoond en geoptimaliseerd voor betere organisatie en efficiëntie. Het notificatiesysteem voor het liken van recepten werd verbeterd door gebruikers zonder account duidelijke meldingen te geven. De layout van de liked-pagina werd aangepast met behulp van @media-queries, zodat deze goed functioneert op verschillende schermformaten.

Er werd ook een probleem opgelost met de registratie, waarbij nieuwe gebruikers onterecht een melding kregen. Hoewel dit tijdelijk werd opgelost, zal dit later verder worden aangepakt. De filteropties werden verbeterd door het toevoegen van pijltjes voor de dropdown en de mogelijkheid om geselecteerde filters te zien en te deselecteren.

Tot slot hebben we het JavaScript-bestand geoptimaliseerd door routes om te zetten naar async functions en herhalingen in de code te minimaliseren door de fetchfromMongoDB functie toe te voegen. Deze verbeteringen maken de website gebruiksvriendelijker, efficiënter en beter georganiseerd.


# Bronnenlijst

API Spoonacular. (n.d.). Spoonacular Food API [API documentatie]. Geraadpleegd op 3 april 2025, van https://spoonacular.com/food-api

RecipePuppy API. (n.d.). RecipePuppy API [API documentatie]. Geraadpleegd op 3 april 2025, van https://publicapis.io/recipe-puppy-api

TheMealDB. (n.d.). TheMealDB API [API documentatie]. Geraadpleegd op 3 april 2025, van https://www.themealdb.com/api.php

Tasty API. (n.d.). Tasty API [API documentatie]. Geraadpleegd op 3 april 2025, van https://tasty.co/api


Extensions

- Express.js – [Express.js documentation](https://expressjs.com/)
- MongoDB – [MongoDB Node.js Driver](https://www.npmjs.com/package/mongodb), [MongoDB Official Documentation](https://www.mongodb.com/docs/)
- bcryptjs – [bcryptjs documentation](https://www.npmjs.com/package/bcryptjs)
- xss – [xss documentation](https://www.npmjs.com/package/xss)
- validator – [validator documentation](https://www.npmjs.com/package/validator)
- Socket.IO – Socket.IO documentation
- dotenv – [dotenv documentation](https://www.npmjs.com/package/dotenv)
- EJS – [EJS documentation](https://www.npmjs.com/package/ejs)