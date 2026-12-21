# Snake Stack Core beta

[Version 0.102.0 for Windows and Android](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/tag/v0.102.0-beta) adds a star screen that waits for you to choose **View results**, optional RUSH goals in Music Journey and clearer options for rejoining a nearby game. Press **Esc** to pause a solo round. In a live room the same key opens the menu while the shared clock continues.

## Update an existing game

Save your round, leave any live room and return Home. Open **Setup → Updates → Check for Updates** and follow the prompts. The game checks the signed notice and package hash. You choose when to install. Use the same version for everyone in a multiplayer room. This beta uses protocol 25.

## Download manually

| Device | Package | Installation |
| --- | --- | --- |
| Windows | [Windows ZIP](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/download/v0.102.0-beta/Snake-Stack-Core-Windows-v01020.zip) | Extract the entire ZIP into a new folder and run `Snake Stack Core.exe`. Keep the previous folder until you've checked your saves. |
| Android on ARM | [Smaller ARM APK](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/download/v0.102.0-beta/Snake-Stack-Core-Android-v01020-ARM-beta.apk) | Install over the existing beta. Keep the app installed and its data intact. |
| Android on ARM or x86-64 | [Universal APK](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/download/v0.102.0-beta/Snake-Stack-Core-Android-v01020-universal-beta.apk) | This is the package offered by Update. Install it over the existing beta and confirm the Android prompt. |

Choose only one APK. After installation, check **Saved games**. The [release notes](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/tag/v0.102.0-beta) cover the changes and test limits. [SHA-256 checksums](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/download/v0.102.0-beta/SHA256SUMS.txt) are available for the downloads.

## Music Journey

The Prelude, Epilogue and tracks 1–10 are included. Tracks 11–40 are optional downloads. At stops 8, 16, 24, 32 and 40, form new words at a steady pace to build momentum. When you reach RUSH, keep the gold bar moving until the timer reaches its target. This optional goal works with sound off and does not change the main goals or star requirements.

## Beta scope

A Windows installer test upgraded a copy of 0.100.0 and verified its backup. An Android emulator upgraded directly from the public 0.100.0 beta and restored a saved Classic round. Windows multiplayer tests used two game processes on one PC. Physical Android, Fire TV, controllers and separate-device multiplayer still need testing. The Android emulator displayed rendering issues with its default graphics configuration and rendered correctly with OpenGL ES. Offline family play remains available. This beta does not provide managed parental consent for online child accounts. Storefront, final rights and production online service reviews remain open. There is no iOS download in this release.

The [signed Update feed](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/download/beta-feed/beta-v2.json) serves current clients. The [legacy feed](https://github.com/jkubalek-snakestack/snake-stack-core-beta/releases/download/beta-feed/beta.json) remains on the 0.83.0 bridge for older installations.

Snake Stack Games LLC · [support@snake-stack.com](mailto:support@snake-stack.com)
