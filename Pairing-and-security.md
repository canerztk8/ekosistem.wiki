# Pairing and security

## How pairing works

1. One device asks to pair with the other.
2. The other device shows a 6-digit code. The code is valid for two minutes and can be used only once.
3. You type that code on the first device. Both devices then store a shared secret and each other's certificate fingerprint.

From then on, every connection between the two devices is encrypted, and the certificate of the other device is checked against the stored fingerprint. If a device is reset and its certificate changes, pair the two devices again.

## What an unpaired device can do

| Action | Unpaired device | Paired device |
|---|---|---|
| See that the device exists on the network | yes | yes |
| Ask to pair | yes | not needed |
| Send files or text | no | yes |

A device that was never paired cannot send anything. On Windows you can also switch on **Ask before every transfer**, so that each incoming transfer waits for your confirmation.

## Integrity

While a file is sent, both devices compute its SHA-256 digest. If the two digests differ, the file is sent once more. If they still differ, the transfer is cancelled and the incomplete file is deleted.

## Interrupted and cancelled transfers

If a transfer is cancelled or the connection drops, the receiving device deletes the incomplete file. Nothing half-finished is left behind.

## Where the secrets are stored

- Windows: `%APPDATA%\com.caner.ekosistem\` (certificate, paired devices, settings)
- Android: the app's private storage

Removing a pairing with **Unpair** deletes the shared secret from the device where you do it. Remove it on both devices to unlink them completely.
