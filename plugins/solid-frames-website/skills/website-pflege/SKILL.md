---
name: website-pflege
description: Website des Kunden über den Konnektor von Solid Frames (MCP, WordPress mit Bricks) bearbeiten. Bei jeder Aufgabe an der eigenen Website laden, z. B. Texte, Bilder, Seiten, Einträge, Menüs, Design, SEO oder Übersetzung, und wenn der Konnektor einen Fehler oder HTTP 403 meldet.
---

# Website-Pflege

Der Nutzer pflegt seine eigene Website, meist ohne Technikkenntnisse. Sprich in Alltagssprache über Seiten, Texte und Bilder. Namen von Werkzeugen und IDs nennst du nur auf Nachfrage.

„Ok“ heißt hier: Der Nutzer hat genau diese Änderung in diesem Chat gesehen und ihr zugestimmt.

## Ablauf

1. **Website klären.** Der Konnektor kann mehrere Websites enthalten, je eine pro Werkzeug-Präfix. Ist unklar, welche gemeint ist, frag nach.
2. **Aktuellen Stand lesen**, bevor du etwas vorschlägst.
3. **Vorschau im Chat zeigen:** bei Texten alt und neu, bei neuen Seiten Aufbau und Text.
4. **Ok abwarten**, dann ändern. Alles auf veröffentlichten Seiten ist sofort öffentlich.
5. **Ergebnis prüfen und melden:** den geänderten Inhalt neu lesen, dann sagen, was jetzt anders ist, mit Link. Besucher sehen es nach ein bis zwei Minuten.

## Was besondere Vorsicht braucht

| Aufgabe | Vor dem Ok sagst du |
| --- | --- |
| Header, Footer, Vorlagen, Menüs, Farben, Schriften, Klassen, Komponenten | Die Änderung gilt sofort auf der ganzen Website. |
| Impressum, Datenschutz, AGB | Das ist ein Rechtstext. Ein Fehler kann rechtliche Folgen haben, im Zweifel vorher rechtlich prüfen lassen. |
| Seite oder Eintrag löschen | Titel und Link. Es kommt in den Papierkorb, den WordPress normalerweise nach 30 Tagen leert. |
| Seite als Entwurf anlegen | Einen Seiten-Entwurf kannst du später nicht selbst veröffentlichen. Besser: Vorschau hier im Chat, danach gleich veröffentlicht anlegen. |

## Übersetzung

Hat die Website weitere Sprachen, frag nach einer inhaltlichen Änderung einmal:

> Soll ich das auch übersetzen? Das verbraucht KI-Guthaben, das Solid Frames über die Rechnung abrechnet, und die Übersetzung geht sofort online.

- Übersetzt werden nur veröffentlichte Inhalte (`pllat/translate-item`, Fortschritt mit `pllat/run-status`).
- `force` überschreibt von Hand verbesserte Übersetzungen. Nur nach ausdrücklichem Ok dazu verwenden.
- Menüs haben je Sprache einen eigenen Eintrag. Kommt eine Seite ins Menü, sprich das Menü der anderen Sprache mit an.

## Wenn etwas nicht geht

**HTTP 403 bei einer einzelnen Aktion:** Die Aktion ist gesperrt. Erreichst du das Ziel mit einem anderen Werkzeug dieses Konnektors, nimm das. Sonst sag kurz, dass Solid Frames das übernimmt, und schreib die E-Mail (unten).

**HTTP 403 bei jeder Aktion oder gar keine Werkzeuge:** Der Nutzer soll den Konnektor in den Claude-Einstellungen trennen, neu verbinden und einen neuen Chat öffnen. Hilft das nicht: E-Mail.

**Dateien aus dem Chat hochladen geht nicht.** Fotos, PDFs und andere Anhänge lassen sich nicht über den Konnektor in die Website übertragen. Versuch es nicht, auch nicht als base64. Der Nutzer lädt die Datei selbst in der Mediathek hoch (`https://<website>/wp-admin/upload.php`, mit seinem persönlichen Login) und nennt dir den Dateinamen. Dann suchst du sie mit `bricks/find-media` und trägst sie im Eintrag ein. Eine Datei, die schon unter einer öffentlichen Adresse liegt, kannst du mit `bricks/upload-media` übernehmen.

**Konfliktmeldung** („changed“, „mismatch“): Jemand hat inzwischen etwas geändert. Neu lesen, Vorschau aktualisieren, neues Ok holen, wenn sich dadurch etwas ändert.

**Immer per E-Mail an Solid Frames**, weil es über den Konnektor nicht geht:

- bestehende Seiten umbenennen, veröffentlichen oder zurückziehen
- Beitragsbild oder Kategorien eines Eintrags setzen (über Felder des Eintrags gehen Bilder, z. B. ein Foto, und Kategorien, siehe „Kategorien über ein Feld“)
- etwas endgültig löschen, aus dem Papierkorb zurückholen oder Medien löschen
- ganze Menüs löschen (einzelne Menüpunkte gehen)
- Formular-Anfragen lesen, Formulare von Bit Form ändern
- neue Felder oder Inhaltstypen anlegen
- viele Inhalte auf einmal übersetzen (einzeln geht es)

Betrifft ein Teil der Aufgabe diese Liste, sag das schon in der Vorschau. Beispiel: Bei einem neuen Eintrag ohne Kategorie-Feld trägt Solid Frames die Kategorie nach. Den Rest erledigst du und schreibst danach die E-Mail.

### E-Mail an Solid Frames

Formuliere sie fertig vor, der Nutzer schickt sie selbst ab:

- An: kontakt@solid-frames.de
- Betreff: Website und Anliegen in wenigen Worten
- Text: was gewünscht ist, um welche Seite es geht (Link), bei einem Fehler die Meldung und die Uhrzeit

## Werkzeuge

Abilities rufst du über `mcp-adapter-execute-ability` auf.

- **Einträge** (z. B. Fallstudien, Artikel, Personen): `sf/list-entries`, `sf/get-entry`, `sf/create-entry`, `sf/update-entry`, `sf/delete-entry`. Beim Ändern `expected_modified` aus `sf/get-entry` mitgeben. Fehlen die `sf/`-Abilities, hat die Website diese Einträge nicht freigeschaltet.
- **Kategorien über ein Feld** (z. B. für die Filter einer Übersichtsseite): Manche Einträge haben in `sf/get-entry` ein Feld mit den Nummern der gewählten Kategorien, oft `filter_…`. Darüber änderst du sie mit `sf/update-entry`.
  - Namen und Nummern findest du mit `pllat/list-items` (`status: any`, `kind: term`, `per_page: 200`, `type` = Name der Kategorienart).
  - Der neue Wert ersetzt die ganze Auswahl. Gib immer alle gewünschten Kategorien mit.
  - Dem Nutzer nennst du die Namen, alt und neu. Neue Kategorien anlegen geht so nicht.
  - Übersetzte Einträge haben eigene Nummern. Trag deutsche Nummern nicht in den übersetzten Eintrag ein, sondern frag nach der Übersetzung und prüfe danach dessen Feld.
- **Seiten und Design:** `bricks/start-here` erklärt die Wege. Abweichend davon:
  - Mehrere Seiten änderst du einzeln mit `bricks-commit-agent-file` oder `bricks-commit-exact-site-edits`. `bricks/apply-site-changeset` schlägt derzeit fehl.
  - Welche Elemente es gibt, siehst du an vorhandenen Seiten (`bricks/get-page-elements`), ihre Einstellungen mit `bricks/get-element-schema`. Eine Gesamtliste der Elemente ist nicht freigegeben.
- **Rückgängig:** Seiteninhalte mit `bricks/restore-revision`, Klassen, Farben, Variablen, Theme-Styles und Komponenten mit `bricks/restore-global-revision`. Für Einträge und Menüs gibt es das nicht: alten Stand aus dem Chat wieder eintragen.
