# Video Online Meeting Software

[English version](README-english.md)

Videomeetings direkt im Browser, geplant aus dem Outlook-Kalender.
Dieses Repository stellt die Outlook-Add-Ins zum Download bereit.

## Broschüre

- [Broschüre (Deutsch, PDF)](../../releases/latest/download/Videomeetings-direkt-im-Browser.pdf)
- [Brochure (English, PDF)](../../releases/latest/download/Brochure-english.pdf)

## Lizenz kaufen

**[Zugangsschlüssel bei Digistore24 kaufen](https://www.digistore24.com/product/799164)**

## Demo testen (ohne Lizenz)

Demo-Schlüssel: `w365u_demo-online-meeting`

- **15 Minuten** je Meeting, gezählt wird die Zeit, in der Organisator und Teilnehmer gemeinsam im Raum sind
- **5 Tage** ab dem ersten Meeting
- **Klassisches Outlook:** Add-In installieren und **Lizenz Setup** öffnen. Ist noch kein Schlüssel gespeichert, ist der Demo-Schlüssel bereits eingetragen: **OK** klicken.
- **Neues Outlook:** in der Seitenleiste **Demo testen** wählen
- Ein Demo-Raum kann nur über den Internetanschluss geändert oder gelöscht werden, über den er angelegt wurde. Den Demo-Schlüssel benutzen alle gemeinsam, verwenden Sie die Demo deshalb nicht für vertrauliche Gespräche.

## Download

| Ihr Outlook | Datei |
|---|---|
| **Klassisches Outlook** für Windows | [OnlineMeeting-Setup.exe](../../releases/latest/download/OnlineMeeting-Setup.exe) (digital signiert, Herausgeber: Helmut Fahr) |
| **Neues Outlook** und Outlook im Web | [OnlineMeeting-manifest.xml](../../releases/latest/download/OnlineMeeting-manifest.xml) |
| Beides mit Anleitung | [OnlineMeeting.zip](../../releases/latest/download/OnlineMeeting.zip) |

Für beide Varianten brauchen Sie einen persönlichen Zugangsschlüssel (beginnt mit `w365u_`). Teilnehmende brauchen keine Installation.

## Optional: weitere Kalender

Für diese Kalender gibt es zusätzliche Add-Ins. Sie sind nicht in den Downloads enthalten und auf [Anfrage](https://www.fahr.it/impressum/) erhältlich.

| Add-In | Funktion | Hinweis |
|---|---|---|
| **Roundcube-Kalender** (optional) | Meetingraum direkt im Termin-Dialog anlegen, aktualisieren und löschen | Installation durch den Administrator des Mailservers |
| **Google Kalender** (optional) | Meetingraum über „Videokonferenz hinzufügen“ anlegen | Einrichtung je Benutzerkonto |

Der Zugangsschlüssel ist derselbe wie für Outlook.

# Klassisches Outlook (OnlineMeeting-Setup.exe)

## Voraussetzungen

- Windows mit klassischem Outlook 2016, 2019, 2021, 2024 oder Microsoft 365 (32 oder 64 Bit, auch mit IMAP/POP-Konten)
- Für das „neue Outlook“ und Outlook im Web verwenden Sie stattdessen die Manifest-Datei (siehe unten)
- Ein persönlicher Zugangsschlüssel (beginnt mit `w365u_`)
- Administratorrechte sind nicht erforderlich

## Installation

1. Outlook vollständig beenden.
2. `OnlineMeeting-Setup.exe` herunterladen und doppelklicken. Zeigt Windows eine SmartScreen-Meldung, prüfen Sie, dass als Herausgeber **Helmut Fahr** angezeigt wird.
3. Die Meldung „OnlineMeeting wurde installiert“ bestätigen und Outlook starten.

## Einrichtung

1. In Outlook einen neuen Termin öffnen. Im Reiter **Termin** finden Sie den Bereich **Online Meeting**.
2. Auf **Lizenz Setup** klicken und den Zugangsschlüssel eingeben. Sie erhalten ihn nach dem [Kauf bei Digistore24](https://www.digistore24.com/product/799164) oder von Ihrem Administrator.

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

Windows-Einstellungen → Apps → „OnlineMeeting (Outlook-Add-In)“ oder `OnlineMeeting-Setup.exe /uninstall`.

## Hilfe bei Problemen

- **Der Bereich „Online Meeting“ fehlt:** Outlook ganz beenden (auch im Infobereich neben der Uhr), `OnlineMeeting-Setup.exe` erneut ausführen und Outlook neu starten.
- **Der Schlüssel wird abgelehnt:** Schlüssel über **Lizenz Setup** neu eingeben und auf vollständiges Kopieren achten. Prüfen Sie auch, ob die Lizenz noch gültig ist.

# Neues Outlook und Outlook im Web (OnlineMeeting-manifest.xml)

## Voraussetzungen

- Neues Outlook für Windows oder Outlook im Web
- Ein Postfach bei Microsoft 365, Exchange oder Outlook.com (reine IMAP/POP-Konten unterstützen keine Add-Ins)
- In Firmenkonten kann der Administrator eigene Add-Ins gesperrt haben

## Installation

1. `OnlineMeeting-manifest.xml` herunterladen (nicht öffnen, nur speichern).
2. Im Browser <https://aka.ms/olksideload> öffnen und mit Ihrem Postfach-Konto anmelden.
3. **Meine Add-Ins** → **Benutzerdefinierte Add-Ins** → **Benutzerdefiniertes Add-In hinzufügen** → **Aus Datei hinzufügen**.
4. Die Datei `OnlineMeeting-manifest.xml` auswählen und die Installation bestätigen.
5. Outlook neu laden bzw. neu starten.

## Einrichtung und Bedienung

1. Einen neuen Termin öffnen, einen Betreff eingeben und den Knopf **Meetingraum** (Gruppe **Online-Meeting**) anklicken. Rechts öffnet sich die Seitenleiste.
2. Beim ersten Mal den Zugangsschlüssel eingeben und **Speichern**. Er wird in Ihrem Postfach gespeichert.
3. **Meetingraum erstellen** legt den Raum an und trägt die Teilnahmedaten in den Termin ein.
4. Die Seitenleiste zeigt Link und Passwort für die Organisation. Geben Sie diese nicht an Teilnehmende weiter.
5. **Raum aktualisieren** übernimmt Änderungen, **Raum löschen** entfernt Raum und Einladungstext.

## Entfernen

Unter <https://aka.ms/olksideload> → **Meine Add-Ins** beim Eintrag **Online-Meeting** auf **Entfernen**.
