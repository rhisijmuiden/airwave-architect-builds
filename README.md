# Airwave Architect: downloads

Build and run your own local radio and television station. A free game for Windows 10 and 11, and for a Mac with macOS 14 or later. This repository only holds finished builds; the updates in the game come from here.

There is no finished version yet, so expect mistakes. Take the newest test version from [Releases](https://github.com/rhisijmuiden/airwave-architect-builds/releases). Later versions come through *Info* in the game.

## Windows

Download `AirwaveArchitect-…-Setup.exe`.

- Windows warns about an unknown publisher, because the installer has no paid certificate. Choose *More info* and *Run anyway*.
- It installs for your own Windows account only and needs no administrator.

## Mac

Download `AirwaveArchitect-…-macOS.zip`. It works on Macs with an Apple chip and with an Intel processor.

1. Open the zip and drag *Airwave Architect* to your *Applications* folder. From another folder, such as Downloads, the game may not be able to update itself.
2. Open it. macOS refuses the first time, because the game is not registered with Apple. Close that message.
3. Go to *System Settings*, *Privacy & Security*, scroll down and choose *Open Anyway*. This is needed once.

The game has been tested on Macs in a data centre, not yet on a Mac with a screen. The picture on an Intel Mac has not been tested at all.

## Checking a download

The `.sha256` file next to each download has the checksum: compare it with `Get-FileHash` on Windows or `shasum -a 256` on a Mac.
