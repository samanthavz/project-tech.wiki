# 👩‍💻 CLI

Command Line Interface, oftewel **CLI**, is een interface bestaand uit alleen maar regels tekst. De gebruiker kan hierbij een regel tekst invoeren die een of meerdere opdrachten moet bevatten. Vaak gebeurt dit in een programma of in een shell (bijvoorbeeld windows terminal). Naast een CLI heb je ook een **Graphical User Interface (GUI)**. De GUI bestaat in tegenstelling tot de CLI uit grafische onderdelen, bijvoorbeeld menu's en navigatie. Daarom is de GUI veel makkelijker voor gebruikers met wat minder technische ervaring.

### Voorbeeld van een CLI vs GUI:

<img src="./images/cli.png" alt="voorbeeld van cli" width="500"/>
<img src="./images/cli2.png" alt="voorbeeld van gui" width="500"/>

Zoals je ziet, lijkt de GUI de makkelijkste optie. De CLI ziet er voor sommigen uit als een of ander hacker programma waar geen logica uit valt te halen, maar het is eigenlijk heel erg handig. Voor dit project gebruik ik dan ook de CLI in Visual Studio Code om de meeste handelingen te doen. Zo commit en push ik naar GitHub en kan ik folder vinden, verwijderen en aanmaken via de cli.

## Waarom gebruikt ik de CLI?

Er zijn een paar redenen waarom ik de CLI makkelijker vind om mee te werken:
1. Het is snel. Je kan snel bij de terminal komen en met een paar zinnen heb je een handeling voltooid. Bij een GUI zou je bijvoorbeeld eerst naar de website moeten gaan, inloggen, op zoek gaan naar waar je moet zijn, op heel veel knoppen klikken, bestanden slepen, nog meer knoppen etc. Daarnaast hoef je bij een CLI ook geen muis te gebruiken.
2. Je hebt meer opties. Hoewel de GUI heel makkelijk is, is het wel beperkt. Met een CLI heb je meer controle over wat je wil en kan je het ook makkelijker uitvoeren.
3. performance. Naast dat het uitvoeren van commands snel gaat bij de CLI, is het programma zelf ook veel sneller. Een GUI heeft over het algemeen veel meer tijd nodig om handelingen uit te voeren.
4. Ik werk sinds vorig jaar met de CLI en ik heb gemerkt dat ik dit een fijnere optie vind. Ik zie geen reden om terug te gaan naar een GUI om bijvoorbeeld commits te maken, omdat het me meer moeite kost.

## commands

Als je met een CLI wilt gaan werken moet je wel de commands weten. Ik weet natuurlijk lang niet alle commands uit mijn hoofd, maar met wat googelen heb je dit snel gevonden. De volgende commands gebruik ik over het algemeen het meest:

#### GIT
Meer info hierover bij [version control](https://github.com/samanthavz/project-tech/wiki/Git).

```js
git add . // om alle bestanden in de huidige directory aan te spreken
git commit -m "message" // om een commit te maken en een message mee te geven
git push // om het naar GitHub te sturen
```

#### File Explorer

```js
cd // change directory, voor het zoeken van mappen/files
cd .. // om terug te gaan naar de vorige directory
ls // list, om te zien welke files er in je huidige directory zitten

touch // om een file aan te maken
mkdir // make directory, om een directory(folder) aan te maken
rm // remove, om iets te verwijderen. (rm -d om een directory te verwijderen)
```

#### NPM

```js
npm start // om het start script te beginnen
npm run dev // om een custom script genaamd "dev" te beginnen
npm install // om alles in de node.js omgeving te installeren
npm install RandomPackage // om een npm package te installeren
```

---

Nu dat ik meer heb verteld over waarmee ik werk (vscode, de build-in terminal en git), ga ik bij [coding standards](https://github.com/samanthavz/project-tech/wiki/Coding-Standards) meer in op hoe ik mijn code schrijf (en verbeter).

### Bronvermelding

- A Designer’s Guide to the Terminal. (z.d.). React for Design. https://react.design/terminal
- Wikipedia-bijdragers. (2021, 24 maart). Command-line-interface. Wikipedia. https://nl.wikipedia.org/wiki/Command-line-interface


