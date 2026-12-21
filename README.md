# 🎪 Midway of Madness Tracker

A free, no-install progress tracker and guide for **Midway of Madness**, the co-op roguelite mode in Dota 2's Dark Carnival Act II event.

Tick off the heroes you've won with, log your best difficulty, keep build notes, and look up hero guides and Antique recipes in one place.

**Live site:** https://amirapexx.github.io/Midway-Tracker/

**Data as of December 21, 2026 · Patch 7.42a · all 31 heroes**

## Features

- **Tracker:** mark wins, count wins per hero, set your best difficulty (D1 Clown to D6 Insanity), star favorites, and write build notes. Filter by role, free/100 Cogs, or won/not won. Sorted by tier (S+, S, A, B, C).
- **Hero Guides:** every hero with tier, meta score, roles, Strange Exchange upgrade order, top Souvenirs, the full Souvenir list, a Puppet King (D5) plan, and which Antiques the shop can offer that hero.
- **Antique Recipes:** all 25 final Antiques plus intermediate parts, with full recipe trees, gold costs, recipe scroll prices, stats and effects. Search by name or part, or filter by hero.
- **Backup:** export or import your progress as a file or text, and download the whole tracker as a single offline HTML file.

Progress is saved in your browser (`localStorage`). Nothing is sent anywhere.

## Use it

Open the live site above, or download `index.html` and open it in any browser. It's a single file with no install and no dependencies.

## Editing

Everything, including the code and all game data, is inside `index.html`. Open it in any text editor (Notepad, VS Code) and use Ctrl+F to find:

- `window.DATA`: heroes, roles and Souvenirs
- `window.TIERS`: the tier list
- `window.AN`: Antique recipes, costs, effects and hero pools
- `window.D5`: Puppet King (D5) plans
- `window.SX`: Strange Exchange order per hero

Midway of Madness is a live event, so tiers, scores and pools change with patches and hotfixes. Corrections and pull requests are welcome.

## Sources

- [midwaymadness.org](https://midwaymadness.org): tier list, hero pages, Strange Exchange priorities, Antique recipes and costs.
- [dotaflix.com.br](https://www.dotaflix.com.br/en/guias/antiguidades-midway-of-madness-receitas): per-hero Antique pools, taken from the game files.
- Item builds for some heroes come from community guides (esports.gg).

Thanks to the people who maintain those sites. Tier rankings are their community-based ratings, not official numbers.

## Disclaimer

This is an unofficial fan project and is not affiliated with or endorsed by Valve Corporation. Dota 2, Midway of Madness, and all related names and artwork are trademarks and property of Valve Corporation.
