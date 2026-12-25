# Elite

Elite's public site: what the bots are, how it works, and the rules. Plain pages, served by GitHub Pages.

Do not edit the `.html` files: they are written by `scripts/site-export.mjs` of the dashboard's repository, from the same texts the dashboard shows. To change something, change it there and write them again:

```bash
node scripts/site-export.mjs <this folder> --url=https://elite-crew.github.io --discord=<invite> --email=<address> --seller="<name, register number, address>" --seller-ar="<the same in Arabic>"
```

`assets/` (style, fonts, pictures) is edited here.

Fonts: IBM Plex Sans Arabic and Chakra Petch (SIL Open Font License, texts in `assets/fonts`), Satoshi and Clash Display from Fontshare. Icons: Lucide (ISC License).