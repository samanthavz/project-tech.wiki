# 📉 Database Structure

Een database is een georganiseerde collectie van vaak veel gegevens. Deze database staat op een computer en is vanuit daar ook toegankelijk. Zo kan je die gegevens bijvoorbeeld archiveren of juist verwijderen/aanpassen via een app. Denk bijvoorbeeld aan alle accounts voor facebook. De gegevens van die accounts staan allemaal opgeslagen in een grote database, die natuurlijk beveiligd is. Dit is erg belangrijk, want je wilt niet dat zomaar iedereen bij die gegevens kan.

Voor mijn app maak ik ook gebruik van een database. Hierin sla ik data op die ik vervolgens ophaal en gebruik in de code. Aangezien mijn database ook beveiligd en niet toegankelijk voor iedereen is, leg ik hier de structuur uit. Zo kan iedereen dit na doen en zijn eigen database voor deze app maken.

## Mijn database

Ik maak voor mijn database gebruik van [MongoDB](https://www.mongodb.com/). Dit is een databank platform waarin je makkelijk je data in de cloud kan zetten. Dit betekent dat het vanuit meerdere plekken toegankelijk is, want het is niet lokaal opgeslagen. MongoDB werd vanuit school aangeraden, dus ik heb daarom ook niet naar andere platforms gekeken of hier onderzoek naar gedaan. Daarnaast was MongoDB alsnog erg makkelijk te gebruiken. 

Aangezien dit de eerste keer is dat ik met een database werk, is hij niet al te complex. Hij bestaat uit twee collecties: *Doggos* en *Users*. Deze twee collecties roep ik, naast de database, ook aan in mijn code. In *Doggos* staat alle informatie van de accounts van de honden. *Users* bestaat nu nog uit maar één user. Dit is omdat ik geen inlog feature heb uitgewerkt, maar een like feature. Mijn focus ligt dus vooral op de *Doggo* collectie. Hieronder zie je een diagram van de structuur.

<img src="./images/database.png" alt="database diagram" width="600px">

---

Zoals je ziet maak ik dus gebruik van MongoDB, of beter gezegd: MongoDB Compass. Dit is een app die ik via mongoDB geïnstalleerd heb. Via deze app maak ik collecties aan en voeg ik al mijn data toe. Het geeft mij daarnaast ook een makkelijk overzicht van mijn database. Het is erg simpel om dit na te doen:

1. Maak een mongoDB account aan
2. Maak een organization aan
3. Maak een cluster aan
4. Maak een database aan
5. Creeër een dbUser en voeg jouw ip adres toe
6. installeer compass en connect met jouw database

## Mijn collecties

### 🐕 Doggos

Zoals ik al zei heb ik twee collecties in mijn *DoggoSwipe* database. De belangrijkste is de *Doggos* collectie. Hierin staat alle informatie per hond opgeslagen in een JSON-format. Deze informatie bestaat uit: Name, images, content, breed, price, age, gender en een id. Hieronder zie je de JSON-format van één hond. Dit zou je makkelijk kunnen kopieëren, aanpassen en duplicaten binnen een database.

```json
  {
    "name": "Karel",
    "imgSrc": "./images/dogPic.jpg",
    "content": "Woof",
    "breed": "Chihuahua",
    "price": "$300",
    "age": 3,
    "gender": "./images/male.png",
    "userId": 1
  }
```

### 👨‍👩‍👦‍👦 Users

De andere collectie heet *Users*. Hoewel deze maar uit één user bestaat, is hij wel belangrijk om toe te voegen. Hierin sla je uiteindelijk ook je likes en dislikes op, zodat de app makkelijk voor jou kan filteren. Users bestaat uit: name, lastname, age, een liked array, een disliked array en maxage. Zie hieronder de JSON-format:

```json
  {
    "name": "Samantha",
    "lastname": "van Zandwijk",
    "age": "19",
    "likedDoggos": [],
    "dislikedDoggos": [],
    "maxAge": 10
  }
```

Met deze informatie kan je makkelijk zelf mijn database namaken. Volg de volgende stappen:

1. Ga naar MongoDB compass
2. Connect met jouw mongodb
3. Maak een nieuwe database aan genaamd: DoggoSwipe
4. Maak binnen DoggoSwipe twee nieuwe collecties aan: Doggos en Users
5. Ga naar die collecties en druk op *ADD DATA*
6. Importeer een JSON bestand met dezelfde inhoud als hierboven uitgelegd

### Bronvermelding

- Inleiding MongoDB | Studieanker. (z.d.). Studieanker. Geraadpleegd op 27 mei 2021, van https://www.studieanker.be/mongodb/001-inleiding.html
- MongoDB. (z.d.). The most popular database for modern apps. Geraadpleegd op 27 mei 2021, van https://www.mongodb.com/



