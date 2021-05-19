# Wat is context?

Nu dat we meer weten over [Scope](https://github.com/samanthavz/project-tech/wiki/Scope), kunnen we verder gaan op context. Vaak worden deze twee ook door elkaar gehaald, maar het zijn toch echt twee verschillende termen. Scope is function-based, dus toegang binnen een functie. Context daarintegen is object-based. Dit betekent dat het een waarde is van een object waarbinnen iets wordt uitgevoerd. Met `this` wijs je die code aan een object. Dit klinkt allemaal best vaag, maar de context wordt dus bepaald door hoe en waar een functie wordt aangeroepen.

Stel je hebt een functie waarin je een console.log hebt staan en je roept deze functie aan in de global scope. De context van de global scope is `window`. Als je deze functie wil aanroepen kan je het zien als `window.functionName()`. Aangezien dit vaak vanzelfsprekend is zou je `window` dus kunnen weghalen. Als je deze functie zou aanroepen d.m.v. een event listener, verandert de context naar het element waar die eventlistener op staat en zou je `this` kunnen gebruiken.

Ik ga dit voorbeeld ook duidelijker maken met een stukje code:

```js
let dog = {
 sound: ‘woof’
 talk: function() {
 console.log(this.sound)
 }
}
dog.talk()
```

In dit geval roep je de `talk()` functie aan die in een object staat. Omdat de console.log in de context van het object `dog` zit, refereert `this` dan ook naar dat object. `This.sound` zou je dus kunnen zien als `dog.sound`. In dit geval maakt het niet uit of je this of dog gebruikt, maar als je ingewikkelde code gaat schrijven kan je te maken krijgen met class inheritance. Dit betekent eigenlijk dat een stuk code wordt overgeschreven door een ander stuk code. Als je dan een specifieke context bindt aan code kan dat ervoor zorgen dat die code dus niet meer werkt, omdat je van context wisselt.

### Call

Met call kan je een functie binden aan een object, bijvoorbeeld om `this` toe te wijzen. Zie:

```js
var sayName = () ={
 console.log(‘My name is ’ + this.name);
});
var Sam = {
name: ‘Sam’,
age: 19
};

sayName.call(Sam)
```

### Apply

Apply lijkt erg op call, maar hiermee kunnen we ook meerdere argumenten meegeven (bijvoorbeeld een array).

### Bind

Het spreekt eigenlijk ook voor zichzelf; binden. Je bindt een object met bijvoorbeeld een functie met als result een nieuwe functie die je later kan callen.

![code example of bind](./images/bind.PNG)

## Execution context

Execution context is de omgeving waarin je code uitgevoerd wordt. De omgeving kan de waarde van `.this`, een variabele, een object en een functie zijn waar de code toegang toe heeft. Er zijn drie verschillende types:

1. Global execution context
2. Functional execution context
3. Eval

### Global execution context (GEC)

Dit is de standaard context waarbij alle code in de global scope uitgevoerd wordt zodra een browser wordt ingeladen. Met de global scope bedoel ik dus alle code die niet in een function/block scope staat. Omdat er maar één global scope is, is er ook maar één global execution context

### Functional execution context (FEC)

Dit is de context waarbij code binnen een functie wordt aangeroepen. Aangezien je meerdere functies kan hebben, heb je ook meerdere functional execution contexts. Elke functie heeft zijn eigen, die wordt aangemaakt zodra die functie wordt aangeroepen in de GEC. Omdat functional execution context binnen de global execution context staat, heeft FEC hier ook toegang tot. Hieronder zie je een voorbeeld waarbij drie verschillende functional execution contexts aan de beurt komen en waar ze toegang tot hebben:

```js
let a = "Hello World!";
function first() {
  console.log("Inside first function");
  second();
  console.log("Again inside first function");
}
function second() {
  console.log("Inside second function");
}
first();
console.log("Inside Global Execution Context");
```

<img src="./images/context.png" alt="pixelart of a bone" width="700px">

### Eval

`eval()` is een functie die de string die je erin stopt uitvoert alsof het JavaScript is. Vervolgens returned hij het resultaat. Eval kan je beter niet gebruiken, omdat je zo misschien JavaScript van buitenaf kan invoeren. Kort gezegd: je kan gehacked worden :)

Naast dat eval gevaarlijk kan zijn heeft het zijn eigen execution context. Alle code binnen zo'n eval functie krijgt een eigen Eval function execution context.

---

### Bronvermelding

- Arora, S. (2019, 29 maart). Understanding Execution Context and Execution Stack in Javascript. Medium. https://blog.bitsrc.io/understanding-execution-context-and-execution-stack-in-javascript-1c9ea8642dd0

- Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75

- Mishra, R. (2020, 20 april). Execution context, Scope chain and JavaScript internals. Medium. https://medium.com/@happymishra66/execution-context-in-javascript-319dd72e8e2c#:%7E:text=Execution%20context%20(EC)%20is%20defined,to%20at%20a%20particular%20time.

- Understand the context in javascript. (2020, 23 juli). [Video]. YouTube. https://www.youtube.com/watch?v=_JMXlGt3OSo

- Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryanmorr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/
