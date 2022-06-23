### Week 3

De week was wat korter vanwege Pinksteren maar dat houd ons niet tegen. 

Deze week ging ik kijken naar Prismic en hoe je dynamische layouts kan maken, tot zekere zinnen is dit mogelijk door middel van componenten te gebruiken maar ik doelde meer op conditionele weergaves en dat heeft Prismic nog niet geimplementeerd. Wel hetgene dat vergelijkbaar is, is ‘variations’ dit is een variabele data response op basis van de variatie dat je oproept. Maar zelf doelde ik naar layouts, zoals components naast elkaar maar dat is nog niet mogelijk en wordt benoemd om dan een unieke component te maken.

[https://community.prismic.io/t/recommended-use-cases-for-slice-variations/8809](https://community.prismic.io/t/recommended-use-cases-for-slice-variations/8809)

[https://community.prismic.io/t/dynamic-content-fields-conditional-fields/159](https://community.prismic.io/t/dynamic-content-fields-conditional-fields/159)

Vervolgens hadden wij samen met CMD Agency een meeting, hier ging het over hun visie van het ontwerp en wat zou wouden voor bepaalde componenten.

Op enkele elementen werden vragen gesteld waar beide partijen geen raad bij wisten omdat dit afhankelijk was van externe partijen. Een voorbeeld hiervan is de content van een tijdlijn. Dit is nodig maar ook weer niet, de ene externe partij wou dat de content er wel in blijft, de ander weer niet. Daarnaast was CMD Agency ook bezig om te kijken hoe zij zelf animaties op de website kunnen toe te voegen, dit waren zij aan het doen door middel van LottieFiles, een manier van animeren door middel van SVG en JSON.

Een opmerking van de coaches van de meesterproef over het product was als volgt;

“Eigenlijk is de tricky part om de mid term accreditatie minder pijnlijk te laten lijken zonder dat je gekke dingen doet.”

Tijdens de design review van week drie zijn er de volgende punten aan bod gekomen;

- Wat ga je doen qua accessibility? Willen jullie er prefers-colorscheme in toepassen, contrast mode print modes en dergelijke? Voor mij lijkt dit inderdaad waardevol om de website zo toegankelijk mogelijk te maken. Dus benoemde dat dit een improvement voor de website zou zijn.
- Hoe kan je de accessibility regels toepassen op het werk wat er nu staat of wat zou je veranderen?

Na de design review had ik ook een code review waar er voornamelijk punten werden benoemd over de beargumentatie;

- Je moet de meta goed kunenn beargumenteren, kill your darlings want waarom het een over het ander. Welke keuzes liggen in onze hand en welke niet?
- Zorg dat er structuur komt in het project, en op welke manieren je dit wilt doen, een voorbeeld hiervan is het samenvoegen van commits. Dit had ik op mij genomen en zal ik gedurende project ook blijven doen.

Later die dag kwam er ook plotseling uit andere reviews dat we ons moesten distancieren van CMD Agency omdat volgens de meesterproef coaches niet genoeg aan bod kwam om de competenties toe te passen. Hieruit hebben wij vervolgens een bericht gestuurd om de opinie te vragen van de opdrachtgever en CMD Agency, dit werdt niet opgepakt op de manier hoe het werd bedoeld, dit heeft in mijn opinie te maken op de spontaniteit van de verandering (wat te maken had met informatie dat wij ook pas die dag ontdekte). Om deze reden werd er zo snel mogelijk een meeting ingepland met CMD Agency en de opdrachtgever zodat er gehoord kan worden wat er veranderd moet worden. Hieruit begreep ik dat CMD Agency vrijwel geschrokken was van het bericht. Uit vergaring van opdrachten bleek het een en ander nog niet volledig bekend te zijn geweest over de opdracht waardoor er situaties zoals dit ging spelen.

Ook omdat we het besluit maakte als we ons afsplitsen om te kijken naar de techstack als hier een heroverweging gemaakt moest worden. Daaruit kwam eigenlijk dat dit niet verstandig is gezien de tijd en het verlies van de tijd en energie dat al in het project was gestoken.

Over het gesprek had ik het volgende gedocumenteerd;


>"Vandaag was een innoverende dag, waar een grote wolk boven hing, Door de nieuws van gisteren en ons plotselinge bericht was CMD Agency in shock, pissig en angstig voor hoe het verder zou gaan. Dit geldt ook voor ons. De reden hiervoor was omdat we dicht op de deadline zitten en dan nog zoveel zouden moeten doen. Samen met David, Jos en Maarten hebben wij een gesprek gevoerd wat de juiste stappen zijn en welke kant wij op kunnen gaan inclusief de feedback die wij hebben gehad van docenten op de minor. 
Eind stand is dat wij toch (gelukkig) samen blijven werken, de opdrachtgever, CMD Agency, de minor en onszelf tevreden kunnen houden door toch input te geven op design en opbouwende kritische maar rechtvaardige kritiek mee te geven.
Daarna zijn wij gaan brainstormen met workshops hoe wij de componenten die de website een geheel maken herontwerpen en bedenken maar vervolgens ook visualiseren.”

Uit die workshop hebben we samen met CMD Agency lopen itereren op het ontwerp en heeft iedereen zijn zeggen erin. Wel is er democratisch gestemd voor het ontwerp van ieder component.
|co-creation|results|
|-:|:-|
|![image](https://user-images.githubusercontent.com/13199349/175423414-20c1de10-0619-4ec0-84c8-1b68adba70b0.png)|![image](https://user-images.githubusercontent.com/13199349/175423428-e052417e-ea0f-42d8-98de-be0d8b0f7348.png)|![image](https://user-images.githubusercontent.com/13199349/175423434-63ca4817-88d4-439c-afa5-302108507004.png)|![image](https://user-images.githubusercontent.com/13199349/175423448-0b29aeb1-6ca4-46d8-8cbe-0ea3663cf591.png)|
|![image](https://user-images.githubusercontent.com/13199349/175423462-3f66fa8e-02cb-41df-8ce2-ea8e0477e26c.png)|![image](https://user-images.githubusercontent.com/13199349/175423472-6a2b0076-48e2-4904-a74d-25b5173ba16f.png)|
|![image](https://user-images.githubusercontent.com/13199349/175423484-7b485350-351e-422f-a5e7-9c8ef65d399a.png)||

Om dit proces zo goed mogelijk te faciliteren hebben we besloten om de repository op te schonen en een iteratie te maken op een de codebase, hiervoor heb ik een nieuw CMS en Frontend opgezet met de eisen die wij hiervoor opstellen, enkele eisen hiervan heb ik kunnen toepassen door gebruik te maken van Nuxt modules. PWA, en Fonts. Dit was een kwestie van de module toe te voegen aan het project en deze te definiëren in een configuratie bestand

```jsx
//nuxt.config.js
export default {
//... meer configuratie
// Modules for dev and build (recommended): https://go.nuxtjs.dev/config-modules
  buildModules: [
    // https://go.nuxtjs.dev/eslint
    '@nuxtjs/eslint-module',
    '@nuxtjs/prismic',
    '@nuxtjs/google-fonts',
    '@nuxt/image',
  ],

  // Modules: https://go.nuxtjs.dev/config-modules
  modules: [
    // https://go.nuxtjs.dev/pwa
    '@nuxtjs/pwa',
    '@nuxt/image',
    ['@nuxtjs/prismic', { endpoint: smConfig.apiEndpoint || '' }],
  ],

  // PWA module configuration: https://go.nuxtjs.dev/pwa
  pwa: {
    meta: {
      appleStatusBarStyle: 'black-translucent',
      favicon: true,
      name: 'CMD Mid Term',
      description: 'CMD Mid term accreditatie website',
      theme_color: '#ffcc21',
      lang: 'nl',
      ogType: 'website',
      ogSiteName: 'CMD Mid Term',
      ogTitle: 'CMD Mid Term',
      ogDescription: 'CMD Mid term accreditatie website',
      nativeUI: 'true',
    },
    manifest: {
      name: 'CMD Mid Term',
      short_name: 'CMD-MD',
      lang: 'en',
      background_color: '#ffcc21',
      theme_color: '#ffcc21',
    },
    workbox: {
      preCaching: [],
      offlineStrategy: 'NetworkFirst',
      offlineAssets: ['/*.png'],
    },
  },
  prismic: {
    endpoint: apiEndpoint,
    modern: true,
    apiOptions: {
      routes: [
        {
          type: 'standaard',
          path: '/standaard/:uid',
        },
      ],
    },
  },
  // Build Configuration: https://go.nuxtjs.dev/config-build
  build: {
    transpile: ['@prismicio/vue'],
  },

  googleFonts: {
    display: 'swap',
    text: 'Hello World',
    prefetch: true,
    preconnect: true,
    preload: true,
    download: true,
    overwriting: false,
    families: {
      'Open+Sans': true,
    },
  },
}
```
Daarnaast ontdekte ik dat mijn contributie tot het project onder een andere alias werd gecommit. Wat jammer is maar gelukkig is het nog wel mijn alias.



