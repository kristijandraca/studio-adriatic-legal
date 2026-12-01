# Studio Adriatic — Legal & Privacy Pages

Static GitHub Pages site hosting official privacy policies and legal pages for games published by **Studio Adriatic**.

## Published URLs

- **Index:** https://kristijandraca.github.io/studio-adriatic-legal/
- **Pair Paws Privacy Policy:** https://kristijandraca.github.io/studio-adriatic-legal/pair-paws-privacy-policy/

## Adding another game's privacy policy

1. Create a folder `<game-slug>-privacy-policy/` with an `index.html` referencing `../styles.css`.
2. Add a link to it in `index.html`.
3. Commit and push to `main`.

## Optional custom subdomain

To serve these pages under `https://legal.studioadriatic.com/pair-paws-privacy-policy/` without changing your Linkie page on `studioadriatic.com`:

1. Add a `CNAME` DNS record for `legal` pointing to `kristijandraca.github.io`.
2. Set `legal.studioadriatic.com` as the Custom domain in **Repository Settings → Pages** and enable **Enforce HTTPS**.
