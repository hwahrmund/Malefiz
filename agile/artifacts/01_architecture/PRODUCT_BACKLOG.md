# Product Backlog: Malefiz (Barricade)

Status: **Refined (v2)** - Ready for Development

## 🏷️ Legend
*   `[FEAT]` **Feature:** Value for the user.
*   `[ARCH]` **Architecture:** Technical foundation.
*   `[SPIKE]` **Research:** Investigation tasks.

---

## 🚀 Epic 1: The Core Game Engine (Sprint 1-3)
**Goal:** A fully playable "Hotseat" version on one screen.

### Sprint 1: The Board & State
*   `[ARCH]` **Story 1.1: React & TypeScript Setup**
    *   **Task:** Initialize Vite project with React + TS.
    *   **Task:** Configure ESLint/Prettier.
    *   **Task:** Create basic folder structure (`src/components`, `src/game-logic`).
    *   **DoD:** `npm start` renders a clean page without errors.

*   `[FEAT]` **Story 1.2: Rendering the Grid**
    *   **Task:** Define the Board Data Structure (Array of Nodes/Tiles).
    *   **Task:** Hardcode the specific Malefiz map layout (Graph of connections).
    *   **Task:** Create `BoardComponent` to render the nodes visually.
    *   **DoD:** Visual representation of the full empty board.

*   `[FEAT]` **Story 1.3: Rendering Pieces**
    *   **Task:** Define `Player` and `Piece` types.
    *   **Task:** Render 5 pieces per player in their "House" (Start zones).
    *   **Task:** Render Barricades in their default positions.
    *   **DoD:** Board looks like the real physical game setup.

### Sprint 2: Movement Logic
*   `[FEAT]` **Story 2.1: The Dice**
    *   **Task:** Create a `Dice` component (Button + Visual).
    *   **Task:** Implement RNG logic (1-6).
    *   **DoD:** Clicking roll displays a number.

*   `[FEAT]` **Story 2.2: Valid Move Calculation (The Brain)**
    *   **Task:** Implement BFS/DFS algorithm to find reachable nodes based on dice roll.
    *   **Task:** Filter invalid moves (cannot walk backwards, cannot land on own color).
    *   **DoD:** When a piece is clicked, valid target nodes are highlighted.

*   `[FEAT]` **Story 2.3: Execution**
    *   **Task:** Handle click on target node to update State.
    *   **Task:** Animate or snap piece to new location.
    *   **DoD:** Piece moves to the target.

### Sprint 3: The Rules Engine
*   `[FEAT]` **Story 3.1: Barricade Mechanics**
    *   **Task:** Logic for "Landing on Barricade" -> Remove from board.
    *   **Task:** UI State for "Holding Barricade" (Mouse cursor or status text).
    *   **Task:** Logic for "Placing Barricade" (Any empty spot except row 1).
    *   **DoD:** Capturing and replacing works correctly.

*   `[FEAT]` **Story 3.2: Combat & Winning**
    *   **Task:** Logic for "Landing on Opponent" -> Send opponent home.
    *   **Task:** Logic for "Landing on Goal" (Must be exact roll?).
    *   **DoD:** Game announces winner when goal is reached.

---

## 🌐 Epic 2: Multiplayer Infrastructure (Sprint 4-6)
**Goal:** Play across the network.

### Sprint 4: Connectivity
*   `[ARCH]` **Story 4.1: Server Setup**
    *   **Task:** Create `server/` folder with `package.json`.
    *   **Task:** Install `express`, `socket.io`.
    *   **Task:** Create basic HTTP server serving the React build.

*   `[FEAT]` **Story 4.2: Handshake**
    *   **Task:** Client connects to Server.
    *   **Task:** Server assigns a `socket.id`.
    *   **DoD:** Console logs "Player connected".

### Sprint 5: State Sync
*   `[ARCH]` **Story 5.1: Shared Types**
    *   **Task:** Extract `GameState` interface to a shared package or folder.
    *   **Task:** Ensure Server is the "Source of Truth".

*   `[FEAT]` **Story 5.2: Broadcasting Moves**
    *   **Task:** Client sends `EVENT_MOVE_PIECE` -> Server updates State -> Server broadcasts `EVENT_GAME_UPDATE`.
    *   **DoD:** Two browser windows stay in perfect sync.

### Sprint 6: Lobby
*   `[FEAT]` **Story 6.1: Room Management**
    *   **Task:** "Create Game" / "Join Game" buttons.
    *   **Task:** Assign Colors to seats (Host=Red, P2=Green, etc.).

---

## 🤖 Epic 3: AI Opponents (Sprint 7)
**Goal:** Single player experience.

*   `[FEAT]` **Story 7.1: Bot Framework**
    *   **Task:** Create `Bot` class that implements `Player` interface.
    *   **Task:** Trigger Bot turn automatically when previous player finishes.

*   `[FEAT]` **Story 7.2: Heuristic Logic**
    *   **Task:** Evaluate all valid moves.
    *   **Task:** Score: +10 for kicking opponent, +5 for moving forward, +100 for winning.
    *   **DoD:** Bot plays a sensible game without crashing.
