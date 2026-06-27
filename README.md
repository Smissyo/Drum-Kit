# 🎵 Virtual Drum Kit Game

An interactive, responsive web application that turns your browser or keyboard into a fully functional virtual drum kit. This project showcases intermediate DOM manipulation, event handling (clicks and keyboard inputs), and structural JavaScript programming using `switch` control structures and CSS animations.

---

## 🚀 Live Demo
> **[Play the Drum Kit Live Here!](https://smissyo.github.io/Drum-Kit/)**

---

## ✨ Features

* **Dual Input Control:** Play the drums by either clicking on the UI buttons or pressing the corresponding keys (`W`, `A`, `S`, `D`, `J`, `K`, `L`) on your keyboard.
* **Dynamic Audio Playback:** Utilizes the HTML5 Audio API to trigger uniquely mapped high-quality drum sound effects (`tom-1`, `tom-2`, `snare`, `crash`, etc.) instantaneously.
* **Button Animations:** Implements an asynchronous visual feedback loop using `classList` toggling and `setTimeout()` to mimic a physical button press when activated.
* **Error Resilience:** Robust runtime conditional validation to prevent script crashes when non-mapped keyboard elements are pressed.

---

## 🛠️ Built With

* **HTML5:** Semantic markup structure for the control grid.
* **CSS3:** Custom styling layout, Google Fonts integration ("Arvo"), and keypress-active animation states.
* **Vanilla JavaScript:** High-efficiency `querySelectorAll` loops, event propagation, keyboard event tracking, and audio instantiation logic.

---

## 📂 Project Structure

```text
├── images/             # Visual kit illustrations
├── sounds/             # MP3 audio drum assets
├── index.html          # Main application markup
├── styles.css          # UI layout and interactive styles
└── script.js           # Core application & animation engine
