# Clean Code

Ergens bij week 4 - Project tech vond ik de volgende quote:

> Anyone can write code that a computer can understand. Good programmers write code that humans can understand.
>
> [Martin Fowler](https://twitter.com/martinfowler/status/1067179181140844544)

Dit vat eigenlijk al samen waarom het belangrijk is dat je code clean en overzichtelijk is. Omdat ik na A1 ga samenwerken in een team, is het al helemaal belangrijk dat je al wat goede coding standards hebt waar jij en je groepje zich aan kunnen houden. Dit zijn de coding standards waar ik me sinds het begin aan houd:

1. Namen schrijven in [CamelCase](https://nl.wikipedia.org/wiki/CamelCase#:~:text=CamelCase%2C%20CamelCaps%20of%20InterCaps%20is,vervangen%20door%20de%20corresponderende%20hoofdletter.). Dus dat betekent in plaats van een spatie, gebruik je een hoofdletter bij het volgende woord: *rodeAuto*.
2. Gebruik maken van [linters](https://github.com/samanthavz/project-tech/wiki/Linters) en een formatter, zodat je sneller je fouten kan opmerken/verbeteren.
3. Duidelijke naamgeving. Ik vind dit soms nog best lastig, omdat je natuurlijk best wel wat verschillende variabelen en functies gebruikt voor een feature, maar ik probeer er toch op te letten. Ik ben namelijk gewend om namen op te schrijven die voor mij goed te onthouden zijn, maar vervolgens niet heel duidelijk voor anderen. Daar werk ik dus aan.
4. gebruik ```let``` en ```const```, geen ```var```. Aangezien ```let``` en ```const``` een verbeterde versie zijn van ```var```.
5. Overzichtelijke mappenstuctuur. Hoewel dit geen code is, vind ik het toch belangrijk dat mensen mijn code makkelijk kunnen terugvinden. Zo zet ik niet alles los in de root, maar maak ik mappen aan met een duidelijke naam.

## Refactoring

Ik begon dit project met niet veel coding standards. Het is in dat geval handig om opnieuw te kijken naar je code om hier en daar wat aan te passen. Dit heb ik dus ook voor dit project gedaan met behulp van de [clean code javascript repo](https://github.com/ryanmcdermott/clean-code-javascript). Ik heb hier een paar concepten uit gehaald die ik toegepast heb op mijn code:

### 1. Remove dead code

 Ik heb hier een daar wat code staan die ik nooit gebruikt heb. Het is beter om dit allemaal weg te halen, omdat het niet gebruikt wordt. Als je het uiteindelijk toch nog nodig hebt, staat het altijd nog op GitHub. Ik heb bijvoorbeeld wat test code weggehaald die ik had gebruikt bij het opzetten van een database (een ```await``` die niks deed), code in comments wat niet gebruikt werd en ```require``` wat niet in gebruik was weggehaald:

<img src="./images/refactor.png" alt="example dead code" width="250"/>

Code geschreven tijdens de les als oefening, maar nooit gebruikt:

<img src="./images/refactor4.png" alt="example dead code" width="250"/>

### 2. Error handling

Het is handig om de errors prominent te laten zien, anders kunnen ze kwijt raken tussen alle console.log tekst. Daarom heb ik het volgende stukje code toegevoegd in een code block waarin je connect met de database:

```js
console.error(error);
```

### 3. Formatting 

Aangezien ik halverwege geswitched was van 4 tabs naar 2 tabs, ben ik mijn code nagegaan om de formatting te checken. Zo heb ik ook gechecked of ik overal camelCase gebruikt heb en of de code geen rare enters heeft.

<img src="./images/refactor2.png" alt="example of weird enter" width="250"/>
<img src="./images/refactor3.png" alt="example of fixed code" width="250"/>

### 4. Function callers and callees should be close

 Dit is een handige tip om je code overzichtelijk te houden. Wanneer je een functie aanroept, is het overzichtelijk om die functie dichtbij te schrijven. Aangezien ik deze tip lees voordat ik veel frontend javascript heb geschreven, heb ik hier alleen voorbeelden van hoe het er uiteindelijk uit ziet:

<!-- TODO: add code from frontend js callers and callees close to eachother -->

### 5. Comments

Ik ben heel goed in comments schrijven, en schrijf soms dan ook onnodige info op. Ik ben dus door mijn code gegaan en heb de comments een beetje aangepast. We weten bijvoorbeeld wat arrays zijn, en form is een vage en onnodige comment:

<img src="./images/refactor5.png" alt="example of comment" width="250"/>
<img src="./images/refactor6.png" alt="example of comment" width="250"/>

### 6. Avoid mental mapping

Expliciet is beter dan impliciet. Dus geef je variabelen een goede naam en geen vage letters of iets dergelijks. Ik doe dit vaak, omdat ik woorden heel slecht kan onthouden. Ik heb hier een voorbeeld van onduidelijke code:

```js
for (let i = 0; i < li.length; i++) {
    if (argument) {
      li[i].style.display = "";
    } else {
      li[i].style.display = "none";
    }
  }
```
En vervolgens een voorbeeld hoe ik het verandert heb:

```js
for (let item = 0; item < li.length; item++) {
    if (argument) {
      li[item].style.display = "";
    } else {
      li[item].style.display = "none";
    }
  }
```

---

Nu dat mijn code is opgeruimd en allemaal werkt, is het tijd voor [deployment](https://github.com/samanthavz/project-tech/wiki/Deployment)!

### Bronvermelding

- Dermott, R. (z.d.). ryanmcdermott/clean-code-javascript. GitHub. https://github.com/ryanmcdermott/clean-code-javascript
