# Wat is context?

Nu dat we meer weten over [Scope](https://github.com/samanthavz/project-tech/wiki/Scope), kunnen we verder gaan op context. Vaak worden deze twee ook door elkaar gehaald, maar het zijn toch echt twee verschillende termen. Scope is function-based, dus toegang binnen een functie. Context daarintegen is object-based. Dit betekent dat het een waarde is van een object. Met ```this``` wijs je die code aan een object. Dit klinkt allemaal heel erg vaak, maar de context wordt dus bepaald door hoe een functie wordt aangeroepen.

Stel je hebt een functie waarin je een console.log hebt staan en je roept deze functie aan in de global scope. De context van de global scope is ```window```.  Als je deze functie wil aanroepen kan je het zien als ```window.functionName()```. Aangezien dit vaak vanzelfsprekend is zou je ```window``` dus kunnen weghalen. Als je deze functie zou aanroepen d.m.v. een event listener, verandert de context naar het element waar die eventlistener op staat en zou je ```this``` kunnen gebruiken.

Ik ga dit voorbeeld ook duidelijker maken met een stukje code:
```
let dog = {
 sound: ‘woof’
 talk: function() {
 console.log(this.sound)
 }
}
dog.talk()
```
In dit geval roep je de ```talk()``` functie aan die in een object staat. Omdat de console.log in de context van het object ```dog``` zit, refereert ```his``` dan ook naar dat object. ```This.sound``` zou je dus kunnen zien als ```dog.sound```. In dit geval maakt het niet uit of je this of dog gebruikt, maar als je ingewikkelde code gaat schrijven kan je te maken krijgen met class inheritance. Dit betekent eigenlijk dat een stuk code wordt overgeschreven door een ander stuk code. Als je dan een specifieke context bindt aan code  kan dat ervoor zorgen dat die code dus niet meer werkt, omdat je van context wisselt.

### Call

Met call kan je een functie binden aan een object, bijvoorbeeld om ```this``` toe te wijzen. Zie:
```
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



---

### Bronvermelding

- Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75

- Understand the context in javascript. (2020, 23 juli). [Video]. YouTube. https://www.youtube.com/watch?v=_JMXlGt3OSo

- Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryanmorr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/

