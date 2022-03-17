**Branches**

Een deel van mijn git strategy is het gebruiken van branches, omdat ik branches een straight forward manier vindt van version control. Dit systeem maakt het voor mij makkelijker zichtbaar wat wel en niet bewerkt mag worden en het is handig dat je tegelijkertijd aan verschillende losse features kan werken. 

De verschillende branches die je dan kan gebruiken zijn: 
* Feature branch: verschillende functionaliteiten of pagina's hebben hun eigen branch. Wanneer ik hiermee klaar ben kan dit gemerged worden met de development branch. 
* Develop branch: de integratietak waar alle features samenkomen. Hier wordt er nog aan het product gebouwd, de eindgebruiker/klant ziet dit niet.
* Main branch: hier staat de code die klaar is voor gebruik. Dit is wat de gebruikers zien, dit mag niet stuk gaan. 

Hoe pas ik dit toe op mijn project? <br>
Ik heb een development branch toegevoegd zodat ik daar dingen naar kan uploaden waar ik nog aan werk. Omdat ik nu maar aan 1 feature werk zal ik de feature branch niet echt nodig hebben tijdens de eerste fase van dit project. Maar dat kan misschien van pas komen tijdens het team onderdeel. 

_(Driessen, V (2010, 5 januari). Geraadpleegd van https://nvie.com/posts/a-successful-git-branching-model)_

<br>

**Commit messages**

Bij het schrijven van commit messages zal ik de tips op [deze site](https://cbea.ms/git-commit/) als richtlijn gebruiken:
- Scheid het onderwerp van het lichaam met een witregel.
- Beperk de onderwerp regel tot 50 tekens.
- Begin de onderwerp regel met een hoofdletter.
- Beëindig de onderwerp regel niet met een punt.
- Gebruik de gebiedende wijs in de onderwerp regel (eg. "Fix bug").
- Gebruik de body om uit te leggen wat en waarom versus hoe.

Hierdoor zal de documentatie leesbaarder en sneller te begrijpen zijn.<br>
_(CBEAMS (2014, 21 augustus). How to Write a Git Commit Message. Geraadpleegd van https://cbea.ms/git-commit/)_