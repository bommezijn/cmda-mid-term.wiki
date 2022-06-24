# Reflectie op eigen niveau

Aan het eind van het project reflecteer je systematisch op je werk en het proces. Aan de hand van de vak-rubrics schrijf je welke vakken wel of niet aan bod zijn gekomen en waarom. Daarbij schrijf je vervolgens aandachtspunten waar jij jezelf op kan verbeteren.

## [Web Apps From Scratch](https://github.com/cmda-minor-web/web-app-from-scratch-2122)
| Deficiency | Criterion | Improvement |
|:--|:--|:--|
|  | *User Interface* - you design, build and test the user interface by applying interface design principles |  |
|  | *Code structure* - you write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI |  |
|  | *Data management* - you understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html |  |
|  | *Project* - your app is working and published on GitHub Pages. Your project is thoroughly documented in the `README.md` file in your repository.  |  |
### Hoe Wat Waar
Web Apps from Scratch is in zekere zinnen van toepassing gekomen omdat het basis principe van WAFS overeenkomt met een van de technologieen die wij hebben gekozen, namelijk Nuxt oftewel vue met een framework. Door middel van de samenwerking met CMD Agency en verder itereren op het ontwerp zijn de **interface design** principes beter toegepast dan eerst het oorspronkelijke idee zou gaan worden. Dit ontwerp is verder opgesplitst op de manier hoe Nuxt dit wil, inhoudelijk houdt dit in dat je een bare minimum starterkit krijgt die je zelf kan uitbreiden met wat je nodig hebt. In ons geval zou dat de components directory zijn, prismic integratie, layouts, en store. Omdat Nuxt een framework is met een mening, ben je verplicht om bepaalde structuren aan te houden voor bestanden, code, styling, folders en meer, waardoor je ten eerste minder kans hebt op errors maar ook een uniformiteit krijgt dus **structuur** in je werk.
**Data management** is een bijzondere situatie bij dit project, de reden hiervoor is omdat de externe API een headless CMS is. De content van de website wordt opgehaald uit het CMS en vult de slices (zogehete componenten van prismic) wat er voor zorgt dat de gebruiker informatie over de mid term accreditatie kan lezen.


## [Progressive Web Apps](https://github.com/cmda-minor-web/progressive-web-apps-2122/)
| Deficiency | Criterion | Improvement |
|:--|:--|:--|
|  | *Project* Your app is published and can be accessed using the browser. Your project is thoroughly documented in the `README.md` file in your repository. Included are an explanation of client- server rendering, an activity diagram including the Service Worker and a list of enhancements to optimize the critical render path implemented your app. |  |
|  |*Serverside rendering* You’ve implemented serverside rendering and have articulated how it works and why you should want it. |  |
|  |*Service Worker* You’ve implemented a usefull Service Worker and show it’s working in an activity diagram. |  |
|  |*Critical render path* You’ve enhanced the critical render path for a better runtime or percieved performance in multiple ways and have described how you managed to do this. |  |

### Hoe Wat Waar
Progressive web apps, een van de onderdelen van de minor dat van belang zou zijn om toe te passen tijdens dit project, Door de technische keuze voor Nuxt (vue framework) hebben wij de mogelijkheid gekregen om performante geoptimaliseerde **server side rendered** content te genereren en te serveren aan de gebruiker. Door middel van een manifest.json en een **serviceworker** zorgen we ervoor dat de website een **network first caching strategie** toepast, Hiermee zeggen we dus in feite dat als er iets gebeurt met het netwerk dat het kan terug vallen op de cache. De keuze voor network first is omdat de content van de website dynamisch is en vaak geupdate kan worden, dus om verandering te kunnen blijven zien moet er eerst gekeken worden als het wel de nieuwste variant is.
Door gebruik te maken van een framework als Nuxt en de juiste modules te gebruiken kan je een mooie lighthouse score scoren;
||score|
|-|-|
|![Lighthouse score](https://user-images.githubusercontent.com/13199349/175427595-4caeb522-37c9-40fb-84bf-3ff480ab4b45.png)||
|**Metric**||
|First Contentful Paint|0.3s
|Time to Interactive|0.3s
|Speed Index|0.5s
|Total Blocking Time|0ms
|Largest Contentful Paint|0.9s
|Cumulative Layout Shift|0.001|



## [Browser Technologies](https://github.com/cmda-minor-web/browser-technologies-2122)
3: Feature detection: Wat laat je zien als een browser of gebruiker 'enhancement' niet kan tonen of zien? Hoe doe je Feature Detection en wat doe je als een techniek niet werkt?
|Criteria||||
|--|--|--|--|--|
|**Student kan uitleggen wat Feature detection is.**|Student begrijpt de principes van Feature detection niet goed en zegt dat je e.e.a. ook met polyfills gemakkelijk kan oplossen.|Student begrijpt de principes van Feature Detection en hoe je dit kan toepassen. Student kan voorbeelden noemen van hoe Feature detection werkt en wat fallback is.|xox|
|**Student laat zien hoe Feature Detection kan worden toegepast in Web Development**|Te weinig feature detection of het ontbreekt. Fallback op features zijn niet goed door- gedacht. User agent sniffing. Er zijn dependencies zonder fallback. Er is niet (goed) getest op verschillende browsers. Er worden features gebruikt die zelf ook weer een fallback nodig hebben.|De verschillende functionaliteiten worden getoond als een browser een gebruikte feature niet ondersteunt. Feature Detection ontbreekt op sommige plekken waardoor error zouden kunnen ontstaan in (oude) browsers. Er zijn nog enkele (kleine) issues in de code die verbeterd kunnen worden.|Er zijn nauwelijks tot geen issues in de code te vinden. De functionaleiten zijn in detail uitgewerkt, met feature detetcion en fallbacks. Er is goed getest en goede code geschreven die het doet in 'alle' browsers.|

### Hoe Wat Waar
Browser technologies, het vak waar we hebben geleerd om **gelaagd** aan de slag te gaan om de website of applicatie **progressively enhanced** te maken. Mocht er geen CSS of JS beschikbaar zijn kan de gebruiker altijd nog navigeren en de tekst lezen over de mid term accreditatie, en dit stapelt op tot een enhanced variant waar je als designer / developer easter eggs kan vinden en mee interacteren. In de onderdelen waar ik bezig mee was heb ik ook gekeken naar beschikbaarheid van bepaalde CSS features, zo geef ik bij css variablen **een fallback** mee mocht er iets gebeuren en CSS variabelen zijn niet beschikbaar dan blijft het nog wel netjes.
```CSS
  /* PrismicHeader.vue */
  .navBar {
    background-color: #fff021;
    background-color: var(--geel);
  }
```



## [Human Centered Design](https://github.com/cmda-minor-web/human-centered-design-2122)
| Ontoereikend  | Criteria  |  Verbetering |
|---|---|---|
|  | Readme - In de beschrijving van het project staat de opdracht uitgelegd, is het probleem duidelijk beschreven en hoe het probleem is opgelost. | | 
|  | Design Principles - Student laat zien hoe de Exclusive Design Principles zijn toegepast in het ontwerp. De principes study situation, prioritise identity, ignore conventions en add nonsense zijn goed uitgelegd. Aan de hand van de principes wordt duidelijk gemaakt hoe deze hebben bijgedragen aan het verbeteren van het ontwerp. | | 
|  | User Needs - Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon. Er is een duidelijk en volledig user scenario geschreven dat antwoord geeft op de 4 w-vragen: Who? What? How? en Why? | | 
|  | Testen - Er is minimaal drie keer getest. Er is een verslaglegging van de tests gedaan waarin de test-opzet wordt behandeld en er is een duidelijke conclusie beschreven met do's en dont's over hoe je goed kan testen. | | 
|  | Testresultaten - Aan de hand van de tests wordt duidelijk gemaakt hoe deze hebben bijgedragen aan het verbeteren van het ontwerp of hoe dit een volgende keer beter of anders kan. | | 
### Hoe Wat Waar
Omdat het ontwerp specifiek CMD is gericht hebben wij gekeken naar de huisstijl van CMD, de gangen van CMD en hoe wij dit terug kunnen laten zien in het ontwerp, Het idee was ook meer een visueel concept ervan te maken met animaties, visualisering van teksten maar ook een van de user stories 3D incorperen. De opdrachtgever is veel en graag bezig met 3D modelleren en dit wouden wij ook terug laten komen, helaas is dit **niet aan bod gekomen** omdat de opdracht ook de andere kant op luidde, **sustainable en accessible**. Dit had te maken met de omvang van tekst dat in het pdf document klaar stond om gevisualiseerd te worden, wel had de opdrachtgever de wens (in samenspraak met de project manager) voor robuustheid, met name een CMS toe te passen waardoor de website herbruikbaar kan maken, dit is wel op een prettige manier toegepast en ontwikkeld waardoor de opdrachtgever of een menig ander de website ten alle tijden kan aanpassen. Het eindresultaat hiervan is dat de opdrachtgever verrast is van hoe simpel een verandering toegepast kan worden, en was hierom ook **blij met het concept**.
Door samen te testen met de opdrachtgever en CMD Agency meerdere keren door het concept en werking heen te gaan of te testen hoe het nu gaat, is duidelijk geworden dat bepaalde elementen aangepast kon worden maar ook dat het CMS zelf af en toe nog voor verwarring kan brengen, hierom zal de opdrachtgever en CMD Agency blij zijn met documentatie waar zij de werking van het CMS zien. 



## [Real Time Web](https://github.com/cmda-minor-web/real-time-web-2122)
| Deficiency | Criterion | Improvement |
|:--|:--|:--|
|  | *Project* Your app is working and published on Heroku. Your project is thoroughly documented in the `README.md` file in your repository. Included are a description of the data-lifecycle, real-time events and external data source used by your app. |  |
|  | *Complexity* You’ve implemented enough real-time functionality for us to test your comprehension of the subject. A lot of functionality is self-written. You are able to manipulate online examples live. |  |
|  | *Client-server interaction* By interacting with the app, a user can influence the data model of the server in real time by directly modifying data OR by influencing API requests between server and source. The student has set up the data manipulations. |  |
|  | *Data management* The server maintains a data model and each client is continuously updated with the correct data. |  |
|  | *Multi-user support* Multiple clients can connect to the server. Interaction works as expected and is not dependent on the number of clients. You can explain how your app approaches this. |  |

### Hoe Wat Waar
Real Time Web, voor mij gevoel een lastig onderwerp om samen te voegen in de casus van de mid-term, in een idealiter wereld zou ik graag de veranderingen live kunnen zien die in de CMS worden gemaakt op een hosted variant van de website maar dat werdt het niet. Hierom is **Real Time Web niet toegepast in dit project**. De reden hiervoor is dat de toepassing van bidirectionele communicatie tussen gebruikers of platformen geen extra toegevoegde waarde zou brengen bij een project waar het doel is om de doelgroep een prettigere leeservaring te geven in plaats van een plat document van 20 pagina's. Hetgene wat hier het dichtste bij komt is een component van Fabienne, dat gebruik maakt van vue's v-model, dit past twee-gangs data binding toe tussen twee componenten.


## [CSS To The Rescue](https://github.com/cmda-minor-web/css-to-the-rescue-2122)
- Je kunt experimenteren met (voor jou) nieuwe css-technieken - om de mogelijkheden op waarde te schatten en te gebruiken waar gepast.
- Je hebt begrip van de volle kracht en mogelijkheden van CSS. Je laat zien dat CSS meer kan dan allen web pages 'stylen'.
- Je hebt begrip van de interactie-technieken van CSS (en HTML). De UX is aangenaam bruikbaar binnen de gekozen context(en).
- Je hebt begrip hoe progressive enhancement elegant toe te passen. Je laat zien dat je cascade, inheritance en specificity kunt toepassen.

* Veel voor jou nieuwe CSS-technieken gebruiken, of meerdere CSS-technieken combineren.
* Een grote variëteit aan selectors passend inzetten en combineren.
* Groot begrip tonen van de scope en mogelijkheden van CSS – weldoordachte en onderbouwde keuzes maken voor het toepassen van bepaalde CSS-technieken.
* Elegante, onderhoudbare en uitbreidbare code schrijven – o.a. door cascading, inheritance en specificity slim toe te passen.
* Code die werkt in meerdere browsers – waarbij je progressive enhancement passend inzet.
* Meerdere contexten – media queries, media types, toegankelijkheid…
Veel resultaat bereiken met weinig code. Zelfde resultaat bereiken met minder code.
* Performance optimaliseren.
* Verfijnde, vernuftige en/of unieke interactie – de interactie­mogelijkheden van CSS, HTML afzonderlijk benutten en deze inventief combineren.
* Meerdere vormen van input ondersteunen.
* Inhoud, vorm en interactie versterken elkaar.
* Oog voor grote geheel en voor corresponderende ieniemienie details.
* Experimenten en randomness floreren.
* Just WOW!

### Hoe wat waar
CSS To The Rescue is van toepassing gekomen in dit project door middel van het slim gebruik maken van nieuwe CSS technieken zoals variabelen, `calc`, `clamp` en verschillende **selectoren** in de CSS. Wel is daarboven op geitereerd door gebruik te maken van selectoren die Vue ook aanbied, Vue bied namelijk een selector aan ook kan kijken naar de kinderen van een element 
```HTML
<style scoped>
  .example >>> .child {
    /* voorbeeld van CSS deep selector, mogelijk gemaakt door vue */
  }
</style>
```
Naast het gebruik maken van selectors, psuedo classes of technieken die wij eerder hebben toegepast in de minor zijn er geen nieuwe CSS technieken geleerd. Wat ik wel graag zouden willen doen mocht er meer tijd zijn is kijken naar de samenwerking van Vue (Nuxt) en `@media` types, met name naar high-contrast, print en dergelijke. `prefers-colorscheme: dark` is niet toegepast omdat de stijlgids van CMD juist tegen dark mode is (Iconen moeten zwart blijven en mogen geen achtergrond hebben).
