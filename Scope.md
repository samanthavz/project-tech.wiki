# Wat is de scope?

Scope is een principe die je moet begrijpen als je in JavaScript wil gaan programmeren. Er zijn twee type scopes:
- Local scope
- Global scope

Om het kort samen te vatten beheert het de toegankelijkheid van een variabele. Met andere woorden: je kan pas bij een variabele als die in dezelfde scope zit. Met een variabele kan je denken aan ```var```, ```let```, ```const```, maar ook functies en objects. Een variabele binnen zo'n scope block noem je **local**. Ze kunnen gebruikt worden binnen die scope, dit betekent ook dat een variabele met dezelfde naam kan worden gebruikt buiten die scope met een andere functie. Een variabele die is aangemaakt buiten zo'n scope block noem je **global**. Dit betekent dat je die variabele altijd binnen elke functie kan gebruiken.

Zie hieronder een voorbeeld:

```js
if (true) {
  const message = 'Hello';
  console.log(message); // werkt
}
console.log(message); // werkt niet
```

In dit geval is het "if" block de scope. Binnen die if statement kan je ```message``` loggen. Daarbuiten niet, want dat is dus buiten de scope. ```If``` is hier een voorbeeld van een code block, net zoals ```for``` en ```while```.

**Let op:** ```let``` en ```const``` zijn block scoped, dus die zijn toegankelijk binnen een bepaalde scope. ```Var``` daarintegen is <u>niet</u> block scoped, dus alles hierboven uitgelegd geldt niet voor ```var```. Je kan die namelijk binnen een van deze scopes declaren (wel bij een function en modules scope), maar alsnog buiten de scope gebruiken. 

Een function is ook een scope. In dit geval is het een scope voor ```let```, ```const``` en dit keer ook ```var```. Het heeft hetzelfde idee als het voorbeeld hierboven, maar dan met een functie. Een module, een block javascript dat je importeert in je huidige code, is ook een scope. Alles wat je in deze module zet kan je niet gebruiken in het bestand waar je die module import, tenzij je ```export``` gebruikt bij die variabele.

<!-- TODO: meer voorbeelden van verschillende scopes-->
<!-- TODO: execution context-->

<!-- TODO: voor closure inner and outer functions-->

## Nested scopes

Het lijkt allemaal best simpel, maar je kan het natuurlijk zo lastig maken als je wilt. Zo kan je ook scopes nesten. Hieronder is een voorbeeld van eigen geschreven code die laat zien wanneer een ```console.log``` wel/niet werkt.

![code example of scope](./images/scope.PNG)


---

### Bronvermelding

- JavaScript Scope. (z.d.). W3Schools. https://www.w3schools.com/js/js_scope.asp

- Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/

