# Donation Popup (Fabric, client-side)

Shows a big animated popup (banner, pop-in text, confetti, sound) when a chat message
matches a "someone paid you" pattern. Works on DonutSMP since it only reads your chat.

## Build
1. Install JDK 21 and Gradle 9.2+ (only needed to generate the wrapper).
2. In this folder run:  `gradle wrapper` (once), then `./gradlew build`
   (Windows: `gradlew.bat build`)
3. Grab `build/libs/donation-popup-1.0.0.jar` and drop it in your `.minecraft/mods` folder
   with Fabric Loader 0.18.1+ and Fabric API for 1.21.11.

## Use
- `/donotest` plays the animation so you can preview it.
- Edit `config/donationpopup.txt` to match the real /pay message format
  (regex, group 1 = name, group 2 = amount), then `/donoreload`.

Different Minecraft version? Change versions in gradle.properties
(see https://fabricmc.net/develop) - small API tweaks may be needed.

## Amounts
The popup only plays for exactly $1, $10, $100, $1,000, $10,000 or $100,000 (also matches 1K, 10K, 100K).
To change the list, edit ALLOWED_AMOUNTS in DonationPopupClient.java.

## Getting the .jar without installing anything
Push this folder to a GitHub repo. The included workflow (.github/workflows/build.yml) builds it
automatically: open the repo's Actions tab, click the latest run, download `donation-popup-jar`,
unzip it, and put the .jar in your mods folder.
Or on your own PC: install JDK 21 + Gradle 9.2+, then run build.bat (Windows) or build.sh.
