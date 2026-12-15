# CocoPocket — landing page

The public, English landing page for **CocoPocket**, with a free-sample request form.

## What's here

```
index.html          the whole page (CSS + a little JS inline, no build step, no CDN)
assets/             optimised images used by the page
  coco-mascot.jpg   512→480px mascot logo (from the YouTube channel profile art)
  char-dino.jpg     🦖 Dino Captain   poster
  char-unicorn.jpg  🦄 Pastel Unicorn poster
  char-bear.jpg     🐻 Fluffy Baby Bear poster
  char-astronaut.jpg🚀 Little Astronaut poster
  favicon-64.png, apple-touch-icon.png
.nojekyll           tells GitHub Pages to serve the files as-is
```

## Sections

1. **Hero** — mascot, headline "A Personalized Birthday Wish From Their Favorite Character", CTA.
2. **Characters** — the four characters, each card links to the first public short.
3. **How it works** — pick a name & character → we craft the video → free delivery by email.
4. **Sample** — link out to the 20-second short on YouTube.
5. **Free sample request** — the Google Form, embedded and also linked in a new tab.
6. **FAQ + final CTA + footer** (YouTube channel link).

## The form

- Title: `CocoPocket — Free Personalized Birthday Video`
- Responder link: https://docs.google.com/forms/d/e/1FAIpQLSckWevfxMH5j3TPac-EQWFZhMl8pJaxSHGggeHMRxmpBNg8ZA/viewform
- Edit link: https://docs.google.com/forms/d/1-u0UUOeBamYKvck1lgkj8y87X0AlfQXugA_2GRw1hes/edit
- Questions: name (required) · character (required, radio) · email (required) · birthday date or note (optional)
- Responses stay in the form's Responses tab (Google Sheets link can be added any time).

The form URL appears in `index.html` in **three** places (embed `src`, the "open in a new tab"
button, and the fallback link). If the form is ever replaced, update all three — search for `docs.google.com/forms`.

## Publishing

GitHub Pages serves the repository root:

- Repository: https://github.com/ftsosi813-sys/cocopocket
- Live site: https://ftsosi813-sys.github.io/cocopocket/

```bash
git add -A && git commit -m "CocoPocket landing page"
git push origin main
```

The repo also carries a `gh-pages` branch with the same content, in case Pages is pointed at it
instead of `main`.

## Editing tips

- Palette and spacing live in `:root` at the top of `index.html` (`--cream`, `--mint-deep`, `--ink`, …).
- Fonts are the system's rounded sans (ui-rounded / SF Pro Rounded / Nunito / Segoe UI) —
  nothing is downloaded, so the page renders offline and fast.
- Replace a poster by dropping a new JPG at the same path with the same 9:16 shape.
