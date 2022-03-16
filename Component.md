**Wat voor component heb ik gemaakt?**<br>
De component die ik heb gemaakt voor de matching app is het toevoegen van voorkeuren aan je profiel.
Aan de server-side moeten deze voorkeuren opgeslagen worden in een database. Aan de client-side moeten gebruikers hun voorkeuren kunnen doorgeven via een formulier en daarna moeten ze hun keuzes weer kunnen inzien en updaten op hun profiel pagina.
Bij het maken van deze component heb ik gebruik gemaakt van progressive enhancement. Dit zorgt ervoor dat de pagina's voor iedereen bruikbaar zijn, of je nou Internet Explorer gebruikt of Firefox.

**Wat is progressive enhancement?**<br>
Progressive enhancement zorgt ervoor dat de HTML, CSS en Javascript van elkaar gescheiden worden.
Ten eerste wordt de HTML laag gebouwd, dit is de basis van de site. Wanneer een browser alleen de HTML kan laden moet de site op die manier bruikbaar zijn. Daarna kan er CSS worden toegevoegd om de site mooier en gebruiksvriendelijker te maken, een "enhancement" dus. Maar als de CSS niet geladen kan worden moet de site nog steeds bruikbaar zijn met alleen de HTML! Hierdoor is de site ook bruikbaar voor gebruikers die een oudere browser gebruiken. Want niet alle browsers ondersteunen alle CSS en JS functionaliteiten. Sowieso is het schrijven van een goede basis van semantische HTML belangrijk voor accessibility, voor bijvoorbeeld gebruikers die een screenreader gebruiken. <br>
_Source: https://www.webfx.com/blog/web-design/progressive-enhancement/_

**Hoe heb ik progressive enhancement toegepast in dit project?**<br>
Een voorbeeld van progressive enhancement in mijn project is wanneer gebruikers het formulier invullen om hun voorkeuren door te geven.
Dit formulier werkt gewoon met semantische HTML, het ziet er nog niet zo mooi uit maar de data kan ingevuld en verstuurd worden:

[img van alleen semantisch html formulier]

Daarna heb ik CSS toegevoegd om het formulier vorm te geven. In plaats van het aanvinken van een radio button kun je direct op de image drukken en krijgt deze een rode rand wanneer hij geselecteerd is. En de opties staan nu mooi naast elkaar met flexbox:

[img van formulier met css styling]

Ten slotte heb ik Javascript toegevoegd voor 'form input validation'. Deze extra functionaliteit voegt iets toe aan de gebruikerservaring, maar zonder dit kan het formulier nog steeds ingevuld en verstuurd worden. 

[img/gif van formulier met JS interactie]

API's <br>
Voor deze component heb ik een web API gebruikt, namelijk de web share API. Hiermee kunnen gebruikers hun keuzes van de app delen en hun vrienden uitnodigen om mee te doen. Bijvoorbeeld met een bericht zoals: "Ik ga Spaans leren met de app Study Buddy. Ook meedoen? Klik op deze link!"

gevonden web api's:
- web share api
- media stream image capture api
- touch events api
- color picker api
- history api
- fullscreen api
- credential management api

source: https://developer.mozilla.org/en-US/docs/Web/API
