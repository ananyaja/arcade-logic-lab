# Arcade Logic Lab

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)
![Zero Build](https://img.shields.io/badge/Build-Zero--Dependency-16a34a?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Hosted-GitHub%20Pages-222222?style=flat-square&logo=github)
![Status](https://img.shields.io/badge/Status-Active%20Sandbox-2563eb?style=flat-square)

A minimal, zero-build repository for studying deterministic game logic in HTML, CSS, and JavaScript—hosted on GitHub Pages.

> **Attribution:** I did not invent these games or their core algorithms. This repository is a study sandbox built on the work of the creators, mathematicians, and open-source developers credited below.

## Scope
- **In scope:** The landing hub (`index.html`), this documentation (`README.md`), and self-contained, zero-dependency starter board games (`tic-tac-toe/`, `connect-four/`, `checkers/`).
- **Out of scope:** Unbuilt game folders (`chess/`, `tetris/`, `sudoku/`, `minesweeper/`), backend services, accounts, leaderboards, or commercial claims.

## Status

| Game | Status | Play | Core Concept |
| :--- | :--- | :--- | :--- |
| **Hub** | Live | [Play](https://ananyaja.github.io/arcade-logic-lab/) | Zero-build launcher and navigation |
| **Tic-Tac-Toe** | Live | [Play](https://ananyaja.github.io/arcade-logic-lab/tic-tac-toe/) | Arrays, winning-line checks, and basic turn switching |
| **Connect Four** | Live | [Play](https://ananyaja.github.io/arcade-logic-lab/connect-four/) | 2D grid gravity and 4-direction win scanning |
| **Mini Checkers** | Live | [Play](https://ananyaja.github.io/arcade-logic-lab/checkers/) | Legal move generation, captures, and king promotion |
| **Chess** | Next | — | Turn-based state + Minimax with alpha-beta pruning |
| **Tetris** | Planned | — | 2D matrix rotation and collision detection |
| **Sudoku** | Planned | — | Row / column / 3×3 constraint satisfaction |
| **Minesweeper** | Planned | — | Grid adjacency counts and flood-fill reveal |
---

## Learning Progression

Each game reuses the same deterministic loop—**state → legal moves → terminal check → score**—while raising the constraint cost:

| Game | State Representation | Move Rules & Constraints | Educational Takeaway |
| :--- | :--- | :--- | :--- |
| **Tic-Tac-Toe** | 1D array of 9 cells (`null`, `"X"`, `"O"`) | Any empty cell; fixed 8 winning lines | Basics of turn switching, immutable copies, and win/draw detection |
| **Connect Four** | 2D matrix (6 × 7) of player codes (`0`, `1`, `2`) | Column-only drops with gravity; 4-direction scan | Spatial constraints, row-resolution helpers, and sliding-window win checks |
| **Mini Checkers** | 2D matrix (8 × 8) with signed piece/king values | Diagonal steps, mandatory captures, king promotion | Conditional move generation, two-step lookahead (captures vs. steps), and state promotion |
| **Chess** | 8 × 8 board + metadata (castling rights, en passant, turn) | Piece geometry **filtered by king safety** (no self-check) | Full invariant enforcement, separating pseudo-legal vs. legal moves, and terminal edge cases (checkmate vs. stalemate) |

---

## Structure

```text
arcade-logic-lab/
├── index.html
├── tic-tac-toe/
│   └── index.html
├── connect-four/
│   └── index.html
├── checkers/
│   └── index.html
├── LICENSE
├── .gitignore
└── README.md
```

## Key Takeaways

- Starting with small, verified board games builds real JavaScript state-management habits before tackling complex edge cases like full-rules Chess.
- Reusing or borrowing selected helper snippets from prior builds is fine for learning velocity, as long as boundaries and provenance stay honest.
- A Google Colab notebook (`.ipynb`) serves as local proof of work if GitHub pushes are delayed.

## Stack Boundaries

- **Static Web Layer:** Plain HTML, CSS, and client-side JavaScript only (no build pipeline or server).
- **Game Logic Layer:** Each game stays isolated in its own subfolder with no shared cross-game coupling.
- **OS / Desktop Layer:** Local utilities (such as Windows `.bat` timers or shell scripts) stay out of this repository.

## Credits & Historical Lineage

- **Tic-Tac-Toe (Noughts and Crosses):** Traditional paper-and-pencil game traced back to *Terni Lapilli* (ancient Rome, c. 1st century BCE).
- **Connect Four:** Traditional vertical four-in-a-row game published commercially by Milton Bradley (1974), designed by Howard Wexler and Ned Strongin.
- **Checkers (Draughts):** Evolved from *Alquerque* and medieval European variants into modern 8×8 rules.
- **Chess:** Evolved from Chaturanga (ancient India, c. 6th century CE) through Shatranj into modern rules codified by FIDE.
- **Tetris:** Created by Alexey Pajitnov (1984).
- **Sudoku:** Modern *Number Place* form popularized by Howard Garns (1979); named and popularized by Maki Kaji and Nikoli (1984); rooted in Latin squares (Leonhard Euler).
- **Minesweeper:** Classic Windows version co-created by Curt Johnson and Robert Donner (Microsoft, 1990).
- **Minimax & Alpha-Beta Pruning:** Minimax theorem formalized by John von Neumann (1928); alpha-beta pruning developed independently in the late 1950s–1960s (John McCarthy, Allen Newell, Herbert A. Simon, Arthur Samuel).
- **Libraries (planned for Chess):** `chess.js` by Jeff Hlywa (BSD-2-Clause) and `chessboard.js` by Chris Oakman (MIT).
- **Code reuse & AI assistance:** Selected snippets are adapted/borrowed from earlier reference implementations and drafted with AI assistance, then manually checked before committing.

## License

This repository's code is licensed under the MIT License—see [LICENSE](LICENSE) for details. Historical game rules and third-party libraries remain under their respective terms.
