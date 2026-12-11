# Pengeblikk 🦉

Pengeblikk holder øye med abonnementene dine, så ingenting fornyes uten at du vet det.

- Oversikt over hva du betaler per måned og per år
- Varsel før gratis prøveperioder blir betalt
- Finner nye abonnementer i Gmail, så du bare trykker «Lagre», omtrent som når passordappen spør om du vil lagre et nytt passord
- Kalenderpåminnelse 3 dager før trekk
- Logg inn med Google, og abonnementene lagres i en skjult mappe i din egen Google Drive
- Kan installeres på mobilen og åpnes også uten nett

Appen er en ren nettside: den har ingen egen server, og all lesing av e-post skjer på din egen enhet.

---

## Oppsett

### Steg 1 – Legg appen ut på GitHub Pages

1. Lag et **offentlig** repo på GitHub som heter `pengeblikk`, og legg filene i det.
2. I repoet: **Settings → Pages**.
3. Under «Build and deployment» velger du **Source: Deploy from a branch**, branch **main** og mappe **/ (root)**. Trykk **Save**.
4. Etter et minutt eller to ligger appen på
   `https://BRUKERNAVN.github.io/pengeblikk/`
   (bytt ut BRUKERNAVN med ditt GitHub-brukernavn).

Uten Google-oppsettet kan du allerede nå bruke «Prøv uten innlogging».

### Steg 2 – Google-innlogging (Google Cloud)

Dette er gratis og tar 10–15 minutter.

1. Gå til <https://console.cloud.google.com/> og logg inn med **Google-kontoen du vil bruke i appen**.
2. Lag et nytt prosjekt (øverst til venstre → «Nytt prosjekt»), og gi det navnet `Pengeblikk`.
3. **Slå på API-ene:** gå til «APIer og tjenester → Bibliotek», søk opp og trykk **Aktiver** på:
   - **Gmail API**
   - **Google Drive API**
4. **Samtykkeskjermen:** gå til «APIer og tjenester → OAuth-samtykkeskjerm» (eller «Google Auth Platform»):
   - Brukertype: **Ekstern**
   - Appnavn: `Pengeblikk`, og e-post for brukerstøtte: din e-post
   - Under **Målgruppe / Testbrukere**: legg til **alle** Gmail-adressene dine som skal sjekkes (både den du logger inn med og de du kobler til under E-post), og eventuelt venners adresser (opptil 100)
   - La appen stå i **Testing**. Da slipper du Googles godkjenningsprosess.
5. **Lag nøkkelen:** gå til «APIer og tjenester → Påloggingsinformasjon → Opprett påloggingsinformasjon → OAuth-klient-ID»:
   - Programtype: **Nettapplikasjon**
   - **Autoriserte JavaScript-opprinnelser:** `https://BRUKERNAVN.github.io`
   - **Autoriserte viderekoblings-URI-er:** `https://BRUKERNAVN.github.io/pengeblikk/` (husk skråstreken til slutt)
   - Trykk **Opprett**, og kopier **klient-ID-en** (den slutter på `.apps.googleusercontent.com`).
6. Åpne `config.js` i repoet på GitHub (blyant-ikonet), lim inn ID-en mellom fnuttene og lagre (commit):

   ```js
   window.PENGEBLIKK_CONFIG = {
     clientId: '1234567890-abc123.apps.googleusercontent.com'
   };
   ```

   Klient-ID-en er ikke hemmelig, så det er helt greit at den ligger på GitHub.

### Steg 3 – Installer på mobilen

1. Åpne `https://BRUKERNAVN.github.io/pengeblikk/` på mobilen.
2. **iPhone (Safari):** Del-knappen → «Legg til på Hjem-skjerm».
   **Android (Chrome):** ⋮ → «Installer app».
3. Åpne Pengeblikk fra hjemskjermen og trykk **Logg inn med Google**.

Flere Gmail-kontoer: logg inn med den ene, gå til **E-post** og trykk **+ Legg til e-postkonto** for de andre. Tilgangen varer en time om gangen. Når du trykker «Sjekk e-posten nå», henter appen ny tilgang selv (du ser et kort blink), så lenge du er innlogget på kontoene i nettleseren.

Første gang viser Google meldingen «Google har ikke bekreftet denne appen». Det er normalt for apper i testmodus. Trykk **Fortsett**.

---

## Del appen med andre

- **Uten Gmail-sjekk:** alle kan bruke appen med en gang. De logger inn med Google, eller trykker «Prøv uten innlogging».
- **Med Gmail-sjekk:** Google krever at du legger dem inn som **testbrukere** (steg 2.4), med inntil 100 personer. Skal hvem som helst kunne bruke Gmail-sjekken, må appen gjennom Googles sikkerhetsgodkjenning for e-posttilgang, og den er dyr og tar tid.

## Personvern

- Pengeblikk kan bare **lese** Gmail (`gmail.readonly`). Den kan ikke sende, endre eller slette e-post.
- Den spør om Gmail-tilgang først når du trykker «Sjekk e-posten nå».
- E-postene leses på enheten din og sendes aldri videre. Bare forslagene (navn, pris og dato) lagres.
- Dataene ligger i en skjult appmappe i din egen Google Drive (`drive.appdata`). Appen ser ikke de andre filene dine.
- «Logg ut» trekker tilbake tilgangen og sletter kopien på enheten.

## Filer

| Fil | Hva den gjør |
| --- | --- |
| `index.html` | Hele appen |
| `config.js` | Google-klient-ID-en din |
| `manifest.webmanifest` | Gjør at appen kan installeres med eget ikon |
| `sw.js` | Gjør at appen åpner seg uten nett |
| `favicon.svg`, `icons/` | Ugla i alle størrelser |
