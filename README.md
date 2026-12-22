# For Shilpi ♥ — A Little Proposal Game

A romantic, fully playable mini-game built as one HTML page. Made with love by Niteesh for Shilpi Prajapati.

Built with Three.js (bundled inside the file), so it needs no server and no installation.

## What it does

1. **Intro screen:** "Shilpi" in big script with a start button and an optional photo picker.
2. **Catch the hearts:** 3D hearts and roses float up the screen. Tap one to catch it and a Hindi shayari appears. Catch 8 to continue.
3. **The proposal:** "शिल्पी, क्या तुम हमेशा के लिए मेरी बनोगी?" with a Yes button that grows and a No button that runs away. After 7 tries the No button turns into "हाँ 💖", so the only answer is yes.
4. **Celebration:** a rotating 3D heart, a rain of roses, floating shayari cards, and "I love you" in 116 languages, each in its own script. A button opens the full list.
5. **Music:** a soft generated tune plays after you tap Start. The speaker button in the corner mutes it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game: page, styles and code in one file |
| `README.md` | This guide |

If your file is still named `Shilpi_Proposal_Game.html`, rename it to `index.html`.

## Run it on your computer

Double-click `index.html` and open it in Chrome or Edge. It works offline. The fonts need internet, but without it a plainer fallback font is used.

## Host it on Replit

1. On replit.com, click **Create App** and choose the **HTML, CSS, JS** template.
2. Delete the starter `index.html`, `style.css` and `script.js`.
3. Upload this `index.html` into the project root.
4. Click **Run** to preview, then **Deploy** and choose **Static** (public directory `/`, no build command).
5. Share the link with Shilpi only.

## Customise it

The game code inside `index.html` is minified, so the variable names are not readable. The easiest ways to change it:

- **Small text changes:** open `index.html` in a text editor and search for the exact text you want to change, for example a shayari line or the words "My dearest Shilpi". Replace it with your own and save. Keep the surrounding quotes and punctuation.
- **Bigger changes** (more hearts to catch, different shayari, your photos built in, a new final message): ask Claude and it will rebuild the file for you.

## Tips before you show her

- Play through the whole thing once yourself first.
- Test on your phone, since she will most likely open it there.
- Tap Start to begin the music, because browsers block sound until the first tap.
- Add her photos on the intro screen to put them in the card carousel. They only last for that session.

## Notes

- The shayari lines are original. The "I love you" phrases come from the model's own knowledge and web research, so check the rarer languages with a native speaker.
- There are over 7,000 languages in the world, so no list can be complete. This one has 116.

With love, Niteesh ♥
