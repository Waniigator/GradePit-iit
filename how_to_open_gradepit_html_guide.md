# 🎮 How to Open & Play GradePit: IIT Edition

Welcome to the 2AM computer lab. This guide explains how to launch **GradePit: IIT Edition** (`index.html`) online or locally, plus a quick crash course so your evaluator or players can jump straight into spinning.

---

## Option 1: Play Online (Recommended — Zero Setup)

The game is live on **GitHub Pages** and runs directly in your browser using **PixiJS (WebGL / WebGL2)**:

* **Live Game:** [https://waniigator.github.io/GradePit-iit/](https://waniigator.github.io/GradePit-iit/)
* **GitHub Repository:** [https://github.com/Waniigator/GradePit-iit](https://github.com/Waniigator/GradePit-iit)

1. Open the live link in any modern browser.
2. Wait a second for the WebGL slot cabinet and CRT effects to initialize.
3. Pick your **Difficulty**, **Gamemode** (Classic, Endless, or Speedrun), and click **ENTER THE LAB**.

---

## Option 2: Download ZIP & Open Locally

1. Go to [https://github.com/Waniigator/GradePit-iit](https://github.com/Waniigator/GradePit-iit).
2. Click the green **`<> Code`** button → **Download ZIP**.
3. Extract the ZIP folder anywhere on your computer.
4. Double-click **`index.html`** (or right-click → **Open with** → Chrome, Edge, Firefox, or Safari).

---

## Option 3: Clone via Git

```bash
git clone https://github.com/Waniigator/GradePit-iit.git
cd GradePit-iit
```

Launch `index.html` from your terminal:
* **Windows:** `start index.html`
* **macOS:** `open index.html`
* **Linux:** `xdg-open index.html`

---

## Quick Controls & Navigation

The game uses a 3-room horizontal layout. Pan between rooms anytime between spins:

| Control | Action |
| :--- | :--- |
| **`SPACE`** / **Pull Lever** | Spin the reels (or submit during *Deadline Rush: MOLE*) |
| **`A` / `D`** or **`←` / `→`** | Pan between **Student ID**, **Slot Machine**, and **Minigames / Wardrobe** |
| **`M`** | Mute / Unmute Web Audio SFX |
| **`R`** | Quick Restart current run |
| **`?`** | Toggle the on-screen Keyboard Shortcuts overlay |

---

## Troubleshooting

* **Blank screen or WebGL warning:** Use an up-to-date browser (Chrome, Edge, Firefox, or Safari) with **Hardware Acceleration** turned on.
* **No sound on launch:** Browsers block autoplay audio until your first click. Click **ENTER THE LAB** or press **`M`** to enable the synthesized Web Audio effects.
* **Styling or fonts look off:** Make sure you have an internet connection on load so **Tailwind CSS**, **PixiJS**, and **Google Fonts** (`VT323` & `Courier Prime`) load from their CDNs.
* **Minecraft Skin upload rejected:** Uploaded custom skins must be a `.png` file sized **`64×64`** or **`64×32`** pixels.

---

## Academic Submission Info
* **Project:** Lab 3 — Game Using WebGL (Individual)
* **Architecture:** Single self-contained `index.html` file (HTML5, Tailwind CSS, PixiJS WebGL)
* **Author:** [@Waniigator](https://github.com/Waniigator)