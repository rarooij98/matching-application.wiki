**Linter kiezen**

Wat voor linters bestaan er allemaal?
- Eslint (voor JS)
- JSHint (voor JS)
- Stylelint (voor CSS)
- Markdownlint (voor Markdown)

Ik ben gaan Eslint en JSHint gaan vergelijken. Welke functionaliteiten hebben deze linters?

1. Eslinter geeft warnings voor fouten in je code. Voor elke warning worden de line en de character gegeven en de error wordt rood onderlijnt in je code.

2. Naast warnings geeft JSHint ook een lijst met het aantal functions, arguments, statements, en ongebruikte variables. Bij het configureren kun je ook instellen om een warning te krijgen wanneer je niet in strict mode aan het werken bent. En je kan aangeven wanneer je in een nieuwe (ES6) of oudere environment (ES3) werkt zodat de linter hier rekening mee houdt bij het geven van warnings zoals 'const' is available in ES6<br>
_(JSHint. (z.d.). Geraadpleegd op 28 februari 2022, van https://jshint.com)_.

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

Welke functionaliteiten hebben deze formatters?

Prettier is een formatter die je code kan omzetten naar bepaalde style eisen zoals de quotes die je gebruikt (doubleQuotes / singleQuotes), hoe en hoever je inspringt op een regel (tab / space, tabWidth), en na hoeveel tekens je tekst wrapt (printWidth).

Simply CSS Formatter is een extension in VS Code waarmee je je CSS kan formatten. Hiermee worden onnodige witregels, spaties en comments verwijdert waardoor de CSS korter en leesbaarder wordt. <br>
_(Dang, W. Simply CSS Formatter (2020, 20 maart). Geraadpleegd op 28 februari 2022, van https://marketplace.visualstudio.com/items?itemName=williamdang.vscode-simply-css-formatter&utm_source=VSCode.pro&utm_campaign=AhmadAwais)_.

Dust-Me Selectors is een dev tool die ongebruikte css selectors kan vinden en deze uit je document verwijdert. Het kan je ook voor een html document vertellen welke css erop wordt toegepast. Je kan dit bijvoorbeeld aanzetten als een Firefox extension. <br>
_(Edwards, J. Dust-Me Selectors (z.d.). Geraadpleegd op 28 februari 2022, van http://www.brothercake.com/dustmeselectors)_.

.editorconfig zorgt voor een consistente coding style, bijvoorbeeld in het gebruik van tabs en spaces. Dit is handig als je met meerdere mensen werkt en misschien zelf in verschillende code editors. <br>
_(EditorConfig (z.d.). Geraadpleegd op 28 februari 2022, van https://editorconfig.org)_.

Welke formatter ga ik gebruiken?

Ik ga Prettier gebruiken, omdat ik hier veel en duidelijke documentatie over kon vinden. Ik vind het ook handig dat ik dit met zowel de VS code extensie als in de command line kan gebruiken. Ik kan ook via de command line checken of alle files zijn geformat, of dat er nog 1 anders is gestyled dan de rest. Ten slotte heb ik in settings.json gezet dat de formatting wordt gedaan elke keer dat ik een bestand save ( `"editor.formatOnSave": true` ). Zo hoef ik er niet te vaak aan te denken en ziet mijn werk er altijd netjes uit.

**Configuratie**

Wat voor regels stel ik in voor mijn formatter?

![](images/prettier.png)

Ik vind het sowieso handig om de tekst goed leesbaar te maken door te laten wrappen na 80 tekens. En de quotes instellen komt ook goed van pas, want die gebruik ik altijd gewoon heel slordig door elkaar heen.
