<div align="center">

# ⚡ AutoExpresso
### Power Automate JSON Expression Studio & Schema Synthesizer
**Stop writing tedious Power Automate expressions manually. Inspect JSON, generate null-safe expressions, and synthesize schemas in seconds.**

[![Vercel Deployment](https://img.shields.io/badge/Deploy-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com)
[![Power Automate Compatible](https://img.shields.io/badge/Platform-Power%20Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)](https://powerautomate.microsoft.com)
[![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind%20CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Version](https://img.shields.io/badge/Version-v2.0-blueviolet?style=for-the-badge)](https://github.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=for-the-badge)](LICENSE)

<br/>

[🚀 Live Demo](#run-the-app) • [✨ Key Features](#-key-features) • [📊 System Architecture](#-system-architecture) • [💡 Expression Cheatsheet](#-expression-output-matrix) • [🇹🇭 ภาษาไทย](#-บทสรุปภาษาไทย-thai-summary)

---

</div>

## 📖 Overview

**AutoExpresso** is a modern, client-side developer studio designed specifically for **Microsoft Power Automate**, **Azure Logic Apps**, and **Power Apps** developers. 

Transform raw and complex API payloads into precision-crafted Power Automate expressions (`outputs('Action')?['field']`), batch extract multiple keys at once, apply null-safe fallback handling, and generate instant **Parse JSON Schemas** with zero server overhead.

---

## 📊 System Architecture

### 1. Data Pipeline & Engine Flow

AutoExpresso parses raw (and even dirty) JSON strings, normalizes them into an expandable AST node tree, and syntactically bridges paths into Power Platform expression formats:

```mermaid
flowchart TD
    classDef input fill:#0284c7,stroke:#0369a1,stroke-width:2px,color:#fff;
    classDef engine fill:#6366f1,stroke:#4f46e5,stroke-width:2px,color:#fff;
    classDef output fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff;
    classDef action fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff;

    A["📥 Raw JSON Payload<br/>File / Clipboard / Dirty text"]:::input --> B["🛡️ Tolerant Parser Engine<br/>Sanitize Trailing Commas & Escapes"]:::engine
    B --> C["🌳 Reactive AST Tree Renderer<br/>Filter, Highlight & Multi-Select"]:::engine
    
    C --> D{"🎯 Configured Target"}
    
    D -->|Empty Prefix| E["Plain Dot / Array Path<br/>items[0].user.name"]:::output
    D -->|PA Action Prefix| F["⚡ Power Automate Expression Engine"]:::action
    
    F --> G1["Standard Safe Access<br/>outputs('Compose')?['user']?['name']"]:::output
    F --> G2["Wrapped Expression<br/>@{outputs('Compose')?['user']}"]:::output
    F --> G3["Null-Safe Fallback<br/>if(empty(...), '', ...)"]:::output
    F --> G4["Batch Multi-Copy<br/>Merged JSON / Comma List"]:::output

    C --> H["📐 Schema Synthesizer"]:::action
    H --> I["📑 JSON Schema for Parse JSON Action"]:::output
```

---

### 2. User Journey & Interactive Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Power Automate Developer
    participant UI as AutoExpresso Studio
    participant Engine as Expression Engine
    participant Clipboard as System Clipboard

    Dev->>UI: 1. Paste JSON or Load File
    UI->>UI: Auto-clean, validate & build visual tree
    Dev->>UI: 2. Set PA Action Prefix (e.g. outputs('Get_Item'))
    Dev->>UI: 3. Search key/value or Multi-select nodes
    Dev->>UI: 4. Click Copy or Toggle Null-Safe Mode
    UI->>Engine: Transform node path to PA syntax
    Engine->>Clipboard: Write formula to Clipboard
    Dev->>Dev: 5. Paste directly into Power Automate Action! 🚀
```

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>⚡ Instant Power Automate Formatter</h3>
      <ul>
        <li>Auto-generate <code>outputs('Action')?['property']</code> safely.</li>
        <li>Automatic single-quote escaping (e.g., <code>it's</code> &rarr; <code>it''s</code>).</li>
        <li>One-click toggle for raw expression vs <code>@{...}</code> wrapped interpolation.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>📑 Parse JSON Schema Generator</h3>
      <ul>
        <li>Generate complete, standard-compliant JSON Schemas directly from your payload.</li>
        <li>Perfect drop-in for Power Automate's <b>Parse JSON</b> action schema field.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🛡️ Null-Safe Fallback Modes</h3>
      <ul>
        <li>Generate formulas with built-in null checking: <code>if(empty(path), '', path)</code> or <code>coalesce(path, '')</code>.</li>
        <li>Prevent flow runtime failures caused by missing object properties.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🎯 Multi-Select & Batch Copy</h3>
      <ul>
        <li>Select multiple tree nodes with <code>Ctrl</code> / <code>Shift</code> + Click.</li>
        <li>Copy as combined JSON object, multiline expressions, or comma-separated lists.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🔍 Real-Time Filter & Search</h3>
      <ul>
        <li>Instant regex/text filtering across keys and nested values.</li>
        <li>Automatic auto-expansion of matching branches and collapsing of irrelevant nodes.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🌓 Modern Minimalist UI & Dark Mode</h3>
      <ul>
        <li>Engineered with Tailwind CSS and sleek dark mode support.</li>
        <li>Zero latency, 100% client-side — your confidential payloads never leave your browser.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 💡 Expression Output Matrix

| Power Automate Action Input | Node Path | Wrapper Mode | Copied Result |
| :--- | :--- | :---: | :--- |
| *(Empty)* | `order.customer.email` | OFF | `order.customer.email` |
| `outputs('Get_Order')?['body']` | `order.items[0].id` | OFF | `outputs('Get_Order')?['body']?['order']?['items']?[0]?['id']` |
| `outputs('Get_Order')?['body']` | `order.items[0].id` | **ON** | `@{outputs('Get_Order')?['body']?['order']?['items']?[0]?['id']}` |
| `item()` | `employee.name` | OFF | `item()?['employee']?['name']` |
| `body('Parse_JSON')` | `status` | OFF | `body('Parse_JSON')?['status']` |

---

## 🚀 Run the App

AutoExpresso runs anywhere with zero dependencies.

### 🌐 Option 1: Deploy to Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Push this repository to GitHub.
2. Import project in Vercel — it works automatically with the included [`vercel.json`](./vercel.json).

### 💻 Option 2: Run Locally

```bash
# Clone the repository
git clone https://github.com/KaoLost277/Auto_Expression_With_Power_automate.git
cd Auto_Expression_With_Power_automate

# Start a local static server
python -m http.server 8000
# Or using Node.js npx serve:
# npx serve .
```

Then open `http://localhost:8000` in your browser.

---

## 🇹🇭 บทสรุปภาษาไทย (Thai Summary)

**AutoExpresso** คือเครื่องมือ JSON Tree Viewer & Expression Studio สำหรับนักพัฒนา **Microsoft Power Automate** และ **Power Apps**:

- 🚀 **แปลง JSON เป็น Expression ทันที**: ไม่ต้องพิมพ์สูตร `outputs('...')?['key']` เองทีละตัว ป้องกันพิมพ์ผิดและตกหล่น
- 🛡️ **ระบบ Null-Safe & Fallback**: สร้างสูตรที่มี `if(empty(...))` หรือ `coalesce(...)` ป้องกัน Flow ติด Error เวลาข้อมูลว่าง
- 📑 **สร้าง Schema สำหรับ Parse JSON**: กดปุ่มเดียว แปลง JSON Payload เป็น JSON Schema พร้อมนำไปแปะใน Action Parse JSON ได้ทันที
- 🎯 **เลือกหลายฟิลด์พร้อมกัน (Multi-select)**: เลือกหลาย Key แล้ว Copy ออกมาเป็น JSON ย่อยหรือรายการสูตรได้ในครั้งเดียว
- 🔒 **ปลอดภัย 100% (Client-Side)**: ข้อมูล JSON ทำงานใน Browser ของคุณทั้งหมด ไม่มีการส่งข้อมูลออกไปยัง Server ภายนอก

---

## 🛠️ Tech Stack & Credits

- **Core**: Vanilla JavaScript (Modern ES6+)
- **Styling**: Tailwind CSS & JetBrains Mono / Inter Fonts
- **Icons**: Lucide & Heroicons SVG icons
- **Deployment**: Vercel & GitHub Pages Ready

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

<div align="center">
  <sub>Built with ❤️ for the Power Platform & Cloud Flow Developer Community</sub>
</div>
