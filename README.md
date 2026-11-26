# Candlewise releases

Windows installers for Candlewise, a desktop trading journal with charts, live quotes, and AI review.

## Install

1. Open the [latest release](https://github.com/itisvincent/candlewise-releases/releases/latest).
2. Download `candlewise-<version>-setup.exe` and run it.
3. Candlewise installs for your user only. It needs no administrator rights.

Windows SmartScreen may warn that the publisher is unknown. Click **More info**, then **Run anyway**.

## Updates

Candlewise checks this page for new versions. When one is out, the app shows an update banner. Click **Install update** to update.

Each release has a `latest.json` file. It holds the version, the installer link, the installer's SHA-256, and an Ed25519 signature. The app accepts an update only when the signature matches the public key built into the app, and runs the installer only when its SHA-256 matches. The update check downloads this one public file and sends nothing about you or your trading data.

You can adjust or turn off automatic checks in **Settings > Advanced > Updates**.
