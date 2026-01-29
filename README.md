# 🐹 Animated Hamster Wheel

A pure CSS animated hamster running endlessly inside a wheel. The animation focuses on smooth motion, detailed limb movement, and continuous wheel rotation—built entirely with HTML and CSS.

![Hamster Wheel](./hamster.gif)

---

## 🧠 Author

| Member       | Position           | Responsibilities                                                      |
| ------------ | ------------------ | --------------------------------------------------------------------- |
| Sergio Sediq | Frontend Developer | CSS Animation Design, HTML Structure, Motion Timing, Visual Detailing |

---

## 📦 Technologies

* **HTML** — Semantic markup for structure
* **CSS** — Advanced animations and styling

**No JavaScript. No frameworks.** Just pure CSS animation.

---

## ⚙️ Features

* **Pure CSS Animation** — Zero JavaScript
* **Continuous Motion** — Infinite wheel rotation
* **Realistic Hamster Movement** — Coordinated limb and body animation
* **Responsive Design** — Works on desktop and mobile
* **Lightweight** — Minimal files, clean structure

---

## 🚦 Getting Started

### Quick Start

1. **Clone the repository**

```bash
git clone https://github.com/SergioSediq/hamster-wheel-animation.git
cd hamster-wheel-animation
```

2. **Open in browser**

Open `index.html` directly in your browser, or:

### Using VS Code Live Server

1. Open the project in Visual Studio Code
2. Install the **Live Server** extension
3. Right-click `index.html`
4. Select **Open with Live Server**

### Using Python

```bash
python -m http.server 8000
# Open http://localhost:8000
```

---

## 📂 Project Structure

```
hamster-wheel-animation/
├── index.html      # HTML structure
├── style.css       # CSS animations and styling
├── hamster.gif     # Preview GIF
└── README.md       # Documentation
```

Simple and focused—everything lives in two core files.

---

## 🖱️ Interaction

* Open the project in your browser
* The hamster runs automatically in an infinite loop
* No user input required

---

## 🔄 Animation Breakdown

### Wheel Rotation

* Continuous `transform: rotate()`
* Linear timing for constant speed
* Creates the illusion of momentum

### Hamster Body

* Subtle vertical and horizontal motion
* Synced with wheel rotation

### Limbs

* Alternating leg movement
* Offset animation delays for realism

---

## 📱 Responsive Design

* Scales proportionally on smaller screens
* Maintains animation smoothness on mobile devices

---

## 🎨 Customization

### Adjust Animation Speed

Animation timing is controlled via the `--dur` CSS variable on the root container:

```css
.wheel-and-hamster {
  --dur: 1s; /* Increase or decrease duration */
}
```

### Change Colors

Colors are defined using HSL values and CSS variables:

```css
:root {
  --bg: hsl(194, 94%, 86%); /* Background */
  --fg: hsl(223, 10%, 10%); /* Foreground */
}

.hamster__head {
  background: hsl(30, 90%, 55%);
}
```

### Resize Animation

Resize by scaling the main container:

```css
.wheel-and-hamster {
  transform: scale(1.2);
}
```

---

## 💡 What I Learned

* Complex CSS keyframe coordination
* Timing synchronization across multiple elements
* Creating lifelike motion without JavaScript
* Performance-friendly infinite animations

---

## 🔮 Future Enhancements

* Pause / resume interaction
* Multiple hamster color variants
* Click-triggered speed boost
* CSS variables for easy theming
* Accessibility motion toggle

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your fork
5. Open a Pull Request

---

## 📄 License

MIT License — free to use for learning and experimentation.

---

## 🔗 Links

* **Repository**: [https://github.com/SergioSediq/hamster-wheel-animation](https://github.com/SergioSediq/hamster-wheel-animation)

---

**Built with 🐹 and CSS by Sergio Sediq**
