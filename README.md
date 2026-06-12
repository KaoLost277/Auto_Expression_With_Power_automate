# AutoExpresso

AutoExpresso is a lightweight JSON viewer that helps you inspect payloads and quickly generate reliable Power Automate paths and expressions.

## What It Does

- Upload or paste JSON and render it as an expandable tree.
- Search keys and values in real time.
- Copy either:
  - Plain JSON-like paths (when PA Action is empty), or
  - Power Automate expressions (when PA Action is provided).
- Optionally wrap copied expressions as `@{...}`.
- Handles common malformed input issues (for example, trailing commas) before parsing.

## Run the App

This project is a single HTML file app.

### Option 1: Open directly

1. Open `AutoExpresso.html` in your browser.

### Option 2: Use a local static server

1. From the project folder, run:
   ```bash
   python -m http.server
   ```
2. Open the URL shown in your terminal (commonly `http://localhost:8000`).

## How To Use

1. Load JSON
   - Click **Upload JSON** to open a `.json` file, or
   - Click **Paste Text**, paste your payload, then click **Render JSON**.

2. Expand and inspect
   - Click arrows or brackets to collapse/expand objects and arrays.
   - Hover over any row to reveal the copy button.

3. (Optional) Configure Power Automate mode
   - In **PA Action**, enter your base action, for example:
     - `outputs('Compose')`
     - `body('Parse_JSON')`
   - Decide output style:
     - Checkbox OFF: copy plain expression.
     - Checkbox ON: copy wrapped expression as `@{...}`.

4. Copy a path/expression
   - Click the copy icon on the field you need.
   - Tooltip previews the exact text that will be copied.

5. Search
   - Use **Search key or value...** to highlight matches.
   - Non-matching branches auto-collapse to help focus on results.

## Copy Output Behavior

### A) PA Action is empty

Copied output is a readable path, for example:

- `customer.address.city`
- `items[0].name`

### B) PA Action is filled, wrapper OFF

Copied output becomes a Power Automate expression, for example:

- `outputs('Compose')?['customer']?['address']?['city']`
- `outputs('Compose')?['items']?[0]?['name']`

### C) PA Action is filled, wrapper ON

Same as above, but wrapped as:

- `@{outputs('Compose')?['customer']?['address']?['city']}`

## Notes

- Object keys containing a single quote are safely escaped for Power Automate.
- If parsing fails, the app shows a detailed error message in the UI.
- For best results, provide valid JSON whenever possible.

## Project Structure

- `AutoExpresso.html`: Complete app (UI + styles + JavaScript logic).
