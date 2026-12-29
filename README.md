# Ultron

A voice assistant that runs on your own Windows PC. Say "Ultron", ask for something, and it does it or answers out loud. What you say stays on your computer.

## Install

1. Open the [newest release](../../releases/latest) and download **Setup-Ultron.exe** (under 1 MB). You don't need the other files: Setup fetches them.
2. Open it, choose where Ultron goes, and press **Install**. It shows what it downloads, how big it is and where it comes from.
3. Ultron opens and offers the parts that suit your PC. Nothing else is downloaded until you choose it. The Brain is usually 5 to 40 GB.

Windows may say "Windows protected your PC", because Setup isn't signed by a company. Click **More info**, then **Run anyway**. Only do that for a file you downloaded from this page.

**Needs:** Windows 10 or 11 (64-bit) and about 5 GB free, plus room for a Brain. A graphics card with 8 GB or more makes it much quicker.

## Update

In Ultron: **More > Settings > Check for updates**, then **Update now**. Only the parts that changed are downloaded. Your settings, chats and Brain stay. Ultron never checks by itself.

## Remove

Windows **Settings > Apps > Installed apps > Ultron > Uninstall**. You choose what to remove and what to keep.

## The files in a release

| File | What it is |
|---|---|
| `Setup-Ultron.exe` | The only one you need |
| `ultron.json` | The version, and the size and SHA-256 of every part |
| `ultron-*.pack` | Ultron's parts. Setup checks each one before using it |

Ultron is free software under the Apache License 2.0. It began from Open Ultron and OpenJarvis; everything it's built on is credited in Ultron under **Settings > Credits**.
