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

## Funktioner (v3)
- **Deltagelse pr. løb:** rytteren slår "Jeg kører" til/fra (grund ved afbud ses kun af DS). Danske løb vs. udtagelsesløb. DS ser "x kører · y fra · z mangler", og påmindelser går kun til de relevante.
- **Klar til start:** tjekliste med cykelcomputer, pulsmåler, gear opladet – og "Tilmeldt via løbets tilmelding" ved danske løb.
- **Nøglesituationer for alle:** rytterne foreslår og giver 👍, DS sætter ind i planen med ét tryk.
- **Sæson:** tabel over kørte løb, udvikling over tid og "holdt planen vs. resultat".
- **Læringer:** alle rytternes læringer samlet med søgning, filtre og holdmøde-visning. Rytteren ser "Mine læringer".
- **Holdfarver:** DS vælger hold- og accentfarve; tekstfarve og for lyse farver justeres automatisk.
- **GPX-rute:** DS uploader en GPX-fil under stamdata. Distance og højdemeter udfyldes, løbets profil bliver den rigtige, og ruten vises som miniature og på et kort (Leaflet + OpenStreetMap). Nøglesituationer og forslag vises som nåle; tryk på ruten for at tilføje (DS) eller foreslå (rytter) ved det sted. Ruten gemmes forenklet til ~1000 punkter i `teams/{t}/routes/{raceId}`.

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
teams/{teamId}/attendance/{raceId}   hvem kører: {riderId: true/false}
teams/{teamId}/suggestions/{id}      rytternes forslag til nøglesituationer (+ like_<riderId>)
teams/{teamId}/routes/{raceId}       GPX-rute: lat[], lon[], ele[], d[] (km), dist, gain, name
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

## Brugermanual
`RaceBrief-brugermanual.pdf` (dansk) og `RaceBrief-user-manual.pdf` (engelsk) ligger i roden. Appen linker til den manual, der passer til det valgte sprog (forsiden og bunden af alle sider).

## Flere DS'er på samme hold
- ⚙️ Holdindstillinger → **👥 DS'er på holdet** → **+ Inviter en DS** laver et engangslink (`#/dsjoin/{hold}/{kode}`), som sendes privat.
- Den nye DS logger ind/opretter konto via linket og føjes til `dsUids` (e-mail i `dsEmails`). Linket slettes, når det er brugt.
- Holdets opretter (`ownerUid`) kan ikke fjernes af andre og er den eneste, der kan slette holdet. Gratis-grænsen på 5 ryttere tæller kun på hold, man selv har oprettet.
- Kræver de opdaterede regler i `firestore.rules` (`dsinvite` og `dsjoin`).

## Vind på ruten
- Kræver en GPX-rute. Når løbet er højst 14 dage væk, henter appen vinden i 6–12 punkter langs ruten fra [Open-Meteo](https://open-meteo.com/) (`models=dmi_seamless`: DMI HARMONIE de første ~2,5 døgn, derefter ECMWF). Kørte løb over 60 dage gamle hentes fra arkivet.
- Tidspunktet ved hvert punkt regnes ud fra **Starttid** og **Forventet fart** (standard kl. 12 og 40 km/t) under Stamdata.
- Vinden vurderes mod kørselsretningen: modvind, medvind eller sidevind fra venstre/højre. Kraftig sidevind (≥ 5 m/s på tværs) kan sættes ind som nøglesituation med ét tryk.
- Resultatet gemmes som `wind` på `routes/{løb}` (kun når en DS henter det), så holdet ser den samme prognose. Den hentes igen efter 3 timer.
- Demoen viser eksempel-vind, når løbet er for langt væk.
- **Licens:** Open-Meteos gratis API er kun til ikke-kommerciel brug. Når RaceBrief tager betaling, skal der købes et Open-Meteo-abonnement (så skal URL'en og en `apikey` tilføjes i `fetchWind`).

## Rytterens tur efter løbet (FIT / GPX / TCX)
- Rytteren uploader filen fra cykelcomputer/ur under **Efter løbet** (også Garmin Connects zip og .gz). Filen læses i browseren.
- Turen lægges på holdets GPX-rute (eller rytterens egen distance) og giver: tal ved hver nøglesituation (sidste 1,5 km op til stedet), hårdeste minutter, bedste watt (5 s/1/5/20 min), pulszoner, fordeling over løbet og finale.
- Kun et resumé gemmes som `ride` på rytterens `entries`-dokument (tal pr. 200 m, ingen GPS-spor). Samme regler som rytterens øvrige svar: kun rytteren og DS kan læse det. Rytteren kan slette det.
- DS ser holdet samlet under **Evaluering**: hvem var aktiv ved nøglesituationerne, og hvem havde mest tilbage i finalen.
- Strava-forbindelse er fravalgt, fordi Stravas API-vilkår ikke tillader at vise en brugers data til andre (fx en DS).

## Dagens rytter
- Under **Efter løbet** kan rytteren rose én holdkammerat: "Hvem gjorde det særligt godt i dag – og hvorfor?". DS kan også give ros.
- Gemmes i `teams/{hold}/kudos/{løb__fra}`. Kun modtageren, afsenderen og DS kan læse den (se `firestore.rules`). Rytterne ser ingen optælling.
- DS ser rosen samlet under **Evaluering**, inkl. hvem der ikke blev nævnt, og kan vise den på holdmødet ("varm stol").

## Sprog (dansk / engelsk)
- Vælg **DA | EN** i toppen af alle sider. Valget gemmes på enheden. Et link med `?lang=en` åbner appen på engelsk.
- Appen er skrevet på dansk; på engelsk oversættes teksterne, når de vises. Ordbogen ligger i `<script type="text/plain" id="i18n-en">` i `index.html` (én linje pr. tekst: `dansk => engelsk`, `{}` = vilkårlig tekst, `{#}` = tal).
- Data gemmes uændret (fx profil "Kuperet", type "Sidevind"), så hold kan skifte sprog frit. Tekster, som DS og ryttere selv skriver, oversættes ikke – undtagen demo-holdets tekster.
- Ny tekst i appen? Tilføj en linje i ordbogen, ellers vises den på dansk i den engelske udgave.

## Bemærk
- Løbsdatoer for 2027 er *forventede* – tjek DCU's løbskalender.
- Demodata laver 5–10 tilfældige, fiktive ryttere hver gang den genereres.

## Udtagelsesløb og ryttere på flere hold

- **Udtagelsesløb** har en liste over udtagne ryttere (`selected` på løbet). DS vælger dem under fanen *Rytterne*. Kun udtagne ser løbet og kan melde til, og en rytter kan tages af og en anden sættes på. Ældre udtagelsesløb uden liste er åbne for alle som før. DS kan markere én udtaget rytter som 1. reserve og én som 2. reserve (`res1`/`res2` på løbet). Reserver ser løbet og en gul boks, der fortæller, at de er reserve.
- **Ryttere på flere hold** (fx klub + landshold) åbner hvert holds personlige link på samme telefon og skifter med *⇄ Skift hold*.

## DCU-løbskalender

`dcu-kalender.json` er et udtræk af DCU's løbskalender (Sportstiming, sæson 2027, hentet 14.12.2026 fra PDF-udskrifter af kalenderen). DS åbner *📅 Vælg løb fra DCU-kalenderen*, filtrerer (kun Danmark / kun landevej / motionsløb), sætter flueben og trykker *Tilføj*. Løbene oprettes som danske løb med `dcuId` og `link` (tilmelding). Løb, der allerede er tilføjet, er markeret. Listen opdateres ved at erstatte JSON-filen.

## Frempind-strimmel

Under *Oplæg* kan DS trække nøglesituationer (og målet) over på en strimmel, rette teksterne (fx "Sprint points") og printe én strimmel pr. rytter (46 mm brede, S/M/L) til at tape på frempinden. Gemmes som `stem` på oplægget (`briefs`).

## Se opløbet i Street View

Har løbet en GPX-rute, viser løbssiden links til Google Street View ved 1 km, 500 m og 200 m til mål, sidste skarpe sving (fundet automatisk i de sidste 3 km) og målstregen – med kameraet i kørselsretningen. Bruger Google Maps URLs (ingen API-nøgle).

## Ruten forklaret, pakkeliste, dæktryk og Min udvikling

- **🧭 Ruten forklaret** (DS og ryttere, kræver GPX): stigninger (km, længde, gns. %, max % over 200 m, hm) og skarpe sving i de sidste 10 km findes automatisk. DS kan sende dem til nøglesituationer (＋) eller frempind-strimlen (🏷). *Kend finalen* viser kort og profil over de sidste 5 km + Street View-links.
- **🎒 Tøj & pakkeliste** (rytter, før løbet): tilpasses temperatur, regn og vind fra vejrudsigten på ruten. Afkrydsning gemmes som `pack` på rytterens svar (`entries`).
- **🛞 Dæktryk** (rytter): udgangspunkt for for/bag ud fra vægt, cykelvægt, dækbredde, fælgbredde, opsætning, hookless (max 5 bar), underlag og vådt føre. Gemmes kun i `localStorage` på telefonen.
- **📈 Min udvikling** (rytter, fanen Tidligere løb): vurderinger over tid, tal fra uploadede ture (km/t, NP/puls, finale = sidste tredjedel), ramte nøglesituationer og samme løb året før (matcher løbsnavn uden årstal).
- Ingen nye Firestore-regler.

## Demo: Kvickly Odder Løb 2027 på den rigtige rute

Demo-løbet `odder-2027` bruger den rigtige GPX for Kvickly Odder Løbet (én omgang, 26,3 km, 301 hm, fra Ride with GPS) indlejret som `ODDER_GPX`. Oplægget har nøglesituationer og frempind-strimmel på de rigtige steder, og Street View-knapperne viser den rigtige finale.

## Omgange (rundstrækning)

Løb på en rundstrækning: DS uploader én omgang (GPX) og skriver antal under *Omgange* i stamdata. Ruten gemmes som én omgang (`routes`), og appen ganger den op (`lapRoute`/`syncRoutes`), så distance, højdemeter, profil, vind, sving, Street View og frempind passer til hele løbet. Stigninger vises pr. omgang. Demo-løbet Kvickly Odder Løb 2027 kører 4 × 26,3 km.

### Dæktryk-modellen (kalibreret mod Silca)

Tryk (bar) = 833,2 × hjullast^0,18 / målt bredde^1,694 × underlag × dæktype, med hjullast = 48 % (for) / 52 % (bag) af systemvægten. Fittet til 6 Silca-beregninger (65–85 kg, 31–33 mm målt, Cat. 1–3-fart) – rammer dem inden for 0,05 bar. Underlag: god asfalt 1, slidt 0,95, brosten 0,778, grus 0,72 (ikke kalibreret). Dæktype: racerdæk tubeless/latex 1, træningsdæk 0,977, butyl 0,94. Vådt 0,95 (egen antagelse). Hookless max 5 bar.
