# RaceBrief – Team Kvickly Odder U19 (demo)

Løbsforberedelse & evaluering som mobilvenlig web-app. Én fil (`index.html`), Firestore som backend.

## Kom i gang (5 min)
1. **Firebase-konsollen → Firestore Database → Create database** (projekt `racebrief-29dc4`, region fx `eur3`).
2. **Firestore → Rules**: indsæt indholdet af `firestore.rules` og tryk *Publish*.
3. **Netlify**: træk mappen ind på app.netlify.com/drop (eller dit eksisterende site).
4. Åbn siden → **Admin** (nederst) → **Generér demodata**.

Hvis Firestore ikke svarer (database ikke oprettet / regler ikke publiceret), kører appen automatisk lokalt i browseren og viser et gult banner. Admin-siden viser fejlen.

## Samlinger
- `races` – løb (navn, dato, sted, distance, profil, info)
- `riders` – ryttere (startnummer, navn, type)
- `briefs` – holdets oplæg + holdevaluering pr. løb (doc-id = løbs-id)
- `entries` – rytterens fokus, pakkeliste, placering, refleksion og scores (doc-id = `løbsid__rytterid`)

## Bemærk
- Løbsdatoer for 2027 er *forventede* og markeret i appen – tjek DCU's løbskalender.
- Demodata bruger holdets rigtige navne, men placeringer, refleksioner og scores er opdigtede.
- Reglerne er åbne (demo). Tilføj login før rigtige ryttere bruger den.
