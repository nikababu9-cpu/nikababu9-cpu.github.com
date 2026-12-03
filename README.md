# ♟️ Chess Game

A clean, interactive, and fully functional Chess game built for the web (or desktop). Play against a friend locally or test your skills against a built-in AI opponent.

---

## ✨ Features

* **Full Chess Ruleset:** Supports all standard chess rules, including:
  * Castling (Kingside and Queenside)
  * *En passant* captures
  * Pawn promotion (Queen, Rook, Bishop, Knight)
  * Check, Checkmate, and Stalemate detection
* **Game Modes:**
  * **Player vs. Player (PvP):** Local pass-and-play mode.
  * **Player vs. AI (PvE):** Challenge the computer *(adjust or remove if not applicable)*.
* **Interactive UI:**
  * Legal move highlighting when selecting a piece.
  * Visual indicators for the last move made and when a King is in check.
  * Captured pieces display and move history log.
* **Game Controls:** Undo move, restart game, and flip board orientation.

---

## 🛠️ Tech Stack

*(Update this section to match the exact technologies used in your project)*

* **Frontend / UI:** HTML5, CSS3, JavaScript (or React / Python / etc.)
* **Logic / Engine:** Custom Move Validation Engine (or `chess.js` / Stockfish)
* **Styling:** Tailwind CSS / Custom CSS

---

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine.

### Prerequisites

Make sure you have the following installed:
* A modern web browser (Chrome, Firefox, Edge, Safari)
* *(Optional)* [Node.js](https://nodejs.org/) or [Python](https://www.python.org/) if running a local development server.

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-chess-repo.git
   cd your-chess-repo
   ```

2. **Launch the game:**
   * **If using plain HTML/JS:** Simply open the `index.html` file directly in your web browser.
   * **If using Node/React:**
     ```bash
     npm install
     npm start
     ```
   * **If using Python:**
     ```bash
     python main.py
     ```

---

## 🎮 How to Play

1. **White** always moves first.
2. Click or tap on any of your pieces to see all valid moves highlighted on the board.
3. Click on a highlighted square to move the piece there.
4. The game automatically detects **Check**, **Checkmate**, and **Draw** conditions, announcing the winner at the end of the match.

---

## 📂 Project Structure

```text
chess-game/
├── index.html          # Main entry point (or main.py / App.jsx)
├── style.css           # Board and piece styling
├── script.js           # Core game logic and move validation
├── assets/             # Chess piece images/SVGs and sound effects
└── README.md           # Project documentation
```

---

## 🔮 Future Improvements

* [ ] Online multiplayer support using WebSockets.
* [ ] Adjustable AI difficulty levels (Minimax with Alpha-Beta pruning).
* [ ] Game timer / Blitz and Bullet modes.
* [ ] PGN (Portable Game Notation) import and export.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).