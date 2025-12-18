# Agile AI Agent Team (v1.0 - Inception & Architecture Edition)

This is the framework for AI-assisted agile software development.
**This release focuses on the early phases of project definition and architectural planning.**

## 📦 Installation

1.  Copy the `agile/` folder into the root directory of your project.
2.  Install the agents and commands into your OpenCode configuration:

    ```bash
    mkdir -p .opencode/agent .opencode/command
    cp agile/agent/*.md .opencode/agent/
    cp agile/agent/commands/*.md .opencode/command/
    ```

## 🚀 Start

Start the process with the **Visionary Agent**:

1.  Open OpenCode.
2.  Type `/visionary-start-interview`.
3.  Let the agent guide you through the interview until the Vision and Backlog are established.
4.  End the phase with `/phase-complete`.

## 👥 The Team (In this Release)

*   **@visionary (Phase 0):** Helps you define the Vision and Backlog. Creates `PROJECT_VISION.md` and `PRODUCT_BACKLOG.md` in `agile/artifacts/00_inception/`.
*   **@architect (Phase 1):** Checks the technology, defines the stack, and creates the Roadmap. Creates `ROADMAP.md` in `agile/artifacts/01_architecture/`.

*Note: Agents for implementation (Team, QA) will follow in a later release.*
