# CRONDO Studio (PC)

[← Zurück zur Übersicht](../README.md)

CRONDO Studio richtet das Display ein: Firmware aufspielen, Fahrzeugprofil wählen, Theme setzen, Logs sichern. Die Setup-Datei liegt unter **Releases**; den Link findest du auch auf crondo.app.

## Versionen

| Version | Plattform | Datum |
|---|---|---|
| 0.4.0-alpha.19 | Windows 10/11, 64 Bit | 2026-12-31 |
| 0.4.0-alpha.18 | Windows 10/11, 64 Bit | 2026-12-01 |
| 0.4.0-alpha.17 | Windows 10/11, 64 Bit | 2026-12-01 |
| 0.4.0-alpha.16 | Windows 10/11, 64 Bit | 2026-11-21 |
| 0.4.0-alpha.14 | Windows 10/11, 64 Bit | 2026-11-15 |

Ältere Versionen bleiben verfügbar – der Rückweg ist derselbe wie beim Update, nur mit der älteren Datei.

## Installation (Windows)

1. Setup starten. Windows meldet **„unbekannter Herausgeber“** – die Datei ist nicht signiert, das ist in der Alpha so vorgesehen. Über „Weitere Informationen“ → „Trotzdem ausführen“ installieren.
2. Administratorrechte sind nicht nötig.
3. Lizenzhinweise zu allen Fremdprogrammen findest du nach der Installation im Startmenü unter **„Lizenzhinweise“**.

## Was Studio kann

Erstinstallation des Displays, Fahrzeug und Profil wählen, Firmware aufspielen und auf eine ältere Version zurück, Themes einspielen, Seiten und Akzentfarbe setzen, Logs ansehen und ein Support-Paket für die Fehlersuche erstellen.

## Changelog

| Version | Datum | Inhalt |
|---|---|---|
| 0.4.0-alpha.19 | 2026-12-31 | Setup-Datei trägt jetzt den Studio-Namen (war nach der Versionstrennung falsch benannt). Theme-Vorschauen für die vier neuen Prism-Themes nachgezogen – alle 15 Iris- und 15 Prism-Themes haben Vorschauen. Fehlerbehebungen aus dem Code-Review. |
| 0.4.0-alpha.18 | 2026-12-01 | Einrichtungs-Text nennt keinen Startlogo-Schalter mehr (das Logo ist fest eingebaut). Themes werden mit ihrer Kennung ohne Gerätepräfix aufgespielt. Studio zählt seine Version jetzt unabhängig von der Firmware. |
| 0.4.0-alpha.17 | 2026-12-01 | **Alle 30 Theme-Pakete im Setup** (15 Themes je Gerät, Katalogstand 01.12.). Theme-Aufspielen prüft Signatur und Paketstruktur; freie Themes (Minimal, Classic, All-out) brauchen keine Lizenz. Portsperre unter Windows meldet wieder PID und Zweck statt „ein anderes Programm". |
| 0.4.0-alpha.16 | 2026-11-21 | Geführter Rundgang beim ersten Start, Board wird erkannt und bestätigt statt geraten, Suche im Profilbestand mit Trefferliste, Themen-Vorschau für alle Pakete, freie Themes ohne Lizenz, Windows-Setup über NSIS (löst Inno ab), Admin-Reiter wieder im Mac-Paket, abgelehnte Befehle trennen die Verbindung nicht mehr. Weiterhin unsigniert. |
| 0.4.0-alpha.14 | 2026-11-15 | Erstes Windows-Paket: Installation ohne Administratorrechte, Lizenzhinweise im Startmenü. Die Datei ist nicht signiert, Windows fragt beim ersten Start einmal nach. Version gleichauf mit der Firmware. |

## Noch nicht verfügbar

Ein Paket für macOS und Linux.
