# Strategic Roadmap: Malefiz

**Strategy:** We will build the game **"Inside-Out"**.
1.  **First:** The Logic (Board, Rules) in isolation.
2.  **Second:** The Network (Connecting players).
3.  **Third:** The Intelligence (Bots).

This ensures we always have a playable product, even if networking or AI gets delayed.

---

## 🗓️ Phase 1: The Core Foundation (Weeks 1-2)
*Focus: A fully playable Single-Player "Hotseat" version.*

*   **Sprint 1: The Board & State**
    *   Goal: Render the board and pieces using React.
    *   Deliverable: A static board where pieces render in correct start positions.
*   **Sprint 2: Movement Logic**
    *   Goal: Implement Dice rolling and valid move calculation.
    *   Deliverable: Click-to-move functionality, respecting simple collisions.
*   **Sprint 3: The Rules Engine**
    *   Goal: Capture mechanics and Barricade logic.
    *   Deliverable: Full implementation of Barricade capture and placement. Win condition check.

## 🗓️ Phase 2: Multiplayer & Networking (Weeks 3-4)
*Focus: Moving from local state to shared server state.*

*   **Sprint 4: The Server Hello**
    *   Goal: Set up Node.js + Socket.io and connect the Client.
    *   Deliverable: A simple "Chat" or "Lobby" confirming connection.
*   **Sprint 5: State Synchronization**
    *   Goal: Move the Game State from React-only to Server-authoritative.
    *   Deliverable: Player A moves, Player B sees it instantly.
*   **Sprint 6: Turn Management**
    *   Goal: Enforce turn order and player identity (Seat 1 can only move Red).
    *   Deliverable: A full multiplayer match flow (Lobby -> Game -> Win).

## 🗓️ Phase 3: Artificial Intelligence (Week 5)
*Focus: Filling the empty seats.*

*   **Sprint 7: The "Greedy" Bot**
    *   Goal: A bot that rolls and picks the move that advances it furthest.
    *   Deliverable: Single player vs 3 Bots.
