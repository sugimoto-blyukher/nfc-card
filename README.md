# nfc-card

誰かに説明する用のNFC名刺サイト。

- URL: https://card.sugimoto.fun
- Japanese / English
- Static HTML and CSS; no JavaScript or build step
- vCard 3.0

## Local preview

```sh
python3 -m http.server 8000 --directory docs
```

## Deployment

GitHub Pages serves `docs/`. For the GitHub Actions publishing source, use the deployment workflow when configured. For branch-based publishing, select `main` and `/docs` in Settings → Pages.

Custom domain: `card.sugimoto.fun` (CNAME target: `sugimoto-blyukher.github.io`).
