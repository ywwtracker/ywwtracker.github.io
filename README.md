# The Young Woman Within

A free app for the teen girls of The Young Woman Within at Kingdom Church Phoenix. It helps them check in with how they feel, find a verse and a prayer, track their cycle, and build daily habits.

## What's in the app

**Today**
- Pick a feeling from six color groups (mad, afraid, sad, happy, calm, strong) and see a verse and a prayer for it
- Save cards to a prayer jar
- Check off daily habits and see your streak
- Log when your period starts, continues, or ends

**Cycle**
- Monthly calendar to log period days and flow
- Track how you felt each day (cramps, headache, mood and more) and add notes
- See your average cycle and period length and when your next period may start
- A note to talk to a parent or doctor if something looks off

**Pray**
- Your saved prayer jar cards
- Write and save your own prayers
- All 36 feelings with their verses and prayers

**Help**
- Call or text 988, call 911, and a link to Take It Down
- Save up to three trusted adults to call or text
- Change your name or delete all your data

## Privacy

Everything a girl enters stays on her own phone, in her browser. There are no accounts, no sign-in, and no server. Nobody else can see it, including the church. If she clears her browser data or gets a new phone, her data does not come with her.

## Add it to your home screen

- **iPhone:** open the link in Safari, tap Share, then Add to Home Screen
- **Android:** open the link in Chrome, tap the menu, then Add to Home screen

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets the app install to a home screen |
| `sw.js` | Lets the app open without internet after the first visit |
| `icon-192.png`, `icon-512.png` | Home screen icons |

## Hosting

This repo is set up to publish with Netlify or GitHub Pages. There is no build step.

- **Netlify:** Add new site › Import an existing project › GitHub › pick this repo. Leave the build command blank and set the publish directory to `/`.
- **GitHub Pages:** Settings › Pages › Deploy from a branch › `main` › `/ (root)`.

To make a change, edit or upload the file here and commit. The live app updates within a minute.

If you change `index.html`, also change `yww-v1` to `yww-v2` (and so on) at the top of `sw.js`, so phones load the new version instead of the saved one.

## Scripture

Verses are from the World English Bible and the Bible in Basic English, both in the public domain.

---

The Young Woman Within · The Woman Within Health & Wellness Workshop · Kingdom Church Phoenix
