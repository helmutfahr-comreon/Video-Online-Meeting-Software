# Video Online Meeting Software

[Deutsche Fassung](README.md)

Video meetings right in your browser, scheduled from your Outlook calendar.
This repository provides the Outlook add-ins for download.

## Brochure

- [Brochure (English, PDF)](../../releases/latest/download/Brochure-english.pdf)
- [Broschüre (German, PDF)](../../releases/latest/download/Videomeetings-direkt-im-Browser.pdf)

## Buy a license

**[Buy an access key at Digistore24](https://www.digistore24.com/product/799164)**

## Try the demo (no license)

Demo key: `w365u_demo-online-meeting`

- **15 minutes** per meeting, counting the time organizer and participant are in the room together
- **5 days** from the first meeting
- **Classic Outlook:** install the add-in and open **Lizenz Setup**. If no key is stored yet, the demo key is already filled in: click **OK**.
- **New Outlook:** choose **Try the demo** in the side panel
- A demo room can only be changed or deleted from the internet connection it was created on. The demo key is shared by everyone, so do not use the demo for confidential conversations.

## Download

| Your Outlook | File |
|---|---|
| **Classic Outlook** for Windows (German user interface) | [OnlineMeeting-Setup.exe](../../releases/latest/download/OnlineMeeting-Setup.exe) (digitally signed, publisher: Helmut Fahr) |
| **New Outlook** and Outlook on the web | [OnlineMeeting-manifest.xml](../../releases/latest/download/OnlineMeeting-manifest.xml) |
| Both, with instructions | [OnlineMeeting.zip](../../releases/latest/download/OnlineMeeting.zip) |

Both variants require a personal access key (it starts with `w365u_`). Participants do not need to install anything.

## Optional: other calendars

Additional add-ins are available for these calendars. They are not part of the downloads and are available on [request](https://www.fahr.it/impressum/).

| Add-in | What it does | Note |
|---|---|---|
| **Roundcube calendar** (optional) | Create, update and delete a meeting room right in the event dialog | Installed by the mail server administrator |
| **Google Calendar** (optional) | Create a meeting room via “Add video conferencing” | Set up per user account |

The access key is the same as for Outlook.

# Classic Outlook (OnlineMeeting-Setup.exe)

The installer and the add-in are in German.

## Requirements

- Windows with classic Outlook 2016, 2019, 2021, 2024 or Microsoft 365 (32 or 64 bit, IMAP/POP accounts included)
- For the “new Outlook” and Outlook on the web, use the manifest file instead (see below)
- A personal access key (starts with `w365u_`)
- No administrator rights required

## Installation

1. Close Outlook completely.
2. Download `OnlineMeeting-Setup.exe` and double-click it. If Windows shows a SmartScreen message, check that the publisher is **Helmut Fahr**.
3. Confirm the message “OnlineMeeting wurde installiert” (OnlineMeeting has been installed) and start Outlook.

## Setup

1. Open a new appointment in Outlook. The **Termin** (Appointment) tab contains the **Online Meeting** group.
2. Click **Lizenz Setup** and enter your access key. You receive it after [buying at Digistore24](https://www.digistore24.com/product/799164) or from your administrator.

The key is stored encrypted in your Windows user profile. Each key is intended for one organizer; please do not share it.

## Buttons

| Button | Function |
|---|---|
| **Meeting erstellen** (create) | Creates a meeting room and adds the joining details to the invitation |
| **Aktualisieren** (update) | Applies changes to title, start and duration |
| **Meeting löschen** (delete) | Deletes the meeting room and removes the invitation text |
| **Organisator E-Mail** (organizer email) | Prepares an email with the organizer link and password (not sent automatically) |
| **Lizenz Setup** (license setup) | Enter or change the access key |

Typical workflow: create the appointment, click **Meeting erstellen**, add participants, send the invitation.

Participants open the link from the invitation in their browser.

## Uninstall

Windows Settings → Apps → “OnlineMeeting (Outlook-Add-In)” or `OnlineMeeting-Setup.exe /uninstall`.

## Troubleshooting

- **The “Online Meeting” group is missing:** close Outlook completely (including the icon next to the clock), run `OnlineMeeting-Setup.exe` again and restart Outlook.
- **The key is rejected:** enter it again via **Lizenz Setup** and make sure you copied all of it. Also check that the license is still valid.

# New Outlook and Outlook on the web (OnlineMeeting-manifest.xml)

## Requirements

- New Outlook for Windows or Outlook on the web
- A mailbox at Microsoft 365, Exchange or Outlook.com (pure IMAP/POP accounts do not support add-ins)
- In company accounts the administrator may have blocked custom add-ins

## Installation

1. Download `OnlineMeeting-manifest.xml` (save it, do not open it).
2. Open <https://aka.ms/olksideload> in your browser and sign in with your mailbox account.
3. **My add-ins** → **Custom Addins** → **Add a custom add-in** → **Add from File**.
4. Select `OnlineMeeting-manifest.xml` and confirm the installation.
5. Reload or restart Outlook.

## Setup and use

1. Open a new appointment, enter a subject and click the **Meetingraum** (meeting room) button in the **Online-Meeting** group. The side panel opens on the right.
2. The first time, enter your access key and save it. It is stored in your mailbox.
3. **Create meeting room** creates the room and adds the joining details to the appointment.
4. The side panel shows the organizer link and password. Do not pass these on to participants.
5. **Update room** applies changes, **Delete room** removes the room and the invitation text.

The side panel appears in English if Outlook is set to English.

## Remove

At <https://aka.ms/olksideload> → **My add-ins**, choose **Remove** for the **Online-Meeting** entry.
