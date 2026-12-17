# Handschrift

Webseite, die getippten Text in meine Handschrift setzt und als echte GoodNotes-Tinte (`.goodnotes`) ausgibt –
gemacht fürs iPad: Text einfügen, Papier wählen (kariert, liniert schmal/groß · A4 oder GoodNotes-Format),
„In GoodNotes öffnen“.

- Läuft komplett im Browser, nichts wird hochgeladen.
- Die Buchstaben-Bibliothek und die Papiervorlagen liegen verschlüsselt in `daten.bin` (AES-GCM, PBKDF2) –
  ohne Passwort ist die Seite nutzlos.
- Stichpunkte: `- Punkt`, `* Punkt`, `1. Punkt`; zwei Leerzeichen davor = Unterpunkt.
- „Natürlich unregelmäßig“ (Anpassen → Schrift): Zeilen laufen leicht schräg, Wörter sitzen mal höher/tiefer,
  sind mal größer/kleiner, Wortabstände und Zeilenanfang schwanken – Stärke 25–200 %, gemessen an echten Mitschriften.
  Ausgeschaltet ist die Schrift genau so gleichmäßig wie vorher (gleicher Würfel = gleiche Seite).
- Zeilen: fester Zeilenschritt je Papier und Schriftgröße – entweder jede oder jede zweite Linie, nie gemischt.
  Stößt ein einzelnes Wort an die Zeile darüber, wird nur dieses Wort etwas kleiner oder zur Seite gesetzt.
- Umbruch: Zahl und Einheit („96 %“, „38 °C“), „S. 48“, „7. Juli“, „z. B.“ und Rechenzeichen („y ≤ 5“) bleiben
  zusammen; kein einzelnes kurzes Wort allein in der letzten Zeile eines Absatzes.
- Buchstaben vom alten Alphabet-Testblatt (`testblatt: true` in `daten.bin`) werden nur genommen, solange es für ein
  Zeichen keine andere Variante gibt – eigene trainierte Varianten ersetzen sie also. Der Trainer schlägt diese Zeichen
  bevorzugt vor.
- Zeichen ohne eigene Variante (°, …, ±, ≠, ×, →, ⇒) werden aus echten Strichen zusammengesetzt; <, ≤, ≈, π, griechische
  Buchstaben, Klammern, & usw. nach Vorlage mit runden Ecken und leicht gebogenen Linien gezeichnet.

Das GoodNotes-Dateiformat ist nicht offiziell dokumentiert. Der Writer folgt
[InkLift](https://github.com/yellowHatpro/InkLift) (MIT), das Einlesen der Proben
[parser-for-goodnotes](https://github.com/Kaih1825/parser-for-goodnotes) (MIT).

Nach Änderungen an JS oder CSS die Version `?v=…` in `index.html` und bei den Imports in `app.js` erhöhen –
GitHub Pages lässt Dateien 10 Minuten im Cache, sonst passt die neue Seite nicht zum alten Programm.
