De templating engine die ik gebruik is Ejs.

Waarom Ejs? <br>
Ik heb eerst een paar templating engines opgezocht en vergeleken, namelijk: Handlebars, Ejs en Pug.
Als eerst heb ik Handlebars geïnstalleerd, omdat ik de syntax er duidelijk en simpel vond uitzien. 
Ook staat er op de site van Handlebars dat deze build-in helpers aanbied zoals de if conditional met #if en de each iterator met {#each}.
Een voorbeeld van Handlebars syntax:

`{{firstname}} {{lastname}}` <br>
`{firstname: "Robin", lastname: "van Rooij"}`

Ik vond wel de installatie van Handlebars een beetje lastig. Toen heb ik besloten om ook Ejs en Pug uit te proberen.

De manier van Ejs is iets meer moeite om uit te typen maar nog steeds duidelijk genoeg:

`<%=firstname%> <%=lastname%>` <br>
`{firstname: "Robin", lastname: "van Rooij"}`

Met Pug kan dat er zo uit zien:

`#{firstname} #{lastname}` <br>
`{firstname: "Robin", lastname: "van Rooij"}`

_wordt vervolgd_ :)

Sources:
- https://handlebarsjs.com/guide/
- https://ejs.co/
- https://www.sitepoint.com/a-beginners-guide-to-pug/

