
<h3>Analyseren</h3>
Tijdens de sprint review met de opdrachtgever heb ik mooie feedback mogen ontvangen over de eerste 3 pagina's. De feedback die ik onder andere kreeg over de test was dat ik een optie moest aanbieden om een account aan te maken. Daarnaast was het in deze sprint van belang dat de website toegankelijk moet zijn voor iedereen. 
 

<h3>Ontwerpen</h3>
Omdat de basis van het ontwerp al stond en er kleine aanpassingen nodig waren was het niet nodig om te schetsen. Ik heb kleine dingen aan het ontwerp moeten aanpassen. Bijvoorbeeld de turquoise kleur die Vini Mini gebruikt in de huisstijl heb ik iets donkerder moeten maken om het contrast te optimaliseren. Dit is voor toegankelijkheid erg belangrijk. Ook heb ik een progressbar toegevoegd aan het design van de test.

<br>
<br>

<img width="1507" alt="Schermafbeelding 2022-11-07 om 14 39 01" src="https://user-images.githubusercontent.com/112857444/200328838-60575794-51bc-43bf-acaf-7461d3706fd5.png">

<br>
<br>

<h3>Bouwen</h3>
Bij het bouwen ben ik doorgegaan in de code die ik al had. Wel heb ik een aantal aanpassingen gedaan in Javascript om de progressiebar werkend te krijgen met de test. Ook heb ik een persoonlijke radio checkbox gemaakt, omdat ik de standaard radio checkbox niet mooi vond. Hier een voorbeeld hoe ik dat met code heb gedaan:
<br>
<br>

```css
 
.checkmark {
  position: absolute;
  top: 0;
  left: 0;
  height: 18px;
  width: 18px;
  background-color:#ddd;
  border-radius: 50%;
}

.container input:checked ~ .checkmark {
  background-color: #649b94;
}
``` 


<h3>Integreren</h3>
De site staat online op Github en kan worden bekeken. Mocht de opdrachtgever iets willen gebruiken is er hulp van de tweedejaars studenten die hier ervaring mee hebben. 

<h3>Testen</h3>
<h4>Automatische test</h4>
<br>
Ik heb een Lighthouse test uitgevoerd en het resultaat is 100%. Samen met Larissa Klaassen ben ik door mijn werk heen gegaan. (zij is slechtziend en gebruikt haar screen reader vrijwel altijd). Zij was enthousiast en merkte dat het voor haar makkelijk was om de website te bezoeken. Uit de kleurcontrast test kwam dat er 1 kleurencombinatie niet goed was, maar volgens Larissa was het kleurcontrast prima.  
<br>

<img width="538" alt="Schermafbeelding 2022-10-28 om 13 31 43" src="https://user-images.githubusercontent.com/112857444/198577861-4128ef23-61c7-4a56-8976-7b269d110c8a.png">

<br>
<h4>Handmatige test</h4>
<i>1. The page has a logical tab order</i>
<br>
<br>
<b>Verbeteringen:</b> De website heeft een duidelijke en logische tab-order. Bij de test slaat hij zelfs steeds de navigatie over. Dit is fijn, zodat je gelijk door kan in plaats van weer opnieuw de informatie van de nav te horen. Er zijn dus geen noodzakelijke verbeteringen. 
<br>
<br>
<h4>Kleurcontrast</h4>
Om de toegankelijkheid van een website zo goed mogelijk te maken is kleurcontrast van groot belang. Ik heb een test gedaan met de kleurcontrasten die Vini Mini gebruikt, om te kijken of de website qua kleurcontrast goed uit de test komt. Hieronder zie je de resultaten:
<br>
<br>

![kleurtest](https://user-images.githubusercontent.com/112857444/198309355-6b1d82e4-9ee4-441e-a799-50fef2b4155c.png)

2 van de 3 kleurcontrasten zijn goed. De middelste is helaas niet goed. De lichtgrijze kleur, met turquoise is niet goed zichtbaar voor mensen die kleurenblind zijn, of slecht zien. Deze kleuren worden we allemaal op deze manier gebruikt op de huidige site van Vini Mini.

Ik heb de turquoise kleur een paar tinten donkerder gemaakt en nu is het contrast wel toegankelijk. 
<br>




