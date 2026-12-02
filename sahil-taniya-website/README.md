# Sahil weds Taniya – wedding website

## Files
| File | What it is |
|---|---|
| `index.html` | The whole website (design, events, music, animations, blessings) |
| `logo.webp` | S&T monogram |
| `groom.webp` | Groom on ghodi (timeline badge) |
| `ganesha.webp`, `shagun.webp`, `cocktail.webp`, `saant.webp`, `baraat.webp`, `reception.webp` | Event animations |
| `chetan.webp`, `abhishek.webp`, `rajat.webp` | Groom's gang photos |
| `wishes.json` | Wishes shown in the scrolling banner |

## Quick edits (in index.html, search with Ctrl+F)
- **Names / baraat date / WhatsApp number** → `const CFG=`
  - WhatsApp: digits only with country code, e.g. `whatsapp:"919876543210"`
- **Venues and map links** → `const PLACES=`
- **Events** → `const events=[`
  - Add a time: `time:"7:00 PM",` inside an event
  - Change text: `one:` (short line), `about:` (details), `exp:[...]` (bullets)
  - Change animation: `img:"file.webp"`
- **Groom's gang** → `const gang=[`
- **Footer text** → `With love from the Manhas family.`

## Add wishes to the banner
Edit `wishes.json`:
```json
[
  {"name":"Chetan Manhas","text":"Wishing you a lifetime of love!"},
  {"name":"Rajat Sharma","text":"Congratulations, bhai!"}
]
```
(The banner only loads `wishes.json` when the site is hosted, e.g. on GitHub Pages, or via VS Code Live Server.)

## Preview locally in VS Code
Install the **Live Server** extension → right-click `index.html` → **Open with Live Server**.

## Publish updates to GitHub
```
git add .
git commit -m "Update website"
git push
```
GitHub Pages refreshes in about 1 minute.
