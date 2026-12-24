# 🎰 GradePit: IIT Edition

A single-file, campus-themed slot-machine roguelite inspired by **MSU-IIT** life. Spin to pass **8 semesters** (plus **Endless Mode**), stack **Charms**, survive **Academic Debuffs**, play bonus **Minigames**, and try not to let your CGPA tank into a `5.0`.

> **Live Build:** Open `index.html` in any modern browser — no build step, server, or dependencies required.

---

## ✨ Features

- **Slot-Based Semester Progression:** Spin a 3×3 / 5-reel campus grid featuring IIT icons (`1.0`, `1.25`, `1.5`, `INC`, `5.0`, `Coffee`, `Laptop`, `Org`, `ID`, `Redbull`, and more).
- **8-Semester Campaign & Endless Mode:** Hit the target GPA/points each semester to advance, or keep spinning in Endless Mode with scaling quotas.
- **Charms & Synergies (`v7.3.2`):** Equip passive charms from the **Campus Shop** (e.g., *Lanyard of Luck*, *Cheat Sheet*, *Caffeine Overdose*) and trigger combo synergies for score multipliers and spin bonuses.
- **Academic Debuffs:** Survive semester hazards like *Brownout*, *Terror Prof*, *WiFi Outage*, and *Overtime*.
- **Bonus Minigames:**
  - **Thesis Defense** — timed clicker/defense challenge
  - **Enrollment Rush** — fast-paced slot-sniping minigame
  - **Pop Quiz** — quick-fire campus trivia for extra cash/spins
- **Receipt Summary & Stats:** Track your highest GPA, best spin, total cash earned, synergies triggered, and run history with a printable-style semester receipt.
- **Juice & Polish:** Web Audio API synthesized sound effects, screen shake, floating score popups, particle bursts, CRT/scanline toggle, and responsive mobile/desktop layout.

---

## 🎮 Controls & How to Play

1. **Spin (`Space` / Spin Button):** Spend cash or free spins to roll the reels.
2. **Meet the Quota:** Score enough points before your spins run out to pass the semester.
3. **Visit the Shop:** Spend leftover cash between semesters on **Charms**, **Upgrades**, and **Consumables** (like *Excuse Letter* or *Late Drop*).
4. **Build Synergies:** Pair matching charms to unlock bonus multipliers (tracked on your run receipt).
5. **Don't Bust:** Missing the quota or letting debuffs overwhelm your bankroll ends the run with an official academic dismissal receipt.

### 📱 Mobile Controls
- **Swipe Left (`←`)** — Switch to the next panel / tab
- **Swipe Right (`→`)** — Switch to the previous panel / tab

---

## 🛠️ Tech Stack

- **HTML5 / CSS3** — Single-file layout with custom animations and responsive grid
- **Vanilla JavaScript (ES6+)** — Game loop, RNG/payout engine, state persistence (`localStorage`), and procedural **Web Audio** SFX

---

## 🚀 Running Locally

```bash
# Clone the repo
git clone [https://github.com/Waniigator/GradePit-iit.git](https://github.com/Waniigator/GradePit-iit.git)
cd GradePit-iit

# Open directly in your browser
open index.html       # macOS
start index.html      # Windows
xdg-open index.html   # Linux
