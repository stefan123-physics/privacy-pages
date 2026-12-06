# Privacy pages for apps

Static privacy policies for the apps published by Stefan. Plain HTML and one
stylesheet, with no build step and no web fonts or scripts, so the pages make no
third-party requests.

| App | Page |
|---|---|
| Animal Guesses (`com.raimonvibe.animalguesses2`) | `/animal-guesses/privacy/` |
| Gloss: Beautiful Words (`com.raimonvibe.beautiful_words`) | `/gloss/privacy/` |
| Music Guesses (`com.raimonvibe.musicguesses`) | `/music-guesses/privacy/` |
| Wonders and Hope (`com.raimonvibe.wonders`) | `/wonders-and-hope/privacy/` |

## Adding an app

1. Copy `gloss/privacy/index.html` to `<app>/privacy/index.html` and rewrite it for that app.
2. Add a line for it to the list in `index.html`.

## Preview locally

```bash
npx serve .
```

Then open http://localhost:3000/gloss/privacy/.

## Deploy

Import the GitHub repository in Vercel. Set **Framework Preset** to **Other**, and leave the
build command and output directory empty. The policy is then at
`https://<project>.vercel.app/gloss/privacy/`. That is the URL to give Google Play Console and
the Google Cloud OAuth consent screen.
