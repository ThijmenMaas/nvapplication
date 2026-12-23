# Next Visual Production Planner

Planner voor Next Visual videoproductions: klussen (multicam clips, live registratie, volledige productie, aftermovie, premovie), stages en camerastandpunten, stroom, paklijsten, briefings, to-do's, agenda en crew & contacten.

## Bestanden

| Bestand | Wat |
|---|---|
| `index.html` | De hele app: HTML, CSS en JavaScript in één bestand |
| `logo.png` | Logo in de kop, het inlogscherm en de PDF-briefings |
| `firebase-config.js` | De gegevens van je Firebase-project (zelf invullen) |
| `firestore.rules` | Beveiligingsregels voor de database (plak je in Firebase) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png` | Maken de planner installeerbaar als app |

Er is geen build-stap. Het is vanilla HTML/JS, zonder Vite, Next of npm.

## Opslag: drie manieren

De app kiest zelf:

1. **In Claude**: de opslag van het Claude-artifact.
2. **Buiten Claude, met `firebase-config.js` ingevuld**: je eigen Firebase-database. Inloggen is verplicht en Jens en Thijmen zien dezelfde gegevens, live.
3. **Buiten Claude, zonder config**: alleen in de browser (localStorage), per apparaat.

## Firebase instellen (eenmalig, ongeveer 15 minuten)

Kun je een menu niet vinden? Gebruik de zoekbalk bovenaan de Firebase-console en typ bijv. *Authentication* of *Firestore*.

Firebase is gratis voor dit gebruik (Spark-abonnement).

1. **Project maken.** Ga naar https://console.firebase.google.com, klik op **Project toevoegen**, geef het een naam (bijv. `nv-planner`) en zet Google Analytics uit.
2. **Database aanzetten.** Ga naar **Build → Firestore Database → Database maken**. Kies de locatie `eur3 (europe-west)` en start in **productiemodus**.
3. **Web-app registreren.** Ga naar **Projectinstellingen** (tandwiel) **→ Algemeen → Je apps**, klik op het `</>`-icoon en geef een naam. Kopieer de waarden uit `firebaseConfig` naar `firebase-config.js`: apiKey, authDomain, projectId, storageBucket, messagingSenderId en appId.
4. **Inloggen aanzetten.** Ga in het linkermenu naar **Security → Authentication** (in het Nederlands: **Beveiliging → Authentication**). Klik eventueel op **Aan de slag**, open het tabblad **Sign-in method**, kies **E-mail/wachtwoord**, zet de eerste schakelaar aan en klik op **Opslaan**. Directe link: https://console.firebase.google.com/project/_/authentication/providers
5. **Gebruikers aanmaken.** Ga in **Security → Authentication**, tabblad **Users**, naar **Gebruiker toevoegen** en maak een account voor Jens en voor Thijmen. Ieder kiest zijn eigen wachtwoord.
6. **Regels instellen.** Ga naar **Firestore Database → Regels**, plak de inhoud van `firestore.rules`, vervang de voorbeeldadressen door jullie echte e-mailadressen en klik op **Publiceren**.
7. **Wie is wie.** Zet in `firebase-config.js` bij `users` dezelfde e-mailadressen met de naam erachter.
8. **Domein toestaan.** Ga naar **Security → Authentication**, tabblad **Settings → Geautoriseerde domeinen** en voeg je GitHub Pages-domein toe, bijv. `jensvangorp.github.io`.

9. **AI-titels bij lange to-do's (optioneel).** Zie hieronder.

### AI-titels instellen (Firebase AI Logic)

De planner laat Gemini via Firebase een korte titel maken van lange to-do's. Er staat geen API-key in de code. App Check zorgt dat alleen jouw site de AI kan gebruiken.

1. **AI Logic aanzetten.** Ga in de Firebase-console naar **AI Services → AI Logic**, klik op **Aan de slag** en kies de **Gemini Developer API**. Die is gratis en heeft geen creditcard nodig.
2. **reCAPTCHA-sleutel maken.** Volg in die stappen de App Check-instellingen, of ga in de Google Cloud-console (zelfde project) naar **Security → reCAPTCHA**. Maak een sleutel aan van het type **Website**, voeg je domein toe (bijv. `thijmenmaas.github.io`) en zet **checkbox-uitdaging uit**. Kopieer de sleutel (site key).
3. **App Check koppelen.** Ga in Firebase naar **Security → App Check → Apps**, kies je web-app, kies **reCAPTCHA Enterprise** en plak de sleutel.
4. **Sleutel in de app zetten.** Voeg in `firebase-config.js` deze regel toe, onder `appId`:
   ```
   appCheckKey: "JOUW_RECAPTCHA_SITE_KEY",
   ```

Wil je een ander model? Voeg dan `aiModel: "modelnaam"` toe. Standaard gebruikt de app `gemini-3.5-flash-lite`. Wil je geen AI, zet dan `ai: false`. Lukt de AI niet, dan krijgt de taak de eerste woorden als titel.

De waarden in `firebase-config.js` zijn niet geheim. De beveiliging zit in het inloggen en de regels uit stap 6: alleen jullie twee kunnen iets lezen of wijzigen.

## Je gegevens overzetten vanuit Claude

1. Open de planner in Claude, klik rechtsboven op het **download-icoon** en kies **Back-up downloaden**.
2. Open de planner op GitHub Pages en log in.
3. Klik op hetzelfde icoon, kies **Back-up terugzetten** en selecteer het bestand.

## Online zetten met GitHub Pages

1. Zet alle bestanden in de hoofdmap van je repository.
2. Ga op GitHub naar **Settings → Pages**, kies de branch `main` met map `/ (root)` en sla op.
3. Na een minuut staat de app op `https://<gebruikersnaam>.github.io/<repository>/`.

Een **privé**-repository kan alleen met een betaald GitHub-abonnement op Pages. Met een openbare repository is de code zichtbaar, maar je gegevens niet: die staan in Firebase achter het inloggen.

## Als app op je telefoon of iPad

De planner is een installeerbare web-app (PWA): met een eigen icoon op je beginscherm, schermvullend zonder adresbalk, en ook te openen zonder internet.

- **iPhone/iPad (Safari):** open de site, tik op het **deel-icoon** (vierkant met pijl omhoog), kies **Zet op beginscherm** en tik op **Voeg toe**.
- **Android (Chrome):** open de site, tik op **⋮** en kies **App installeren** of **Toevoegen aan startscherm**.
- **Mac/Windows (Chrome of Edge):** klik op het installeer-icoon rechts in de adresbalk.

Updates komen vanzelf binnen: de app haalt bij het openen altijd de nieuwste versie op.

## Klantbriefing met opmaak in Apple Mail (opdracht "NV Mail")

Een website kan je mail-app alleen openen met platte tekst. Met een opdracht in de app **Opdrachten** (Shortcuts) opent Apple Mail de klantbriefing wel direct met de volledige opmaak. Dit werkt op Mac, iPhone en iPad. Je stelt het per apparaat één keer in:

1. Open de app **Opdrachten** en maak een nieuwe opdracht. Noem hem precies **NV Mail**.
2. Voeg deze drie acties toe, in deze volgorde:
   - **Haal klembord op**
   - **Maak opgemaakte tekst van HTML**, met als invoer **Klembord**
   - **Verstuur e-mail**, met als bericht **Opgemaakte tekst** en als onderwerp **Opdrachtinvoer**. Zet **Toon opstelvenster** aan.
3. Open de details van de opdracht (het i-icoon) en zet **Ontvang invoer** aan, voor **Tekst**.
4. Zet in de planner bij het download-icoon → **Gegevens** het vinkje **Mail met opmaak via Opdrachten** aan.

Klik daarna in de klantbriefing op **Open in mail**. Apple Mail opent met het onderwerp en de opgemaakte briefing. Je vult alleen nog de ontvanger in en verstuurt.

## Lokaal testen

```
python3 -m http.server 8000
```

Ga daarna naar http://localhost:8000. Voeg voor Firebase ook `localhost` toe bij de geautoriseerde domeinen (dat staat er meestal al).

## Verschillen met de versie in Claude

| Functie | In Claude | Buiten Claude |
|---|---|---|
| Korte titels bij lange to-do's | Claude bedenkt de titel | De eerste woorden van de tekst worden de titel |
| PDF en agendabestand (.ics) | Download via Claude | Gewone browserdownload |
| Deelknop rechtsboven | Claude-deelknop | Niet aanwezig (delen gaat via inloggen) |

## Externe bronnen

- Firebase JS SDK 10.12.2 via gstatic.com (alleen als `firebase-config.js` is ingevuld)
- Lettertype Roboto via Google Fonts
- jsPDF en jsPDF-AutoTable via cdnjs, alleen geladen als je een PDF maakt

## Back-ups

Maak af en toe een back-up via het download-icoon. Firebase bewaart je gegevens, maar wat je zelf verwijdert, kan het niet terughalen.
