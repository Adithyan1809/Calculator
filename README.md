<div align="center">

# 🧮 Classic Web Calculator

### *Clean Interactive Arithmetic Calculator Built with HTML5, CSS3 & Vanilla JavaScript*

[![HTML5](https://img.shields.io/badge/HTML5-Markup-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-DOM%20Events-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

*A lightweight, distraction-free browser calculator featuring circular tactile keys, `AC` / `DEL` controls, percentage & standard arithmetic operations, and custom typography.*

</div>

---

## ✨ Features

- **Standard Arithmetic:** Addition (`+`), subtraction (`-`), multiplication (`*`), division (`/`), modulo/percentage (`%`), decimal (`.`), and double-zero (`00`) input.
- **Display Controls:**
  - `AC` — Clears the current expression and resets the display.
  - `DEL` — Removes the last entered character (`backspace`).
  - `=` — Evaluates the current mathematical expression and displays the result.
- **Visual Design:** Styled with Google Fonts (`Poppins`), a right-aligned display (`#inputBox`), circular shadow-depth buttons, a warm backdrop (`calc.jpg`), and a highlighted `#fb7c14` equals button.

---

## 📦 Repository Contents

The project files are packaged inside [`calculator project.zip`](./calculator%20project.zip):

```text
calculator/
├── index.html      # Calculator keypad layout and input display
├── style.css       # Circular button grid, Poppins font, and background styling
├── script.js       # Click event handlers for digits, operators, AC, DEL, and =
└── calc.jpg        # Background image asset
```

---

## 🚀 Quick Start

### 1. Clone & Extract

```bash
git clone https://github.com/Adithyan1809/Calculator.git
cd Calculator
```

Unzip `calculator project.zip`:

```bash
# Linux / macOS
unzip "calculator project.zip"

# Windows PowerShell
Expand-Archive -Path ".\calculator project.zip" -DestinationPath .
```

### 2. Run in Browser

Open `calculator/index.html` directly in your web browser, or serve locally:

```bash
cd calculator
python -m http.server 5500
```

Then visit `http://localhost:5500`.

---

<div align="center">

Built by **[Adithyan P.](https://github.com/Adithyan1809)**

</div>
