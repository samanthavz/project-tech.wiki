Voordat ik aan mijn functionaliteit ga beginnen, ga ik eerst een codeplan schrijven. Hierin vertel ik hoe ik de code per stap ga opzetten. De uitleg wordt ook ondersteunt door afbeeldingen van code en/of designs.

## 🌱 Stap 1: HTML

We gaan beginnen met de basis: HTML. Ik laat in een schets hieronder zien hoe dit met elementen in elkaar eruit gaat zien. Ook heb ik een paar screenshots van code en de website zonder CSS. Dit ziet er niet uit, maar met data uit de database zou dit functioneel moeten kunnen zijn. De HTML ga ik schrijven met mijn gekozen templating engine: [Pug](https://pugjs.org/api/getting-started.html).

### Breakdownschetsen homepage + matches:

<img src="./images/codeplan1.png" alt="breakdownschets van homepage" width="300"/>
<img src="./images/codeplan2.png" alt="breakdownschets van matches" width="300"/>

### Afbeeldingen van geschreven code:

Hier zie je mijn website met alleen HTML. Het ziet er misschien niet mooi uit, maar het werkt!

<img src="./images/html.png" alt="website with html only" width="300"/>

---

Template.pug gebruikt als template voor home en matches. Er staat een include naar een js file, maar die wordt niet gebruikt (alvast ingezet om te testen of het linken werkt):

<img src="./images/codeplan5.PNG" alt="code van template.pug"/>

---

Home.pug en Matches.pug:

<img src="./images/codeplan4.PNG" alt="code van home.pug"/>
<img src="./images/codeplan3.PNG" alt="code van matches.pug"/>

### Voordat er vragen komen, heb ik er al een paar beantwoord:

#### 1. Hoe kan dit werken zonder JavaScript?

Ik ga gebruik maken van een database en Node.js (server side). Er is een grote database met alle geregistreerde honden. Wanneer jij op de button klikt, wordt de data van die hond doorgestuurd naar een andere array. In die array komen dus alle honden te staan die jij liked. De informatie per hond zit erbij opgeslagen als data. Als jij vervolgens naar "matches" gaat, zie je in een lijst al deze honden staan.

#### 2. Waarom gebruik ik zo veel divjes?

Omdat ik ze nodig heb voor styling. Je zult zien dat ik veel containers heb in mijn styling en ik ga veel werken met `flexbox` om alles goed naast/onder elkaar te krijgen. Daardoor vind ik het fijn om met veel div's te werken en vaak hebben ze ook geen betere vervanger, omdat het dus voor styling bedoeld is.

#### 3. Waarom gebruik ik soms een link en soms een button?

Ik gebruik een button wanneer het klikken voor verandering moet zorgen in de code/backend. Ik gebruik een link element als het doorlinkt naar een andere pagina of niks beïnvloedt.

---

## 🌿 Stap 2: CSS

Tijd voor CSS! Dit betekent dat we styling gaan toevoegen. De app zal er aesthetisch beter gaat uit zien. Wat functionaliteit betreft, gaat er niks veranderen. Ik wil vooral veel gebruik gaan maken van `flexbox`. Met behulp van `position` kan ik tekst over een image krijgen. Daarnaast zal ik een font toevoegen en kleuren/borders hier en daar aanpassen. Ook ga ik ervoor zorgen dat de app responsive wordt, hoewel mijn focus op mobile ligt. Bij het design ben ik geinspireerd door [glassmorphism](https://dribbble.com/shots/14695232-Glassmorphism-trend-for-2021-glass) en zal er ongeveer zo uit komen te zien (het design):

<img src="./images/hifi3.png" alt="hifi wireframe" width="300"/>
<img src="./images/hifi5.png" alt="hifi wireframe" width="300"/>

En hier hoe het er uiteindelijk uit ziet (met css), ik gebruik nog wel dezelfde afbeelding, maar dat wordt aangepast via de database:

<img src="./images/codeplan7.PNG" alt="hifi wireframe" width="300"/>
<img src="./images/codeplan9.PNG" alt="hifi wireframe" width="300"/>
<img src="./images/codeplan8.PNG" alt="hifi wireframe" width="300"/>

Ik heb ervoor gekozen om de navigatie balk iets aan te passen, want ik vond de cirkels eromheen niet mooi achteraf. Verder heb ik geprobeerd zo dicht mogelijk bij het design te komen, en volgens mij is dat wel goed gelukt.


---

## 🌳 Stap 3: JavaScript

Last but not least... JavaScript! Hoewel de app zou moeten werken zonder JavaScript, is het natuurlijk veel leuker om het botje naar een hond te slepen ipv er alleen op te klikken. Als je een hond wilt disliken, moet je het kaartje ook kunnen wegslepen. Daarnaast moet er een pop-up komen met tips en misschien wel een zoekbalk. Dit soort details zal ik toe gaan voegen met JavaScript. Dit zal ik gaan doen met behulp van event handlers, for loops met filters voor een zoekbalk en ben ik van plan te gaan kijken naar libraries. Hieronder zie je een gifje van mijn werkende JavaScript(nog zonder drag and drop helaas):


<img src="./images/js.gif" alt="gif of my app with js" height="500"/>

### Bronvermelding

- Afbeelding:
  Noh, G. (z.d.). [Picture of drag and drop]. marvel. https://marvelapp.com/blog/drag-drop-design-systems/
