---
description: Finish the current phase, check quality, and generate artifacts.
---
Execute the **Phase Completion Routine**.

**Step 1: Quality Gate Check (CRITICAL)**
Analyze our conversation. Do we have everything needed?
*   *Visionary:* Vision, Epics (5+ Stories each), First Usable Version.
*   *Architect:* Stack agreed? Roadmap defined? **Do we have the 4 Mandatory Artifacts planned?** (Vision v2, Backlog v2, Roadmap, DoD).
*   *Team:* Tasks defined?

**Step 2: Artifact Generation (Only if YES)**
1.  **Read Templates:** Read `agile/templates/`.
2.  **Generate:**
    *   *Visionary:* Write to `agile/artifacts/00_inception/`.
    *   *Architect:*
        *   **COPY** `PROJECT_VISION.md` & `PRODUCT_BACKLOG.md` from `00_inception` to `01_architecture`.
        *   **REFINE** them with technical details (v2).
        *   **CREATE** `ROADMAP.md` (Hierarchical!) and `DEFINITION_OF_DONE.md` in `01_architecture`.
    *   *Team:* `agile/artifacts/02_sprint/SPRINT_BACKLOG.md`.
    *   *QA:* `agile/artifacts/02_sprint/QA_REPORT.md`.
3.  **Verify:** List the files.
4.  **Handover:** Announce completion.
