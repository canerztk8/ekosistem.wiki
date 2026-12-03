# Troubleshooting

## The other device does not appear in the list

1. Make sure both devices are on the **same Wi-Fi network**. A computer on a cable and a phone on Wi-Fi usually work only if the router connects the two. If not, connect the computer to Wi-Fi as well.
2. Guest networks and routers with "client isolation" or "AP isolation" enabled stop devices from seeing each other. Use your main network.
3. On Windows, the firewall permission must have been given. If the Ekosistem window shows a warning banner, click **Allow** in it.
4. If the device still does not appear, add it by hand with **Add IP**. Type the address shown in the Ekosistem window on the other device, for example `192.168.1.20:43110`.
5. Company and school networks often block traffic between devices.

## "Could not connect to the device"

The other device is switched off, is in another network, or its app is closed. On the phone, keep the Ekosistem app open on the screen, then try again.

## A transfer stops halfway

- The Ekosistem app on the receiving phone must stay open. The screen is kept on automatically during a transfer. If you switch to another app or lock the phone, the transfer can be interrupted. The incomplete file is deleted; send the file again.
- Large files take time. A two-hour film needs a few minutes on a good Wi-Fi connection and longer on a weak one. The progress display shows the speed and the time remaining.
- If a device is far from the router, the connection can drop.

## The firewall banner does not go away

Clicking **Allow** in the banner asks for administrator approval. Approve it. If the banner is still shown afterwards, open Windows Defender Firewall by hand and allow **Ekosistem** for private and public networks.

## Windows says it protected your PC

This is the SmartScreen warning. The installer is not code-signed, so Windows does not know its publisher. It does not mean the app was found to be harmful. Click **More info** and then **Run anyway**. The warning comes back for every new version.

## Android says the app may be harmful

This is the Play Protect warning. It appears for every app that does not come from Google Play, including updates that Ekosistem installs itself. Tap **Install anyway**.

## "Builder error" when sending

This message appeared in versions before 0.1.0 when the computer found the phone through an IPv6 address. Update the app on the computer.
