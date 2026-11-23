# Calm Life Support – GitHub Pages

Fertige, responsive und zweisprachige (DE/EN) Supportwebsite ohne Cookies, Tracking, Server oder Datenbank. Der Inhalt wurde an den Funktionsumfang der bereitgestellten iOS-Projektdatei angelehnt.

## Unbedingt vor Veröffentlichung

**1. Support-E-Mail eintragen**: Öffne `config.js` und ersetze `SUPPORT_EMAIL_HIER_EINTRAGEN` durch eine tatsächlich erreichbare Support-E-Mail-Adresse. Danach wird der E-Mail-Button aktiviert. Verwende nur eine Adresse, die du öffentlich machen möchtest. Apple verlangt eine Support-URL mit einer echten Kontaktmöglichkeit.

**2. Angaben prüfen**: Prüfe die Beschreibungen und Funktionen gegen den aktuellen Release-Stand. Die Website ersetzt keine rechtlich notwendige Datenschutzerklärung oder ein ggf. erforderliches Impressum. Ergänze diese separat, wenn du sie benötigst. Personenbezogene Kontaktdaten nur nach deiner Entscheidung veröffentlichen.

## Veröffentlichung (neues, separates öffentliches Repository)

1. Bei GitHub ein Repository namens `calm-life-support` unter `prsoftriedel-tech` als **Public** erstellen. Am besten leer, ohne initiale README.
2. Die Dateien **aus diesem Ordner** (nicht einen übergeordneten Ordner) in die Wurzel des Repositorys hochladen: `index.html`, `styles.css`, `script.js`, `config.js`, `.nojekyll` und `assets/`.
3. Repository → **Settings → Pages** → unter **Build and deployment**: **Deploy from a branch**, Branch `main`, Ordner `/(root)` → **Save**.
4. Nach der GitHub-Pages-Veröffentlichung die öffentliche Website im Browser testen.
5. Voraussichtliche Support-URL nach der Veröffentlichung: `https://prsoftriedel-tech.github.io/calm-life-support/`
6. Erst wenn Seite und Kontakt funktionieren, diese vollständige HTTPS-Adresse im Feld **Support-URL** in App Store Connect eintragen.

## Sprache

- Deutsche Seite: `/` (Standard).
- Englisch: `/?lang=en` oder oben rechts auf **EN** klicken.

## Technisches

- Statisches HTML/CSS/JavaScript ohne externe Abhängigkeiten. Schriftarten werden vom System geladen.
- Es werden keine Cookies gesetzt und keine Besucherdaten gesammelt. Die Website verwendet nur eine lokal ausgeführte Suchfunktion und die eingestellte Sprache in der URL.
- GitHub Pages ist öffentlich. Niemals private Projektdaten, API-Schlüssel oder Kundeninformationen hochladen.

## Kontakt und Datenschutz

Wenn du eine separate Datenschutzerklärung einbindest, solltest du in Header oder Footer einen funktionierenden Link aufnehmen. Der Hinweis zu CloudKit in der FAQ ist **keine** rechtliche Datenschutzerklärung.
