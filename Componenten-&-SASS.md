## Wat zijn components?

Componenten verdelen de gebruikersinterface in onafhankelijke, herbruikbare delen. Je kunt ook elk onderdeel apart bekijken. Conceptueel zijn componenten hetzelfde als JavaScript-functies. Ze accepteren willekeurige invoerwaarden (we noemen ze "rekwisieten") en retourneren React-elementen die beschrijven wat er op het scherm zou moeten verschijnen.

Componenten zijn als functies die HTML-elementen returnen. Componenten zijn onafhankelijke en herbruikbare stukjes code. Ze hebben hetzelfde doel als JavaScript-functies, maar werken afzonderlijk en retourneren HTML.
Componenten zijn er in twee soorten, `klassecomponenten` en `functiecomponenten`

### Class Component

Een Class-component moet de instructie `extends React.Component` bevatten. Deze instructie creëert een overerving naar `React.Component` en geeft de component toegang tot de functies van `React.Component`.

**Voorbeeld**
```javascript
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```


### Functie Component

Een functiecomponent retourneert ook HTML en gedraagt ​​zich ongeveer hetzelfde als een klassecomponent, maar functiecomponenten kunnen worden geschreven met veel minder code en zijn gemakkelijker te begrijpen.

**Voorbeeld**
```javascript
function Car() {
  return <h2>Hi, I am a Car!</h2>;
}

```


## SASS
Het is een scripttaal die CSS uitbreidt. Dit stelt ontwikkelaars in staat om code in een taal te schrijven en deze vervolgens te compileren (samengevoegd) in CSS. Met Sass kunt u functies gebruiken zoals variabelen, nestregels, inline imports, enz. Het helpt ook om dingen georganiseerd te houden, zodat u sneller stylesheets kunt maken. Hieronder worden enkele functies toegelicht.

SASS moet je in de package.json aangeven. 

### Hoe installeer je sass?

Met de commando 

```
Npm i -d sass
```

