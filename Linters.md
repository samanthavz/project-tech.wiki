## 🙋‍♀️ Wat zijn linters?

Linters zorgen ervoor dat je code 'clean' is. Dit betekent geen errors en issues. Ze gaan goed samen met formatters (formatters zorgen ervoor dat je code mooi staat geschreven, dus niet per se errors). Als jij een linter, bijvoorbeeld ESLint, installeert via jouw code editor zal de linter ergens gaan aangeven of er wel of geen problemen in je code zijn. Dit is erg handig om te hebben, want zelf kan je af en toe bijvoorbeeld een haakje of een puntkomma vergeten.

Omdat ik de minste ervaring heb met JavaScript kan ik daar snel wat foutjes maken. Daarom heb ik besloten om een linter te installen voor Js. Ook ben ik gaan kijken naar linters voor CSS.

## ⭐ ESLint

Ik gebruik voor dit project ESLint. Ik heb voor ESLint gekozen omdat het simpelweg beter scoort dan andere linters op meerdere vlakken. Daarnaast is ESLint erg goed te customizen, dus kan je het aanpassen naar jouw voorkeuren. Ook heeft het veel downloads; het is een populaire linter. Ik heb het heel simpel via extensions geïnstalleerd in vscode, maar daarnaast heb ik er ook een run script van gemaakt. Dit is handig wanneer je in een team werkt, want dan kan je makkelijk dezelfde linter met dezelfde settings overnemen. Zie hieronder het resultaat:

1. <img src="./images/linter.PNG" alt="picture of a run script" width="200"/>
2. <img src="./images/linter2.PNG" alt="picture of my terminal with errors" width="400"/>

## ⭐ JSHint

Ik heb altijd gebruik gemaakt van JSHint, tot vorig blok. Ik kreeg namelijk een vervelende error die ik niet weg kreeg en heb het uninstalled. Toch scoort JSHint redelijk hoog op het internet en wordt het veel gebruikt. Ondanks dat JSHint doet wat hij moet doen, ben ik toch voor ESLint gegaan (zoals hierboven uitgelegd). Hieronder zie je een tabel waarin ik de twee vergelijk:

| ESLint                       | JSHint                  | 
| -----------------------------|:-----------------------:| 
| #1 best JavaScript tool      | #2 best JavaScript tool | 
| 14,337,751 downloads         | 1,859,402 downloads     |  
| Rating: 4.3/5                | Rating: 4.1/5           | 
| Includes many rules          | Only basic rules        |
| Clear warnings               | Confusing warnings      | 
| Customisable                 | Customisable with limits|     

## ⭐ Stylelint

Ik heb daarnaast ook stylelint geïnstalleerd voor CSS. Ik heb stylelint gekozen, omdat het veel naar boven komt als je zoekt naar css linters. Ook zijn er meer downloads dan andere linters, zoals: CSSLint, en heeft het goede ratings. Hieronder kan je de populariteit van stylelint vergelijken met andere css linters:

<img src="./images/linter3.PNG" alt="picture of stylelint comparison" width="600"/>

### Bronvermelding

- JSHint vs ESLint detailed comparison as of 2021. (z.d.). Slant. https://www.slant.co/versus/8627/8628/%7Ejshint_vs_eslint

- stylelint vs csslint vs sass lint vs csscomb | npm trends. (z.d.). NPM Trends. https://www.npmtrends.com/stylelint-vs-csslint-vs-sass-lint-vs-csscomb

