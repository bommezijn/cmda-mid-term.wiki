### Week 5

De laatste week van de meesterproef, Deze week moesten wij echt afronden en de componenten samenvoegen. Nadeel hiervan is dat we ook een vertaalslag moesten maken van component based naar (prismic) slice based. Hier heb ik voornamelijk aan gewerkt. Het had wel hier en daar een iteratie nodig omdat de styling afhankelijk was van bepaalde content of niet samenwerkt met prismic slices.

```jsx
//prismic variant (dynamic
<template>
  <section class="section">
    <div class="bubble">{{ slice.primary.componentIndex }}</div>
    <PrismicRichText :field="slice.primary.title" class="backBubble" />
    <ul>
      <li v-for="(item, i) in slice.items" :key="`slice-item-${i}`">
        <span class="number">{{ item.number }}</span>
        <PrismicRichText :field="item.summary" />
      </li>
    </ul>
  </section>
</template>

// Component variant (static)
<template>
  <section>
    <div class="main-time-line">
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week -3</p>
        </div>
        <div class="popup-items">
          <button class="popup-item" @click="toggleModal($event, index)">
            Afstuurdeervaardigheden
          </button>
        </div>
      </div>
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week -2</p>
        </div>
        <div class="popup-items">
          <button class="popup-item" @click="toggleModal($event, index)">
            Projectvoorstel
          </button>
        </div>
      </div>
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week -1</p>
        </div>
      </div>
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week 0</p>
        </div>
      </div>
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week 1</p>
        </div>
      </div>
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week 2</p>
        </div>
      </div>
      <div class="main-time-line-container">
        <div class="main-time-line-block">
          <p>Week 3</p>
        </div>
      </div>
    </div>
    <generalModal :is-visible="visible" :title="title" @clicked="closeModal">
      <p>{{ content }}</p>
    </generalModal>
  </section>
</template>
```
Op Dinsdag 21 Juni hadden wij onze eindgesprek met de opdrachtgever met de doel; “Zijn jullie blij met het proces en concept?”

Op dat moment waren zij nog niet helemaal tevreden met het concept, ze kregen het gevoel dat het nog de puntjes op de i mistte. Hier en daar waren er schoonheidfoutjes dat in feite goed / vlot opgelost kan worden. Dit hebben wij opgeschreven als issues en geprobeerd stuk voor stuk op te lossen. De volgende punten moesten echt aangepast worden;

- Titels uniform (margin en dergelijke)
- Hero intro in iedere standaard
- Footer moet nog gemaakt worden
- Summary moet worden verbeterd
- Iteratie van components naar slices

Dit zijn voornamelijk slice styling issues of creatie van slices. Dit heb ik samen met Fabienne in mijn opinie heel snel en juist opgelost. Ook destijds voelde de opdrachtgevers dat het chaos was omdat het niet duidelijk was voorbereid.

Om dit allemaal op te lossen heb ik nog een iteratieslag gemaakt in de codebase maar heb wel bepaalde elementen laten liggen omdat dit onderzoek nodig hebben of lagere prioriteit heeft.

voorbeelden hiervan zijn het volgende;

- Layout styling voor slices zelf. In plaats van een variatie op slices wil ik eigenlijk de slices positioneren. Maar zo ver met heb ik nog geen onderzoek kunnen doen of resultaten hebben kunnen vinden.
- Documentatie voor het gebruik en verbeteren van de codebase en prismic.

Hier ben ik flink mee bezig geweest, een element waar ik trots op ben is de dynamische navigatiebalk dat gemaakt is met prismic en nuxt. Zo kan de content writers zelf de navigatie kunnen aanpassen, zowel tekstueel als navigatie.

Vervolgens op Donderdag hebben wij de iteratieslag laten zien aan de opdrachtgever en op basis van zijn reactie kan ik met een gelucht hart zeggen dat hij nu meer tevreden en blijer is dan de vorige keer. Enkele punten van deze meeting was het volgende; 

- Hoe zit het met hosten? Als dit op een hosting geplaatst wordt, wat moet er gebeuren? Hierop heb ik kunnen antwoorden dat er twee keuzes zijn. 1. je kan de domain koppelen aan vercel, hiermee heb je een auto CI/CD tool die veranderingen naar laat zien op cmd’s eigen host. Daarnaast heb ik ook verteld dat je in feite een node script (of github action) kan uitvoeren dat de website genereert zodat de distributie directory wordt gekopieerd naar de host.
- Graag ziet de opdrachtgever documentatie hoe iemand de content kan aanpassen zonder enige technische kennis, maar ook documentatie voor hoe een developer verder kan werken op dit project.
- Graag een lijst van features / issues waar verder gewerkt aan kan worden.