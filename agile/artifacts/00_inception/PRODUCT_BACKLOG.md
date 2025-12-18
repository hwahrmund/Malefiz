# Product Backlog: Malefiz (Barricade)

Status: **Inception**

## 🏷️ Legend
*   `[FEAT]` **Feature:** Value for the user.
*   `[ARCH]` **Architecture:** Technical foundation.

---

## 🚀 High Priority (Ready)

### Epic 1: The Core Game Engine
**Goal (Business Value):** Establish the fundamental rules and visuals so we can play the game locally before worrying about networking.
**Experience:** I see the board. I can roll a die. I can move my pieces. The game stops me from cheating (illegal moves).

*   `[ARCH]` **Story 1.1: Project Skeleton**
    *   **As a** Developer
    *   **I want to** have a basic HTML/JS project structure with a build script
    *   **So that** I can start coding the game logic.
    *   **Demo:** `npm start` opens a "Hello Malefiz" page.

*   `[FEAT]` **Story 1.2: The Board & Pieces**
    *   **As a** Player
    *   **I want to** see the Malefiz board with my 5 starting pieces
    *   **So that** I know where the game begins.
    *   **Demo:** A visible board grid with home bases filled with colored tokens.

*   `[FEAT]` **Story 1.3: Dice & Movement**
    *   **As a** Player
    *   **I want to** roll a die and move a piece that many steps
    *   **So that** I can advance toward the goal.
    *   *Acceptance Criteria:*
        *   Click "Roll" -> Random 1-6.
        *   Click Piece -> Highlights valid destination.
        *   Cannot move through barricades.
        *   Cannot land on own color.

*   `[FEAT]` **Story 1.4: Barricade Mechanics**
    *   **As a** Player
    *   **I want to** capture barricades and place them anywhere
    *   **So that** I can block my opponents.
    *   *Acceptance Criteria:*
        *   Landing on a Barricade removes it.
        *   Player must immediately place the barricade on an empty spot (except lowest row).

### Epic 2: Multiplayer Infrastructure
**Goal:** Enable play across different screens.

*   `[ARCH]` **Story 2.1: Game Server**
    *   **As a** Developer
    *   **I want to** implement a WebSocket server (e.g., Socket.io)
    *   **So that** multiple clients can communicate.

*   `[FEAT]` **Story 2.2: Lobby & Sync**
    *   **As a** Player
    *   **I want to** join a game room and see opponent moves in real-time
    *   **So that** we play the same game.

### Epic 3: AI Opponents
**Goal:** Fill empty seats with bots.

*   `[FEAT]` **Story 3.1: Basic Bot**
    *   **As a** Solo Player
    *   **I want** the computer to take a turn automatically
    *   **So that** I can play even without 3 friends.
