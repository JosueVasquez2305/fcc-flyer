# 🎮 Gaming Festival - Event Flyer Page

Welcome! This project is a practical challenge developed as part of the **Responsive Web Design** certification on **freeCodeCamp**. The primary focus of this project was to master the application of **absolute and relative units in CSS** to build a fluid, responsive layout that adapts seamlessly to any screen size.

---

## 🚀 Technologies Used

* **HTML5:** Semantic architecture utilizing structure elements such as `<header>`, `<main>`, `<section>`, and `<footer>`.
* **CSS3:** Modern layout styling based on block-level elements, overflow prevention, and a custom Premium Dark Mode theme.

---

## 🧠 Core Concepts: Absolute vs. Relative Units

The core objective of this challenge was learning when and why to implement different CSS units to ensure the layout scales beautifully from desktop monitors down to mobile viewports:

### 1. Viewport-Relative Units (`vw` / `vh`)
* **`width: 100vw`**: Used on the `body` to guarantee that the content canvas spans exactly 100% of the available viewport width.
* **`min-height: calc(100vh - 100px)`**: Leveraged the `100vh` unit inside a dynamic `calc()` function to subtract the top and bottom padding (50px each). This ensures the dark background covers the full screen height perfectly without triggering an unwanted vertical scrollbar.

### 2. Parent-Relative Units (`%`)
* **`width: 85%`**: Applied to both `<section>` and `<hr>` elements. By using percentages, the tournament cards and horizontal dividing lines maintain a proportional, balanced width relative to their parent container as the screen expands or shrinks.

### 3. Absolute Units (`px`)
* **`padding: 50px 0`** & **`max-width: 280px`**: Used fixed pixels for structural constraints where precise, unyielding measurements were critical. Setting a `max-width` on the `<ul>` wrappers prevents the tournament rule cards from breaking or overflowing on ultra-narrow mobile screens.

---

## 🛠️ Responsive Challenges & Troubleshooting

While previewing and developing for mobile screens, a major horizontal layout break was detected due to inline alignments trying to fit elements side-by-side in a tight space. To enforce a clean mobile-first layout structure, the following fixes were engineered:
* Implemented `display: block` on headers, sections, and titles to force a clean, linear vertical stack.
* Utilized `margin: 15px auto` to harness the browser's automatic spacing matrix, centering the rule blocks horizontally.
* Applied `clear: both` as a layout safeguard to isolate block spaces from any overlapping floating elements.

---

## 👤 Author

* **Josué Vásquez** - [JosueVasquez2305](https://github.com/JosueVasquez2305)
* Completed as part of the freeCodeCamp Responsive Web Design Curriculum.
