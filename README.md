# 21st Century Flight School: home page mockup (V4)

Community Aviation home page concept. Static HTML, no build step.

**This is a mockup.** Invented data is marked `PLACEHOLDER` in code comments and with a visible "Sample" tag. The page is `noindex, nofollow`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Main page. Uses local images and videos from `img/` and `vid/`. Open it in a browser or serve the folder. |
| `img/`, `vid/` | Images (AI-generated with Recraft, plus partner logos) and low-res background video loops. |
| `staging/index.html` | Single-file version used for Vercel preview deploys. Images point to Recraft URLs, videos to Wistia. |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Page structure

Hero, features (scroll story), value props, Discovery+ (main CTA), how it works, partner logos, master instructors and steward, pathways, PPL program and price, comparison table, stats, testimonial, school finder, community, courses, goal quiz, talk to your steward (booking calendar mock), financing, closing CTA.

## Before launch

- Replace every `PLACEHOLDER` and "Sample" item with real data.
- Confirm logo use with Blackstar, Thrustmaster, Varjo and Avemco.
- Replace the mock booking calendar with the real tool (Calendly, Cal.com or similar).
- Replace AI images of invented instructors with real photos.
