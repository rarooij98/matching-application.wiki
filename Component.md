**Wat voor component heb ik gemaakt?**<br>
De component die ik heb gemaakt voor de matching app is het toevoegen van voorkeuren aan je profiel.
Aan de server-side moeten deze voorkeuren opgeslagen worden in een database. Aan de client-side moeten gebruikers hun voorkeuren kunnen doorgeven via een formulier en daarna moeten ze hun keuzes weer kunnen inzien en updaten op hun profiel pagina.
Bij het maken van deze component heb ik gebruik gemaakt van progressive enhancement. Dit zorgt ervoor dat de pagina's voor iedereen bruikbaar zijn, of je nou Internet Explorer gebruikt of Firefox.

**Wat is progressive enhancement?**<br>
Progressive enhancement zorgt ervoor dat de HTML, CSS en Javascript van elkaar gescheiden worden.
Ten eerste wordt de HTML laag gebouwd, dit is de basis van de site. Wanneer een browser alleen de HTML kan laden moet de site op die manier bruikbaar zijn. Daarna kan er CSS en JS worden toegevoegd om de site mooier en gebruiksvriendelijker te maken, een "enhancement" dus. Maar als de CSS en/of JS niet geladen kan worden moet de site nog steeds bruikbaar zijn met alleen de HTML! Hierdoor is de site ook bruikbaar voor gebruikers die een oudere browser gebruiken. Want niet alle browsers ondersteunen alle CSS en JS functionaliteiten. Sowieso is het schrijven van een goede basis van semantische HTML belangrijk voor accessibility, voor bijvoorbeeld gebruikers die een screenreader gebruiken. <br>
_Source: https://www.webfx.com/blog/web-design/progressive-enhancement/_

**Hoe heb ik progressive enhancement toegepast in dit project?**<br>
Een voorbeeld van progressive enhancement in mijn project is wanneer gebruikers het formulier invullen om hun voorkeuren door te geven.
Hieronder zie je een screenshot van het formulier met alleen de HTML. Het ziet er dus nog niet zo mooi uit, de afbeeldingen zijn niet allemaal even breed en ze worden niet naast elkaar gezet met flexbox. Maar de data kan gewoon ingevuld en verstuurd worden met de radio buttons:

<kbd>![form met alleen html](images/html.PNG)</kbd>
<kbd>![succes pagina met alleen html](images/succes.PNG)</kbd>

Daarna heb ik CSS toegevoegd om het formulier vorm te geven. In plaats van het aanvinken van een radio button kun je nu direct op de image drukken en krijgt deze een rode rand wanneer hij geselecteerd is. De afbeeldingen hebben nu een width en height meegekregen en staan netjes naast elkaar met flexbox:

<kbd>![form met css styling](images/css.PNG)</kbd><kbd>![form met css styling](images/succescss.PNG)</kbd>

Ten slotte heb ik Javascript toegevoegd voor 'form input validation'. Javascript wordt hier gebruikt om te checken of er iets in het formulier is ingevuld voordat deze verstuurd wordt. Als er niks is ingevuld verschijnt er een rode border om het formulier heen en krijgt de gebruiker een alert bericht. Deze bron heeft me hierbij geholpen: https://stackoverflow.com/questions/10339073/radio-button-validation-in-javascript. Deze extra functionaliteit voegt iets toe aan de gebruikerservaring, maar zonder dit kan het formulier nog steeds ingevuld en verstuurd worden. 

<kbd>![form met js functionaliteit](images/red.PNG)</kbd>
<kbd>![form met js functionaliteit](images/alert.PNG)</kbd>

**API's** <br>
Aan deze component heb ik een web API toegevoegd, namelijk de web share API. 
Na het invullen van het formulier wordt je namelijk doorgestuurd naar de profiel pagina. Hier kun je de zojuist gemaakte keuzes inzien en updaten. Maar misschien wil je je keuzes ook wel delen met je vrienden. Daarom heb ik de web share API toegevoegd aan de profiel pagina. Door op een share button te drukken kunnen gebruikers hun vrienden uitnodigen om mee te studeren. Bijvoorbeeld met een bericht zoals: "Ik ga Spaans leren met de app Study Buddy. Ook meedoen? Klik op deze link!" Om in het bericht het juiste studie onderwerp te zetten heb ik de informatie opgehaald die in de database is opgeslagen.<br>
_Source: https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API_

Wanneer je op de share button drukt kan je dit bericht versturen met jouw gekozen studie via Whatsapp, Signal, sms, etc. : <br>
<kbd>![screenshot share functie](images/share.png)</kbd>

