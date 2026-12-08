# Self Assessment – Produktionsleitung (Edelstahlrohr GmbH)

Baustein 1 des Assessment Centers für die Stelle „Produktionsleitung" in einem mittelständischen Unternehmen, das Edelstahlrohre herstellt (fiktiv: *Edelstahlrohr GmbH*).

Das gesamte Tool besteht aus **einer einzigen Datei: `index.html`**. Es braucht kein Internet, keinen Server und speichert oder versendet keine Daten.

---

## 1. Kurzbeschreibung

**Zweck.** Interessierte bearbeiten vor einer Bewerbung 12 kurze Situationen aus dem Alltag einer Produktionsleitung und wählen jeweils die Reaktion, die ihrem eigenen Vorgehen am ehesten entspricht. Am Ende erhalten sie eine Rückmeldung zu vier Kompetenzbereichen und ein Gesamtfazit.

**Realistic Job Preview (RJP).** Nach jeder Antwort erscheint die Infobox „So ist es wirklich bei uns". Sie beschreibt ehrlich, wie häufig solche Situationen vorkommen und was die Stelle konkret verlangt – auch die unbequemen Seiten (Termindruck, Schichtkonflikte, persönliche Verantwortung für Arbeitssicherheit). Die Person bekommt so ein realistisches Bild der Stelle, bevor sie sich bewirbt.

**Jobship-Prinzip (Selbstselektion).** Das Ergebnis ist **kein** Auswahlinstrument: Es gibt kein Bestanden/Nicht bestanden, und das Unternehmen erfährt nichts vom Ergebnis. Die Person entscheidet anhand der ehrlichen Rückmeldung selbst, ob die Stelle zu ihr passt und ob sie sich bewirbt. Das spart beiden Seiten Aufwand und senkt das Risiko späterer Fehlbesetzungen und Frühfluktuation.

**Ablauf.**
1. Startseite mit Erklärung → Button „Starten"
2. Countdown 10:00 Minuten oben rechts (ab 2:00 orange, bei 0:00 rot mit Hinweis „Zeit abgelaufen – bitte zügig abschließen"; der Test wird **nicht** abgebrochen)
3. 12 Situationen nacheinander, mit Fortschrittsbalken („Situation 3 von 12"). Die Antwortreihenfolge wird bei jeder Situation zufällig gemischt. Die Kompetenzdimension und die Punkte werden nicht angezeigt. Nach der Auswahl erscheint die Infobox, dann „Weiter". Zurückgehen ist nicht möglich.
4. Ergebnisseite: je Dimension ein Balken (Punkte von 9 und Prozent), Stufe und Rückmeldetext; Gesamtfazit; Hinweis, dass es sich um eine Orientierung und keine Auswahlentscheidung handelt; Button „Neu starten".

---

## 2. Auswertungslogik (für das Beurteilungsschema)

### Dimensionen und Szenarien

| Kürzel | Dimension | Szenarien | max. Punkte |
|---|---|---|---|
| PK | Prozesssteuerung & Krise | 1, 7, 10 | 9 |
| AQ | Arbeitssicherheit & Qualität | 2, 5, 12 | 9 |
| FK | Führung & Konfliktlösung | 3, 6, 9 | 9 |
| WS | Wirtschaftlichkeit & Schnittstellen | 4, 8, 11 | 9 |
| | **Gesamt** | 12 Szenarien | **36** |

### Punkte je Antwort

Jedes Szenario hat vier Antworten mit **0, 1, 2 und 3 Punkten** (jede Punktzahl kommt genau einmal vor).

| Punkte | Bedeutung (Ankerlogik) |
|---|---|
| 3 | Beste Reaktion: löst das akute Problem, bindet die relevanten Bereiche/Personen ein und geht die Ursache an |
| 2 | Gute, aber unvollständige Reaktion: richtige Richtung, es fehlt jedoch ein Aspekt (z. B. Ursache, Beteiligung, Abwägung) |
| 1 | Schwache Reaktion: einseitig, abwartend oder nur kurzfristig wirksam |
| 0 | Ungeeignete Reaktion: verschiebt das Problem, gefährdet Sicherheit/Qualität oder delegiert Verantwortung weg |

Schlüssel (Buchstaben wie im Konzept, im Test gemischt):

| Nr. | Szenario | Dim. | A | B | C | D |
|---|---|---|---|---|---|---|
| 1 | Ausfall der Schweißlinie | PK | 2 | **3** | 1 | 0 |
| 2 | Überbrückte Sicherheitsvorrichtung | AQ | **3** | 2 | 0 | 1 |
| 3 | Widerstand gegen digitale Datenerfassung | FK | 1 | 0 | 2 | **3** |
| 4 | Zusage des Vertriebs | WS | 2 | 1 | **3** | 0 |
| 5 | Grenzwertige Wandstärken | AQ | 1 | 2 | **3** | 0 |
| 6 | Dauerkonflikt Früh-/Spätschicht | FK | **3** | 2 | 1 | 0 |
| 7 | Materialengpass | PK | 1 | **3** | 0 | 2 |
| 8 | Steigender Ausschuss | WS | 1 | 0 | **3** | 2 |
| 9 | Überlasteter Schlüsselmitarbeiter | FK | **3** | 1 | 2 | 0 |
| 10 | Wartung gegen Monatsziel | PK | 1 | 2 | 0 | **3** |
| 11 | Begrenztes Investitionsbudget | WS | 1 | 2 | **3** | 0 |
| 12 | Wiederholte Kundenreklamation | AQ | 1 | **3** | 0 | 2 |

### Stufen je Dimension

| Punkte (von 9) | Stufe |
|---|---|
| 0–3 | niedrig |
| 4–6 | mittel |
| 7–9 | hoch |

Zu jeder Stufe gibt es pro Dimension einen eigenen Rückmeldetext (steht in `index.html` unter `dimensionen`). Der Prozentwert auf der Ergebnisseite ist `Punkte / 9 × 100`, gerundet.

### Gesamtfazit (Summe aller 12 Szenarien, 0–36)

| Gesamtpunkte | Fazit |
|---|---|
| 27–36 | „Die Stelle passt gut zu Ihnen. …Wir freuen uns auf Ihre Bewerbung." |
| 18–26 | „Die Stelle passt in Teilen zu Ihnen. Prüfen Sie vor einer Bewerbung besonders, ob Ihnen folgende Bereiche liegen: …" – hier werden **alle Dimensionen mit Stufe „niedrig" oder „mittel"** namentlich eingesetzt (z. B. „Führung & Konfliktlösung und Wirtschaftlichkeit & Schnittstellen"). |
| 0–17 | „Die Stelle passt eher nicht zu Ihren Vorstellungen. Das ist kein Urteil über Ihre Fähigkeiten …" |

Hinweis: Im Bereich 18–26 ist immer mindestens eine Dimension „niedrig" oder „mittel" (wären alle vier „hoch", läge die Summe bei mindestens 4 × 7 = 28).

---

## 3. Szenarien hinzufügen oder ändern

Öffnen Sie `index.html` mit einem einfachen Texteditor (Windows: Editor/Notepad oder besser [Notepad++](https://notepad-plus-plus.org/) bzw. VS Code; Mac: TextEdit im Modus „Reiner Text"). Ganz oben im `<script>`-Teil steht das Objekt **`INHALT`** – nur dort müssen Sie etwas ändern.

**Grundregeln**
- Texte stehen zwischen geraden Anführungszeichen: `"Text"`.
- Zitate **innerhalb** eines Textes mit deutschen Anführungszeichen „so" schreiben – ein gerades `"` mitten im Text würde den Text beenden (alternativ `\"` schreiben).
- Nach jedem Eintrag ein Komma, **außer** nach dem letzten Eintrag einer Liste.
- Datei als **UTF-8** speichern (sonst werden Umlaute falsch angezeigt).
- Danach im Browser neu laden (F5) und einmal komplett durchklicken.

**Ein Szenario ändern** – suchen Sie z. B. nach `/* 5 */` und ändern Sie `titel`, `situation`, die `text`e bzw. `punkte` der Antworten oder den `realitaet`-Text (= Infobox).

**Ein Szenario hinzufügen** – kopieren Sie einen kompletten Block von `{` bis `}`, fügen Sie ihn in die Liste `szenarien: [ … ]` ein (Komma zwischen den Blöcken!) und passen Sie ihn an:

```js
    /* 13 */ {
      titel: "Kurzer Titel",
      dimension: "PK",            // PK, AQ, FK oder WS
      situation: "Beschreibung der Situation …",
      antworten: [
        { text: "Antwort 1 …", punkte: 3 },
        { text: "Antwort 2 …", punkte: 2 },
        { text: "Antwort 3 …", punkte: 1 },
        { text: "Antwort 4 …", punkte: 0 }
      ],
      realitaet: "Text für die Infobox „So ist es wirklich bei uns“ …"
    }
```

Was sich automatisch anpasst: Anzahl im Fortschritt („Situation x von 13"), die Maximalpunkte je Dimension und der Prozentwert. Was Sie **selbst** anpassen müssen, wenn sich die Gesamtzahl der Szenarien oder Punkte ändert:
- `startText` (dort steht „12 kurze Situationen" und „ca. 10 Minuten"),
- `zeitMinuten` (Countdown),
- die Grenzen unter `stufen` (`niedrigBis`, `mittelBis`) und unter `fazit` (`ab`-Werte),
- diese README (Tabellen oben).

**Weitere Stellschrauben im Objekt `INHALT`**
- `texte` – alle festen Beschriftungen (Buttons, Hinweise, Überschriften),
- `dimensionen` – Namen und Rückmeldetexte je Stufe,
- `fazit` – die drei Fazittexte; `{BEREICHE}` wird automatisch durch die Dimensionsnamen ersetzt,
- Farben stehen ganz oben im `<style>`-Teil unter `:root`.

---

## 4. Öffnen und Verteilen

### Laptop (Windows / Mac)
`index.html` herunterladen und per **Doppelklick** öffnen. Läuft in Chrome, Edge, Firefox und Safari ohne Internet.

### Android-Tablet
Datei herunterladen, in der App „Dateien" antippen und mit **Chrome** öffnen. Falls Chrome nur den Quelltext anzeigt oder sich nicht anbietet: Variante GitHub Pages (unten) nutzen.

### iPad
1. Datei aus Stud.IP herunterladen (landet in der **Dateien**-App unter „Downloads").
2. In der Dateien-App antippen. Es öffnet sich eine **Vorschau** (Quick Look).
3. **Testen:** Auf „Starten" tippen. Startet der Countdown und erscheint Situation 1, funktioniert es.

**Wichtig:** In der Quick-Look-Vorschau der Dateien-App ist JavaScript in der Regel **deaktiviert** – die Seite wird angezeigt, die Buttons reagieren aber nicht. Das ist kein Fehler im Tool, sondern eine Einschränkung von iPadOS. Lokale Dateien lassen sich am iPad auch nicht zuverlässig in Safari öffnen. Die zuverlässige Lösung ist ein Link über GitHub Pages:

### Veröffentlichen über GitHub Pages (kostenlos, ca. 10 Minuten)

1. Auf <https://github.com> ein kostenloses Konto anlegen und anmelden.
2. Oben rechts auf **„+" → „New repository"**.
3. Name eingeben, z. B. `self-assessment`. **Public** auswählen (GitHub Pages ist im kostenlosen Konto nur für öffentliche Repositories verfügbar). Haken bei „Add a README file" setzen. **„Create repository"**.
4. Im Repository auf **„Add file" → „Upload files"**, die Datei `index.html` hineinziehen, unten **„Commit changes"**.
   (Der Dateiname muss genau `index.html` lauten.)
5. Oben im Repository auf **„Settings"**, links auf **„Pages"**.
6. Unter „Build and deployment" → **Source: „Deploy from a branch"**, **Branch: `main`**, Ordner **`/ (root)`** → **„Save"**.
7. 1–2 Minuten warten, Seite neu laden. Oben auf der Pages-Seite erscheint: „Your site is live at `https://<benutzername>.github.io/self-assessment/`".
8. Diesen Link auf dem iPad in Safari öffnen und testen. Den Link können Sie in Stud.IP posten oder als QR-Code (z. B. über die Kamera-/Teilen-Funktion des Browsers) verteilen.

**Änderungen später:** Im Repository auf `index.html` → Stift-Symbol (Bearbeiten) oder neue Version über „Add file" → „Upload files" hochladen → „Commit changes". Nach 1–2 Minuten ist die neue Version unter demselben Link online.

**Datenschutz:** Auch über GitHub Pages werden keine Antworten gespeichert oder übertragen – die Auswertung läuft vollständig im Browser der teilnehmenden Person. Beachten Sie nur, dass der Inhalt des Repositories (also die Datei mit allen Punkten) öffentlich einsehbar ist.

---

## 5. Getestet

- Keine Fehler in der Browser-Konsole.
- Jede Dimension hat genau 3 Szenarien und maximal 9 Punkte, gesamt 36.
- Stufengrenzen 3/4 und 6/7 sowie Fazitgrenzen 17/18 und 26/27 werden korrekt zugeordnet.
- Die Antwortreihenfolge wird gemischt; die Punkte bleiben der jeweiligen Antwort zugeordnet.
