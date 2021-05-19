# Wat is hoisting?

Ik heb het hiervoor al over execution context gehad. Wanneer je JavaScript schrijft, wordt er een global execution context gemaakt door de JavaScript engine. Meer over execution context kan je vinden bij [context](https://github.com/samanthavz/project-tech/wiki/Context). Execution context bestaat uit twee delen: creation en execution. Bij het eerste deel worden alle variabelen en functie declaraties die jij hebt aangemaakt helemaal bovenin je script geplaatst. Hierbij spreken we van **hoisting**.

Hierbij moet je ook kijken naar de scope. Maakt niet uit waar je een functie of variabele declareert, ze zullen altijd bovenaan terecht komen. Dit geldt voor globale en locale scopes.

Aangezien alle variabelen en functie declaraties naar boven worden gehaald, is het belangrijk om te weten dat JavaScript eerst een variabele declareert en dan pas initialiseert. Het declareren van die variabelen en functies is dan ook het eerste wat er gebeurd voordat de rest van de code uitgevoert wordt. 
Daarnaast kan het ook gebeuren dat je een **undeclared** variabele hebt. Deze variabelen bestaan niet totdat de bijbehorende code uitgevoerd wordt. Undeclared variabelen zijn daardoor altijd globale variabelen (maakt niet uit in welke scope ze staan). Zie hieronder een voorbeeld:

```js
function hoist() {
  a = 20;
}

hoist();

console.log(a); // 20
```

Dit werkt dus, omdat a nooit gedeclared is en daardoor als een globale variabele wordt gezien.

## Variabele hoisting

Zoals ik al zei worden alle variabelen dus bovenaan je code geplaatst door de engine. Hieronder zie je een voorbeeld. Als je deze code zou schrijven, zou de console.log geen error returnen, maar ook geen "Dit is een test" loggen. Hoe werkt dit dan?

Het is simpel. ```let test``` wordt gehoist. Het wordt dus naar boven in de code gehaald. Dit zorgt er voor dat er geen error is. De reden waarom de ```console.log``` niet werkt zoals hij moet, is omdat je de variabele pas na de ```console.log``` een waarde mee geeft. De variabele is opgeslagen in de *memory* van JavaScript, maar het is nog niet geïnitialiseerd. ```Var``` daarintegen wordt wel geïnitialiseerd; de value zal automatisch op undefined staan.

```js
console.log(test); 
let test = "Dit is een test";
```

Technisch gezien zou de bovenste code er zo uit komen te zien:

```js
let test

console.log(test); 
test = "Dit is een test";
```


## Function hoisting

Hetzelfde idee geldt voor functies. Wanneer je een functie declareert, wordt het ook bovenaan een script gezet:

```js
test1()

function test1() {
  console.log("this will work!")
}
```

Hoewel je de functie eerst aanroept en later pas declareert, werkt het nogsteeds. Dit komt dus opnieuw door hoisting. De bovenste code komt er vervolgens zo uit te zien:

```js
function test1() {
  console.log("this will work!")
}

test1()
```

## function expressions


```js
let log = test2();
console.log(log);

var test2 = function() {
 console.log("this will not work...")
}
```

Zie het bovenste voorbeeld. Hoewel dit voorbeeld erg op het vorige voorbeeld lijkt, is er toch iets veranderd. Hierbij is de test1 functie van het vorige voorbeeld omgezet naar een **function expression**. Dit komt doordat de functie nu in de variabele ```test2``` staat. De ```console.log``` zal een error aangeven, want ```test2``` is geen functie meer. Waarom is dat dan? 

Omdat zoals eerder uitgelegd: een variabele wordt door hoisting naar boven gehaald in het script. Daar staat hij opgeslagen in de *memory* als undefined. Hij bestaat dus wel, maar heeft nog geen waarde. Deze waarde (de functie) voeg je pas toe **nadat** je hem probeert aan te roepen. Vandaar de error.

<img src="./images/hoisting.png" alt="example of hoisting" width="400px">

Dit zal ook hetzelfde gelden voor arrow functies. Dus stel je zou het volgende schrijven ipv de vorige ```function```, dan ga je dezelfde error krijgen als hierboven:
```js
var test = (a) => console.log(a);
```

## Strict mode

Het is handig om je variabelen te declareren voordat je ze gebruikt. Dit kan veel verwarring en moeilijkheden veroorzaken. Sinds [es5](https://www.w3schools.com/js/js_es5.asp) kan je gebruik maken van strict-mode. Als je strict-mode aanzet, gaat JavaScript het niet leuk vinden als je een variabele gebruikt voordat die is gedeclareerd. Je kan strict makkelijk aanzetten door het volgende stukje code in je file of functie te zetten:

```js
"use strict";
```
---

### Bronvermelding

- JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/

- Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:%7E:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local.

- Durgesh, K. (z.d.). Hoisting [Afbeelding]. Blog. http://blog.durgeshk.com/single.php?id=13
