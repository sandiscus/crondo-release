# Firmware-Pakete

[← Zurück zur Übersicht](../README.md)

Hier liegen die Firmware-Pakete für beide Displays – **Iris** (rund, 1,46″) und **Prism** (eckig, 2,8″) –, jeweils für jede Version eine Datei.

## Welche Version für mein Gerät?

| Version | Iris | Prism | Datum |
|---|---|---|---|
| 0.4.0-alpha.19 | ✓ | ✓ | 2026-12-31 |
| 0.4.0-alpha.18 | ✓ | – | 2026-12-01 |
| 0.4.0-alpha.17 | ✓ | ✓ | 2026-12-01 |
| 0.4.0-alpha.16 | ✓ | – | 2026-11-16 |
| 0.4.0-alpha.14 | ✓ | ✓ | 2026-11-13 |
| 0.4.0-alpha.13 | ✓ | ✓ | 2026-11-12 |
| 0.4.0-alpha.12 | ✓ | – | 2026-11-11 |
| 0.4.0-alpha.11 | ✓ | ✓ | 2026-11-10 |
| 0.4.0-alpha.10 | ✓ | ✓ | 2026-11-10 |

Nimm die neueste Version, die für dein Gerät angeboten wird.

## Aufspielen

1. Display mit dem Datenkabel an den PC, CRONDO Studio starten.
2. Reiter **Firmware**, die passende Datei wählen, aufspielen. Das Gerät startet danach neu.
3. Während des Aufspielens nicht trennen. Bricht es ab, bleibt das Gerät im bisherigen Stand und Studio meldet den Fehler.

Eine Datei für das falsche Gerät wird abgelehnt – du kannst dabei nichts kaputt machen.

## Zurück auf eine ältere Version

Gleicher Weg wie beim Update, nur die ältere Version wählen. Deine Profile und Einstellungen bleiben erhalten.

## Changelog

| Version | Datum | Inhalt |
|---|---|---|
| 0.4.0-alpha.19 | 2026-12-31 | Sammelt alles seit alpha.18: **Themes** lassen sich schneller aufspielen (die Platzprüfung läuft einmal statt nach jedem gelöschten Paket, geschrieben wird in kleineren Häppchen), und die Schriften eines Themes liegen jetzt im PSRAM – rund 200 kB mehr freier Speicher, kein Absturz mehr bei großen Themes. Wird das gerade aktive Theme gelöscht, startet das Display neu. **OBD:** Die langsamen Abfragen richten sich nach der Seite, die du gerade siehst (Zeiten, Kraftstoff) – beim Blättern muss das Display nicht mehr auf alle Werte warten. Iris und Prism teilen sich jetzt denselben Oberflächen-Code und verhalten sich damit gleich. Läuft auf Iris und Prism. |
| 0.4.0-alpha.18 | 2026-12-01 | Ruhigere Kilometeranzeige nach einem Aussetzer: Fällt der Stecker oder die OBD-Abfrage kurz aus, geht das Display nicht mehr dauerhaft auf langsame Einzelabfragen zurück, sondern versucht die schnelle Abfrage jede Minute erneut. Die Meldung „Zündung aus“ kommt später und nur, wenn wirklich kein Wert mehr kommt – kurzzeitige Lücken lösen sie nicht mehr aus. **Nur Iris.** |
| 0.4.0-alpha.17 | 2026-12-01 | Sammelt alles seit alpha.16: Das G-Meter steht beim Start ruhig bei null und springt nicht mehr, die Zeiten-Seite zeigt einen km/h-Ring und lädt die Fahrwerte in vier Schritten, ein Absturz bei den Themes **All-out** und **Minimal** ist behoben. Auf dem PC meldet das Aufspielen einen belegten USB-Anschluss klar, statt mittendrin abzubrechen. Dazu vier neue Iris-Themes (Hatchback, Waves, Autobahn, Muscle) – Iris hat damit 15 Looks, Prism zieht nach. Läuft auf Iris und Prism. |
| 0.4.0-alpha.16 | 2026-11-16 | Nur die Versionsnummer, keine Funktionsänderung. |
| 0.4.0-alpha.14 | 2026-11-13 | Behebt blockierte Theme-Übertragungen: abgebrochene Übertragungen hinterließen Reste, die danach jedes Aufspielen scheitern ließen. Reste werden jetzt automatisch entfernt, freier Platz wird angezeigt, und Studio prüft die Größe vor dem Senden. |
| 0.4.0-alpha.13 | 2026-11-12 | Theme-Übertragung wieder schnell: nach einer Umstellung brauchte ein großes Theme rund drei Minuten, jetzt geht es in Sekunden. |
| 0.4.0-alpha.12 | 2026-11-11 | Bunny-Gesichter folgen den Drehzahlbereichen: müde im unteren Bereich, neugierig in der Mitte, erschrocken kurz vor der roten Linie. |
| 0.4.0-alpha.11 | 2026-11-10 | Themes werden geprüft, bevor das Display sie annimmt. Dazu eine Sperre, damit nicht zwei Programme gleichzeitig auf dasselbe Gerät zugreifen. |
| 0.4.0-alpha.10 | 2026-11-10 | Themes kommen als eigenes Paket statt fest in der Firmware: weniger Speicherbedarf, Themes lassen sich einzeln nachinstallieren und austauschen. |
