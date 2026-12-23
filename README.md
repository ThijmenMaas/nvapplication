# Next Visual Production Planner

Planner voor Next Visual videoproductions: klussen (multicam clips, live registratie, volledige productie, aftermovie, premovie), stages en camerastandpunten, stroom, paklijsten, briefings, to-do's, agenda en crew & contacten.

## Bestanden

| Bestand | Wat |
|---|---|
| `index.html` | De hele app: HTML, CSS en JavaScript in één bestand |
| `logo.png` | Logo in de kop, het inlogscherm en de PDF-briefings |
| `firebase-config.js` | De gegevens van je Firebase-project (zelf invullen) |
| `firestore.rules` | Beveiligingsregels voor de database (plak je in Firebase) |

Er is geen build-stap. Het is vanilla HTML/JS, zonder Vite, Next of npm.

## Opslag: drie manieren

De app kiest zelf:

1. **In Claude**: de opslag van het Claude-artifact.
2. **Buiten Claude, met `firebase-config.js` ingevuld**: je eigen Firebase-database. Inloggen is verplicht en Jens en Thijmen zien dezelfde gegevens, live.
3. **Buiten Claude, zonder config**: alleen in de browser (localStorage), per apparaat.

## Firebase instellen (eenmalig, ongeveer 15 minuten)

Firebase is gratis voor dit gebruik (Spark-abonnement).

1. **Project maken.** Ga naar https://console.firebase.google.com, klik op **Project toevoegen**, geef het een naam (bijv. `nv-planner`) en zet Google Analytics uit.
2. **Database aanzetten.** Ga naar **Build → Firestore Database → Database maken**. Kies de locatie `eur3 (europe-west)` en start in **productiemodus**.
3. **Web-app registreren.** Ga naar **Projectinstellingen** (tandwiel) **→ Algemeen → Je apps**, klik op het `</>`-icoon en geef een naam. Kopieer de waarden uit `firebaseConfig` naar `firebase-config.js`: apiKey, authDomain, projectId, storageBucket, messagingSenderId en appId.
4. **Inloggen aanzetten.** Ga naar **Build → Authentication → Aan de slag → E-mail/wachtwoord** en zet het aan.
5. **Gebruikers aanmaken.** Ga in **Authentication → Users → Gebruiker toevoegen** en maak een account voor Jens en voor Thijmen. Ieder kiest zijn eigen wachtwoord.
6. **Regels instellen.** Ga naar **Firestore Database → Regels**, plak de inhoud van `firestore.rules`, vervang de voorbeeldadressen door jullie echte e-mailadressen en klik op **Publiceren**.
7. **Wie is wie.** Zet in `firebase-config.js` bij `users` dezelfde e-mailadressen met de naam erachter.
8. **Domein toestaan.** Ga naar **Authentication → Instellingen → Geautoriseerde domeinen** en voeg je GitHub Pages-domein toe, bijv. `jensvangorp.github.io`.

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
