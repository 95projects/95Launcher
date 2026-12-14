# 95Launcher

A Windows 95-style home screen launcher for Android.
Built from scratch: custom drawn views, one activity, no Material/Compose.

Ein Android-Launcher (Startbildschirm) im Stil von Windows 95.
Komplett selbst gebaut: eigene gezeichnete Oberfläche, eine Activity, kein Material/Compose.

> Not affiliated with, endorsed by, or connected to Microsoft.
> "Windows" is a trademark of Microsoft Corporation.
>
> Steht in keiner Verbindung zu Microsoft und wird nicht von Microsoft unterstützt.
> „Windows“ ist eine Marke der Microsoft Corporation.

<p>
  <img src="screenshots/desktop.png" width="250" alt="Desktop with Start menu / Desktop mit Startmenü">
  <img src="screenshots/welcome.png" width="250" alt="Welcome window, language selection / Willkommensfenster, Sprachauswahl">
  <img src="screenshots/explorer.png" width="250" alt="Explorer / Arbeitsplatz">
</p>

## Features / Funktionen

- Windows 95-style desktop, taskbar and Start menu
- Explorer (file browser) with "Open with…"
- Paint, Editor and Calculator
- Control Panel (date/time, display, sound, system)
- Recycle Bin
- Program folders and folder shortcuts on the desktop
- Portrait and landscape layouts
- German and English (selectable at first start and under Control Panel → Language)

---

- Desktop, Taskleiste und Startmenü im Stil von Windows 95
- Arbeitsplatz (Dateimanager) mit „Öffnen mit…“
- Paint, Editor und Rechner
- Systemsteuerung (Datum/Uhrzeit, Anzeige, Sound, System)
- Papierkorb
- Programm-Ordner und Ordner-Verknüpfungen auf dem Desktop
- Hoch- und Querformat
- Deutsch und Englisch (wählbar beim ersten Start und unter Systemsteuerung → Sprache)

## Requirements / Voraussetzungen

Android 8.0 (API 26) or newer.

Android 8.0 (API 26) oder neuer.

## Permissions / Berechtigungen

| Permission | Why |
|---|---|
| Query all packages | List installed apps for the desktop and Start menu |
| All files access / Read storage | Explorer and Paint can open and save files |
| Request delete packages | Uninstall apps from the launcher (Android asks for confirmation) |
| Accessibility service (optional) | Opens Android's power-off menu from the Start menu. Not used for anything else |
| Write secure settings (optional) | Only if granted manually via ADB; not required |

95Launcher has **no internet permission**. It does not collect or send any data.
Android's own backup (to the user's Google account) is allowed.
All permissions are asked for when needed. You can refuse them; only the related
function will then not work.

---

| Berechtigung | Wofür |
|---|---|
| Alle Pakete abfragen | Installierte Apps für Desktop und Startmenü auflisten |
| Zugriff auf alle Dateien / Speicher lesen | Arbeitsplatz und Paint können Dateien öffnen und speichern |
| Deinstallation anfragen | Apps aus dem Launcher heraus deinstallieren (Android fragt nach) |
| Bedienungshilfe-Dienst (optional) | Öffnet das Ausschalt-Menü von Android über das Startmenü. Wird für nichts anderes genutzt |
| Sichere Einstellungen schreiben (optional) | Nur wenn per ADB von Hand erteilt; nicht nötig |

95Launcher hat **keine Internet-Berechtigung**. Er sammelt und sendet keine Daten.
Die Android-eigene Sicherung (ins Google-Konto des Nutzers) ist erlaubt.
Berechtigungen werden erst abgefragt, wenn sie gebraucht werden. Du kannst sie
ablehnen; dann funktioniert nur die jeweilige Funktion nicht.

## Installation

1. Download `95Launcher.apk` from the [latest release](../../releases/latest).
2. Open the file on your device. Android may ask you to allow installing apps
   from this source (browser or file manager) — allow it.
3. Press the Home button and choose **95Launcher**.
   To keep it, select "Always" or set it under
   *Settings → Apps → Default apps → Home app*.

To go back to your old launcher, choose it again under *Default apps → Home app*,
or uninstall 95Launcher.
On some devices (e.g. Xiaomi, Samsung) you may also need to allow autostart
and turn off battery optimization for 95Launcher.

**Warnings or blocked installation?** (Play Protect, Samsung Auto Blocker,
"unverified developer") → see [INSTALL.md](INSTALL.md).

---

1. `95Launcher.apk` aus dem [neuesten Release](../../releases/latest) herunterladen.
2. Die Datei auf dem Gerät öffnen. Android fragt eventuell, ob Apps aus dieser
   Quelle (Browser oder Dateimanager) installiert werden dürfen — erlauben.
3. Home-Taste drücken und **95Launcher** wählen.
   Damit er bleibt, „Immer“ wählen oder unter
   *Einstellungen → Apps → Standard-Apps → Startbildschirm* einstellen.

Zurück zum alten Launcher: ihn unter *Standard-Apps → Startbildschirm* wieder
auswählen oder 95Launcher deinstallieren.
Auf manchen Geräten (z. B. Xiaomi, Samsung) muss für 95Launcher zusätzlich
Autostart erlaubt und die Akku-Optimierung abgeschaltet werden.

**Warnungen oder blockierte Installation?** (Play Protect, Samsung
Automatische Sperre, „nicht verifizierter Entwickler“) → siehe [INSTALL.md](INSTALL.md).

### Verify the download / Download prüfen (optional)

Each release contains a `SHA256SUMS` file. /
Jedes Release enthält eine Datei `SHA256SUMS`.

Windows (PowerShell):
```
Get-FileHash 95Launcher.apk -Algorithm SHA256
```
Linux:
```
sha256sum -c SHA256SUMS
```

## Notes / Hinweise

- The APK is a **debug build**. It works like a normal app. Being a debug build,
  someone with USB debugging (ADB) access to your device could read the
  launcher's own data (layout, settings). 95Launcher stores no accounts or passwords.
- Source code is not published at the moment. It may be published later.

---

- Die APK ist ein **Debug-Build**. Sie funktioniert wie eine normale App. Als
  Debug-Build kann jemand mit USB-Debugging-Zugriff (ADB) auf dein Gerät die
  eigenen Daten des Launchers lesen (Anordnung, Einstellungen). 95Launcher
  speichert keine Konten oder Passwörter.
- Der Quellcode ist derzeit nicht veröffentlicht. Vielleicht später.

## Bugs / Fehler melden

Bug reports are welcome under [Issues](../../issues).
There is no guarantee that issues will be fixed.

Fehlermeldungen sind unter [Issues](../../issues) willkommen.
Es gibt keine Garantie, dass sie behoben werden.

## License / Lizenz

See [TERMS.txt](TERMS.txt).
Included open-source libraries (Apache 2.0) are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Siehe [TERMS.txt](TERMS.txt).
Die enthaltenen Open-Source-Bibliotheken (Apache 2.0) stehen in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
