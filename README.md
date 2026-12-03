# kukuucorp.com

The Kukuu Games website, served by GitHub Pages at https://kukuucorp.com (the `CNAME` file holds the domain).

- `index.html`: the studio page.
- `kukuu-bunny/`: Kukuu Bunny's page; `kukuu-bunny/privacy/` is its privacy policy (the Play listing and AdMob's
  consent message link there). Its source text is `docs/store/privacy-policy.md` in the game's repository: change both
  together, and the effective date, before an app version that needs it goes out.
- `app-ads.txt`: AdMob's line for the publisher account. Every game shown by this account is covered by this one file,
  so it stays at the root.
- `assets/`: the stylesheet, the game's icon and feature graphic, the bunny, and the Press Start 2P font (by Cody
  "CodeMan38" Boisclair, SIL Open Font License 1.1, https://openfontlicense.org).

A new game gets its own folder beside `kukuu-bunny/`, and a card on `index.html`.
