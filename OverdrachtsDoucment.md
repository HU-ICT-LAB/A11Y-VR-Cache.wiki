## Inleiding
Dit document beschrijft de overdracht van het softwareproduct Accessible-VR Escape room van 
Niels Hoogeboom, Julie Gunning, Pepijn van Leeuwen, en Astra Hedvat naar het volgende groepje dat hieraan gaat werken. Het doel van dit document is om alle relevante informatie met betrekking tot het softwareproduct te documenteren en te delen met de nieuwe eigenaar/ontwikkelaar.

## Overzicht van het Software Product

Naam van het softwareproduct: Accessible-VR Escape Room

Versienummer: 1.0.0

 Het doel van dit project is een VR Escape room die gespeeld kan worden door zowel mensen met zicht als mensen met een visuele beperking dit om te kijken hoe accessible html en webvr nou daadwerkelijk zijn en wat er nog nodig zou moeten zijn om het nog meer accessible te maken.
Het doel is om mensen met een visuele beperking toch de indruk te kunnen geven van VR en op een andere manier een immersie te kunnen bieden aan slechtziende mensen

Belangrijkste kenmerken: 
* 	Een handmatige border die graat trillen als je te dichtbij komt die (ongeveer) 1 op 1 staat met de ruimte waarin we spelen
* 	Een tracker die bijhoudt hoever de speler daadwerkelijk van de border is
*	Objecten waarmee de blinde mensen kunnen interacteren
* 	2 versies waar tussen de slechtziende mensen kunnen switchen een met trillengen om een object weer te geven en een doormiddel van geluid
* 	Beacons waardoor blinden mensen weten waar ze naar toe zouden moeten lopen

## Technische Specificaties

Programmeertaal(en):
* 	Javascript
* 	Html
* 	Css(voor het stylen van de start pagina en game over scherm)

Technologieën en frameworks: 
* 	Aframe
* 	Aframe haptics components
* 	Aframe-extras

Vereisten: 
* 	Een oculus bril om het spel goed te testen
* 	Redelijke computer met nieuwste versie browser om assets op pc in te laden

Architectuur: 

Wij hebben onze lagen als volgt ingedeeld:
* 	Assets
* 	Components
* * 	Environment: in deze map kun je alle assets vinden en los de border want die behoort tot het volledige environment
* *  	World: in deze map staan alle assets die ook in de wereld te zien zijn hier maken wij ook alle assets als een nieuwe file (component) aan en 
         maken gebruik van encapsulation om er voor te zorgen dat assets niks met andere assets te maken hebben
* * 	Player: in deze map kun je de player files vinden die de controller aansturen en zo het spel speelbaar maken
* * 	Utils: in deze map kun je functies vinden die zijn gemaakt voor de start scherm en uitleg en timer die in het spel zit die niets te maken hebben 
        met assets
* 	Scenes: in deze laag kun je de html files vinden die het spel in laden

Deployment stappen plan:
* 	Zet de nieuw gemaakte code op de review branch
* 	Als alles is getest en werkend is zet het op de main branch
* 	De main branch word gepublished naar github pages

Installatiehandleiding
* 	Clone de code van github
* 	Open de code in een IDE naar keuze die wel javascript en html ondersteund
* 	Open de terminal van je IDE
* 	Zorg dat je in de root folder zit
* 	Type npm install en wacht tot alle dependencies zijn geinstalleerd

Gebruikershandleiding

Om het product te gebruiken moet je de volgende stappen gebruiken:
1. 	Voor de desktop:
      a.	Type in je terminal npm run dev of ga naar de github pages link op de github
      b.	Hier zie je 2 knoppen 1 uitleg en 2 start game
      c.	Als je op uitleg drukt krijg je een kleine uitleg hoe het spel werkt (vooral voor op de oculus)
      d.	Druk vervolgens op start game om het spel te starten je wordt gespawned in een kamer
      e.	Nu kun je rond kijken
      f.	Om te testen op de computer zul je de uitgecommente cursor in de game.html moeten terug zetten en alle oculus controls tijdelijk ombouwen naar standaard klik events
2. 	Voor de oculus:
      a.	Ga naar de github pages url van de github op je vr bril
      b.	Hier zie je 2 knoppen 1 uitleg en 2 start game
      c.	Als je op uitleg drukt krijg je een kleine uitleg hoe het spel werkt 
      d.	Druk vervolgens op start game
      e.	Als het spel is ingeladen zie je rechtsonderin je browser window de knop VR staan druk hierop en je wordt volledig in de wereld gezet
      f.	Nu kun je met de rechter controller alle controls gebruiken als in de uitleg al gezegt was maar hier nog een keer:
              i.	A om met interacteerbare objecten te interacteren
             ii.	B om tussen versies te switchen
            iii.	Home knop ingedrukt om de wereld weer goed te positioneren in de room scaling van oculus
             iv.	Click knop (kleine knop achterop de controller) om in versie 2 het object waar je overheen hovert af te laten spelen
## Onderhoud en Hoe verder

 Er zijn nog wat bekende problemen zo  kan de headset nog wel is vervelend doen met het inspawnen en ben je even bezig met het weer goed krijgen van de wereld. Verder is de VR-bril ook hardnekkig in het behouden van browser data en als je een nieuwe github pages released wil deze nog wel eens de oude versie behouden en moet je echt alle browser data verwijderen om de juiste in te laden

Er zitten een aantal code smells in deze code:
* 	Er zitten stukjes dode code in
* 	Er zitten dependencies in die niet meer helemaal gebruikt worden
* 	Ook zouden sommigen benaming beter en consistenter kunnen
* 	En zouden sommigen functies met wat meer tijd iets netter uitgetypt kunnen worden zodat er iets meer onderhoudbaarheid en uitbreidbaarheid mogelijk is

Known bugs:
* 	Er zit een bug in dat als je de joystick gebruikt(wat niet de bedoeling is voor dit project) dat de wereld vast loopt
* 	De wereld wilt soms ook nog wel is vast lopen als je niks geks doet
* 	De wereld is nu vervelend gestretched omdat we niet met dynamische input hebben gewerkt voor de borders dus om de kamer fitting te maken met de borders hebben we de room een beetje raar gestretched

Hoe verder:
In de laatste sprint hebben we nog het een en ander aan feedback gekregen wat er beter kan aan dit spel om het nog meer accessible te maken hier volgt een lijstje waar nog wel wat aan gedaan kan worden:
* 	Een synthesized geluid voor als je om hoog of naar beneden wijst waardoor als je naar beneden wijst de synthesiser een laag geluid afspeelt en de hoger je wijst een hoger geluid afspeelt
* 	Een extra laag complexiteit op het spel. Het spel was nog niet heel erg uitgebreid maar wij zijn vooral bezig geweest met de technologieën dus het spel kan mooier
* 	Als het spel complexer wordt zouden er nog hints kunnen komen die de speler in de juiste richting stuurt (wel cryptisch)
* 	Mocht er een update komen in aframe waarbij de roomscaling wel uitgelezen kan worden maak hier dan gebruik van ipv de handmatige border en zet de trilling dan daarop
* 	Kijk of er meer mogelijk is met het framework tree.js
*       Kijk of er een mogelijkheid is om een accessible optie menu te maken waar de blinden mensen zelf hun opties kunnen invullen* 	Kijk of collide werkent kan maken zodat in plaats van een tracker de border ook af gaat als de speler er echt tegen aan loopt

## Decharge
Licentie overeenkomst:
Deze licentieovereenkomst wordt gesloten tussen Niels Hoogeboom, Astra Hedvat, Julie Gunning,  Pepijn van Leeuwen en Alex Jongman. Deze Overeenkomst regelt het gebruik van het softwareproduct genaamd Accessible-VR Escape Room door de Licentienemer.

1.	Licentieverlening
* *  De Licentieverlener verleent de Licentienemer hierbij een niet-exclusieve, niet-overdraagbare licentie om de Software te gebruiken in overeenstemming met de voorwaarden en beperkingen van deze Overeenkomst.
* *  De Licentienemer mag de Software gebruiken om er verder op uit te bouwen en zo een mooier product neer te kunnen zetten dan dat er al staat
2.	Intellectuele Eigendomsrechten 
* *  De Licentiegever behoudt alle intellectuele eigendomsrechten op de Software. De Licentienemer erkent dat deze Overeenkomst geen enkel eigendomsrecht op de Software aan hem/haar overdraagt.
3.	Aansprakelijkheid
* * 	De Licentiegever is niet aansprakelijk voor enige directe, indirecte, incidentele, bijzondere of gevolgschade die voortvloeit uit het gebruik van de Software.
Door het gebruik van de Software verklaart de Licentienemer dat hij/zij deze Overeenkomst heeft gelezen, begrepen en ermee akkoord gaat.

Licentiegever
[Naam van de Huidige Eigenaar/Ontwikkelaar]
[Bedrijfsnaam]
[Contactgegevens]

Licentienemer:

