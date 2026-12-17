[Français](README.md) | [English](README.en.md)

<p align="center">
  <img src="images/ironmon-analyzer.png" width="300" alt="IronMON Analyzer">
</p>

# IronMON Analyzer — V1.1.4

**A free companion for your IronMON runs, developed by Neromancia.**

Track your Pokémon, compare movesets, explore maps and keep a record of your adventures in a Windows application that runs on your PC.

**[Official website and download](https://ironmonanalyzer.com/index.en.html) · [Game & tracker setup (French)](https://ironmonanalyzer.com/installation-jeux.html) · [Using Analyzer](https://ironmonanalyzer.com/guide.en.html) · [Contact](mailto:contact.ironmonanalyzer@gmail.com)**

**Website — December 17, 2026:** stable trailer layout, responsive images and clearer search metadata. The visual design and navigation remain unchanged.

## Version 1.1.4 — available

Version 1.1.4 refines analysis and verdicts, fixes DS alternate forms and OBS sprites, preserves custom Tier List order and adds a pinnable native map window with WebView2 help. Gym TMs for six games and the latest Black 2 map corrections are included. Usage counting remains optional and OFF by default. Runs, personal map edits, Monaris and settings are preserved.

**[Download the current version](https://ironmonanalyzer.com/index.en.html) · [Full release notes](https://ironmonanalyzer.com/release-notes.en.html)**

## Your run, in one place

- **Pokédex and profile analysis**: stats, IV estimates, ability, nature, weaknesses and an explained verdict.
- **Moveset advisor**: simulate a moveset and compare suggestions based on stats, abilities, coverage and the rules of your chosen mode.
- **Interactive maps**: HGSS, Sinnoh, Black / White, Black 2 / White 2, Kanto (FireRed) and Hoenn (Emerald), with markers, filters, correction tools and annotations.
- **Progress tracking**: runs, badges, timer, favorites, GOD RUN, tier lists and Hall of Fame.
- **Monaris**: a small reward for your progress. Reach milestones during your runs, earn booster packs and discover collectible cards… with more to come.
- **OBS streaming**: a scene template or separate blocks, customization and a preview before saving.
- **An interface that fits your play**: French and English, a reduced layout, a getting-started tutorial and tracker connection assistance.

### Pokédex — a live run

![Pokédex tracking Crobat live, interface shown in French](images/interface.png)

### Moves — compare before choosing

![Moveset simulator and advisor with Crobat, shown in French](images/attaques.png)

### Tier List — your personal rankings

![Personal Black 2 / White 2 Tier List with the current Pokémon, shown in French](images/tier-list.png)

## 1.1.3 fixes

- Sharing defeats, resets, abandoned and finished runs: no video or email fields. For an Analyzer victory, these fields appear only when requesting the Verified badge.
- Sharing form: separate checkbox rows, no overlapping text and an accessible confirmation button.
- Community leaderboard: opening Progress automatically selects the Progress sort and all attempts for the selected game. Existing data, maps and shared entries are preserved.

## New in 1.1.2

- **Community Hall of Fame**: voluntary sharing, rankings by game and detailed cards with PP, power, accuracy, stats and available IV estimates.
- **Victory Pantheon**: browse shared victories on the [website](https://ironmonanalyzer.com/victoires.html?lang=en). Past victories and Verified badge requests are reviewed by the creator using the video.
- **Maps and tutorials**: December 6 Platinum and Black 2 corrections, consistent move category icons and improved installation guides.

## Games and installation

Public version 1.1.2 supports **Pokémon HeartGold / SoulSilver, Platinum, Black / White, Black 2 / White 2, FireRed and Emerald**.

Nintendo DS games use the NDS IronMON Tracker. FireRed and Emerald use Besteon’s GBA tracker with the Analyzer extension. Your game language and patches must be compatible with the tracker you choose; see the guide.

It runs on **64-bit Windows**, with BizHawk and a compatible tracker configured as described in the guide. Analyzer's installer does not require Python, Git or Codex. No game or ROM is included. There is no mobile or tablet version.

1. Set up your emulator, game and tracker using the [guide](https://ironmonanalyzer.com/guide.en.html).
2. Download and install Analyzer from the [official website](https://ironmonanalyzer.com/index.en.html).
3. Connect your tracker in the application and start your run.

## Your data stays on your PC

Runs, Hall of Fame entries and your Monaris collection are stored in your local profile. The application includes a backup option for this data. Personal map corrections are saved in the browser you use and are separate from the profile backup.

The website counts download starts in aggregate; this number does not represent unique users or completed installations. See the [credits and privacy notice](https://ironmonanalyzer.com/credits-confidentialite.en.html) for details.

Community sharing is optional: after confirmation, your nickname and selected card become public. The review email stays private; saves, game files and personal notes are not published.

## Help with decisions

Scores and suggestions compare profiles and moves. They cannot account for every upcoming battle: a theoretical plan does not guarantee that you will obtain its moves during a run or have a safe opportunity to set up. Feedback from actual runs helps improve this reasoning.

## Monaris

![Example Monaris booster opening, shown in French](images/monaris.png)

Discover cards as you progress. Their use and sharing are described in the [Monaris terms](https://ironmonanalyzer.com/monaris-rights.en.html).

## Feedback and future updates

An inconsistent move suggestion, a map error or an idea for an improvement? Email [contact.ironmonanalyzer@gmail.com](mailto:contact.ironmonanalyzer@gmail.com) with your version, game, mode and the steps needed to reproduce the issue. Please do not attach ROMs or personal information.

Planned areas of improvement are listed in the [roadmap](ROADMAP.en.md). Priorities will evolve with your feedback.

## Support the project

[Support via PayPal](https://paypal.me/ironmonanalyzer) is optional. It helps cover website hosting, downloads and development tools. The application remains free, with no gameplay benefits reserved for donors.

---

**by Neromancia** · An independent project, not affiliated with Nintendo, Game Freak or The Pokémon Company.

This public repository presents the application; Analyzer's source repository remains private. Third-party credits and licenses are listed in the application and on the website. Third-party resources and Monaris remain subject to their respective rights and terms.
