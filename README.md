# 着せ替え (Dress-Up)
1. Push these files (including the hidden `.github` folder) to the `main` branch.
2. Repo Settings → Pages → Source: **GitHub Actions**.
3. The Actions tab shows the deploy and the site URL.

## Using your own art
Put transparent PNGs (600×1280, same pose) in `site/assets/`, then in `site/index.html`
replace an item's SVG with `png('assets/your-file.png')`.
