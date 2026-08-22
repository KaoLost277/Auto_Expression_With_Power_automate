# AGENTS & Project Guidelines

## Project Snapshot
- Single-file web app in AutoExpresso.html.
- No build system, package manager, or test runner is configured.
- UI and inline comments are English.
- Current visual direction is VS Code-like dark theme.

## Fast Start
- Run locally by opening AutoExpresso.html in a browser.
- For a local server workflow, use any static server (for example: python -m http.server) and open the file path.

## Where To Work
- Main implementation: AutoExpresso.html
- JavaScript logic is embedded in a script block near the end of the file.
- Styling uses Tailwind utility classes plus custom CSS variables and gradients in the head style block.

## Code Conventions
- Keep everything in plain client-side HTML/CSS/JavaScript unless explicitly requested otherwise.
- Preserve existing DOM ids because event listeners depend on exact id names.
- Keep XSS protections intact by routing rendered text through escapeHTML.
- Preserve Power Automate path/expression behavior in buildTree and getFinalCopyText.
- Preserve the PA wrapper toggle behavior (plain expression vs @{...}).
- Keep user-facing text in English unless the user explicitly asks for another language.
- Do not add heavy dependencies or bundlers for small edits.

## Validation Checklist For Changes
- Load page and verify file upload still parses valid JSON.
- Verify paste flow works from toggle button to render button.
- Confirm search highlighting still marks keys and values.
- Confirm copy button behavior for both:
  - plain path mode (empty PA action input)
  - Power Automate expression mode (PA action input provided, wrapper off)
  - wrapped Power Automate mode (PA action input provided, wrapper on => @{...})
- Verify malformed JSON shows the error panel and does not break UI interaction.
- Verify dark theme contrast remains readable for keys, values, brackets, and hover states.

## Common Pitfalls
- sanitizeJSON uses regex-based repair; broad regex changes can unintentionally alter valid payloads.
- display path and Power Automate path are separate formats; updating one without the other causes copy bugs.
- Recursive tree rendering relies on wrapper/content/children structure and toggle wiring; small DOM structure changes can break collapse/expand.
- Changing generated Tailwind class strings inside buildTree can break readability in dark mode.

## UI & Visual Design Guardrails
- **No Emojis**: Do NOT use emojis anywhere in the UI (buttons, headings, alerts, placeholders, or labels). Use clean SVG / Lucide icons or plain text instead.
- **No Color Gradients on Buttons**: Buttons must use solid, flat colors (e.g. `bg-slate-800`, `bg-sky-600`, `bg-zinc-800`) rather than gradient fades (`bg-gradient-to-r`, etc.).
- **No Glowing / Neon Effects**: Avoid neon glow animations, ambient blur orbs, glowing drop shadows (`shadow-sky-500/25`, `blur-2xl`), or pulsating neon effects.
- **Flat, Elegant & Minimalist Aesthetic**: Use subtle, refined dark/neutral tones (e.g. slate, zinc, neutral grays), crisp thin borders (`border-slate-700/80` or `border-zinc-800`), clean typography, and purposeful micro-interactions with flat hover states.

## Git & Branching Workflow Guardrails
- **Branch-First Principle**: NEVER write or commit code directly on the `main` branch. Every feature, enhancement, bug fix, or refactor MUST be developed on its own dedicated working branch.
- **Branch Naming Standard**:
  - `feature/<feature-name>`: For new capabilities and UI features (e.g. `feature/multi-copy`, `feature/parse-json-schema`).
  - `fix/<bug-name>`: For bug fixes and regression resolutions (e.g. `fix/coalesce-expression-quotes`).
  - `refactor/<name>`: For code cleanups and structure improvements without functional change.
  - `chore/<name>`: For documentation, config, or agent rule updates.
- **Mandatory Pre-Flight Branch Check**:
  - Before making any code modifications, the Agent must verify the current active branch using `git branch --show-current`.
  - If the active branch is `main` or if a new independent task is starting, the Agent MUST create and checkout a new branch (e.g. `git checkout -b feature/<name>`) from the latest stable base and announce the branch name in the plan.
- **Easy Rollback & Isolation**:
  - Keeping development strictly on feature branches ensures that if any issue, regression, or dead end occurs, changes can be cleanly discarded (`git checkout main`, `git branch -D ...`) or reverted without impacting the stable codebase.

## Agent Behavior In This Repo
- Always perform the Mandatory Pre-Flight Branch Check before modifying files; never work directly on `main`.
- Prefer small, surgical edits in AutoExpresso.html.
- Avoid refactors that split files unless the user asks for restructuring.
- When adding logic, keep functions readable and side effects localized.
- Strictly adhere to the UI & Visual Design Guardrails (no emojis, no gradients, no glows, flat and elegant).
- Do not change theme or language direction unless explicitly requested.
