# Badnotes mit Firebase-Cloud

Mit dieser Version werden deine Notizen in deiner eigenen Firebase-Cloud gespeichert. Du meldest dich an, und auf jedem Gerät ist alles da. Was du in einem Kurs freigibst, sehen alle, die mit dem Code beigetreten sind.

Die Einrichtung dauert etwa 20 Minuten und geht am besten am Computer. Firebase ist für kleine Gruppen kostenlos (Spark-Tarif, keine Kreditkarte nötig).

## Die Dateien

| Datei | Wofür |
|---|---|
| `index.html` | Die App |
| `firebase-config.js` | Hier trägst du deine Projektdaten ein |
| `firestore.rules` | Sicherheitsregeln: wer was sehen darf |
| `firebase.json` | Einstellungen zum Hochladen mit der Firebase-CLI |
| `LIESMICH.md` | Diese Anleitung |

Lege alle Dateien zusammen in einen Ordner `Badnotes`.

---

## Schritt 1: Firebase-Projekt anlegen

1. Öffne https://console.firebase.google.com und melde dich mit einem Google-Konto an.
2. Klicke auf **Projekt erstellen** und nenne es zum Beispiel `badnotes`.
3. Google Analytics brauchst du nicht, du kannst es ausschalten.
4. Merke dir die **Projekt-ID**. Sie steht unter dem Projektnamen, zum Beispiel `badnotes-1a2b3`.

## Schritt 2: Web-App registrieren und Daten eintragen

1. Klicke auf der Projektübersicht auf das Symbol **`</>`** (Web).
2. Gib einen Namen ein (`Badnotes`). „Firebase Hosting“ musst du hier nicht anhaken.
3. Firebase zeigt dir jetzt einen Block `const firebaseConfig = { ... }`.
4. Öffne `firebase-config.js` mit einem Texteditor und übertrage diese vier Werte:
   - `apiKey`
   - `authDomain`
   - `projectId`
   - `appId`
5. Speichere die Datei.

Diese Werte sind nicht geheim. Sie dürfen in der Datei stehen, weil die Sicherheitsregeln den Zugriff schützen.

## Schritt 3: Anmeldung einschalten

1. Gehe links auf **Build → Authentication** und klicke **Jetzt starten**.
2. Öffne den Reiter **Anmeldemethode**.
3. Aktiviere **E-Mail-Adresse/Passwort** und speichere.
4. Aktiviere **Google**, wähle eine Support-E-Mail und speichere.

## Schritt 4: Datenbank anlegen

1. Gehe auf **Build → Firestore Database** und klicke **Datenbank erstellen**.
2. Als Standort wählst du **europe-west3 (Frankfurt)**. Das lässt sich später nicht ändern.
3. Wähle **Im Produktionsmodus starten**.
4. Öffne danach den Reiter **Regeln**.
5. Lösche alles, was dort steht, und füge den kompletten Inhalt von `firestore.rules` ein.
6. Klicke **Veröffentlichen**.

## Schritt 5: Online stellen

Die App muss unter einer echten Internetadresse laufen, damit die Anmeldung funktioniert. Per Doppelklick auf die Datei geht das nicht. Du hast zwei Möglichkeiten.

### Möglichkeit A: Netlify Drop (am einfachsten, ohne Programme)

1. Öffne https://app.netlify.com/drop und erstelle ein kostenloses Konto.
2. Ziehe den ganzen Ordner `Badnotes` in das Fenster.
3. Du bekommst eine Adresse wie `https://lustiger-name-123.netlify.app`.
4. Ganz wichtig: Gehe in Firebase auf **Authentication → Einstellungen → Autorisierte Domains**.
5. Klicke **Domain hinzufügen** und trage deine Netlify-Adresse ohne `https://` ein, also zum Beispiel `lustiger-name-123.netlify.app`.

Wenn du später etwas änderst, ziehst du den Ordner einfach erneut hinein.

### Möglichkeit B: Firebase Hosting (mit Kommandozeile)

Dafür brauchst du Node.js von https://nodejs.org. Dann öffnest du ein Terminal im Ordner `Badnotes`:

```
npm install -g firebase-tools
firebase login
firebase deploy --project DEINE-PROJEKT-ID
```

Danach läuft die App unter `https://DEINE-PROJEKT-ID.web.app`. Diese Adresse ist automatisch freigegeben. Die Sicherheitsregeln werden dabei gleich mit hochgeladen.

## Schritt 6: Loslegen

1. Öffne deine Adresse am Handy, Tablet oder Computer.
2. Melde dich mit Google an oder erstelle ein Konto mit E-Mail.
3. Gehe auf **Kurse → Kurs anlegen** und gib den 6-stelligen Code an deine Leute weiter.
4. Die anderen öffnen dieselbe Adresse, erstellen sich ein Konto und tippen auf **Mit Code beitreten**.

Tipp: Am Handy kannst du die Seite im Browser-Menü über **Zum Home-Bildschirm** wie eine App ablegen.

---

## Admin-Zugang (ab Version 11)

Als Admin siehst du in der Seitenleiste den Bereich „Admin“ mit allen Notizbüchern aller Personen und ihren Namen – nur zum Ansehen.

1. Neue Regeln aus `firestore.rules` in der Firebase-Konsole unter **Firestore Database → Regeln** einfügen und **Veröffentlichen**.
2. In Badnotes unten auf **Admin-Zugang** tippen und deine **Benutzer-ID kopieren**.
3. Firebase-Konsole → **Firestore Database → Daten** → **Sammlung starten** → Sammlungs-ID `admins`.
4. Dokument-ID = deine Benutzer-ID, ein Feld `an` (Typ boolean) = `true` → Speichern.
5. Badnotes neu laden – fertig.

Admin kann man nur über die Firebase-Konsole werden. Auf dem Anmeldebildschirm steht ein Hinweis, dass der Admin Notizbücher einsehen kann – sag das den Leuten in deinem Kurs bitte auch direkt.

## Wer sieht was?

- **Deine Notizbücher** sieht nur du.
- **Kurse:** Freigegebene Notizbücher sehen nur Mitglieder des Kurses. Mitglied wird nur, wer den Code kennt. Eine Liste aller Kurse gibt es nicht.
- **Ändern:** Nur wer etwas freigegeben hat, kann es aktualisieren oder entfernen. Die Person, die den Kurs angelegt hat, kann außerdem alles darin löschen.
- **Bilder und PDF-Seiten** liegen unter zufälligen IDs. Abrufen kann sie nur, wer angemeldet ist und die ID kennt, also wer die Seite sehen darf.

## Gut zu wissen

- **Offline:** Was du ohne Internet schreibst, wird auf dem Gerät zwischengespeichert und hochgeladen, sobald du wieder online bist.
- **Kostenlos-Grenzen (Spark):** 1 GB Speicher, 50.000 Lesevorgänge und 20.000 Schreibvorgänge pro Tag. Das reicht für eine Lerngruppe locker. Bei sehr vielen PDFs füllt sich der Speicher schneller.
- **Große PDFs:** Jede PDF-Seite wird als Bild gespeichert, höchstens 200 Seiten pro PDF.
- **Ohne Einrichtung:** Solange `firebase-config.js` noch nicht ausgefüllt ist, bietet die App „Ohne Cloud nutzen“ an. Dann wird nur im Browser gespeichert.

## Wenn etwas nicht klappt

| Meldung | Lösung |
|---|---|
| „Firebase ist noch nicht eingerichtet“ | `firebase-config.js` ausfüllen (Schritt 2) |
| „Diese Webadresse ist nicht freigegeben“ | Adresse bei den autorisierten Domains eintragen (Schritt 5) |
| „Diese Anmeldeart ist noch nicht aktiviert“ | Anmeldemethode einschalten (Schritt 3) |
| Kurs anlegen oder Beitreten schlägt fehl | Prüfen, ob die Regeln aus `firestore.rules` veröffentlicht sind (Schritt 4) |
