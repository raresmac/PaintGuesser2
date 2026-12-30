![PaintGuesser 2 gallery backdrop — Stańczyk by Jan Matejko](background.jpg)

# PaintGuesser 2

PaintGuesser 2 is a shipped commercial Android art-trivia game developed by NamelessRose. Players identify famous paintings, artists, and art movements across curated chapters, daily and weekly challenges, Grand Exhibition Mode, and an in-game classical music jukebox, with offline play and six supported languages.

- [Download on Google Play](https://play.google.com/store/apps/details?id=com.NamelessRose.PaintGuesser2)
- [Landing Page](https://raresmac.github.io/PaintGuesser2)
- [Privacy Policy](https://raresmac.github.io/PaintGuesser2/privacy.html)

## Technical Overview

Built with Godot 4 and distributed on Google Play as an Android App Bundle (`.aab`), PaintGuesser 2 pairs local gameplay state with Google Play services and on-demand media delivery:

- Engine and rendering: Godot 4 and custom shaders
- Data and offline play: SQLite database, local save state (`user://paintguesser_save.json`), and full offline support
- Localization: 6 languages (English, Spanish, French, German, Italian, Romanian)
- Platform services: Google Play Games Services (sign-in, achievements, cloud saves), Google Play In-App Billing, Google AdMob, and Firebase Analytics
- Media delivery: Cloudflare R2 HTTPS streaming for classical music jukebox tracks and cover art

## Repository Scope

This repository hosts the public landing page (`index.html`), stylesheet (`styles.css`), and privacy policy (`privacy.html`) published via GitHub Pages at [raresmac.github.io/PaintGuesser2](https://raresmac.github.io/PaintGuesser2). The full game source repository is private; an architecture walkthrough is available upon request via [rares.mac03@gmail.com](mailto:rares.mac03@gmail.com).
