# Video Online Meeting Software

Videomeetings direkt im Browser, geplant aus dem Outlook-Kalender.
Dieses Repository stellt das **Outlook-Add-In „OnlineMeeting“** für Windows zum Download bereit.

## Download

**[Setup.exe herunterladen](../../releases/latest/download/Setup.exe)** (digital signiert, Herausgeber: Helmut Fahr)

## Voraussetzungen

- Windows mit klassischem Outlook 2016, 2019, 2021, 2024 oder Microsoft 365 (32 oder 64 Bit, auch mit IMAP/POP-Konten)
- **Nicht** unterstützt: das „neue Outlook“, Outlook im Web und Outlook für Mac
- Ein persönlicher Zugangsschlüssel (beginnt mit `w365u_`)
- Administratorrechte sind nicht erforderlich

## Installation

1. Outlook vollständig beenden.
2. `Setup.exe` herunterladen und doppelklicken. Zeigt Windows eine SmartScreen-Meldung, prüfen Sie, dass als Herausgeber **Helmut Fahr** angezeigt wird.
3. Die Meldung „OnlineMeeting wurde installiert“ bestätigen und Outlook starten.

## Einrichtung

1. In Outlook einen neuen Termin öffnen. Im Reiter **Termin** finden Sie den Bereich **Online Meeting**.
2. Auf **Lizenz Setup** klicken und den Zugangsschlüssel eingeben. Sie erhalten ihn nach dem Kauf oder von Ihrem Administrator.

Der Schlüssel wird verschlüsselt in Ihrem Windows-Benutzerprofil gespeichert. Jeder Schlüssel ist für eine Organisatorin oder einen Organisator bestimmt, bitte geben Sie ihn nicht weiter.

## Bedienung

| Knopf | Funktion |
|---|---|
| **Meeting erstellen** | Legt einen Meetingraum an und trägt die Teilnahmedaten in die Einladung ein |
| **Aktualisieren** | Übernimmt Änderungen an Titel, Beginn und Dauer |
| **Meeting löschen** | Löscht den Meetingraum und entfernt den Einladungstext |
| **Organisator E-Mail** | Bereitet eine E-Mail mit Organisator-Link und Passwort vor (wird nicht automatisch gesendet) |
| **Lizenz Setup** | Zugangsschlüssel eingeben oder ändern |

Typischer Ablauf: Termin anlegen, **Meeting erstellen**, Teilnehmende eintragen, Einladung senden.

Teilnehmende brauchen keine Installation. Sie öffnen den Link aus der Einladung im Browser.

## Deinstallation

Windows-Einstellungen → Apps → „OnlineMeeting (Outlook-Add-In)“ oder `Setup.exe /uninstall`.

## Hilfe bei Problemen

- **Der Bereich „Online Meeting“ fehlt:** Outlook ganz beenden (auch im Infobereich neben der Uhr), `Setup.exe` erneut ausführen und Outlook neu starten.
- **Der Schlüssel wird abgelehnt:** Schlüssel über **Lizenz Setup** neu eingeben und auf vollständiges Kopieren achten. Prüfen Sie auch, ob die Lizenz noch gültig ist.
