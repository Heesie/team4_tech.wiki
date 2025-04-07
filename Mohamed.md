# Individueel productbiografie

## WEEK 1

We hebben bepaald dat ik de backend doe en dat ik hulp krijg van teamgenoten als ik er niet uit kom.

**Teamrol Backend**
* NodeJS en NPM 
* Dynamische website bouwen met module Express 
* Routing van pagina’s 
* MongoDB database gebruiken




Deze week zijn we begonnen met het bedenken van een idee voor de app voor de groepsopdracht. Hierbij heeft ieder teamlid een aantal ideeën bedacht en daarbij bedacht hoe die uit te werken. 

Ik kwam met een aantal ideeën.

1. Een muzieklyric app die muziek vindt op basis van de woorden die je dan onbewust meezingt door de dag, alleen niet wist van wie het is.

2. Een gerechten app die op basis van de ingrediënten die je nog over hebt een gerecht voor je vindt en je kan het filteren op je voorkeuren.

3. Een filmapp die je films biedt op basis van je humeur en deze voor je categoriseert.

4. Een reisapp die vluchten voor je uitkiest.

Ik heb verder gezocht naar een website die API's aanbood en die voorgelegd aan de groep. Op rapidapi.com kwam ik zo ook op andere ideeën en dit hielp met het brainstormen.

Er is een taakverdeling voor deze week:

* Louise: verdiepen in Jobstories
* Mohamed: Concept verder uitwerken
* Vera: idee Visueel look & feel geven.
* Lucas: Passend API vinden

Ik heb daarna onze uiteindelijke idee verder in concept uitgewerkt. Zie hieronder:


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



## Week 2

Ik heb op maandag 4 maart een begin gemaakt door 4 begin pagina's te maken en de server te koppelen aan de ejs bestanden, verder css gekoppeld aan de pagina's. De dev dependencies met dotenv, nodemon geïnstalleerd met de terminal zoals we hebben geleerd met de opdrachten. Ik had even moeite hiermee maar daarna is het gelukt. Verder heb ik een pagina met activeren van account gemaakt en een login pagina. 

Verder ga ik wireframes maken in figma en die uitwerken volgens de schets die we hebben besproken tijdens de les op maandag 4 maart.

![image](https://github.com/user-attachments/assets/db135a1b-61d9-48ca-a60e-e21608994ea6)
![image](https://github.com/user-attachments/assets/4ba343a5-889f-4347-8718-c38e4bb508c9)
![image](https://github.com/user-attachments/assets/46ec845e-70a2-42b6-81da-1c8b28d9d986)



Ik heb daarna een begin gemaakt met de website en de server.js gekoppeld. Daarbij de ejs, nodemon, dotenv, mongodb geïnstalleerd via de terminal. Ik linkte daarna in de server 4 pagina's alvast met .get ('/', home) en function home (req, res) {res.render('index.ejs'); En daarna de stylesheet gelinkt in de ejs bestanden. 

<img width="1257" alt="wiki" src="https://github.com/user-attachments/assets/247149af-a38d-484a-9756-dead9401a504" />

![image](https://github.com/user-attachments/assets/615e246a-96ac-4713-a0e7-549af6b3a6dc)

## Week 3

Ik heb de mongoDB database aangemaakt en gekoppeld aan de server. Ik had ook als taak om de API te koppelen, maar Lucas lukte dat eerder. Alleen bleek dus dat het beter is om API database in mongoDB in te zetten en dat heb ik d.m.v MongoDB Compass gedaan door de API in een JSON bestand te zetten en over te zetten naar Mongo. Nu moet ik alleen nog de API van mongo koppelen met de server. edit- het is niet per se beter om een API extern te linken of in mongodb te zetten, maar laadt wel sneller.

De data wil ik nog goed structuren aka datamodelling. 

![image](https://github.com/user-attachments/assets/6d2cf55a-5b21-49c7-8801-fd618d7fe71d)

Verder heb ik de data kunnen structureren en krijgt elk recept een unieke id in mongodb

<img width="1408" alt="database" src="https://github.com/user-attachments/assets/53a363fa-618c-405f-81bf-b0ac0f036715" />

## WEEK 4

Als opdracht heb ik de zoekfunctie koppelen met de database van Mongodb
Hier heb ik lang meem moeten worstelen en ik liep wel vaak vast met de code. Achteraf had ik wel wat dingen goed maar de code was niet helemaal goed. Na een vragenuurtje met Berry is het eindelijk wel gelukt.
<img width="1256" alt="zoekfunctie" src="https://github.com/user-attachments/assets/3aa211bc-2665-49af-a3a2-17b0b187cb49" />


## WEEK 5

In deze week heb ik in de backend tools geïnstalleerd die de code netter weten te maken en ook kunnen compressen. 
Dit zijn o.a. ESlint, stylelint, editorconfig, cleancss, lazy load voor de images.

<img width="489" alt="codelint" src="https://github.com/user-attachments/assets/11787a6c-afa1-4394-8b93-208c2cb8903b" />

## WEEK 5

Deze week wil ik de route maken naar de receptpagina vanuit de mainscherm.

hier heb ik een begin gemaakt maar het lukt nog niet echt.

![image](https://github.com/user-attachments/assets/2466d420-2d9f-46b7-8f63-ae3b338f240d)


## WEEK 6

Ik heb

## WEEK 7

## WEEK 8

![image](https://github.com/user-attachments/assets/3e1a8af9-96b7-4b14-9b5f-2efe6556be22)


Ik heb de chatbox op de website gemaakt die berichten tussen de gematched profielen laat zien. Dit heb ik gedaan d.m.v. van een plugin en de code die ik heb hierbij gebruikt is heb ik mede door een tutorial en chatgpt gemaakt en eerst proberen te snappen en daarna ervoor gezorgd dat de chats ook worden opgeslagen in MongoDB.




Feedback teamleden:

Doorzettingsvermogen
wilt graag nieuwe dingen proberen 
deelt alles, communicatief
Teamgericht
Doorzettingsvermogen: Wanneer hij ergens aan begint, zet hij door tot het af is. Doet zijn best om he



