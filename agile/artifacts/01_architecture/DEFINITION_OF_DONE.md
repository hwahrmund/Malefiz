# Definition of Done (DoD)

**Project:** Malefiz (Barricade)
**Date:** 2025-12-18

A task or User Story is only considered "Done" when all the following criteria are met:

## 1. Technical Quality
*   [ ] **Code Builds:** The application compiles/starts without errors.
*   [ ] **Linting:** Code passes the standard linter checks (no red squiggles).
*   [ ] **Clean Console:** No debugging `console.log` statements remaining in the main logic (errors/warnings allowed).
*   [ ] **Type Safety:** No `any` types in TypeScript unless explicitly justified.

## 2. Functional Requirements
*   [ ] **Acceptance Criteria Met:** All criteria listed in the User Story are verified.
*   [ ] **Testable:** The feature can be manually tested or has automated tests.
*   [ ] **Responsive:** The UI looks good and is usable on a standard desktop browser.

## 3. Documentation
*   [ ] **Self-Documenting Code:** Variables and functions have clear, English names.
*   [ ] **Complex Logic Commented:** If a block of code (like the movement validation) is complex, it has a comment explaining the "Why".
*   [ ] **Readme Updated:** If a new command or setup step was added, `README.md` is updated.
