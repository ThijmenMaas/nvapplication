# Plannen voor later

Afgesproken op 23 december 2026, nog niet uitgevoerd.

## 1. iPhone-app via TestFlight
- De planner verpakken als echte iOS-app met **Capacitor**: dezelfde code, dezelfde Firebase-database en hetzelfde inloggen. De beveiliging blijft gelijk.
- Nodig: een Mac met Xcode en het betaalde Apple Developer-account (€99 per jaar). TestFlight zelf is gratis.
- Elke build werkt 90 dagen na de upload. Een update is een nieuwe upload, met weer 90 dagen. Upload dus minstens elke 90 dagen een nieuwe build (Xcode: Product → Archive → Distribute App).
- Keuze bij het bouwen: de app bevat de planner zelf (werkt beter zonder internet, updates via een nieuwe build), of laadt de site (aanpassingen direct, maar de 90 dagen lopen gewoon door).

## 2. Agenda synchroniseren met iCloud
- **In de iOS-app:** klussen direct in een gekozen iCloud-agenda zetten, aanpassen en verwijderen. Toestemming is één keer per telefoon nodig: kies "Volledige toegang", niet "Alleen afspraken toevoegen". De agenda wordt bijgewerkt als de app geopend wordt. Bij een gedeelde agenda laat maar één telefoon schrijven, anders ontstaan dubbele afspraken.
- **Alternatief, ook zonder app:** een agenda-abonnement (webcal-link) dat iCloud zelf regelmatig ververst. Dat vraagt Firebase Cloud Functions (Blaze-abonnement, in de praktijk €0, wel een creditcard opgeven). Het is alleen-lezen.

## 3. Meldingen bij een nieuwe to-do of klus
- Voorkeur: een **Telegram-bot** (officieel, gratis, het betrouwbaarst). Alternatieven: WhatsApp via CallMeBot (gratis maar onofficieel) of de officiële WhatsApp-API van Meta (betaald, veel werk).
- In de iOS-app kunnen het ook echte pushmeldingen worden. Daarvoor zijn Firebase Cloud Functions met het Blaze-abonnement nodig.
