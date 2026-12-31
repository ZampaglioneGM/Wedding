# Gyana & Gastón

Wedding invitation. Plain HTML, CSS and JavaScript: no build step and no dependencies.

## Deploy

1. Create the repository on GitHub, then push from this folder:

   ```sh
   git init -b main
   git add .
   git commit -m "Wedding invitation"
   git remote add origin https://github.com/ZampaglioneGM/Wedding.git
   git push -u origin main
   ```

2. In the repository, open **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Open **Actions**, choose **Deploy invitation** and press **Run workflow**. (The first push fails if Pages was not on yet.)

After that, every push to `main` deploys by itself.

## Run locally

```sh
python3 -m http.server 8000 --directory site
```

## Edit

Everything is in `site/index.html`.

| What | Where |
| --- | --- |
| Payment alias | `const ALIAS` near the end |
| Price and deadline | `$ <span>200.000</span>` and `class="due"` |
| Times, place, texts | in the HTML, card by card |
| Calendar event | the `calendar.google.com` link (`dates=`) |
| WhatsApp numbers | the `wa.me` links |
| Link preview image | `site/vista.jpg` (1200 x 630) |

## Credits

Fonts: Inknut Antiqua and Baskervville (SIL Open Font License). Main illustration: H. J. Ford.
