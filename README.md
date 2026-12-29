# Ultron

A voice assistant that runs on your own Windows PC. Say "Ultron", ask for something, and it does it or answers out loud. What you say stays on your computer.

## Install

1. Open the [newest release](../../releases/latest) and download **Setup-Ultron.exe** (about 1.6 GB). You don't need the other files.
2. Open it, choose where Ultron goes, and press **Install**. Everything Ultron needs to start is in that one file.
3. Ultron opens and offers a Brain that suits your PC, usually 5 to 40 GB. Nothing is downloaded until you choose it.

Windows may say "Windows protected your PC", because Setup isn't signed by a company. Click **More info**, then **Run anyway**. Only do that for a file you downloaded from this page. If your antivirus says it found something, don't open the file: report it under Issues instead.

**Needs:** Windows 10 or 11 (64-bit) and about 5 GB free, plus room for a Brain. A graphics card with 8 GB or more makes it much quicker.

## Update

In Ultron: **More > Settings > Check for updates**, then **Update now**. Most updates are a few MB. Your settings, chats and Brain stay. Ultron never checks by itself.

You can also open a newer Setup-Ultron.exe and choose the same folder.

## Remove

Windows **Settings > Apps > Installed apps > Ultron > Uninstall**. You choose what to remove and what to keep.

## The files in a release

| File | What it is |
|---|---|
| `Setup-Ultron.exe` | The only one you need |
| `ultron.json` | The version and the SHA-256 checksums |
| `ultron-*.pack` | What "Update now" fetches. Ultron checks each one before using it |

Ultron is free software under the Apache License 2.0. It began from Open Ultron and OpenJarvis; everything it's built on is credited in Ultron under **Settings > Credits**.
