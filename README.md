# RaceBrief – løbsforberedelse & evaluering (U19)

Én fil (`index.html`) med Firebase (Auth + Firestore). Hostes på Netlify direkte fra dette repo.

## Roller
| Rolle | Login | Kan |
|---|---|---|
| **Demo** | Intet | Prøve appen som rytter eller DS på demo-holdet (`teams/demo`) |
| **DS** | E-mail + adgangskode | Oprette flere hold, ryttere og løb; skrive oplæg; se alle svar på egne hold |
| **Rytter** | Personligt link fra DS | Se holdets oplæg; skrive eget fokus, refleksion og scores (kun synligt for rytteren selv og DS) |
| **Admin** | E-mail + adgangskode + `role: "admin"` på `users/{uid}` — kun via `/#/admin` | Demodata; hold pr. DS med sletning; brugere og aktivitetslog; eksport/import af alt |

Demodata ligger kun i `teams/demo` og blandes aldrig med rigtige hold.

## Opsætning i Firebase (én gang)
1. **Authentication → Sign-in method**: slå **Email/Password** og **Anonymous** til.
2. **Authentication → Settings → Authorized domains**: tilføj dit Netlify-domæne (fx `racebrief.netlify.app`).
3. **Firestore Database → Create database** (fx region `eur3`).
4. **Firestore → Rules**: indsæt `firestore.rules` og tryk *Publish*.
5. Åbn appen → **Log ind → Opret ny DS-konto** med din e-mail.
6. Log ind én gang, så oprettes `users/{din uid}`. Åbn det i **Firestore → Data → users** og tilføj feltet `role = "admin"` (string). Herefter kan du gøre andre til admin fra admin-siden.
7. Åbn `/#/admin` → **Generér demodata**.

## Gratis-version og godkendelse
En ny DS kan have **5 ryttere i alt** (på tværs af sine hold). Herefter vises **Anmod om pris**, som gemmer en anmodning på `users/{uid}.priceRequest`.
Admin ser anmodningerne øverst under Admin → Oversigt og trykker **Godkend** (`users/{uid}.approved = true`). Godkendte DS'er og admins har ingen grænse.
Grænsen håndhæves i appen; `approved` og `role` kan kun ændres af admin.

## Datastruktur
```
teams/{teamId}                 name, season, dsUids[], ownerEmail
teams/{teamId}/races/{id}
teams/{teamId}/riders/{id}
teams/{teamId}/briefs/{raceId}       holdets oplæg + holdevaluering
teams/{teamId}/entries/{raceId__riderId}  rytterens svar
teams/{teamId}/codes/{riderId}       personlig login-kode (kun DS)
teams/{teamId}/members/{uid}         enheder logget ind som rytter
users/{uid}                          sidst set / sidste login · role: "admin" = admin
logs/{id}                            aktivitetslog (ts, who, role, action, target, teamName, detail)
```

## Backup / eksport
Admin → **Eksport** henter hele databasen som én JSON-fil:
```json
{ "format": "racebrief-export", "version": 1, "exportedAt": "...", "counts": {...},
  "docs": { "teams/abc": {...}, "teams/abc/riders/r-1": {...}, "logs/...": {...} } }
```
Hver nøgle i `docs` er dokumentets fulde Firestore-sti, så filen kan importeres igen 1:1 (Admin → Eksport → Importér) – eller læses af ethvert andet værktøj. Aktivitetsloggen kan også hentes som CSV til Excel.

## Bemærk
- Løbsdatoer for 2027 er *forventede* – tjek DCU's løbskalender.
- Demodata laver 5–10 tilfældige, fiktive ryttere hver gang den genereres.
