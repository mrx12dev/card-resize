# 🃏 Expanding Flex Cards — Interactive Image Accordion Gallery

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

An interactive **Expanding Flex Cards** UI component built with **CSS3**, **HTML5**, and lightweight **jQuery**[cite: 26, 27, 28, 29]. Clicking any collapsed vertical card smoothly expands it horizontally via Flexbox `flex-grow` cubic-bezier transitions to reveal full-bleed landscape photography, circular category badges, and sliding caption overlays[cite: 27, 28, 29].

🔗 **Live Demo:** [the12x.github.io/cardsResizing](https://the12x.github.io/cardsResizing/)[cite: 26]

---

## ✨ Features

- **Smooth Flexbox Accordion Expansion:**
  - Powered by CSS3 `flex-grow` transitions (`0.5s cubic-bezier(0.05, 0.61, 0.41, 0.95)`) that dynamically resize cards between collapsed pill states (`border-radius: 30px`) and expanded hero panels (`border-radius: 40px`).
- **5 Curated Nature & Landscape Cards:**
  - Showcases **Rivers**, **Winter pro**, **Sunny**, **Lake**, and **Desert** themes using CSS custom properties (`--optionBackground`), bottom vignette shadows, Font Awesome circular icons, and staggered caption animations.
- **Automatic Dark & Light System Theme:**
  - Adapts seamlessly to the user's OS color preference via `@media (prefers-color-scheme: dark)` and theme-switchable classes.
- **Responsive Breakpoint Adaptation:**
  - Automatically adjusts container width and progressively hides trailing cards across smaller tablet and mobile viewports (`718px` down to `478px`) to preserve clean proportions.
- **Zero-Build Static Architecture:**
  - Cleanly organized into `index.html`, `style.css`, and `script.js` with CDN-backed Normalize.css, Font Awesome, Google Fonts (**Roboto**), and jQuery[cite: 26, 27, 28, 29].

---

## 📊 Languages Used

![Top Language](https://img.shields.io/github/languages/top/THE12X/cardsResizing?style=for-the-badge&color=1572B6)
![Language Count](https://img.shields.io/github/languages/count/THE12X/cardsResizing?style=for-the-badge&color=E34F26)

| Language | Icon | Share | Usage |
| :--- | :--- | :---: | :--- |
| **CSS** | ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) | `74.5%` | Flexbox card expansion transitions, cubic-bezier timing, label/shadow animations & responsive media queries |
| **HTML** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | `24.6%` | Card container structure, `--optionBackground` image variables, icon/caption markup & CDN imports |
| **JavaScript** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | `0.9%` | jQuery click handler toggling the `.active` state across `.option` cards[cite: 26, 27, 28, 29] |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Core** | HTML5, CSS3 (Flexbox, CSS Custom Properties, Cubic-Bezier Transitions, Media Queries), JavaScript |
| **Libraries & Icons** | jQuery 3.3.1 (CDN), Font Awesome 5 (CDN), Normalize.css (CDN), Google Fonts (`Roboto`) |
| **Deployment** | GitHub Pages[cite: 26, 28, 29] |

---

## 📂 Project Structure

```text
cardsResizing/
├── index.html             # Expanding flex cards markup, background image variables & CDN scripts
├── style.css              # Flexbox expansion animations, dark/light theme & responsive breakpoints
├── script.js              # jQuery active-card click toggle logic
├── icon.ico               # Website favicon
└── README.md              # Project documentation[cite: 26, 27, 28, 29]
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/THE12X/cardsResizing.git](https://github.com/THE12X/cardsResizing.git)
   cd cardsResizing
   ```
2. **Run locally:**
   Open `index.html` directly in any modern browser or serve it locally:
   ```bash
   npx serve .
   ```

---

## 👤 Author

**Mohamed Kammou (MRX)**
- GitHub: [@THE12X](https://github.com/THE12X)
- LinkedIn: [mohamedkammou](https://www.linkedin.com/in/mohamedkammou)
- Email: mrxmk700@gmail.com
