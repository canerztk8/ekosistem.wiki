# Design decisions

The planning document [`PLAN.md`](https://github.com/canerztk8/ekosistem/blob/master/PLAN.md) (in Turkish) records every decision and the reasons behind it. The protocol both apps speak is specified in [`docs/PROTOCOL.md`](https://github.com/canerztk8/ekosistem/blob/master/docs/PROTOCOL.md).

The main decisions in short:

- **Direct connection.** The devices connect to each other over HTTPS on port 43110. There is no server and no cloud.
- **Finding devices.** mDNS (`_ekosistem._tcp`) with a UDP broadcast fallback on port 43111. A device can also be added by its address.
- **Pairing.** A one-time 6-digit code. Afterwards every connection is pinned to the other device's certificate.
- **No background service on the phone.** The phone listens only while the app is open, so battery use is zero when the app is not used. The price is that the app must be open to receive files.
- **Technology.** Kotlin and Jetpack Compose on Android. Rust and Tauri 2 on Windows, with an HTML/CSS/JS interface and no build step.
- **Distribution.** GitHub Releases with updates from inside the apps. MIT license.
