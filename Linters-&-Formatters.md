**Linter kiezen**

Wat voor linters bestaan er allemaal?
- Eslint (voor JS)
- JSHint (voor JS)
- Stylelint (voor CSS)
- Markdownlint

Ik ben gaan Eslint en JSHint gaan vergelijken. Welke functionaliteiten hebben deze linters?

1. Eslinter geeft warnings voor fouten in je code. Voor elke warning worden de line en de character gegeven en de error wordt rood onderlijnt in je code.

2. Naast warnings geeft JSHint ook een lijst met het aantal functions, arguments, statements, en ongebruikte variables. Bij het configureren kun je ook instellen om een warning te krijgen wanneer je niet in strict mode aan het werken bent. En je kan aangeven wanneer je in een nieuwe (ES6) of oudere environment (ES3) werkt zodat de linter hier rekening mee houdt bij het geven van warnings zoals _'const' is available in ES6_.
(source: https://jshint.com/)

Ik heb gekozen om Eslinter te gebruiken. Ik vind het handig dat je in de code zelf een rode onderlijning krijgt bij de warning, en dat niet alleen de line maar ook de character wordt genoemd voor elke warning. Hierdoor is het makkelijker te vinden waar de error staat. 

**Configuratie**

Wat voor regels stel ik in voor mijn linter?

![](images/linter.png)


**Formatters**

Ik ben op zoek gegaan naar verschillende opties:
- Prettier
- Simply CSS Formatter
- Dust-Me Selectors
- .editorconfig

_Welke functionaliteiten hebben deze formatters?_

Simply CSS Formatter is een extension in VS Code waarmee je je CSS kan formatten. Hiermee worden onnodige witregels, spaties en comments verwijdert waardoor de CSS korter en leesbaarder wordt. 
(source: https://marketplace.visualstudio.com/items?itemName=williamdang.vscode-simply-css-formatter&utm_source=VSCode.pro&utm_campaign=AhmadAwais)

Dust-Me Selectors is een dev tool die ongebruikte css selectors kan vinden en deze uit je document verwijdert. Het kan je ook voor een html document vertellen welke css erop wordt toegepast. Je kan dit bijvoorbeeld aanzetten als een Firefox extension.
(source: http://www.brothercake.com/dustmeselectors/)

.editorconfig zorgt voor een consistente coding style, bijvoorbeeld in het gebruik van tabs en spaces. Dit is handig als je met meerdere mensen werkt en misschien zelf in verschillende code editors.
(source: https://editorconfig.org/)

Welke formatter ga ik gebruiken?

Ik ga Prettier gebruiken, omdat ..

**Configuratie**

Wat voor regels stel ik in voor mijn formatter?
