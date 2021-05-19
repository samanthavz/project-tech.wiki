# Wat is de scope?

Scope is een principe die je moet begrijpen als je in JavaScript wil gaan programmeren, want zonder kennis over scope kan je al snel in de knoop raken met je code.

Om het kort samen te vatten beheert het de toegankelijkheid van een variabele. Met andere woorden: je kan pas bij een variabele als die in dezelfde scope zit. Met een variabele kan je denken aan `var`, `let`, `const`, maar ook functies en objects. Een variabele binnen zo'n scope block noem je **local**. Ze kunnen gebruikt worden binnen die scope, dit betekent ook dat een variabele met dezelfde naam kan worden gebruikt buiten die scope met een andere functie. Een variabele die is aangemaakt buiten zo'n scope block noem je **global**. Dit betekent dat je die variabele altijd binnen elke functie kan gebruiken.

## type scopes

Er zijn meerdere scopes:

- Global scope
- Local scope (or function scope)
- Module scope
- Block scope

<img src="./images/scope2.png" alt="html+css+js website" width="300">

#### Global scope

Zoals hierboven genoemd, is een global scope de buitenste scope (oftwel de app zelf). Elke variabele die niet binnen een function of block scope staat, staat in de global scope. Zo heb je dus altijd toegang tot deze variabelen. Zie hier een voorbeeld van een global scope:

```js
var globalVar = "I am in the global scope";

function global() {
  console.log(GlobalVar);
}

global();
// in de console: 'I am in the global scope'
```

#### Local/function scope

Zodra een variabele aangemaakt wordt binnen een functie, staat het in een local scope. Je hebt nu alleen nog toegang tot deze variabele binnen die functie scope. Buiten de functie kan je ze niet gebruiken. Zie hier een voorbeeld van een local scope:

```js
function local() {
  var localVar = "I am in the local scope";
  console.log(localVar);
}

local();
// In de console: 'I am in the local scope'

console.log(localVar);
// Dit gaat zeggen dat localVar niet defined is
```

#### Module scope

Een module, een block javascript dat je importeert in je huidige code, is ook een scope. Alles wat je in deze module zet kan je niet gebruiken in het bestand waar je die module import, tenzij je `export` gebruikt bij die variabele. Dit is vergelijkbaar met een function scope, waarbij het ene bestand de functie is en het bestand waarin je die functie importeert de global scope is.

#### Block scope

Een block scope bestaat voornamelijk uit {curly braces} en heeft hetzelfde idee als een function scope. In dit geval is het "if" block de scope. Binnen die if statement kan je `message` loggen. Daarbuiten niet, want dat is dus buiten de scope. `If` is hier een voorbeeld van een code block, net zoals `for` en `while`. Zie hieronder het voorbeeld:

```js
if (true) {
  const message = "Hello";
  console.log(message); // werkt
}
console.log(message); // werkt niet
```

**Let op:** `let` en `const` zijn block scoped, dus die zijn toegankelijk binnen een bepaalde scope. `Var` daarintegen is <u>niet</u> block scoped, dus wat hierboven wordt uitgelegd, geldt niet voor `var`. Je kan die namelijk binnen een block scope declaren, maar alsnog buiten de scope gebruiken. Dus met uitzondering van een function en modules scope, wat een scope is voor `let`, `const` en ook `var`. Daarom heb ik bij de andere voorbeelden gebruik gemaakt van `var`.

## Nested scopes

Het lijkt allemaal best simpel, maar je kan het natuurlijk zo lastig maken als je wilt. Zo kan je ook scopes nesten. Hieronder is een klein voorbeeld van eigen geschreven code die laat zien wanneer een `console.log` wel/niet werkt.

![code example of scope](./images/scope.PNG)

## Lexical scope

Een lexical scope, oftewel static scope, is een lastig begrip. Verschillende talen maken gebruik van een static of een dynamic scope. JavaScript maakt in dit geval gebruik van een static scope. Om het kort samen te vatten: lexical scope betekent dat de waarde van bijvoorbeeld een variabele afhangt van de omgeving waar die in defined is. Zie hieronder een voorbeeld:

```js
function test1() {
  console.log(myName); // Error: myName not defined
}

function test2() {
  let myName = "Sam";
  const go = test1();
  return go;
}

test2();
```

Je krijgt dus een error, omdat JavaScript kijk naar waar `myName` is aangemaakt wanneer hij bij de console.log komt in zijn eigen **scope chain**. Aangezien test2 een andere scope is, gaat hij die niet vinden. Dit is dus lexical scope. Wanneer een taal gebruik maakt van een dynamic scope, zou het bovenste voorbeeld wel werken. Dit komt omdat een variabele dan gechecked wordt tijdens _run-time_. Dit betekent dat wanneer je bij test1 aankomt hij kijkt naar waar de code aan het runnen is, in dit geval test2. Hierdoor kan hij `let myName` wel vinden.

## Scope chain

Het kwam net al voorbij; scope chain. Heel simpel gezegd: de scope chain zijn alle scopes waar een variabele zich in bevindt. JavaScript begint bij het zoeken naar een variabele bij de current scope. Als er daar niks gevonden wordt gaat hij naar de outer scope en vervolgens naar de global scope. Als hij in geen van deze de variabele vindt, krijg je een error terug. Ook kan het zo zijn dat er dan een variabele voor je wordt aangemaakt als je er een value aan hebt toegewezen. Dit gebeurt niet als je script in _strict_ mode staat.

## Waarom is een scope belangrijk?

Met behulp van scopes heb jij controle over de toegankelijkheid van variabelen, dit kan bijvoorbeeld zorgen voor meer veiligheid. Zo kan je alleen bij een variabele als je die nodig hebt en heb je misschien geen toegang in gevallen dat dat niet nodig is. Daarnaast, zoals ik het al een beetje genoemd had, is de naam van een variabele gekoppeld aan een scope, dit betekent dat je dezelfde naam binnen een andere scope ook kan gebruiken, zonder problemen.

---

### Bronvermelding

- JavaScript Scope. (z.d.). W3Schools. https://www.w3schools.com/js/js_scope.asp

- Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/

- Arora, S. (2019, 1 april). Understanding Scope and Scope Chain in JavaScript - Bits and Pieces. Medium. https://blog.bitsrc.io/understanding-scope-and-scope-chain-in-javascript-f6637978cf53

- Okiche, E. (2019, 6 september). I would try to explain lexical scope in plain English. Wish me luck. DEV Community. https://dev.to/fleepgeek/i-would-try-to-explain-lexical-scope-in-plain-english-wish-me-luck-4j06

- Rivera, C. (2019, 2 mei). Trying to Understand The Different Types of Scopes In JavaScript. Medium. https://medium.com/@ccrive10/trying-to-understand-the-different-types-of-scopes-in-javascript-3f9cef358c2f
