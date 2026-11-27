# Astro Clash's public pages (step 9a)

The privacy policy, terms and account-deletion pages, in static HTML (light and dark, phone width).
This repo is private: these files are **copied** to the public GitHub Pages repo
`pocketpowerlabs/astro-clash` (Settings → Pages → Deploy from branch `main`, folder `/`), served at
`https://pocketpowerlabs.github.io/astro-clash/`. The app's Settings and the Play Console use those URLs
(`game/data/platform.json`, `PLAY-CONSOLE.md`); a new address means changing both.

- `index.html`: the three links and the contact.
- `privacy.html`: what is collected, from the code (`PLAY-CONSOLE.md`'s Data safety traces each item).
- `terms.html`: virtual items, purchases and refunds (MON-10), fair play.
- `delete-account.html`: Play's "data deletion URL": in the app (Settings → Reset progress, TECH-14)
  and by email (`game/tools/delete-player.sh`).

When what the app or the server collects changes, change `privacy.html` (its date too), the Data safety
answers in `PLAY-CONSOLE.md`, then copy the files over and push.
