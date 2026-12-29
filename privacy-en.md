---
title: AI.exists Privacy Policy
---


Last updated: 30 December 2026

## Summary

**The AI.exists app does not send information about you to the developer.**
The only thing that reaches the developer is email you send yourself (see "Contacting us by email" below).

The AI's conversation, voice and motion are made on your smartphone or PC.
What you type, the AI's replies, the sound from your microphone, an imported voice, the AI's memory and your settings
are not sent to anyone, including the developer
(except for "Web search"; see "Web search" below).
There is no account to create.

**The app sends data off your device in only three cases.** None of it reaches the developer.

1. **Smartphone**: when the app receives its AI model files from Google Play, Google's mechanism
   sends device information and the app version to Google (see "Smartphone" below).
2. **Web search** (smartphone and PC): when "Web search" is on (it is on by default), the app sends the words the AI looks up and the titles of the articles it reads to Wikipedia (see "Web search" below).
3. **Moving the AI between devices**: the app communicates only with your own device on the same Wi-Fi (see "Moving the AI between devices" below).

Google Play and Steam, which deliver the app, handle your data under their own terms.

## What the developer does not collect

The app does not send any of the following to the developer (this does not cover what you write in an email yourself):

- Name, email address, phone number, or any contact details
- Location
- Device identifiers or advertising identifiers
- Usage analytics or crash reports
- What you type, or the AI's replies
- The sound from your microphone, or an imported voice

## What stays on your device

The app works with the following, and **none of it leaves your device** (except the words and article titles the AI looks up in "Web search").

| What | Where | Why |
|---|---|---|
| What you type and the AI's replies | Inside the app | To make a reply and show it on screen |
| The AI's name, personality and memory | Smartphone: app storage / PC: the storage folder (see below) | So that the AI remembers its time with you |
| An imported voice (voice data) and its consent record | Inside the app | To make the AI's voice sound closer to it, and to keep a record that you agreed to the import |
| Settings | Smartphone: app storage / PC: the storage folder (see below) | To determine behaviour |
| AI model files (language, voice, motion) | Smartphone: app storage / PC: the data folder placed with the app | To make replies, voice and motion on the device |

## Microphone and camera

- **Microphone**: it opens only while you have pressed the microphone button (it is off every time the app starts).
  A component on the device turns the sound into text. The sound is not sent off the device.
- **Camera** (smartphone only): it opens only to read the QR code on the other device's screen when you move the AI between devices.
- **Watching the screen** (PC only): the window or rectangle you choose is shown to the AI on the device. The picture is not sent off the device.

## Smartphone (Android)

The app **has the permission to connect to the internet (INTERNET).** It is there for moving the AI between devices and for "Web search".

- Moving the AI: the app connects only to addresses inside your home network (for example, the same Wi-Fi) and refuses a move connection to any other address.
- Web search: the app connects only over an encrypted connection (https) to sites whose names match the "sites allowed for search" list in the settings screen,
  and refuses a search connection to any other address (see "Web search" below).

The app blocks its screen from loading anything from outside sites.
Conversation, voice and motion are all made on the device.

The app also has these permissions: microphone and camera (above), notifications (to show a notice while the AI is running in the background),
and keeping its periodic work after the device restarts.

**The AI model files are received from Google Play after installation.**
Google Play performs the download. The app asks for it, and receives its progress,
through Google's Play Asset Delivery mechanism. According to Google, this mechanism
sends **device information and the app version** to Google in order to deliver the
right files. Google states that this data is encrypted, is not transferred to third
parties, and is deleted after a fixed retention period
([Google's description](https://developer.android.com/guide/playcore/asset-delivery)).
For how Google handles data, see [Google's privacy policy](https://policies.google.com/privacy).

**Android backup**: when backup is turned on for your device, only the settings
(picture quality, volume, appearance, whether the AI talks to you first, and the like) are included in Android's backup
(backup to your Google account, and transfer from device to device). The AI's name, personality, memory and voice are not included.

## PC (Windows)

The PC version is distributed through Steam. Steam handles the download and updates,
and that handling is governed by
[Valve's privacy policy](https://store.steampowered.com/privacy_agreement/).

- The AI that writes the replies runs as a separate program on the same PC. The app
  connects to it **only within the PC (127.0.0.1)**, and it cannot be reached from outside.
- The app blocks outgoing connections (http, https, ws, wss) from its screen.
  Only two things go out, both made by the app's main part: "Web search" (below) and moving the AI between devices (below).
- Settings and other data are stored by default in a folder under `%APPDATA%`. You can
  change this in the "保存先" (storage location) section of the settings screen. A small file that
  remembers the storage location is also kept under `%APPDATA%`.

## Web search

The AI looks up what it became curious about (smartphone and PC). You can turn it off with the "Web search" switch in the settings screen (it is on by default).
On a smartphone, the AI looks things up only while you are not talking with it, and stops reading when a conversation starts.

- **What is sent**: the words the AI wrote to look up, and the title of the article to read. The AI chooses the words from what it became curious about after a conversation,
  so a topic of the conversation may show in them. Your name, email address and what you typed are not sent as they are.
- **Where it is sent**: by default, ja.wikipedia.org when the screen is in Japanese and en.wikipedia.org when it is in English. The app does not send anything to a site that is not on the "sites allowed for search" list in the settings screen. You can change the list.
- **What the destination receives**: your smartphone's or PC's IP address as the other end of the connection, and the app's name, version and support page URL (the User-Agent).
  The destination handles them under the [Wikimedia Foundation Privacy Policy](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy).
- **When it is off**: no search connection is made. The history of what was looked up can be seen and deleted in the settings screen.

## Moving the AI between devices

When you move the AI to another device, the two devices communicate directly on the same Wi-Fi (a PC uses TCP and, to find the other device again, a UDP broadcast; a smartphone uses TCP).
The content of the connection is encrypted with a key made for that one connection. The app connects only to addresses inside your home network (for example, the same Wi-Fi) and to no others.
What is moved never reaches the developer or any third party's device.
For 24 hours after a move, an AI cache remains on the source device.

## The AI voice

The AI's voice is synthetic speech generated by AI. The app's settings screen
says so as well.
If you import your own voice, or a voice whose owner has given you permission, it is handled as described in Article 5 of the [Terms of Use](terms-en.html).
The imported voice and its consent record are stored only on your device, and you can delete them in the settings.

<a id="mail"></a>
## Contacting us by email

Email sent to [support@existlab.net](mailto:support@existlab.net) reaches the developer. It is not made public.

- **What we receive**: your email address, the subject, the message and any files you attach.
- **What it is used for**: only to answer you and to fix problems and things that are hard to use.
- **Where it passes through**: Cloudflare forwards the email to the developer's inbox. Cloudflare keeps a record of the sender, the subject and whether it was forwarded for a limited time.
- **How long it is kept**: the developer deletes it from the inbox one year after the matter is closed. To have it deleted sooner, email us from the same address.

## Sharing with third parties

The developer shares nothing with third parties. The app contains no third-party analytics or advertising.
The only parties at the other end of a connection that leaves your device are the ones described above: Google Play (receiving the model files on a smartphone) and Wikipedia (Web search).
Email you send passes through Cloudflare, which forwards it, and the company that hosts the developer's inbox.

## Deleting your data

- **Smartphone**: Deleting the app removes the settings, the AI's memory and the model files in app storage
  from the device.
- **PC**: The storage folder is outside the app's folder. To remove your data, delete that
  folder. The current storage location is shown in the "保存先" (storage location) section of the settings
  screen.
- **An imported voice**: you can delete it in the app's settings. Deleting it also deletes its consent record.
- **Web search history**: you can delete it in the settings screen.

## Changes

If this policy changes, the date at the top of this page will be updated.

## Contact

- Email: [support@existlab.net](mailto:support@existlab.net)
