## week 1

Introductie week, de week begon met het eerste contactpunt leggen met de opdrachtgever, hierin werdt duidelijk wat de opdracht precies zou gaan worden en met wie wij te maken zouden hebben. Voor dit contactpunt hebben wij een debriefing geschreven die je kan vinden als een bijlage en notities geschreven tijdens dit contactpunt.

[Debrief Voorbereiding](https://sha-na.notion.site/23-05-22-Debrief-voorbereiding-e565135f71df4aa9bde4151c37da706c)

Het bleek dat de opdracht zelf relatief simpel was maar er zaten wat caveats in, hier kom ik later op terug.

Naast de opdrachtgever kwam er nog een factor bij kijken, want de opdracht was niet zoals de rest van de ontwerp en ontwikkel. Het was een opdracht dat van team naar team werd overgedragen en dat beide teams elkaar zouden gaan ondersteunen.

De opdracht; het visueler vormgeven van een specifiek soort documentatie en dit herbruikbaar maken zodat dit voor de doelgroep de kwaliteiten en vaardigheden kan weergeven die studenten leren op de opleiding Communicatie en Multimedia Design (verder in het document benoemd als CMD).

De caveat, wat destijds voor ons een pré leek te zijn is dat wij met een team van CMD Agency werken waar wij hun gaan ondersteunen om hun visualisering van het ontwerp te realiseren. Om dit te faciliteren gingen wij ook met hun in gesprek over wat de planning is en hoe wij aan de slag gaan.

Samen met ons eigen team hebben wij onszelf georiënteerd hoe wij te werk willen gaan, onze doelen aan elkaar voorleggen maar ook hoe wij dit project willen realiseren.

Hierbij vertelde en liet ik zien dat ik al een beetje onderzoek had gedaan naar de technologieen die gebruikt konden worden in dit project, met name een library of framework maar ook een headless content management system (hierna CMS).

### Workshop

In relatie tot mijn eigen onderzoek en de casus krijgen wij ook een workshop over Headless CMS en JAMStack van Joost Faber, hier vertelde Joost over wat JAMStack nou eigenlijk inhoudt, net als het verschil tussen Headless CMS en een normale CMS en gaf voorbeelden met eigen werk.

![[cmd-amsterdam.nl](http://cmd-amsterdam.nl), een website destijds gemaakt door Joost Faber met Wordpress](https://user-images.githubusercontent.com/13199349/175403141-bbaea3e5-43af-4278-b13e-6d2463c911a8.png)

[cmd-amsterdam.nl](http://cmd-amsterdam.nl), een website destijds gemaakt door Joost Faber met Wordpress

[cmd-amsterdam.nl](http://cmd-amsterdam.nl) is een website dat gemaakt is met wordpress, een CMS met zowel een front-end als back-end, de visualisatie als content wordt allemaal verwerkt in één systeem. Tegenovergesteld met het systeem waar Joost dit moment mee werkt, [prismic.io](http://prismic.io) een closed source headless CMS waar je alleen een back-end krijgt en zelf een front-end aan kan koppelen. Hier gaf Joost zijn nieuwe opleiding Frontend Design & Development (Hierna FDnD) hun website als voorbeeld neer.

![fdnd.nl, een nieuwe associate degree opleiding van de Hogeschool van Amsterdam](https://user-images.githubusercontent.com/13199349/175401458-95d4fb0f-199a-4732-ba88-30879dce28d4.png)

fdnd.nl, een nieuwe associate degree opleiding van de Hogeschool van Amsterdam

Hierbij vertelde Joost dat de website eigenlijk gemaakt is met allerlei micro frontends, een manier van werken dat ieder team zijn eigen features, apps, websites beheert zonder afhankelijkheid. Het voordeel hiervan is zoals benoemd afhankelijk kan zijn maar ook leuk kan experimenteren met verschillende technologieeen.

Nadat het verschil was uitgelegd tussen Headless en niet vertelde Joost over de voor- en nadelen van JAMStack en een headless CMS. Na de workshop was de vraag van Joost naar de groepen die een CMS nodig hebben om Prismic te gebruiken. de reden hiervoor was dat dan de drempel van opdracht overname lager zou zijn.

Na de workshop is de keuze geworden om met Nuxt (een vue framework) en Prismic te werken om dit project te realiseren.

De reden is als volgt; Wij als team hadden een collectieve interesse in een uitdaging met een technologie dat veel in de industrie wordt gebruikt. Daarnaast was het belangrijk voor de performance van de website dat het een static site rendering / generator tot onze beschikking is. Ook lag er een afhankelijkheid op Prismic wat zij als tool toelaten. Gelukkig heeft prismic documentatie voor verschillende frameworks.

![Screenshot van de [prismic.io/docs](http://prismic.io/docs) documentatie website. getting started.](https://user-images.githubusercontent.com/13199349/175401715-5dcaf30a-c455-43d3-8d11-27f20f9fcfd7.png)

Screenshot van de [prismic.io/docs](http://prismic.io/docs) documentatie website. getting started.

De reden dat het bijvoorbeeld geen eleventy, Svelte, React (Next) of Express is geworden is om de volgende redenen.

- Eleventy heeft geen officiele support vanuit prismic, maar is onderhouden door een community, dit kan tricky zijn omdat prismic zelf closed source is. Ondanks dat dit zeker niet tegenwerkend hoeft te zijn.
- Wij een ervaring willen opdoen met het ontwikkelen van een van de standaarden van de industrie. De reden dat het niet **de** industrie standaard is geworden is omdat de achterliggende kennis gelijk zou zijn maar de drempel lager ligt, met React zouden wij JSX ook moeten leren terwijl met Vue (Nuxt) het meer lijkt op een HTML pagina met HTML, CSS en JavaScript.
    - Om deze reden konden wij ook svelte kiezen maar dit had niet bepaald onze interesse.
- Templating, omdat Nuxt (vue) hier een duidelijke opinie over heeft en duidelijke documentatie leek het ons handig om hier zo modulair mogelijk te werken waar ieder deel van de website een eigen component zou zijn, dit werkt mooi met Prismic omdat het framework ook werkt met componenten, genaamd slices.
- Prismic raadt vanilla JavaScript af en schreef alleen documentatie voor de theoretische implementatie ervan.
- Nuxt (vue) heeft zijn eigen opinies bovenop die van vue dat een bepaalde code structuur voortzet. hiervan wouden wij gebruik maken.
    - Naast dat het een opinionated framework is, is het ook modulair waardoor het niet direct een grote brok is, mochten wij iets nodig hebben en er bestaat een module voor, dan voegen wij die toe en scheelt dat werk voor de developer en implementatie over het hele project.
- Voor het online zetten van ons werk heb ik advies gegeven om [vercel](http://vercel.com) te gebruiken. De reden hiervoor was voor mij simplistisch, vercel zorgt ervoor dat jij als developer aan de slag kan gaan en jouw iteratieslagen kan laten zien, voor iedere commit naar een bepaalde branch of pull request maakt vercel een versie van je website en kan je deze delen of bekijken.

Tijdens de eerste week voordat er substantieel werk geleverd was of konden beginnen had ik voor het team wat voorbeelden gemaakt met prismic en frontends om onze keuze te kunnen onderbouwen.

In onderstaande link heb ik een frontend implementatie geschreven met prismic voor nuxt en Gatsby.

[https://github.com/bommezijn/prismic-example](https://github.com/bommezijn/prismic-example)