<div align="center">

# ⚖️ Fancy Dress 2 · Balancing Act

**A 3D storybook with a balance-scale game inside: weigh everyday objects in blocks across four levels.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Web Audio](https://img.shields.io/badge/Web_Audio-API-555555?style=flat-square)

<img src="assets/cover%20page.webp" width="100%" alt="The Fancy Dress Competition - 2 cover: two children beside a balance holding a toy bus and a toy car">

</div>

## About

*The Fancy Dress Competition - 2* is an interactive flipbook for young learners
about measuring weight. Nine animated story pages lead to **Balancing Act**, a
game played inside the book: children add blocks to a balance until it matches
an object, compare two objects by their block counts, and say which is heavier.
The game is a Unity learning game rebuilt in plain HTML, CSS and JavaScript so it
runs in any browser with no plugin or WebGL build.

## Highlights

- **3D hardcover flipbook** that opens on the Play tap, with page turns by
  corner arrows, keyboard or dragging a page
- **Balancing Act game** on page 9 with four levels: a book and a pencil box, a
  bottle and a mug, a teddy bear and a doll, a pumpkin and a watermelon
- In the game: add and remove blocks, check the balance, get a "try again" on a
  wrong count, voice-over synced with typed instructions, and a confetti cheer
  on each correct answer
- **Story-first pacing**: on a first read, Next appears only after a page's clip
  has played or the game is finished, with a gold glow pulse
- **Page-turn hint** (a hand and a ghost page peel) 5 seconds after a clip ends
- **Loading bar** that preloads the book and the whole game, so the game page
  opens instantly
- The game expands to fill the screen on its own **Let's Go** button and shrinks
  back into the book when it's done
- **Replay** on The End, a rotate prompt in portrait, and reduced-motion support

## How to play

1. Open the book in landscape and wait for the loading bar to fill.
2. Tap **Play** on the cover.
3. Watch each story clip, then tap the forward arrow or drag the page to turn.
4. On the game page, tap **Let's Go**. In each level, add or remove blocks
   until the balance is level, then check your answer.
5. Finish the story and tap **Replay** on The End to read again.

## Tech stack

- HTML5, CSS3 (3D transforms, keyframe animation) and vanilla JavaScript,
  with no framework and no build step
- Game: a hand-written runtime that recreates the original Unity scene layout,
  animations and level logic in the DOM, embedded in an `<iframe>` and
  connected to the book with `postMessage`
- Web Audio API for the synthesised celebration sound
- WebM (VP9 + Opus) video, WebP images, Ogg audio
- Google Fonts: Fredoka and Patrick Hand; Lilita One in the game

## Run locally

```bash
git clone https://github.com/aniketchauhan-star/fancy-dress-2.git
cd fancy-dress-2
npx serve .
```

Then open the URL that `serve` prints (`python3 -m http.server 8000` works too).
The game can also be opened on its own from `game/index.html`.

## Project structure

```
fancy-dress-2/
├── index.html        # page shell, 3D cover, loading bar, game overlay
├── script.js         # flip engine, page list, nav gates, preloader, overlay
├── styles.css        # red-and-gold theme, layout and animations
├── sfx-data.js       # page-flip sounds inlined as base64
├── assets/           # story clips 1–9, first-frame posters, cover, Play button
├── sfx/              # page-flip and cover-flip sounds
├── game/             # Balancing Act: the HTML/JS game
│   ├── index.html
│   ├── js/           # engine, level controllers, voice-over sync, embed bridge
│   ├── css/
│   ├── assets/       # sprites, voice-over clips, font
│   ├── god-mode/     # developer and QA tools (not deployed)
│   └── README.md     # how the game was rebuilt, level answers, known gaps
└── .vercelignore     # keeps dev tools and notes out of the deploy
```

More detail on the game is in [game/README.md](game/README.md),
[game/final-qa-report.md](game/final-qa-report.md) and
[game/ASSET-AUDIT.md](game/ASSET-AUDIT.md).

## Credits

Design & development: **Aniket Chauhan**, UI/UX Designer & Developer
