# 🌀 Neomorphism Progress Bar

A beautiful **circular progress bar** with a **neomorphic design**, built using HTML, CSS, and JavaScript. The bar visually represents a percentage with smooth animation and a colorful SVG stroke gradient.

---

## ✨ Features

- Neomorphic (soft UI) design for modern aesthetics
- Animated circular progress with gradient stroke
- Pure HTML, CSS, and JavaScript
- Lightweight and responsive

---

## 📦 Installation

1. **Clone the repository:**

      ```bash
      git clone https://github.com/JasvanthMajjari/neomorphism-progress-bar.git
      cd neomorphism-progress-bar

🚀 Usage

      1.Open index.html in your browser.
      2.The circular progress bar will animate from 0% to 65%.
  can change the target percentage in script.js:
 if (counter == 65) { // Change this value to your desired percent
 }

🧠 How It Works

      The SVG <circle> uses stroke-dasharray and stroke-dashoffset to animate the circular fill.
      JavaScript increments the counter and updates the number shown inside.
      A linear gradient adds a colorful effect to the progress stroke.

📁 Project Structure

      neomorphism-progress-bar/
      ├── public/
      │   └── images/
      │       └── favicon.ico (optional)
      │
      ├── src/
      │   ├── style.css
      │   └── script.js
      │
      ├── index.html
      ├── package.json
      ├── .gitignore
      └── README.md

📄 License

      This project is licensed under the ISC License

