# Mogra Studio website

Public website for Mogra Studio games, served by GitHub Pages at
https://mograstudioapps-ctrl.github.io

- `privacy.html`: privacy policy (all five games: Gulal Sort, Jaali Blocks, Bazaar Car Escape, Haat Tiles, Jhatpat Quiz). Keep it in step with what the games do.
- `terms.html`: terms of service (all five games) (needed as a Google Play trader account).
- `app-ads.txt`: the line AdMob gave (16 Nov 2026). AdMob checks it once the games are on Google Play with this website as the developer website.

Source of truth for game behaviour: the `mogra-studio` repository.

Keep the `google-site-verification` meta tag in `index.html`: it proves to Google Search Console
(and Play Console) that Mogra Studio owns this website. Removing it loses the verification.
