# 💡 Toggle Light Project
### A Day/Night Theme Switch with Bulb Animation

> ⚠️ **DISCLAIMER:** This is a **personal learning and portfolio project**. It demonstrates conditional DOM manipulation, CSS toggle-switch mechanics, and smooth state transitions. All logic runs entirely in the browser — no data is collected or transmitted.

A minimal, interactive web toy where flipping a stylish day/night toggle swaps between two bulb images — a dimmed "off" bulb and a glowing "on" bulb. Built with vanilla JavaScript and pure CSS, it showcases a custom checkbox-based toggle switch with sliding animation, sun/moon icons, and a smooth dark-mode aesthetic.

![Version](https://img.shields.io/badge/Version-1.0.0-4361ee)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-F4B400)
![Responsive](https://img.shields.io/badge/Responsive-Desktop%20%26%20Mobile-2D6A4F)

---

## 🔗 Live Links

- **Live Demo:** [toggle-light-project.netlify.app](https://toggle-light-project.netlify.app)
- **Source Code:** [github.com/Ashish22Gupta/Blub_project](https://github.com/Ashish22Gupta/Blub_project)

---

## ✨ Implemented Features

### 💡 Bulb Toggle
- **Dual Image Swap** - Toggles between two bulb states (`bulb1234.jpg` off, `bulb4321.jpg` on) by switching CSS `display` on click.
- **Instant State Detection** - Reads the checkbox `checked` property to decide which bulb to show.

### 🎚️ Custom Toggle Switch
- **Pure-CSS Slider** - Built on a hidden checkbox + styled `<span>`, with no JavaScript library required for the visual.
- **Sliding Knob Animation** - The white circle translates 40px on toggle with a smooth `0.4s` ease transition.
- **Color Shift on Toggle** - Track background turns golden (`#FBC02D`) when active, staying black when off.
- **Sun / Moon Icons** - Inline SVG icons sit on either side of the switch, hinting at the day/night metaphor.

### 🎨 Visual Design
- **Dark Canvas** - `#121212` background with white text for a modern, high-contrast look.
- **Bulb Brightness Filter** - The off bulb is dimmed with `filter: brightness(0.8)` for a subtle unlit effect.
- **Smooth Transitions** - Both the slider and knob animate with `0.4s` ease for a polished feel.

### 📱 Responsive Design
- **Fluid Layout** - Flexbox column centers the bulb and toggle vertically and horizontally.
- **Image Constraints** - Bulb images are capped at `90%` width/height so they never overflow on any screen.
- **Fluid Height** - `100dvh` keeps everything centered on mobile browsers with dynamic toolbars.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic markup with inline `onclick` handler and inline SVG icons |
| **CSS3** | Custom toggle switch, transitions, filter effects, flexbox centering |
| **Vanilla JavaScript** | State reading and conditional `display` toggling |
| **Inline SVG** | Sun and moon icons rendered without external assets |
| **Netlify** | Static hosting and deployment |

---

## 📁 Project Structure

```text
Blub_project/
├── index.html          # Bulb containers, toggle switch markup, SVG icons
├── style.css           # Dark theme, custom slider, transitions, responsive rules
├── script.js           # toggleBulbs() display-swap logic
├── bulb1234.jpg        # "Off" bulb image
└── bulb4321.jpg        # "On" bulb image
