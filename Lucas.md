Lucas

# Individueel:

## # **WEEK 3**

- Deze week heb ik veel vooruitgang geboekt met de opdrachten op DLO en uit de slides, dit heeft mij een beter beeld gegeven van wat er dit project verwacht word. https://github.com/Heesie/tech
- Ik heb drie concepten bedacht voor onze app/website 

<img width="508" alt="image" src="https://github.com/user-attachments/assets/ded72f16-e598-4870-ba6b-8974a88660d2" />


- Uiteindelijk hebben we samen voor een ander concept gekozen namelijk: Een recepten app/website. Dit is verder te lezen in onze algemene Productbiografie onder het kopje concept.

### ## API Onderzoek

- Nadat we het concept hadden gekozen heb ik gekeken naar welke API's het beste past bij ons concept en waarom. ik heb hierbij gebruik gemaakt van https://rapidapi.com/search?term=recipe&sortBy=ByRelevance. 

**1. Spoonacular API**

Deze API https://spoonacular.com/food-api lijkt erg geschickt voor ons concept, omdat deze goed aansluit bij de functies die we nodig hebben. Er zijn veel functies mogelijk met deze API, van hoeveelheden voedingswaardes in recepten/ingredienten tot recepten gebaseerd op ingredienten die je over hebt als gebruiker. Meer informatie is hier te vinden: https://spoonacular.com/application/frontend/downloads/spoonacular-api-slides.pdf. Deze API heeft een gratis versie beschikbaar alleen met beperkte verzoeken. Ook moet er rekening gehouden worden met de licenses van deze API. Dit is iets waar wij rekening mee moeten houden als we daadwerkelijk deze API gaan gebruiken.

![image](https://github.com/user-attachments/assets/2a5249b5-47c4-4a5f-81c2-5b69bd2bfaf6)


**Met de gratis versie van Spoonacular zijn deze functies haalbaar:**
- _Recepten Opslaan en Organiseren:_ Je kunt recepten van verschillende websites opslaan en deze ordenen in gepersonaliseerde online kookboeken. 
- _Voedingsinformatie:_ Krijg gedetailleerde voedingsinformatie en prijsinschattingen voor opgeslagen recepten.

**2. RecipePuppy API**

- De Recipe Puppy API biedt een eenvoudige manier om duizenden recepten te doorzoeken op basis van ingrediënten, titels of een combinatie daarvan. Het werkt als een API, waarmee ontwikkelaars recepten kunnen opvragen uit een database via zoekopdrachten doormideel van JavaScript code. Door een ingrediënt of titel van en recept in te voeren, krijg je direct een lijst met bijpassende recepten. Dit is ideaal voor onze app, omdat gebruikers op basis van één ingrediënt snel een passend recept kunnen vinden, wat de zoekervaring verbetert. https://publicapis.io/recipe-puppy-api 
De API is helemaal gratis en word verwerkt met Javascript code. 

Voorbeeld: 

<img width="637" alt="image" src="https://github.com/user-attachments/assets/4e1ab90e-471c-4fca-ba8c-eb4c4199f9e0" />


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

# Week 4:

## Wat heb ik afgelopen week gedaan?

- Ik ben de week begonnen met de mappenstructuur toevoegen aan ons studio code bestand
- Veel vragen gesteld over hoe github in zijn werking gaat wanneer er een repo wordt gedeeld.
- Ik heb de functies van onze app/website uitgebreid uitgetypt:
Welke functies moeten er allemaal in de app komen?

Beginscherm: dit moet optie geven om de hele app te doorlopen zonder in te loggen 

Filteropties: Japans, mexicaans, etc. -> glutenvrij, lactosevrij, vegetarisch, etc. -> makkelijk/moeilijk -> (pittigheid)

Zoekfunctie: gebruiker kan op basis van trefwoorden een recept vinden. bijvoorbeeld: ingrediënt of burrito

Recepten:  gebruiker kan scrollen door verschillende recepten, zodra de gebruiker op recept drukt wordt dit uitgelicht en komt er te staan wat nodig is, hoe lang het koken duurt, aantal punten wat je krijgt zodra het is gekookt, etc.

Rankingsysteem:  hier zie je als gebruiker welke rang je bent en heb je de optie voor een leaderboard van je vrienden/medespelers.

Log in: Deze functie komt later tevoorschijn zodra er een recept wordt opgeslagen, of wanneer de gebruiker zijn/haar punten wil opslaan/tonen aan de andere vrienden/medespelers van deze app.
Hier ga ik nog afbeeldingen bij zoeken voor meer visualisatie.
- Doordat ik deze functies heb uitgetypt heb ik een beter beeld gekregen van de schermen die we daadwerkelijk willne toepassen aan onze app. Hier heb ik vervolgens ook me-fi schetsen van gemaakt: 

<img width="709" alt="image" src="https://github.com/user-attachments/assets/910f8a7e-ec06-43ae-bd91-1bf37eabe022" />

- We hebben als team de schermen onderverdeeld. 
- We hebben als team uiteindelijk gekozen voor de Tasty API, deze hebben wij gekozen omdat de API ons de meeste mogelijkheden geeft om onze functies die wij willen toepassen in onze website/app toe te passen. 

## Verslag Week 4 

### Oriënteren en Begrijpen  
Deze week heb ik de mappenstructuur opgezet en de functies van de app uitgeschreven. Ik heb gekeken welke eisen nodig zijn om de app eenvoudig en handig te gebruiken: Een beginscherm zonder login, filteropties, een zoekfunctie, een receptenoverzicht en een rankingsysteem. We hebben als team gekozen voor de "Tasty API", omdat deze veel mogelijkheden biedt om recepten makkelijk te filteren en te zoeken. Hier hebben we samen over gespart en vonden de andere opties minder goed bij onze functies passen, hadden te weinig recepten of moesten we extra geld voor betalen om bepaalde functies te krijgen.

### Verbeelden en Conceptualiseren  
Om een beter beeld te krijgen van de app/website, heb ik schetsen (wireframes) gemaakt van de verschillende schermen. Dit hielp om de navigatie en werking duidelijk te maken. Bij het ontwerp hebben we gelet op gebruiksgemak, overzichtelijke filters en een beloningssysteem om gebruikers te motiveren en om ervoor te zorgen dat de gebruikers terug komen naar onze app. Deze keuzes hebben we vervolgens besproken en toegepast.

### Prototypen en Uitwerken  
We hebben de schermen verder uitgewerkt in Figma om een beter beeld te krijgen van de structuur en functionaliteit. Vanaf aankomend weeken gaan we beginnen aan het coderen van de verschillende pagina's. Daarna voegen we stap voor stap de filter- en zoekfuncties toe. De wireframes zorgen ervor dat we altijd een stapje terug kunnen doen en hier weer meer inspiratie voor op kunnen doen.

# Week 5

- Ik ben begin deze week begonnen met het maken van een template voor het mainscherm, op dit scherm kan de gebruiker alle recepten vinden, filteren en zoeken. 
<img width="365" alt="image" src="https://github.com/user-attachments/assets/ee08b594-f60f-489d-9806-cd88ef1473bd" />
- Deze week heb ik de API dit we gekozen hebben gekoppeld aan onze code. Ik heb met behulp van ChatGPT, gekeken op welke manier ik dit het beste kan doen. Alle end points van onze api heb ik toegevoegd alleen moet ik nog nog kijken naar welke voor ons echt van belang zijn en welke ik weg kan laten, waardoor de website sneller kan laden. <img width="513" alt="image" src="https://github.com/user-attachments/assets/7eba8d82-6775-41bf-8d9c-59354bb18cff" />

- Ik heb geprobeerd de api data te koppelen aan de recepten die te zien zijn op het mainscherm. Dit is gelukt met behulp van ChatGPt, aleen ga ik hier zelf code aan aanpassen. de code staat nu als Embedded JavaScript erin, alleen wil ik dit gaan veranderen naar daadwerkelijk javascript code tussen <script> benden in het ejs bestand. 
<img width="890" alt="image" src="https://github.com/user-attachments/assets/0e8bb1ed-db5d-44fd-8918-9f518dafae07" />
- Volgende week wil ik mij meer gaan foccussen op de front end van onze app. ik wil graag aan de slag met de verschillende ejs templates en verschillende componenten (buttons, Mascotte?, layout) in onze app stylen. 
- persoonlijk vind ik dat ik deze week te weining tijd heb besteed aan dit vak. Volgende week ga ik een grote inhaalslag maken.

Vragen: 
- wat is het belangrijkste waar we aankomende week op moeten letten?
- Zijn er taken onder front-end die we nog niet besporken hebben dit wij nog wel moeten uitvoeren?

# Week 6
- Deze week heb ik de filteropties een mooiere opmaak gegeven. Ook heb ik deze werkend gemaakt. Hiervoor ben ik eerst gaa nkijken naar hoe de data van de recepten in de Mongo Database werden aangegeven. Vervolgens heb ik hierop de filteropties aangepast op bruikbare functies. Ook heb ik ervoor gezorgd dat de gebruiker kan zien welke filter er geselecteerd is. 

<img width="365" alt="image" src="https://github.com/user-attachments/assets/5db78f09-4997-4f60-b5a8-b774a9923266" />
<img width="365" alt="image" src="https://github.com/user-attachments/assets/c8a90b67-e273-4df2-8deb-ff9fd7ce371c" />

- de opmaak voor het geselecteerde filters deel ga ik nog maken.
# Week 7

- Hier heb ik de route naar het receptenscherm gemaakt. Eerst word alle data vuit de database opgehaald, vervolgens word de pagina met de data van de recipe id geladen op de route /recipe/:id. op deze pagina word het ejs bestand recept.ejs gerenderd.

![image](https://github.com/user-attachments/assets/b8091372-4380-4d97-9f33-dab41f4f0b3f)

- Ik heb de code voor de API weg gehaald, en bij elke route ervoor gezorgd dat de Data uit de Mongo database komt en niet van de externe databsi (Rapidi), dit had ik eerste gedaan om ervoor te zorgen dat we alle data konden gebruiken voor onze templates. De reden voor deze code weghalen was, dat deze code overbodig was en ervoor zorgde dat het inladen van de pagina's erg traag ging. Zodra deze code weg was ging het veel snelelr ook. Op de afbeelding hieronder zoe je hoe ik het voor het beginscherm heb aangepast. 
![image](https://github.com/user-attachments/assets/e3a6d96f-6ee6-48b6-9d34-6431f4462b73)

- Voor het receptenscherm waar een specefiek recept op staat heb ik gekeken naar hoe de data in de databse staan. Dit heb ik gedaan om het op de juiste manier in de code te zetten. Eerst kreeg ik namelijk dat er [object, object, etc] stond.
<img width="676" alt="image" src="https://github.com/user-attachments/assets/2a6e7c9f-90e5-4f0b-bb4a-5d82c1cc4664" />

-  Uit eindelijk, heb ik het zo in de code verwerkt:
![image](https://github.com/user-attachments/assets/1998b9d8-8b33-4ef0-8f86-c52e452dbb23)

Vragen:
- Hoe kan ik het beste de geselecteerde filteropties weergeven?

# Week 8


- Deze week heb ik de filteropties veranderd. Ik heb een pijltje toegevoegd aan de filteropties, zodat het duidelijker is voor de gebruiker dat het gaat om een dropdownmenu. Ook heb ik toegevoegd dat de gebruikjer ziet welke filters er zijn geselecteerd. Hij/Zij heeft ook de keuze om de filters te verwijderen.

1. Op deze afbeelding zijn de filter buttons te zien met pijltje.
<img width="400" alt="Scherm­afbeelding 2025-04-03 om 14 51 55" src="https://github.com/user-attachments/assets/94d8d440-d0e4-4a87-afc9-af66472f741d" />

2. Op deze afbeelding is te zien als de gebruiker op 1 van de filterbuttons drukt het pijltje omdraait en de filteropties te voorschijn komen doormiddel van een dropdown. 
![image](https://github.com/user-attachments/assets/d0970d0c-f769-455c-aadb-7da445056fb1)
3. Op deze afbeelding is te zien dat de gebruiker gekozen heeft voor chicken. Wanneer de gebruiker een filteroptie heeft geselecteerd komt dit in beeld bij "Selected filters"
![image](https://github.com/user-attachments/assets/9573c4d5-7c06-467e-858d-984ef79c64ef)
4. Op deze afbeelding zijn meerdere filteropties geselecteerd. de recepten worden ook gefilterd op basis van de filteropties.
![image](https://github.com/user-attachments/assets/eeaa17ab-45b1-4aa4-bdfa-c79290a94b34)
5. De gebruiker kan ook op de kruisjes drukken om de geselecteerde filters weer te deselecteren. Dit zie je op de afbeelding hieronder
![image](https://github.com/user-attachments/assets/f0261a9d-f261-4593-b024-8515f5093d00)

- Deze week heb ik veel opschoning gedaan aan ons javascript bestand, Ik heb bijvoorbeeld de routes die ik eerst heb gemaakt veranderd naar async functions. Hierin heb ik ook gebruik gemaakt van de fetchfromMongoDB function zodat we niet steeds dezelfde variabelen hoeven te gebruiken in alle routes waar data uit de database moet komen te staan een voorbeeld hiervan:

<img width="745" alt="image" src="https://github.com/user-attachments/assets/a8d358e1-dd24-40ea-81be-74ad2e10acf2" />














