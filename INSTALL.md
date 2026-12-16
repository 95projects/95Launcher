# Installing 95Launcher / 95Launcher installieren

95Launcher is not distributed through Google Play and the developer is
deliberately not registered with Google. Android and some manufacturers
therefore show warnings or block the installation at first. This page explains
what you may see and how to continue. You decide whether you want to.

95Launcher gibt es nicht im Google Play Store, und der Entwickler ist bewusst
nicht bei Google registriert. Android und manche Hersteller zeigen deshalb
Warnungen oder blockieren die Installation zunächst. Diese Seite erklärt, was
dir begegnen kann und wie du weitermachst. Ob du das willst, entscheidest du.

---

## 1. Basic installation / Grundinstallation

1. Download `95Launcher.apk` from the [latest release](../../releases/latest).
2. Open the file. Android asks whether your browser or file manager may
   install apps ("Install unknown apps"). Allow it for that app.
3. Tap **Install**.
4. Press the Home button and choose **95Launcher** → "Always".

---

1. `95Launcher.apk` aus dem [neuesten Release](../../releases/latest) herunterladen.
2. Datei öffnen. Android fragt, ob dein Browser oder Dateimanager Apps
   installieren darf („Unbekannte Apps installieren“). Für diese App erlauben.
3. **Installieren** tippen.
4. Home-Taste drücken und **95Launcher** wählen → „Immer“.

---

## 2. Google Play Protect

Play Protect may say the app is unknown or unsafe, or offer to send it to
Google for scanning. This happens because the app is not registered with
Google — not because something harmful was found.

- Tap **More details** (or the small arrow) → **Install anyway**.
- If asked to send the app for scanning, you can choose either option.

**No "Install anyway" button?** Play Protect sometimes says the app can access
sensitive data and offers no way to continue. This is because a launcher needs
the list of installed apps, file access and an (optional) accessibility service.
In that case:

1. Open the **Play Store** → tap your profile picture → **Play Protect** →
   gear icon (top right).
2. Turn off **Scan apps with Play Protect**.
3. Install 95Launcher.
4. Afterwards, turn Play Protect back on or leave it off — that is your choice.

---

Play Protect meldet eventuell, die App sei unbekannt oder unsicher, oder bietet
an, sie zur Prüfung an Google zu senden. Das passiert, weil die App nicht bei
Google registriert ist — nicht, weil etwas Schädliches gefunden wurde.

- **Weitere Details** (oder den kleinen Pfeil) tippen → **Trotzdem installieren**.
- Wird gefragt, ob die App zur Prüfung gesendet werden soll, kannst du beides wählen.

**Kein „Trotzdem installieren“?** Play Protect meldet manchmal, die App könne
auf sensible Daten zugreifen, und bietet keinen Weg weiter. Das liegt daran,
dass ein Launcher die Liste der installierten Apps, Dateizugriff und einen
(optionalen) Bedienungshilfe-Dienst braucht. Dann:

1. **Play Store** öffnen → auf dein Profilbild tippen → **Play Protect** →
   Zahnrad (oben rechts).
2. **Apps mit Play Protect scannen** ausschalten.
3. 95Launcher installieren.
4. Danach Play Protect wieder einschalten oder ausgeschaltet lassen — das
   entscheidest du.

---

## 3. Check the APK yourself / APK selbst prüfen

You can check the APK **before** installing it:

- **VirusTotal** checks a file with about 70 virus scanners at once:
  [report for 95Launcher v1.1](https://www.virustotal.com/gui/file/df09dc45e518e335320a60cad59d29966738f9d11459c265b838273ead8d319b).
  You can also upload the APK yourself at [virustotal.com](https://www.virustotal.com).
- **SHA256SUMS** in each release shows whether your download is exactly the
  published file (see README → "Verify the download").

No scanner can give a 100 % guarantee. Some scanners may show a generic hint
because the app is a debug build or uses sensitive permissions.

---

Du kannst die APK **vor** der Installation prüfen:

- **VirusTotal** prüft eine Datei mit rund 70 Virenscannern gleichzeitig:
  [Bericht für 95Launcher v1.1](https://www.virustotal.com/gui/file/df09dc45e518e335320a60cad59d29966738f9d11459c265b838273ead8d319b).
  Du kannst die APK auch selbst auf [virustotal.com](https://www.virustotal.com) hochladen.
- **SHA256SUMS** in jedem Release zeigt, ob dein Download genau die
  veröffentlichte Datei ist (siehe README → „Download prüfen“).

Kein Scanner kann 100 % garantieren. Manche Scanner zeigen eventuell einen
allgemeinen Hinweis, weil die App ein Debug-Build ist oder sensible
Berechtigungen nutzt.

---

## 4. Samsung: Auto Blocker / Automatische Sperre

On Samsung devices (One UI 6.1.1 and newer), **Auto Blocker** is often turned on
from the start. It blocks every app that does not come from Google Play or the
Galaxy Store — the installation simply stops.

*Settings → Security and privacy → Auto Blocker* → turn off.

Afterwards you can turn it back on. Note: while it is on, 95Launcher cannot be
**updated** — turn it off again for an update.

---

Auf Samsung-Geräten (One UI 6.1.1 und neuer) ist die **Automatische Sperre**
(englisch „Auto Blocker“) oft von Anfang an eingeschaltet. Sie blockiert jede
App, die nicht aus Google Play oder dem Galaxy Store kommt — die Installation
bricht einfach ab.

*Einstellungen → Sicherheit und Datenschutz → Automatische Sperre* → ausschalten.

Danach kannst du sie wieder einschalten. Hinweis: Solange sie an ist, lässt sich
95Launcher nicht **aktualisieren** — für ein Update wieder ausschalten.

---

## 5. "Unverified developer" / „Nicht verifizierter Entwickler“

Google is introducing developer verification for apps installed outside Google
Play. Since 30 September 2026 it applies in Brazil, Indonesia, Singapore and
Thailand; Google plans to extend it worldwide in 2027. Where it applies,
95Launcher counts as an app from an **unverified developer**. Two ways remain:

**a) Advanced flow (on the phone, one time):**
1. Turn on developer options (tap *Build number* 7 times in *About phone*).
2. Follow Android's steps to allow apps from unverified developers and confirm
   that nobody is pressuring you.
3. Restart the phone and unlock it.
4. After a one-time waiting period of one day, confirm with fingerprint,
   face or PIN.
5. Choose "7 days" or "indefinitely". When installing, tap **Install anyway**.

The exact names of the menu items may differ by device.

**b) ADB (from a computer):**
```
adb install 95Launcher.apk
```

---

Google führt eine Entwickler-Verifizierung für Apps ein, die außerhalb von
Google Play installiert werden. Seit dem 30. September 2026 gilt sie in
Brasilien, Indonesien, Singapur und Thailand; weltweit ist sie für 2027
geplant. Wo sie gilt, zählt 95Launcher als App eines **nicht verifizierten
Entwicklers**. Zwei Wege bleiben:

**a) Erweiterter Ablauf (am Handy, einmalig):**
1. Entwickleroptionen einschalten (*Über das Telefon* → 7× auf *Build-Nummer* tippen).
2. Den Schritten von Android folgen, um Apps nicht verifizierter Entwickler zu
   erlauben, und bestätigen, dass dich niemand unter Druck setzt.
3. Handy neu starten und entsperren.
4. Nach einer einmaligen Wartezeit von einem Tag mit Fingerabdruck, Gesicht
   oder PIN bestätigen.
5. „7 Tage“ oder „unbegrenzt“ wählen. Bei der Installation **Trotzdem installieren** tippen.

Die genauen Namen der Menüpunkte können je nach Gerät abweichen.

**b) ADB (vom Computer aus):**
```
adb install 95Launcher.apk
```

---

## 6. Xiaomi and others: keep it running / Xiaomi u. a.: am Laufen halten

Some manufacturers (e.g. Xiaomi, Samsung) stop apps in the background. If
95Launcher restarts or loses its place, allow **Autostart** for it and set its
battery usage to **No restrictions**.

Manche Hersteller (z. B. Xiaomi, Samsung) beenden Apps im Hintergrund. Wenn
95Launcher neu startet oder hängt, für ihn **Autostart** erlauben und die
Akku-Nutzung auf **Keine Einschränkungen** stellen.

---

## 7. Going back / Zurück zum alten Launcher

*Settings → Apps → Default apps → Home app* → choose your old launcher,
or uninstall 95Launcher.

*Einstellungen → Apps → Standard-Apps → Startbildschirm* → alten Launcher
wählen, oder 95Launcher deinstallieren.
