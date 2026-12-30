# artifacts

Amazing artifacts made by AI.

A daily collection of small, self-contained browser games and interactive pages with a desi touch. Each artifact lives in its own folder as a single `index.html` with no build step and no dependencies.

**Play them all on one page: [usamadev326.github.io/artifacts](https://usamadev326.github.io/artifacts/)**

## Artifacts

| Artifact | Description |
| --- | --- |
| [Kite Clash](bo-kata/) | Basant kite-fighting over Lahore. Cross strings and saw through your rivals' kites. |
| [Lights Out](load-shedding/) | Find the items on Mum's list in a dark room with a torch, swat mosquitoes and manage the battery. |
| [Lantern Drift](lantern-drift/) | Paper boat with a diya on the night Ravi. Collect diyas to keep the lau alive, ride combos and dodge bhanwar, rocks and logs. |
| [Maze Quest](maze-quest/) | Torch-lit galiyan of Andaroon Lahore. Grab jalebis and the chabi, reach the darwaza and escape Moti the kutta. |
| [Moonlight Moth](moonlight-moth/) | Parwana and shama in a haveli room. Fly close to the flame for a x5 multiplier without singeing your wings. |
| [Paper Skies](paper-skies/) | Steer a paper plane through golden rings while dodging clouds and wind gusts. |
| [Street Hoops](tokri/) | Slingshot a football into a basket on the street wall while the crowd cheers. |
| [Offline Dino](net-gaya/) | The internet is down. Run the dino from Cholistan to Hunza before the buffering wheel catches it. |

## Run locally

Open any artifact's `index.html` directly in a browser, or serve the repo:

```bash
npx serve .
```

Then visit `http://localhost:3000/<artifact-folder>/`.

## Structure

```
artifacts/
├── <artifact-name>/
│   └── index.html
├── previews/         # gameplay GIFs and stills for the arcade page
├── index.html        # arcade page that plays every game in place
├── GAMES-REVIEW.md   # review and fix plan for the games
└── README.md
```

New artifacts are added daily, one folder per artifact.

## Controls

All games work on desktop and mobile. Tap or click once to start and enable sound.

| Artifact | Controls |
| --- | --- |
| Kite Clash | Drag anywhere or arrow keys |
| Lights Out | Move the torch, tap items and mosquitoes |
| Lantern Drift | Drag, touch or WASD |
| Maze Quest | Swipe, tap, arrows or WASD |
| Moonlight Moth | Pointer, touch or WASD |
| Paper Skies | Pointer, touch or arrow keys |
| Street Hoops | Pull back and release, or arrow keys and space |
| Offline Dino | Space or tap to jump, down arrow or swipe down to duck |

## Built with

- Plain HTML, CSS and JavaScript on a single `<canvas>`
- Web Audio API for all sound effects, no audio files
- Google Fonts: Rozha One, Noto Nastaliq Urdu and IBM Plex Mono
- `localStorage` for best scores

## Adding a new artifact

1. Create a new folder with a short kebab-case name, e.g. `my-game/`.
2. Put the whole artifact in a single `my-game/index.html`.
3. Add a row for it in the Artifacts and Controls tables above.
4. Add it to the `GAMES` list in the root `index.html`, with a GIF and JPG in `previews/`.
5. Commit it on its own with a message like `Usama: "My Game - short description"`.
