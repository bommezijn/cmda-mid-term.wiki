### Week 4
Een week waar we eigenlijk eindelijk goed aan de slag konden gaan, er stond een design waar wij wel content mee konden zijn.
<details>
<summary><strong>Lange screenshot van het nieuwe ontwerp</strong></summary>
<img src="https://user-images.githubusercontent.com/13199349/175423844-72ee68e5-67da-4397-8bbd-8579cfa7f4f2.png" alt="Nieuw ontwerp van CMD Agency in samenwerking met de minor Web development and design">
![image](https://user-images.githubusercontent.com/13199349/175423844-72ee68e5-67da-4397-8bbd-8579cfa7f4f2.png)
</details>

Het was dus aan ons eindelijk te taak om dit ontwerp te converteren van design naar code. Om dit te doen heeft iedereen in het team een deel op zijn naam gezet en is hier aan de slag mee geweest.

Omdat het weer een nieuwe week was, hebben wij weer een gesprek met onze coach Sanne. Hieruit vertelde wij wat de uitkomsten waren van vorige week en hoe we verder aan het slag gaan. Het blijkt dus ook dat de opdrachtgever een product wilt waar hij verder aan kan itereren. Gelukkig is dit een mogelijkheid omdat alles wat wordt gemaakt staat online en is beschikbaar. Uit het besluit samen met de andere teamleden hebben we besloten om eerst componenten te bouwen zonder prismic zodat dit sneller getest kan worden en zonder prismic content. Dit zorgde ervoor dat sneller getest kon worden en sneller itereren en verbeteren.

Hierop kwam ik weer met Sanne op het accessibility standpoint en hoe dit toegepast kan worden. Ook benoemde we dat dark mode niet echt een mogelijkheid is door de design systeem van CMD. waar iconen zwart moeten blijven zonder achtergrond (wat logisch is).

Vervolgens hadden wij weer een meeting met CMD Agency, om het herontwerp aan ons te laten tonen, zo heeft de workshop naar mijn gevoel echt geholpen en is het ontwerp verbeterd. Wel zijn er flinke stappen nodig om dit toe te passen. Zo benoemde ik ook nog om de sidebar te vervangen met een header menu. voor bruikbaarheid en een strakkere look.

De opdrachtgevers waren er ook bij en waren blij hoe wij als de minor en CMD Agency weer met elkaar kunnen werken. De opdrachtgever vond het wel jammer dat hij nog kon laten zien aan de mid term accreditatie omdat het nu alleen een design is. Hier brengen wij snel verandering in.

Zo heb ik aan een voorkomend component gewerkt, namelijk de article. Deze was voor mij interessant omdat er verschillende iteraties van wordt gebruikt. Door middel van prismic en vuejs heb ik een conditionele render geschreven.
```jsx
//slices/ArticleSlice.vue
<template>
  <section v-if="slice.variation == 'single'">
    <PrismicRichText :field="slice.primary.content" />
  </section>
  <section v-else-if="slice.variation == 'imgLeft'">
    <PrismicRichText :field="slice.primary.content" />
    <PrismicImage :field="slice.primary.img" class="img" />

  </section>
  <section v-else-if="slice.variation == 'imgRight'" class="alt">
    <PrismicImage :field="slice.primary.img" class="img" />
    <PrismicRichText :field="slice.primary.content" />

  </section>
  <section v-else class="multipleArticles">
    <p v-for="(item, i) in slice.items" :key="`slice-item-${i}`">
      <PrismicRichText :field="item.content" />
    </p>
  </section>
</template>
//...
```
Op deze manier maakt het niet uit hoeveel content je erin stopt want het loopt over de paragrafen heen. 

Zo heb ik ook verder gewerkt aan het PWA toepassen en dit komt later weer aan bod.

Zoals wekelijks weer twee reviews; dit keer was de code review over accessibility en de codebase zelf. Dit ging niet zo zeer over mijzelf maar in het algemeen waar we punten benoemde over best practices. 

Bij de design review zelf ging het mij om het ontwerp van de navigatie header, want het leek mij van belang om te navigeren tussen headings. Hier kwam uit dat je eigenlijk op basis van de pagina dat je een sub menu wilt laten zien of juist niet. Ook vroeg ik hoe het zag met het responsiveness hiervan. Dit vond ik nog wel tricky want het zijn lange titels dat weergeven moet worden.
![Nieuwe Navigatie op basis van de feedbacl](https://user-images.githubusercontent.com/13199349/175424167-bc2d4f8c-91fa-45e1-981c-6dfc6f66677a.png)

