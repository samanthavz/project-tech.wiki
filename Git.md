# Version control

Version control is een systeem waarbij je versies van een bestand kan opslaan om er op terug te kunnen komen. Als je dus verschillende versies, van bijvoorbeeld je code, wilt opslaan is een version control system (VSC) hier perfect voor. Naast het terugvinden van een vorige versie, kan je ook makkelijk je code opslaan, code vergelijken, zien wie wat heeft aangepast en issues aanmaken. Ook als je iets verkeerd doet of iets perongeluk verwijdert, kan je makkelijk terug. 

## 🤖 GIT

Voor version control gebruik ik [GIT](https://git-scm.com/). GIT is een open source version control system waarbij je makkelijk je code kan opslaan op GitHub. Via GIT kan je commits maken en je code pushen. Dit kan bijvoorbeeld naar de default branch ```master``` maar ook naar een andere branch. Deze andere branches staan los van de main code en je kan er dus ook mee werken zonder die code te beïnvloeden. Dit kan erg handig zijn als je bijvoorbeeld in een team werkt. Je kan dan zonder de main code aan te passen dingen gaan uitproberen. Zo kan je hier en daar testen en als het niks wordt, kan je het makkelijk verwijderen. Ook kan je tegelijk aan verschillende features werken. Zodra jij en je teamgenoten de code goed vinden, kan je een branch mergen met je main code.

<img src="./images/git.png" alt="example terminla git code" width="450"/>

## 🧠 GIT strategies

Je kan voor jezelf invullen wanneer je commits maakt, hoe je commits maakt, hoe en met welke branches je werkt etc. Dus hoe pak ik dit aan?

#### Commits
Ik ga in ieder geval zo veel mogelijk commits maken. Zo kan ik altijd makkelijk terug en hoef ik me niet zorgen te maken dat ik code niet heb opgeslagen. Zodra ik aan committen denk, moet ik dit doen. De hoofdregel is: ik mag vsc niet afsluiten als de code niet gecommit is. Regels voor commit messages:

- Zo kort en duidelijk mogelijk
- kleine letters
- Het moet voor anderen ook logisch zijn

#### Cli
Voor die commits gebruik ik de terminal en niet de website. Waarom? Omdat ik dit nu al via deze manier doe sinds internetstandaarden en het is simpelweg veel sneller en kost je een simpele handeling:

1. Zorg dat je in de juiste folder zit (gebruik ```cd``` om daar te komen)
2. git add .
3. git commit -m "schrijf hier wat je hebt gedaan"
4. git push

#### Branches

Aangezien ik bij dit onderdeel nog alleen werk, zijn branches niet noodzakelijk. Ik ben de enige die commits maakt dus dingen zoals merge conflicts (Dat 2 stukken code elkaar overwriten en je er één moet kiezen) gaat niet gebeuren. Wanneer het teamonderdeel begint, ga ik wel met branches werken. Bijvoorbeeld een aparte branch voor elke feature van de app.

---

Ga verder naar [Text editor](https://github.com/samanthavz/project-tech/wiki/Text-Editor) om te lezen hoe ik mijn code editor aanpas naar mijn wensen.