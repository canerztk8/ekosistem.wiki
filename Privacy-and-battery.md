# Privacy and battery

## No internet for transfers

Files and text go directly from one device to the other over your own network. Nothing is uploaded to any server. The only internet connection the apps make is the daily check for updates, which downloads a small text file from GitHub. On Android you can turn this check off with **⋮ → Check automatically**.

## Android

- The receiver runs only while the Ekosistem app is on the screen. When you leave the app, it stops completely after 15 seconds. There is no background service, no permanent notification and nothing is started at boot.
- Exception: while a file is being received, the screen is kept on and the receiver keeps running until the transfer finishes, so long transfers are not cut off.
- While you send files, a short-lived foreground service runs so that the transfer continues if you leave the app. It stops when the transfer ends.

## Windows

- The tray process does nothing except wait for the phone. When the window is closed, no browser (WebView2) processes remain.
- The app announces itself on the network only while its window is open. At other times it still answers the phone's announcements.

## Data the apps store

| Device | Location | Contents |
|---|---|---|
| Windows | `%APPDATA%\com.caner.ekosistem\` | device certificate, paired devices, settings, a log file |
| Android | the app's private storage | device certificate, paired devices, settings |

Uninstalling the app removes this data. A pairing stays on the other device until you remove it there.
