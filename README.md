<div align="center">

# ⚡ AiMG — Root Macro & Visual AI Overlay

**Developed by Magisk God**

*High-speed native C++ (`NDK`) screen recognition, smart auto-tap, and precision macro automation overlay for rooted Android devices.*

[![Telegram Channel](https://img.shields.io/badge/Telegram-@Magisk__God-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Magisk_God)
[![Buy Key](https://img.shields.io/badge/Buy_Key-@MrJasonGod-7C3AED?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MrJasonGod)
[![YouTube](https://img.shields.io/badge/YouTube-@magiskgod-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@magiskgod)
[![Latest Release](https://img.shields.io/github/v/release/tast9883/AiMG-Releases?style=for-the-badge&color=10B981&label=Latest%20APK)](https://github.com/tast9883/AiMG-Releases/releases/latest)

</div>

---

## 🎯 Quick Cheat Sheet: When to Use Which Mode

| In-Game Situation | Detection Mode | Tap Action Mode |
| :--- | :--- | :--- |
| **Solid color changes** (e.g., black tiles, green/red lights, color blocks) | **`Colour`** | **`STap`** (single spot) or **`Pt`** (multi-lane) |
| **Specific icon, arrow, or button appears** (`⬆️ ⬇️ ⬅️ ➡️`, branches, Claim/Next icons) | **`Texture`** | **`STap`** (direct tap) or **`Pt`** (mapped controls) |
| **Both color AND shape must match** (e.g., colored arrows or rhythm notes) | **`All`** | **`STap`** or **`Pt`** |
| **Instant tap on one fixed spot** as soon as a trigger appears | **`Colour` / `Texture` / `All`** | **`STap`** |
| **Trigger appears in one area, tap needed elsewhere or in a multi-step combo** | **`Colour` / `Texture` / `All`** | **`Pt`** |

---

## 🧠 Detection Modes Explained (`All` vs `Colour` vs `Texture`)

### 1. 🎨 `Colour` Mode (Pixel RGB Color Detection)
- **When to use:** Use `Colour` when object shape does not matter and you only need to react to a **specific color change** on screen.
  - *Piano Tiles / Rhythm Tiles:* Detects a black or colored tile entering the lane and triggers an instant tap.
  - *Color Match & Reaction Games:* Taps the exact millisecond a target box switches to your selected color.
- **Recommended `Match %`:** **`85% – 95%`**
- **Advantage:** Fastest detection mode with minimal CPU usage and near-zero latency.

### 2. 🧩 `Texture` Mode (Shape, Arrow & Icon Pattern Detection)
- **When to use:** Use `Texture` when background colors fluctuate or you need to recognize a **specific shape, directional arrow, obstacle, or UI button**.
  - *Arrow Reflex:* Identifies whether `Up`, `Down`, `Left`, or `Right` appears and triggers the matching control button.
  - *Timberman / Arcade Obstacles:* Detects tree branches or obstacles on one side and taps the safe opposite side.
  - *Auto-Farming & Menus:* Recognizes **Claim**, **Next**, **Attack**, or **Retry** icons and clicks them automatically.
- **Recommended `Match %`:** **`80% – 90%`**

### 3. 🔥 `All` Mode (Hybrid: `Colour` + `Texture` Combined)
- **When to use:** Use `All` when the game displays **identical shapes in different colors** (such as Red Arrows vs. Green Arrows, or standard notes vs. bonus gold notes) and both must be verified together.
  - *Guitar Band & Multi-Color Rhythm Games:* Confirms both the button icon (`Texture`) and the exact note color (`Colour`) before firing a tap.
- **Recommended `Match %`:** **`82% – 92%`** (prevents false triggers and maximizes accuracy).

---

## 👆 Tap Action Modes Explained (`STap` vs `Pt`)

### ⚡ `STap` (Single Instant Tap)
- **How it works:** Fires an ultra-fast hardware-level root tap at **one single target point** the instant your trigger matches.
- **When to use:**
  - Repeatedly or instantly tapping the **same spot** on screen.
  - High-speed single-button reflex games (*Infinite Staircase*, single-tap jump/shoot triggers, or direct UI button clicks).

### 📍 `Pt` (Multi-Point / Custom Coordinate Tap)
- **How it works:** Triggers taps on **custom screen coordinates (`Pt 1`, `Pt 2`, `Pt 3`...)** placed anywhere on the screen whenever a visual trigger matches.
- **When to use:**
  - **Separate Trigger & Control Positions:** When an arrow (`Texture`) appears in the center of the screen, `Pt 1` taps the directional button at the bottom.
  - **Multi-Step Combos:** Chain actions in sequence (e.g., `Pt 1` presses Scope/Skill, followed milliseconds later by `Pt 2` pressing Fire/Attack).
  - **Multi-Lane Automation:** Assign dedicated `Pt` coordinates for each lane or control zone.

---

## 🎚️ `Match %` Sensitivity Guide

- **`90% – 98%` (Strict Match):** Best for static icons and solid colors that never change brightness or background.
- **`80% – 89%` (Balanced — Recommended):** Ideal for most games (*Arrow Reflex*, *Guitar Band*, *Timberman*, and menu buttons).
- **`65% – 79%` (Flexible Match):** Useful when animations, glow effects, or moving backgrounds slightly alter the target appearance.

---

## 📖 Step-by-Step Setup & Usage Guide

1. **Requirements:**
   - Rooted Android device (**Magisk**, **KernelSU**, or **APatch**).
   - Active internet connection (required for license validation and GitHub update verification).
2. **Download & Install:**
   - Download the latest APK from [**Releases**](https://github.com/tast9883/AiMG-Releases/releases/latest) and install it.
3. **Grant Permissions:**
   - Open **AiMG** and grant **Root (Superuser)** and **Display Over Other Apps (Overlay)** permissions.
4. **Activate License Key:**
   - Tap **`START`**, enter your `MG-XXXX-XXXX-XXXX-XXXX` license key, and tap **`Verify & Start`**.
   - Need a key? Tap **`Get Free Key`** (`@Magisk_God`) or **`Buy Key`** (`@MrJasonGod`) inside the license dialog.
5. **Configure & Play:**
   - Launch your game, tap the floating **`MG`** menu, pick **`All` / `Colour` / `Texture`**, choose **`STap`** or **`Pt`**, set **`Match %`**, and tap **Start**.
6. **Automatic Updates:**
   - AiMG checks GitHub Releases automatically on startup (and via **`Check Update`**) so you always stay on the latest build.

---

## 🔗 Official Links & Community

- 📢 **Telegram Channel (Free Keys & Updates):** [t.me/Magisk_God](https://t.me/Magisk_God)
- 💎 **Buy Premium / Lifetime Key:** [t.me/MrJasonGod](https://t.me/MrJasonGod)
- ▶️ **YouTube Tutorials & Gameplay:** [youtube.com/@magiskgod](https://youtube.com/@magiskgod)

---

<div align="center">
<sub>© 2026 Magisk God. All rights reserved.</sub>
</div>
