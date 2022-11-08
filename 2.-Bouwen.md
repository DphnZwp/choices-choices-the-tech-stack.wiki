## Bouwen
Er zijn twee verschillende functies in React: class en functional component. De functional component heeft minder code en is makkelijker om te begrijpen. Verder moet ik ook letten op het gebruik van camelCase.

### Hier zijn alle verschillen tussen class en functional components
**Class components:**
* Verlengen van React.Component
* Worden ook wel stateful componenten genoemd
* Kan reageren op gebeurtenissen in de levenscyclus
* Staatsinformatie bijhouden
* Ondersteuning van props
* Vereisen dat een constructor de status opslaat voordat ze kunnen worden gebruikt om rekwisieten door te geven aan de bovenliggende klasse
* Vereist een renderfunctie die een HTML-element retourneert

**Functional components:**
* Breiden niet uit vanuit React.Component
* Staan bekend als staatloze componenten
* Reageer niet op gebeurtenissen in de levenscyclus
* Bewaar geen staatsinformatie
* Accepteert elk type gegevens (props)
* Ondersteun geen constructor
* HTML-elementen retourneren of niets
* Ondersteuning Reageren 16.8 haken

## CMS
Voor het CMS heb ik Hygraph (oftewel GraphQL) gebruikt.