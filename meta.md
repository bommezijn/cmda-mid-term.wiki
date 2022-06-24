# Technische keuzes


Voor de casus [mid-term accreditatie](https://github.com/cmda-minor-web-cases/cmda-mid-term) hebben wij een eigen keuze kunnen maken in welke tools wij mogen gebruiken en hoe we deze gebruiken. de huidige techstack ziet er uit als volgt;

Dit heeft ook een andere naam; JAMstack, een architectuur om sneller het web te ontwerpen en veiliger te maken. Ook kan je makkelijker schakelen en schalen. De Belangrijkste principe van JAMstack is pre-rendering en decoupling. 

## Frontend
Er is specifiek gekozen voor een JavaScript Framework, een omgeving die zijn eigen opinie heeft en structuur in een project. Op deze manier kan je met de transpiler van de framework op een snellere manier een website ontwikkelen. Zelf zou dit de developer (in dit geval mijn team en ik) veel configuratie schelen en konden wij sneller aan de slag. Daarnaast door het gebruik van een framework kunnen wij ook aan de slag op een lager niveau, namelijk componenten. Zo splitsen we de code op om de codebase zo netjes mogelijk houden. 

- Nuxt, een vuejs opinionated framework, het is open source en minimaal setup. Door via de CLI te benoemen dat ik ESLint regels wil en prettier wil toepasen. Ook page routing is gemakkelijk. Verder de redenering om nuxt te gebruiken is ervaring op te doen met een populair framework. Als laatste reden omdat een .vue pagina erg veel lijkt op een HTML pagina is dit ook prettig voor de minder ervarende.
  - Ook is Nuxt in dit geval prettig omdat je met modules en configuratie kan benoemen dat Nuxt een statische website moet genereren waardoor de gebruiker alleen nog maar HTML wordt geserveerd.

## Backend
Omdat een Content Management Systeem functionaliteit is op de backend benoem ik dit de backend, maar in feite is het een API. De reden hiervoor is omdat het een Headless CMS is, inhoudelijk een CMS zonder frontend, hiermee krijg je de vrijheid om te kiezen wat jij wilt gebruiken en hoe je dit wilt gebruiken.

om headless CMS te begrijpen, wil je eerst weten wat normale CMS is. CMS staat voor Content Management System, het kan content opslaan en presenteren, Onder content versta je het volgende; text, images, video en dergelijke. 

Een Headless CMS is in feite een backend content management systeem waar de content repo “body” los staat van de presentatieve laag.