# AGENTS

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

## Agent Behavior In This Repo
- Prefer small, surgical edits in AutoExpresso.html.
- Avoid refactors that split files unless the user asks for restructuring.
- When adding logic, keep functions readable and side effects localized.
- Do not change theme or language direction unless explicitly requested.
