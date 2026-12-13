<div align="center">

# ⚡ AiMG — Root & Non-Root Visual AI Macro Overlay

**Developed by Magisk God**

*High-speed native C++ (`NDK`) screen recognition, universal object-isolation AI matching, and precision auto-tap macro overlay for **BOTH Rooted & Non-Rooted** Android devices — all in one single APK.*

[![Telegram Channel](https://img.shields.io/badge/Telegram-@Magisk__God-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Magisk_God)
[![Buy Key](https://img.shields.io/badge/Buy_Key-@MrJasonGod-7C3AED?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MrJasonGod)
[![YouTube](https://img.shields.io/badge/YouTube-@magiskgod-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@magiskgod)
[![Latest Release](https://img.shields.io/github/v/release/tast9883/AiMG-Releases?style=for-the-badge&color=10B981&label=Latest%20APK)](https://github.com/tast9883/AiMG-Releases/releases/latest)

</div>

---

## 🚀 Hybrid Engine: Root + Non-Root in One APK

AiMG automatically detects your device setup and routes touches through the fastest available method — **no separate APK needed**:

| Feature | 🔓 Rooted Device (`Magisk` / `KernelSU` / `APatch`) | 📱 Non-Rooted Device (`Android 7 – 17+`) |
| :--- | :--- | :--- |
| **Visual AI Recognition Speed** | 100% Native C++ Speed | 100% Native C++ Speed |
| **Touch Execution Method** | Hardware-Level Root Touch | Android Accessibility Gesture Service |
| **Tap Latency** | Ultra-Fast (`~2–5 ms`) | Fast (`~15–25 ms`) |
| **Supported Modes** | All Modes (`All`, `Colour`, `Texture`, `InnerC`, `Pt`, `STap`) | All Modes (`All`, `Colour`, `Texture`, `InnerC`, `Pt`, `STap`) |
| **Setup Effort** | Grant Root + Overlay | Enable Accessibility + Overlay |

---

## 🎯 Quick Cheat Sheet: When to Use Which Mode

Mode Cycle Order: **`All` → `Colour` → `Texture` → `InnerC` → `Pt` → `STap`**

| In-Game Situation | Best Mode | Why It Works Best |
| :--- | :--- | :--- |
| **Live matching puzzles & quizzes** (match a top target `Look` icon/number/arrow against multiple `F1..Fn` options) | **`STap`** | Automatically compares `Look` box(es) with `F1..Fn` options in real time and taps the exact match |
| **Icon, number, or symbol appears on changing/different backgrounds or box sizes** | **`InnerC`** | Isolates the foreground object, ignores background color flips, and matches shape with high accuracy |
| **Solid color changes** (e.g., Piano Tiles, black/colored blocks, traffic lights) | **`Colour`** | Fastest pixel RGB detection with near-zero CPU usage |
| **Fixed icon, arrow, obstacle, or UI button** (`Claim`, `Next`, `Retry`, branches) | **`Texture`** | Recognizes fixed visual patterns and textures reliably |
| **Both color AND shape must match** (e.g., Red Arrow vs. Green Arrow, colored rhythm notes) | **`All`** | Combines `Colour` + `Texture` together to prevent false taps |
| **Trigger appears in one spot, tap needed elsewhere or in a multi-step combo** | **`Pt`** | Maps any visual trigger to custom screen coordinates (`Pt 1`, `Pt 2`, `Pt 3`...) |

---

## 🧠 All 6 Modes Explained in Detail

### 1. 🔥 `All` Mode (Hybrid: `Colour` + `Texture` Combined)
- **When to use:** Use `All` when a game shows **identical shapes in different colors** (such as Red Arrows vs. Green Arrows, or normal notes vs. gold bonus notes) and both must match together.
  - *Guitar Band & Multi-Color Rhythm Games:* Verifies both the icon shape (`Texture`) and the exact color (`Colour`) before tapping.
- **Recommended `Match %`:** **`82% – 92%`**

### 2. 🎨 `Colour` Mode (Pixel RGB Color Detection)
- **When to use:** Use `Colour` when shape does not matter and you only want instant reaction to a **specific color change**.
  - *Piano Tiles / Rhythm Tiles:* Detects a black or colored tile entering the lane and triggers an instant tap.
  - *Color Match & Reaction Games:* Taps the exact millisecond a box changes to your saved color.
- **Recommended `Match %`:** **`85% – 95%`**
- **Advantage:** Lowest CPU usage and fastest frame reaction.

### 3. 🧩 `Texture` Mode (Fixed Shape & UI Pattern Detection)
- **When to use:** Use `Texture` for consistent **shapes, obstacles, or game UI buttons** where background stays mostly similar.
  - *Timberman / Arcade Obstacles:* Detects branches or obstacles on one side and taps the safe side.
  - *Auto-Farming & Menus:* Recognizes **Claim**, **Next**, **Attack**, or **Retry** buttons automatically.
- **Recommended `Match %`:** **`80% – 90%`**

### 4. 🎯 `InnerC` Mode (Universal Smart Object-Isolation AI — *NEW*)
- **How it works:** Powered by AiMG's advanced native C++ **Smart Object-Isolation + Contrast-Polarity-Invariant Edge-Orientation** engine.
- **When to use:** Use `InnerC` whenever standard `Texture` or `All` struggles due to **changing backgrounds, glow effects, transparent icons, or slightly shifted/scaled objects**.
  - Isolates the foreground object from the box background automatically.
  - Works even when contrast inverts (e.g., transparent icon on light vs. dark background).
  - Ignores background color changes and only checks foreground object color as a smart gate.
- **Recommended `Match %`:** **`75% – 88%`**

### 5. 📍 `Pt` Mode (Multi-Point / Custom Coordinate Tap)
- **How it works:** Triggers taps on **custom screen coordinates (`Pt 1`, `Pt 2`, `Pt 3`...)** placed anywhere on the screen whenever your visual trigger matches.
- **When to use:**
  - **Separate Trigger & Control Buttons:** When an arrow or prompt appears at the center/top, `Pt 1` taps the control button at the bottom.
  - **Multi-Step Combos:** Chain multiple taps in order (e.g., `Pt 1` triggers Skill/Scope, followed milliseconds later by `Pt 2` pressing Attack/Fire).
  - **Multi-Lane Automation:** Assign dedicated `Pt` tap points for each lane.

### 6. ⚡ `STap` Mode (Smart Look & Find Auto-Tap — *UPGRADED*)
- **How it works:** Place one or more **`Look` (`L1`, `L2`...)** boxes on the target/question area and **`Find` (`F1`, `F2`, `F3`, `F4`...)** boxes on the answer/option buttons. AiMG compares them live on every frame using its **Universal Object-Isolation & Edge-Orientation** engine and instantly taps the winning `F` box.
- **Key Highlights:**
  - **100% Universal (Zero Hardcoding):** Works across numbers (`1–9`), letters/words (`ATM`, `WC`), directional arrows (`↗ ↖ ↘ ↙`), transparent symbols (`*`), emojis, fruits, animals, cards, and solid-color tiles.
  - **Multi-Look Best-Match Support:** If an icon spawns in slightly different positions, place 2+ `Look` boxes — AiMG evaluates all of them and picks the highest true match without letting empty boxes drag down the score.
  - **Background & Size Independent:** Accurately matches objects even when `Look` and `F` boxes have very different sizes or different colored tile backgrounds (e.g., black `3` on white vs. black `3` on pink/blue).
  - **Sharp Wrong-Option Rejection:** Perpendicular or rotated wrong arrows and wrong digits stay low (`< 45%`) while true matches score high (`80% – 98%`).
- **Recommended `Match %`:** **`70% – 85%`**

---

## 🎚️ `Match %` Sensitivity Guide

- **`90% – 98%` (Strict Match):** Best for static solid colors (`Colour`) or identical pixel-perfect icons.
- **`75% – 89%` (Balanced — Recommended):** Ideal for most games using `STap`, `InnerC`, `All`, and `Texture`.
- **`60% – 74%` (Flexible Match):** Useful for heavy animations, motion blur, or glowing/transparent effects.

---

## 📖 Step-by-Step Setup & Usage Guide

### 1. Requirements
- Android **7.0 – 16** (works on **both Rooted & Non-Rooted** devices).
- Active internet connection (required for license validation and GitHub update checks).

### 2. Download & Install
- Download the latest APK from [**GitHub Releases**](https://github.com/tast9883/AiMG-Releases/releases/latest) and install it.

### 3. Grant Permissions
Open **AiMG** and enable these two permissions:
1. **Overlay Permission:** Tap to allow **Display over other apps**.
2. **Touch Permission (Single Smart Line):**
   - **Rooted Users:** Tap the status line and grant **Superuser (Root)** access → status turns green: **`Root Status: Granted`**.
   - **Non-Rooted Users:** Tap **`Touch Permission: Tap to Enable`** → Android Accessibility Settings will open → go to **Downloaded apps → AiMG → Turn ON** → status turns green: **`Accessibility: Granted (Non-Root)`**.

> **💡 Important Tip for Non-Root Users (Android 13+ / Xiaomi / HyperOS / Samsung):**
> - **If AiMG is greyed out ("Restricted setting"):** Open **Phone Settings → Apps → AiMG (App Info) → tap the 3 dots (⋮) in the top-right corner → Allow restricted settings**, then go back to Accessibility and turn **AiMG** ON.
> - **Prevent background kill:** Set AiMG's Battery setting to **No restrictions / Unrestricted** and **Lock AiMG** in your Recent Apps menu so your phone does not turn off the Accessibility Service when clearing RAM.

### 4. Activate License Key
- Tap **`START`**, enter your `MG-XXXX-XXXX-XXXX-XXXX` license key, and tap **`Verify & Start`**.
- Need a key? Tap **`Get Free Key`** (`@Magisk_God`) or **`Buy Key`** (`@MrJasonGod`) directly inside the app.

### 5. Configure & Play
- Open your game and tap the floating **`MG`** button.
- Add boxes (`+`), pick your mode (**`All` / `Colour` / `Texture` / `InnerC` / `Pt` / `STap`**), adjust **`Match %`**, tap **`Save`** (for template modes or saving setups), and press **`Start`**.
- Use **`Setups`** to save and reload exact box layouts for different games anytime.

### 6. Automatic Updates
- AiMG checks GitHub Releases automatically on launch (and via **`Check Update`**) so you always stay on the latest build.

---

## 🔗 Official Links & Community

- 📢 **Telegram Channel (Free Keys & Updates):** [t.me/Magisk_God](https://t.me/Magisk_God)
- 💎 **Buy Premium / Lifetime Key:** [t.me/MrJasonGod](https://t.me/MrJasonGod)
- ▶️ **YouTube Tutorials & Gameplay:** [youtube.com/@magiskgod](https://youtube.com/@magiskgod)

---

<div align="center">
<sub>© 2026 Magisk God. All rights reserved.</sub>
</div>
