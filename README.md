# Hill Climb Game

Browser-based physics driving game built with **vanilla JavaScript**, **HTML5 Canvas**, and an **MVC architecture** — featuring menu, settings, gameplay loop, tilt/keyboard controls, and high-score persistence.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-22c55e?logo=githubpages&logoColor=white)](https://dj-rom.github.io/Hill_Climb/project%20Hill%20Climb/src/view/view_main/main_game_start.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)

---

## Live Demo

- **Start Game:** [Play Hill Climb](https://dj-rom.github.io/Hill_Climb/project%20Hill%20Climb/src/view/view_main/main_game_start.html)
- **Main Menu:** [Open Menu](https://dj-rom.github.io/Hill_Climb/project%20Hill%20Climb/src/view/view_menu/menu.html)

## Features

- **Custom HTML5 Canvas Gameplay** — procedural driving physics, acceleration/braking, and mobile tilt sensitivity support.
- **MVC Architecture** — cleanly separates `model/` (game state, settings, results, persistence), `view/` (menu, game screen, settings, leaderboard UI), and `Controller/` (input handling and navigation).
- **Settings & Results Views** — configurable controls/preferences and persisted score records via AJAX helper utilities.

## Project Structure

```text
Hill_Climb/
└── project Hill Climb/
    └── src/
        ├── Controller/
        │   ├── Controller_main/      # Gameplay input & tilt handling
        │   ├── Controller_menu/      # Menu navigation controller
        │   ├── Controller_result/    # Results screen controller
        │   └── Controller_setting/   # Settings controller
        ├── model/
        │   ├── model_main/           # Game loop & physics state
        │   ├── model_menu/           # Menu state logic
        │   ├── model_result/         # Score & results storage
        │   ├── model_setting/        # Settings persistence
        │   └── ajax.js               # Async persistence helper
        └── view/                     # HTML views & responsive CSS
```

## Quick Start

Open `project Hill Climb/src/view/view_menu/menu.html` using any local static HTTP server (e.g., VS Code Live Server or `npx serve`).

```bash
git clone https://github.com/Dj-Rom/Hill_Climb.git
cd Hill_Climb
npx serve "project Hill Climb/src"
```

## Author

**Aleh Kapusta** — Full-Stack Developer (.NET / TypeScript / React / Angular)  
[GitHub](https://github.com/Dj-Rom) · [LinkedIn](https://pl.linkedin.com/in/aleh-kapusta) · [Telegram](https://t.me/DjRomPoland)
