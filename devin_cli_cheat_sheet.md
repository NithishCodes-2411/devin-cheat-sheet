# Devin CLI Cheat Sheet

A quick-reference guide for using **Devin CLI** for AI-assisted software
development, coding, debugging, and repository management.

> **Version note:** Devin CLI commands and features can change. Check
> `devin --help` and the official documentation for the commands
> supported by your installed version. Do not assume every slash command
> below is available in every release.

## 1. Basic commands

  Command             Purpose
  ------------------- ----------------------------
  `devin`             Launch Devin CLI
  `devin --help`      Display available commands
  `devin --version`   Check installed version

Authentication and account commands may vary by release. Use the CLI
help or official documentation rather than assuming `devin login` or
`devin logout` exists.

## 2. Working with your codebase

Use prompts like these inside Devin:

  Task                 Example prompt
  -------------------- --------------------------------------------------------
  Understand project   `Explain this codebase architecture.`
  Find entry point     `Identify the application entry point.`
  Add a feature        `Implement JWT authentication.`
  Fix a bug            `Find and fix the race condition in server.js.`
  Refactor             `Refactor this module using clean architecture.`
  Write tests          `Add unit tests for this service.`
  Review code          `Review this repository for bugs and security issues.`
  Explain code         `Explain how this function works.`

## 3. Git workflow

  Task             Command
  ---------------- --------------------------------
  Check changes    `git status`
  View changes     `git diff`
  Create branch    `git checkout -b feature/name`
  Stage changes    `git add .`
  Commit changes   `git commit -m "Add feature"`
  View history     `git log --oneline`
  Switch branch    `git checkout branch-name`

**Useful Devin prompt:**

``` text
Before making changes:
1. Inspect the repository.
2. Understand the existing architecture.
3. Create a feature branch.
4. Implement the requested feature.
5. Run tests and linting.
6. Summarize all changes.
Do not commit or push without my approval.
```

## 4. Devin CLI slash commands

These are examples of commands that may be available inside the
interactive CLI. Availability and exact syntax can vary by version; run
`/help` to see the commands supported by your installation.

  Command      What it does
  ------------ ---------------------------------------------
  `/help`      Show available commands
  `/plan`      Plan before making changes, if supported
  `/ask`       Ask a question, if supported
  `/model`     Change AI model, if supported
  `/fast`      Switch to a faster model, if supported
  `/loop`      Iterate on implementation, if supported
  `/btw`       Ask a side question, if supported
  `/recap`     Summarize the session, if supported
  `/compact`   Compress conversation context, if supported
  `/context`   Inspect context usage, if supported
  `/fork`      Branch the current session, if supported
  `/revert`    Revert to an earlier step, if supported
  `/resume`    Resume a previous session, if supported
  `/handoff`   Transfer work to Devin Cloud, if supported
  `/mcp`       Inspect connected MCP servers, if supported
  `/share`     Share a session, if supported
  `/exit`      Exit the CLI, if supported

## 5. Permission modes

Permission modes and shortcuts depend on the CLI release and
configuration. Check `/help` or the official documentation before
relying on a specific mode.

  Mode           General behaviour
  -------------- -------------------------------------------
  Normal         Requests approval for certain actions
  Accept Edits   Automatically accepts workspace edits
  Bypass         Automatically approves tool actions
  Autonomous     Runs with configured sandbox restrictions

**Safety:** Avoid broad approval or bypass modes in unfamiliar
repositories. Review filesystem, shell, network, and secret-access
permissions before allowing unattended execution.

## 6. Useful terminal shortcuts

Keyboard shortcuts can vary by version and terminal. Check the CLI's
help or documentation for the current list. Common terminal controls
include:

  Shortcut          Typical action
  ----------------- -------------------------------------------------
  `Ctrl + C`        Interrupt a running command
  `Esc`             Cancel or dismiss an operation, where supported
  `Shift + Enter`   Insert a newline in some prompt interfaces

## 7. Starting Devin from a terminal

``` bash
# Navigate to your project
cd ~/projects/my-project

# Launch Devin
devin

# Ask a one-off question (if supported by your version)
devin -p "Explain the authentication flow"

# Check available options
devin --help
```

Do not assume session flags such as `-c` or `-r` are supported; verify
them with `devin --help`.

## 8. Prompt engineering templates

### A. Build a feature

``` text
Implement [FEATURE].

First inspect the existing architecture.
Follow the existing coding conventions.
Avoid unnecessary dependencies.
Add appropriate tests.
Run the tests and report the results.
```

### B. Debug an issue

``` text
Investigate this issue: [BUG].

1. Reproduce the issue.
2. Identify the root cause.
3. Explain the problem.
4. Implement the smallest safe fix.
5. Add regression tests.
6. Verify the fix.
```

### C. Code review

``` text
Review the current changes.

Focus on:
- Security vulnerabilities
- Race conditions
- Performance
- Error handling
- Code maintainability
- Test coverage

Do not modify any files.
Report findings by severity with file references.
```

### D. Refactoring

``` text
Refactor [MODULE].

Requirements:
- Preserve existing functionality.
- Follow SOLID principles.
- Avoid unnecessary abstractions.
- Maintain backward compatibility.
- Add tests where necessary.
```

## 9. MCP integration

If your Devin CLI version supports MCP, use its help or MCP command to
inspect the configured servers and available tools.

Example task prompt:

``` text
Inspect the configured MCP servers.

For each server:
1. Identify its connection type.
2. List available tools.
3. Check for connection errors.
4. Explain which tools are available to this project.
```

Do not assume a particular MCP slash command exists until you verify it
in your installation.

## 10. Project-level instructions with AGENTS.md

Create an `AGENTS.md` file in your repository root to document project
conventions and instructions for coding agents.

Example:

``` markdown
# Project Instructions

## Architecture
- Follow the existing architecture.
- Keep business logic separate from API routes.
- Use modular services.

## Coding Standards
- Follow SOLID principles.
- Use type hints.
- Write clean, maintainable code.
- Avoid unnecessary dependencies.

## Testing
- Add unit tests for new functionality.
- Run tests before completing tasks.

## Git
- Never push without approval.
- Never commit without approval.
- Do not modify unrelated files.

## Security
- Never expose secrets.
- Validate external inputs.
- Follow secure coding practices.
```

Check Devin's current documentation to confirm which repository
instruction files and locations it reads.

## 11. Installation and updates (macOS)

Installation method may change. Follow the current official Devin CLI
installation instructions. If Homebrew support is documented for your
release, use the documented cask name.

``` bash
# Check whether Devin is installed
which devin

# Check version and available options
devin --version
devin --help
```

## 12. Recommended daily workflow

1.  **Open your repository:** `cd my-project && devin`
2.  **Understand before coding:** Ask Devin to inspect the architecture,
    dependencies, and relevant files.
3.  **Plan:** Request a short implementation plan before making changes.
4.  **Implement:** Give Devin one clearly scoped task at a time.
5.  **Review:** Ask Devin to inspect its changes for correctness and
    security.
6.  **Validate:** Run tests, inspect `git diff`, and check for
    unintended changes.
7.  **Finish safely:** Commit or push only after reviewing and approving
    the changes.

**Recommended default cycle:**

`Understand → Plan → Implement → Review → Test → Approve`

## Official resources

-   [Devin documentation](https://docs.devin.ai/)
-   [Devin CLI documentation](https://docs.devin.ai/)
