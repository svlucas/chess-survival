# Chess Survival ♟️

A strategic turn-based survivor roguelike built with Phaser 3, where you control a Queen fighting against waves of traditional chess pieces.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

---

## 🎮 Play

Open `chess_survival.html` in any modern browser — no build step or external assets required.

### Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

---

### 2. Gameplay & Enemies
---

## 🎯 How to Play

* **Movement**: Click on any valid square to move your Queen (horizontally, vertically, or diagonally).
* **Capturing**: Move onto an enemy piece's square to capture it.
* **Survival**: You lose if an enemy piece moves onto your square. Stay out of their attack range!
* **Waves**: New enemies spawn after a set number of turns or when the board is cleared.
* **Turns**: Each move counts as a turn. Keep an eye on the "Next Wave" counter.

---

## 👾 Enemies

Each enemy piece follows its traditional chess movement but behaves with unique AI logic:

| Enemy       | Behaviour                                |
| ----------- | ---------------------------------------- |
| **Pawn** | Moves forward; captures diagonally. Promotes to a Queen if it reaches the bottom! |
| **Rook** | Moves in straight lines to align with and charge at you. |
| **Knight** | Jumps in "L" patterns to surround you from unexpected angles. |
| **Bishop** | Patrols diagonals, trying to strike from a distance. |
| **Queen** | The ultimate threat. Moves in all directions with high aggression. |
---

## 🏆 Achievements

Unlock 14 unique achievements by mastering the game mechanics, such as:

* **Fast Checkmate**: Clear a wave in under 3 turns.
* **Peasant Revolt**: Capture 500 Pawns in total.
* **Hardcore Veteran**: Reach Wave 50 on Hardcore difficulty.
* **Tourist**: Visit all 4 corners of the board in a single game.

---

## ⚙️ Settings & Features

| Option        | Description                                  |
| ------------- | -------------------------------------------- |
| **Language** | English / Português / Español                |
| **Difficulty**| Casual / Normal / Hardcore (Reduced turns)   |
| **Stats** | Track high scores, total waves, and captures |
| **Share** | Integrated modal to share scores to Twitter/WhatsApp |

---

## 🛠 Tech

* [Phaser 3.60](https://phaser.io/) — game engine.
* **Procedural Art**: All graphics are generated via code using HTML5 Canvas — no external image files.
* **Single File**: The entire game (logic, assets, and styles) is contained in a single HTML file.
---

## 🤖 AI Assistance

This project was developed with the assistance of AI tools (Gemini by Google) for logic optimization, internationalization, and UI implementation.

---

## 📜 License

Copyright (C) 2026 svlucas

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version**.

This program is distributed in the hope that it will be useful, but **without any warranty**; without even the implied warranty of merchantability or fitness for a particular purpose. See the GNU General Public License for more details.