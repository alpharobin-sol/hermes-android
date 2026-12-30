# Hermes for Android: downloads

The app installers (APKs) and over-the-air update files of [Hermes](https://www.hermesagg.xyz) for Android. This repository holds files only.

- **Install the app:** find Hermes: Solana Yield in the Solana dApp Store on a Seeker ([hermesagg.xyz/seeker](https://www.hermesagg.xyz/seeker)), or take the newest APK from [Releases](https://github.com/alpharobin-sol/hermes-android/releases).
- **Releases named "over-the-air update files"** are for the app itself. There is nothing in them to install by hand.

## Check a download

Every Hermes APK is signed with the same key. Its certificate's SHA-256 digest:

```
93452cc4728987dfd8d2879e95207233990b8c8fb8352593badd74cd448cb433
```

```bash
apksigner verify --print-certs hermes-android-X.Y.Z.apk
```

Found a security bug? Email [team@hermesagg.xyz](mailto:team@hermesagg.xyz) with "Security" in the subject. Hermes never asks for your seed phrase or private key.
