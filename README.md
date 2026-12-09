<div align="center">
  <img src="assets/social-preview-v2.jpg" width="100%" alt="ScreenRing Phone — phone call alerts on your KDE desktop with KFritz">
  <h1>ScreenRing Phone</h1>
  <p><strong>See incoming Android calls on your TV or KDE desktop.</strong></p>
  <p>Mobile call alerts over your home network with ScreenRing TV and KFritz.</p>
  <p>
    <a href="https://play.google.com/store/apps/details?id=de.agundur.screenring.phone"><img src="https://img.shields.io/badge/ScreenRing_Phone-Google_Play-157347?style=for-the-badge&logo=googleplay&logoColor=white" alt="ScreenRing Phone on Google Play"></a>
    <a href="https://github.com/Agundur-KDE/ScreenRing-Phone/releases/download/v0.6.0-alpha.2/ScreenRing-Phone-0.6.0-alpha.2.apk"><img src="https://img.shields.io/badge/Download-Android_APK-68E1C5?style=for-the-badge" alt="Download the signed Android APK from GitHub"></a>
    <a href="https://github.com/Agundur-KDE/kfritz/releases/tag/v0.5.0"><img src="https://img.shields.io/badge/Desktop-KFritz_0.5.0+-3498DB?style=for-the-badge&logo=kde&logoColor=white" alt="Get KFritz 0.5.0 or newer for KDE Plasma"></a>
  </p>
  <p><a href="https://www.agundur.de/projects/android-phone-call-alerts-tv-kde-fritzbox.html">Illustrated setup guide</a> · <a href="https://www.agundur.de/projects/handyanrufe-tv-kde-fritzbox.html">Deutsche Anleitung</a> · <a href="https://www.agundur.de/projects/screenring-tv.html">ScreenRing TV</a> · <a href="https://www.agundur.de/datenschutzerklaerung.html#screenring">ScreenRing privacy policy</a> · <a href="https://github.com/Agundur-KDE/ScreenRing-Phone/discussions/1">Share your experience</a> · <a href="https://github.com/Agundur-KDE/ScreenRing-Phone/issues">Bug reports</a></p>
</div>

## What ScreenRing Phone does

ScreenRing Phone sends incoming cellular call alerts to paired receivers on your
local network. Use [ScreenRing TV](https://www.agundur.de/projects/screenring-tv.html)
on Google TV or Android TV, [KFritz](https://github.com/Agundur-KDE/kfritz) on
KDE Plasma, or both. You answer the call on your phone. The app transmits call
alerts without conversation audio.

The app runs without a developer account, advertising or analytics SDKs.
ScreenRing Phone connects directly to each paired receiver.

| On your Android phone | On your Linux desktop |
| --- | --- |
| ScreenRing Phone detects an incoming cellular call. | KFritz receives the alert and shows its notification or call overlay. |
| The GitHub APK can include the caller’s number and contact name with optional permissions. | When those details are available, KFritz can display them and apply its configured blocklists. |
| Start forwarding once and keep the foreground service running. | Keep the computer awake and reachable on your home network. |

<p align="center">
  <img src="assets/kfritz-call-history.png" width="382" alt="Existing KFritz screenshot showing its recent-call list and blocklist styling">
  <br><em>The recent-call list in KFritz.</em>
</p>

## Get ScreenRing Phone and choose a receiver

**For your phone**, install [ScreenRing Phone from Google Play](https://play.google.com/store/apps/details?id=de.agundur.screenring.phone)
or download the signed [GitHub APK](https://github.com/Agundur-KDE/ScreenRing-Phone/releases/tag/v0.6.0-alpha.2).

- **Google Play:** general call alerts without the caller’s number or contact name.
- **GitHub APK (0.6.0-alpha.2):** signed test release with optional caller number and contact name. Download `SHA256SUMS` and `SIGNER.txt` from the same release and follow [Verify the APK](#verify-the-apk).

**For the receiver**, install [ScreenRing TV from Google Play](https://play.google.com/store/apps/details?id=de.agundur.screenring)
on a Google TV or Android TV device, or install [KFritz 0.5.0 or later](https://github.com/Agundur-KDE/kfritz/releases/tag/v0.5.0)
on KDE Plasma. You can set up both receivers on the same phone.

ScreenRing Phone requires Android 8 or later on a phone with cellular calling.
The phone and its receivers must be reachable on the same home network. Mobile
alerts also work without a FRITZ!Box. KFritz can monitor FRITZ!Box landline calls
independently.

## Pair your phone with KFritz

1. In KFritz, open **Settings → Mobile calls**, enable reception, generate a
   pairing key and **save**.
2. In ScreenRing Phone, enable **Send call alerts to KFritz**. Enter the
   computer's local IP address, receiver port (**10123** by default), and key.
3. Tap **Save and forward calls** and allow **phone-state** access. Call your
   mobile from a second phone and check for the alert in KDE Plasma.

If the connection fails, check that KFritz is running and mobile reception is
on. Guest Wi-Fi/client isolation or a desktop firewall can block the connection;
allow the configured TCP port only on your trusted home-network zone.

Keep the pairing key private. If you change it in KFritz, enter the new key on
each paired phone.

## Verify the APK

On Linux, put the APK and `SHA256SUMS` in the same folder and run:

```sh
sha256sum -c SHA256SUMS
```

The SHA-256 fingerprint of the GitHub APK’s signing certificate is:

```text
e126db475859e63617676ac0030acb3ee3b87242779b26cdced241f1a7405d86
```

It must match the APK signing certificate and `SIGNER.txt`. With Android SDK
build-tools installed, `apksigner verify --print-certs <downloaded.apk>` displays
that certificate fingerprint. A checksum downloaded alongside an APK detects
corruption; it does not independently prove the publisher's identity.

Android will ask you to permit installation from your browser or file manager.
You can disable that permission again afterward. Existing debug/development
builds use another signature and cannot be updated in place. **Uninstalling
deletes settings and pairing information**; plan that transition first.

[APK-Installation auf Deutsch](INSTALL.de.md)

## What to expect

- Incoming cellular calls: ringing, answer and end events; no outgoing-call alerts.
- The GitHub APK can include caller details when you enable the option and grant
  call-log and contacts permissions. Both editions send general alerts.
- Background forwarding with an ongoing notification. Unlock once after reboot.
  Force-stop and manufacturer power-saving rules may require opening and starting
  the app again.
- Device and call identifiers and event types are visible in the protocol header.
  Caller details, when sent by the GitHub APK, and the phone label are encrypted.
  See [GitHub APK privacy and permissions](PRIVACY.md).
- The app supports incoming cellular calls. You handle the conversation on your phone.

## Pair your phone with ScreenRing TV

Install [ScreenRing TV on your TV device](https://play.google.com/store/apps/details?id=de.agundur.screenring).
Enable reception from paired phones and allow overlays in ScreenRing TV. Start
call monitoring on the TV. On the phone, enable **Send call alerts to the TV** and
enter the TV’s local IP address and pairing key. Tap **Save and forward calls**,
allow phone-state access, then send a test message to the TV. Each receiver uses
its own key.

See the [illustrated English setup guide](https://www.agundur.de/projects/android-phone-call-alerts-tv-kde-fritzbox.html)
or the [German guide](https://www.agundur.de/projects/handyanrufe-tv-kde-fritzbox.html)
for the TV permissions, FRITZ!Box setup and troubleshooting.

## Feedback and project information

**Using ScreenRing Phone with KFritz? [Share your experience in Discussions](https://github.com/Agundur-KDE/ScreenRing-Phone/discussions/1).**
Working setups, problems and ideas are all welcome. If useful, include app/KFritz
versions, Android version, phone model, Linux distribution and what you tried.
Real reports help us understand which setups are actually used; there is no need
to endorse the app. This is voluntary feedback, not installation tracking.

See also [the German KFritz project page](https://www.agundur.de/projects/fritzbox_callmonitor_for_kde.html#screenring-phone).

Report reproducible problems in [Issues](https://github.com/Agundur-KDE/ScreenRing-Phone/issues).
Include app/KFritz version, Android version and the error state — **no real
caller data, pairing keys, phonebooks or unredacted logs**.

This is a binary-download and documentation repository. The Android application
source and the TV application are not published here. No open-source licence for
the Android binary is granted by this repository. KFritz is a separate
[GPL-3.0-or-later project](https://github.com/Agundur-KDE/kfritz/blob/main/LICENSE).

[GitHub APK release notes](CHANGELOG.md) · [GitHub APK privacy](PRIVACY.md) · [Artwork and screenshot credits](ASSETS.md)
