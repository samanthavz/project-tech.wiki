# Wat is Closure?


Closure is een JavaScript term die samenhangt met de vorige uitgelegde principes. Het houdt in dat een geneste functie toegang heeft tot variabelen in de buitenste functies, oftewel een via de scope chain. (Dit is ook weer een referentie naar de lexical scope genoemd in [scope](https://github.com/samanthavz/project-tech/wiki/Scope)). Een scope chain houdt in dat JavaScript binnen een context kijkt van locaal naar globaal. Deze buitenste functies kan je ook wel enclosing functies noemen. Dit betekent dus dat een closure je dus toegang geeft tot outer functies en worden pas aangemaakt zodra een functie wordt aangemaakt.

Een closure heeft drie scope chains:

- Toegang tot zijn eigen scope
- Toegang tot de variabelen in outer (enclosing) functies
- toegang tot alle globale variabelen

De volgende afbeelding geeft hier dan ook meer duidelijkheid over:

<img src="./images/closures.png" alt="example of closure" width="400px">

Zie hieronder een voorbeeld van een closure:

```js
function outer() {
  var a = "ik ben a"
  
  function inner() {
    console.log(a) // ik ben a
  }

  inner()
}
```

```Outer``` is hierbij een enclosed function van ```inner()```. Inner function heeft hierbij zijn eigen scope net als de outer function, maar dankzij lexical scoping en closures heb je binnen de functie ```inner()``` toegang tot de outer functie ```outer()```. Dit klinkt allemaal heel simpel als je het principe [scope](https://github.com/samanthavz/project-tech/wiki/Scope) ook begrijpt. 

Het volgende voorbeeld legt closures met betrekking tot lexical environment goed uit:

```js
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```

Hierbij is makeAdder een **function factory**. ```makeAdder(x)``` neemt een argument en returned een nieuwe functie. Die functie neemt ook een argument en returned de opsomming van x + y. makeAdder maakt dus een nieuwe functie aan die een waarde toevoegd aan zijn eigen argument. ```add5``` en ```add10``` zijn beide een closure van die functie, maar hebben beide een andere lexical environment. Bij ```add5``` is x = 5 en bij ```add10```is x = 10.

Ik kan nog veel meer voorbeelden laten zien, maar het idee van een closure is duidelijk. Zeker als je ook naar scope kijkt zie je hoe closures daar bij betrokken zijn. Kort samengevat: closures zijn nested functies die toegang hebben de outer(buitenste) scopes.

## Waarom zijn closures handig?

Het heeft hetzelfde idee als een scope, vandaar de herhaling: ook met behulp van closures heb jij controle over de toegankelijkheid van variabelen, dit kan bijvoorbeeld zorgen voor meer veiligheid. Daarnaast is de naam van een variabele gekoppeld aan een scope(dus binnen de closure), dit betekent dat je dezelfde naam binnen een andere closure van een andere scope chain ook kan gebruiken, zonder problemen. Handig toch?

---

### Bronvermelding

- Closures - JavaScript | MDN. (2021, 27 april). MDN Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- Lempesis, D. (2019, 19 maart). Closures Explained, Simply - Daniel Lempesis. Medium. https://medium.com/@daniellempesis/closures-explained-simply-e83680793e4f
- Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

