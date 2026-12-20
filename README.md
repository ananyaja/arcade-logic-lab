# Arcade Logic Lab

A minimal, zero-build repository for studying deterministic game logic in HTML, CSS, and JavaScript—hosted on GitHub Pages.

> **Attribution:** I did not invent these games or their core algorithms. This repository is a study sandbox built on the work of the creators, mathematicians, and open-source developers credited below.

## Scope
- **In scope:** The landing hub (`index.html`), repository documentation (`README.md`), license (`LICENSE`), and ignore rules (`.gitignore`), kept intentionally small while the repository is frozen at its initial baseline.
- **Out of scope:** Unbuilt game folders (`chess/`, `tetris/`, `sudoku/`, `minesweeper/`), backend services, accounts, leaderboards, or commercial claims.

## Status

| Game | Status | Core Concept |
| :--- | :--- | :--- |
| **Chess** | Next | Turn-based state + Minimax with alpha-beta pruning |
| **Tetris** | Planned | 2D matrix rotation and collision detection |
| **Sudoku** | Planned | Row / column / 3×3 constraint satisfaction |
| **Minesweeper** | Planned | Grid adjacency counts and flood-fill reveal |

## Structure

```text
arcade-logic-lab/
├── .gitignore
├── index.html
├── LICENSE
└── README.md
```

## Key Takeaways

- Freezing at the initial baseline prevents half-finished scaffolding from piling up before a single game loop is verified.
- Reusing or borrowing selected helper snippets from prior builds is fine for learning velocity, as long as boundaries and provenance stay honest.
- A Google Colab notebook (`.ipynb`) serves as local proof of work if GitHub pushes are delayed.

## Stack Boundaries

- **Static Web Layer:** Plain HTML, CSS, and client-side JavaScript only (no build pipeline or server).
- **Game Logic Layer:** When added later, each game stays isolated in its own subfolder with no shared cross-game coupling.
- **OS / Desktop Layer:** Local utilities (such as Windows `.bat` timers or shell scripts) stay out of this repository.

## Credits

- **Chess:** Evolved from Chaturanga (ancient India, c. 6th century CE) through Shatranj into modern rules codified by FIDE.
- **Tetris:** Created by Alexey Pajitnov (1984).
- **Sudoku:** Modern *Number Place* form popularized by Howard Garns (1979); named and popularized by Maki Kaji and Nikoli (1984); rooted in Latin squares (Leonhard Euler).
- **Minesweeper:** Classic Windows version co-created by Curt Johnson and Robert Donner (Microsoft, 1990).
- **Minimax & Alpha-Beta Pruning:** Minimax theorem formalized by John von Neumann (1928); alpha-beta pruning developed independently in the late 1950s–1960s (John McCarthy, Allen Newell, Herbert A. Simon, Arthur Samuel).
- **Libraries (planned for Chess):** `chess.js` by Jeff Hlywa (BSD-2-Clause) and `chessboard.js` by Chris Oakman (MIT).
- **Code reuse & AI assistance:** Selected snippets are adapted from earlier reference implementations and drafted with AI assistance, then manually checked before committing.

## License

This repository's code and documentation are released under the [MIT License](https://www.google.com/search?q=./LICENSE). Historical game rules and third-party libraries remain under their respective terms.
