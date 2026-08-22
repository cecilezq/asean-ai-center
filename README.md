# ASEAN AI Innovation Center · 东盟AI创新中心

Runjian (M) Sdn Bhd — bilingual briefing deck, 13 slides.

A single self-contained HTML page. All images are embedded; no external
requests, no build step, no dependencies. Works online or offline.

## Publish

1. Push to GitHub, then **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
2. Once the URL exists, fill it into the link-preview tags:

   ```bash
   sed -i '' 's|__SITE_URL__|https://YOURNAME.github.io/REPO|g' index.html
   git commit -am "set site url" && git push
   ```

   Without this, pasting the link in WeChat/Slack shows no preview card.

## Controls

| Key | Action |
|-----|--------|
| `←` `→` `Space` | Navigate — or tap the left / right half of the screen |
| `Home` / `End` | First / last slide |
| `L` | Language — EN + 中文 / English / 中文 |
| `E` | Edit mode — click any text to change it, then export |
| `F` | Fullscreen |
| `P` | Print / export to PDF |
| `?` | Keyboard help |

Append `#7` to the URL to open directly on slide 7.
Phones in portrait get a rotate prompt; landscape shows the deck full size.

## Editing

Press `E`, click text to edit, then **导出 HTML**. Replace `index.html` with the
exported file, then commit and push.

## Still to fill in

- Slide 13 application email (orange placeholder in the deck)
- `__SITE_URL__` in the meta tags, per step 2 above
