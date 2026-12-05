# Energidryck

En webbapp som listar energidrycker, med en adminsida där drycker kan läggas till och redigeras.

## Funktioner

- Startsida (`/`) som visar alla drycker från databasen
- Adminsida (`/admin`) för att lägga till nya drycker med titel, bild, information och smak
- Redigering av en dryckes titel från adminsidan

## Teknik

- Node.js och Express
- EJS som mallmotor
- MongoDB via Mongoose

## Kom igång

Kräver Node.js 20.6 eller senare (för `--env-file`). Repot saknar `package.json`, så beroendena installeras manuellt:

```
npm install express mongoose body-parser ejs
```

Kopiera `.env.example` till `.env` och fyll i din MongoDB-anslutningssträng i `MONGODB_URI`. Starta sedan servern:

```
node --env-file=.env server.js
```

Servern körs på port 3000, eller på den port som anges i `PORT`.

## Projektstruktur

```
server.js         Server, routes och databasanslutning
models/drink.js   Modell för en dryck (titel, bild, info, smak)
views/
  home.ejs        Startsidan med alla drycker
  admin.ejs       Adminsidan
.env.example      Mall för miljövariabler
```
