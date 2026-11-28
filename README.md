# GDG-UX-design
# GDG on Campus RVCE: Interface Unlocked

A single-page website for the Google Developer Group on Campus chapter at RV College of Engineering, Bengaluru. 

## Visual design

- **Palette and style:** Google blue, red, yellow and green on a light grey background, with thick black outlines and hard offset shadows. This follows the GDG logo sticker style (arrows, slashes, braces, hashes and pills).
- **Hero:** An inline SVG illustration of a futuristic RVCE campus, with a floating GDG logo sign, a drone, skybridges, the pixel T-Rex and a SEE asteroid.
- **Light and dark mode:** A sun and moon switch in the header. It follows the system setting on first load and remembers your choice.
- **Typography:** Outfit for headings and Figtree for body text.

## Features

| Area | What it does |
| --- | --- |
| Home | Hero, countdown to the next event, upcoming events, latest recap and the dino game |
| Events | Search and filter by type (Workshop, Talk, Hackathon, Online) and by Upcoming or Past |
| Event detail | Date, venue, description, and recap links for past events |
| Team | Profile cards with expandable bios and links |
| Dino game | Endless runner with college buildings obstacles, tank power-up and a leaderboard |

## Dino game rules

- **Controls:** Tap the game area or press Space or Up Arrow to jump. Hold Down Arrow, or swipe down on a touch screen, to roll.
- **Buildings:** Jump over single, double or triple college blocks. Triples are the rarest.
- **Pterosaurs:** Jump over the red pterosaurs tagged CIE or EL EVALUATION.
- **Tank:** Clearing a triple block spawns the RVCE tank pickup. It lets you smash through any obstacle for 10 seconds.
- **SEE asteroids:** Roll under them. The first one after the tank ends is guaranteed, and they also appear at random later in a run.
- **Name box:** The name field under the game sets the name shown on the leaderboard.

## Technologies used

- **HTML5:** semantic markup, a single self-contained file
- **CSS3:** custom properties for theming, Grid and Flexbox, no framework
- **Vanilla JavaScript (ES2020):** hash-based routing, rendering and game logic, with no build step or dependencies
- **Inline SVG:** the logo, campus illustration, sun and moon switch and decorative shapes
- **Canvas 2D API:** the dino game, with pixel sprites drawn from string maps
- **Google Fonts:** Outfit and Figtree
- **Claude Artifacts runtime**, used only for the shared leaderboard:
  - `db` capability: stores each player's best score in a `scores` collection
  - `user` capability: identifies the player so each person writes only their own row
- **Web Storage:** `localStorage` for the theme and player name, wrapped in `try/catch`

## Project structure

```text
.
├── index.html   # the entire site: markup, styles and scripts
└── README.md
