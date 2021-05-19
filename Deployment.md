## Wat is deployment?

Deployment in de software wereld betekent dat je een website of software toegankelijk voor gebruik maakt. Dit kan bijvoorbeeld het runnen van je website op een server zijn. Deployment bestaat uit meerdere stappen en processen die je moet volgen om je software toegankelijk te maken voor meerdere gebruikers. Denk aan software release, installatie, testen, performace bijhouden etc.

Bij dit project praten we bij deployment over het online zetten van mijn app. Dit kan je op heel veel manieren doen. Je kan het via een van de duizenden (misschien wel meer) online services doen, of op een eigen server zetten. De laatste optie is natuurlijk meer advanced en vereist een extra computer, dus wij gaan het hosten via een online hosting service.

<img src="./images/deployment.jpg" alt="hosting voorbeeld" width="500"/>

## Hosting service

Een hosting service is een website waar je makkelijk jouw app toegankelijk kan maken via het World Wide Web. Zij hosten jouw code op een server, vaak voor een kleine prijs, zodat iedereen er bij kan. Voor mijn project wou ik mijn app hosten via [heroku](https://www.heroku.com/about) of [DigitalOcean](https://www.digitalocean.com/). Daarom heb ik ze met elkaar vergeleken:

| Heroku                       | DigitalOcean            | 
| -----------------------------|:-----------------------:| 
| heeft een gratis optie       | kost geld               | 
| makkelijk te begrijpen       | Moeilijker te begrijpen |  
| Platform as a Service – PaaS | Infrastructure as a Service – IaaS| 
| Minder flexibel              | Meer flexibel        |
| Geen virtual private server  | Virtual Private server  | 

### Iaas vs PaaS

Iaas staat voor Infrastructure as a Service en is een type van [cloud computing](https://nl.wikipedia.org/wiki/Cloud_computing). De hardware (servers, netwerk, data center) zijn van de provider. Je betaalt hierbij alleen voor wat je gebruikt en hebt vrijheid over de hardware. Alles staat hierbij in de cloud.

PaaS staat voor Platform as a Service en is ook een type van [cloud computing](https://nl.wikipedia.org/wiki/Cloud_computing). Hierbij hoef je je geen zorgen te maken over de infrastructuur en de hardware. Hierbij wordt een platform aangeboden waarbij je applicaties kan beheren zonder alle complexiteit van IaaS.

## Heroku

Ik heb uiteindelijk voor Heroku gekozen vanwege de volgende redenen:
1. Het is makkelijk te gebruiken voor een beginner
2. Het is gratis
3. DigitalOcean vroeg om een creditcard of paypal toen ik een account wou aanmaken en dat heb ik beide niet.

Het deployen van mijn app ging ook best makkelijk, waar ik blij mee was. De GUI van Heroku is vanzelfsprekend en daarom kwam ik er makkelijk doorheen. Ik heb mijn project-tech github repo gelinked aan heroku en dat wordt nu dus gehost. Ik heb ook alle IP's toegevoegd aan mijn database (0.0.0.0/0), want heroku geeft niet het IP adres van de server mee. Zie hier mijn app:
https://doggoswipe.herokuapp.com/

### Bronvermelding

- afbeelding: [Heroku deployment]. (z.d.). this is how heroku works. https://www.sumanastech.com/this-is-how-heroku-works/
- DigitalOcean vs Heroku | Which is better? (2021, 14 mei). Back4App Blog. https://blog.back4app.com/digitalocean-vs-heroku/
- Wikipedia-bijdragers. (2019a, januari 3). Infrastructure as a service. Wikipedia. https://nl.wikipedia.org/wiki/Infrastructure_as_a_service
- Wikipedia-bijdragers. (2019b, januari 24). Platform as a service. Wikipedia. https://nl.wikipedia.org/wiki/Platform_as_a_service