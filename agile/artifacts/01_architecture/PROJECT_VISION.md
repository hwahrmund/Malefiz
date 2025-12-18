# 🔭 Project Vision: Malefiz (Barricade)

**Date:** 2025-12-18
**Status:** Architecture Defined (v2)

## 1. Elevator Pitch
*For casual gamers who enjoy classic strategy board games, Malefiz is a digital multiplayer browser game that provides an authentic Barricade experience with friends or AI. Unlike physical board games, our product allows flexible 1-4 player matches with instant setup and AI opponents to ensure a full game every time.*

## 2. Business Goals
*   Deliver a playable, bug-free implementation of the classic Malefiz rules.
*   Enable seamless multiplayer connectivity on a local network.
*   Provide challenging AI opponents to allow single-player or partial-group play.

## 3. Scope & Constraints
*   **In Scope:**
    *   Standard Malefiz board layout and rules (5 pieces/player, dice 1-6).
    *   Browser-based UI (React/TypeScript).
    *   Localhost "Online" Multiplayer (Node.js + Socket.io).
    *   AI Bots for missing players (Heuristic-based).
    *   Lobby system to join games.
*   **Out of Scope:**
    *   Public Internet hosting (deployment to cloud).
    *   3D Graphics or complex animations (keep it simple/2D first).
    *   Custom rule variations or map editors.
    *   Persistent accounts or leaderboards.
*   **Risks:**
    *   Complexity of real-time multiplayer state synchronization.
    *   Creating an AI that is "smart enough" to be fun but not impossible.

## 4. Roadmap (The Epics)
*   **Epic 1: The Core Game Engine** - Implement the board, pieces, dice, and movement validation (Single-player Hotseat prototype).
*   **Epic 2: Multiplayer Infrastructure** - Separate Client and Server, allowing multiple browsers to connect and sync the game state.
*   **Epic 3: AI Opponents** - Implement the logic for computer players to take valid and strategic turns.

## 5. Technical Strategy
*   **Frontend:** **React** (initialized via Vite) using **TypeScript**. Chosen for robust state management of the complex board game logic.
*   **Backend:** **Node.js** with **Socket.io**. chosen for low-latency real-time event capability (essential for multiplayer sync).
*   **Language:** **TypeScript** across the full stack to ensure type safety and share types (e.g., `GameState` interfaces) between client and server.
*   **AI:** **Heuristic Algorithms**. A simplified "Greedy" approach (prioritizing forward movement and capturing) rather than full Minimax, to keep complexity manageable for the MVP.
