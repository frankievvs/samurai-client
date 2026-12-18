# Samurai Client

Releases of Samurai Client, a PvP client for Minecraft Java 1.7.10 and 1.8.9 on Windows x64. This repository holds only the release files. The source is not public.

## Download

Download `Samurai-Client.exe` from the [latest release](https://github.com/frankievvs/samurai-client/releases/latest) and run it. No installer is needed. The exe is not code signed, so Windows may say it does not recognize the app: choose **More info**, then **Run anyway**.

After that the launcher updates itself from this repository. It checks for a new release each time it starts and installs it once no game is running.

## How updates are checked

Each release has an `update.json` with the version, size and SHA-256 of the exe, signed with Ed25519. The launcher refuses an update whose signature or hash does not match the release key built into it.

Samurai Client is an independent project, not affiliated with Mojang, Microsoft or Lunar Client. Each release includes `THIRD-PARTY.txt` with the notices for the included code, fonts and icons.
