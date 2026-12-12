<div align="center">

# ⚡ AiMG — Root Macro & Visual AI Overlay

**Developed by Magisk God**

*Native C++ (`NDK`) screen recognition, smart auto-tap, and precision macro automation overlay for rooted Android devices.*

[![Telegram Channel](https://img.shields.io/badge/Telegram-@Magisk__God-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Magisk_God)
[![Buy Key](https://img.shields.io/badge/Buy_Key-@MrJasonGod-7C3AED?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MrJasonGod)
[![YouTube](https://img.shields.io/badge/YouTube-@magiskgod-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@magiskgod)
[![Latest Release](https://img.shields.io/github/v/release/tast9883/AiMG-Releases?style=for-the-badge&color=10B981&label=Latest%20APK)](https://github.com/tast9883/AiMG-Releases/releases/latest)

</div>

---

## 🎯 Quick Cheat Sheet: Game Mein Kya Aane Par Kaun Sa Mode Use Karein?

| Game Situation (Screen Par Kya Aa Raha Hai) | Detection Mode | Tap Action Mode | Recommended `Match %` | Example Games |
| :--- | :--- | :--- | :--- | :--- |
| **Sirf ek solid rang (Color) badal raha hai** (jaise black tile, green light, red target) | **`Colour`** | **`STap`** (ek jagah tap) ya **`Pt`** (alag-alag lane) | `85% – 95%` | *Piano Tiles 2, Color Match Tap, Reaction Tests* |
| **Koi fix design, arrow, icon, ya button aa raha hai** (jiska shape/pattern pehchanna hai) | **`Texture`** | **`STap`** (button par tap) ya **`Pt`** (direction/combo tap) | `80% – 90%` | *Arrow Reflex, Timberman, Guitar Band, AFK Claim Buttons* |
| **Color aur Design (Texture) dono ek saath verify karne hain** (taaki galat jagah tap na ho) | **`All`** | **`STap`** / **`Pt`** | `82% – 92%` | *Fast Arcade, Complex UI Menus, Multi-Element Triggers* |
| **Ek hi trigger aane par screen ke ek hi point par turant tap karna hai** | **`Colour` / `Texture` / `All`** | **`STap`** | `80% – 92%` | *Single-button rhythm, instant shoot/jump trigger* |
| **Ek trigger aane par ek se zyada jagah (step-by-step) tap ya combo chalana hai** | **`Colour` / `Texture` / `All`** | **`Pt`** | `80% – 90%` | *Left/Right lanes, Quick-scope + Fire, Loot + Equip combos* |

---

## 🧠 Har Mode Ka Detailed Explanation (Kab Aur Kaise Use Karein)

### 1. 🎨 `Colour` Mode (Pixel Color Detection)
- **Kab use karein:** Jab game mein kisi object ka shape matter nahi karta, sirf **rang (RGB color)** badalne par tap karna ho.
  - *Example 1:* **Piano Tiles** mein white lane par jaise hi **Black/Blue tile** aaye, turant tap ho.
  - *Example 2:* **Color Match** games mein jab target box ka color match kare, tab tap ho.
- **Kaise set karein:** Target area ko us rang ke upar rakhein, **`Colour`** select karein, aur **`Match %` ko `85% – 95%`** rakhein taaki halka shade change hone par bhi miss na ho.
- **Fayda:** Sabse fast detection mode (zero CPU load, millisecond response).

### 2. 🧩 `Texture` Mode (Shape, Arrow & Icon Pattern Detection)
- **Kab use karein:** Jab background ka color badalta rehta ho ya screen par **koi khaas design, arrow (`⬆️ ⬇️ ⬅️ ➡️`), branch/obstacle, ya button icon** pehchanna ho.
  - *Example 1:* **Arrow Reflex** mein kaun sa arrow dikh raha hai (`Up`, `Down`, `Left`, `Right`), uska pattern pehchan kar sahi button dabana.
  - *Example 2:* **Timberman** mein tree ke left ya right side branch (`Texture`) aate hi opposite side tap karna.
  - *Example 3:* Kisi game mein **"Claim"**, **"Next"**, **"Retry"** icon dikhte hi auto-click karna.
- **Kaise set karein:** Target icon/arrow ko crop/capture karein, **`Texture`** mode chunein, aur **`Match %` ko `80% – 90%`** par set karein.

### 3. 🔥 `All` Mode (Hybrid: Colour + Texture Combined)
- **Kab use karein:** Jab game mein **ek hi shape ke alag-alag color** aate hon (jaise Red Arrow vs Green Arrow, ya Blue Note vs Gold Note) aur aapko dono cheezein ek saath check karni hon.
  - *Example:* **Guitar Band** ya **Rhythm Games** jahan button ka shape (`Texture`) aur note ka rang (`Colour`) dono match hone par hi tap karna sahi hota hai.
- **Kaise set karein:** **`All`** mode select karein aur **`Match %` ko `82% – 92%`** rakhein. Yeh false taps ko rokta hai aur maximum accuracy deta hai.

---

## 👆 Tap Action Modes: `STap` vs `Pt` Kab Use Karein?

### ⚡ `STap` (Single Instant Tap)
- **Kya karta hai:** Trigger detect hote hi **seedha usi point (ya ek fixed single point)** par lightning-fast root touch marta hai.
- **Kab use karein:**
  - Jab aapko **ek hi jagah** par baar-baar ya turant tap karna ho.
  - High-speed reflex games jahan single tap chahiye (jaise *Infinite Staircase* climb, single-button jump/attack, ya direct icon click).

### 📍 `Pt` (Multi-Point / Custom Coordinate Tap)
- **Kya karta hai:** Screen par kisi trigger ke match hone par **aapke dwara set kiye gaye alag-alag points (`Pt 1`, `Pt 2`, `Pt 3`...)** par tap karta hai.
- **Kab use karein:**
  - **Trigger kahin aur ho, aur tap kahin aur karna ho:** Jaise screen ke beech mein Left Arrow (`Texture`) dikhe, toh neeche Left Control Button (`Pt 1`) par tap ho.
  - **Multi-Step Combos:** Jaise pehle Scope/Skill button (`Pt 1`) dabana, phir kuch millisecond baad Fire/Attack button (`Pt 2`) dabana.
  - **Multi-Lane Games:** Har lane ke liye alag `Pt` coordinate set karke full automation chalana.

---

## 🎚️ `Match %` Sensitivity Guide

- **`90% – 98%` (Strict Match):** Jab icon ya color bilkul static ho aur background change na hota ho.
- **`80% – 89%` (Balanced — Recommended):** Zyadatar games (`Arrow Reflex`, `Guitar Band`, `Timberman`, UI buttons) ke liye best accuracy + speed.
- **`65% – 79%` (Loose Match):** Jab game mein glowing effects, shadows, ya moving background ki wajah se target thoda change hota rehta ho.

---

## 📖 Step-by-Step Setup & Usage Guide

1. **Requirements:**
   - Rooted Android device (**Magisk**, **KernelSU**, or **APatch**).
   - Active internet connection (required for license & GitHub update verification).
2. **Install & Permissions:**
   - Download the latest APK from [**Releases**](https://github.com/tast9883/AiMG-Releases/releases/latest) and install it.
   - Open **AiMG** and allow **Root (Superuser)** and **Display Over Other Apps (Overlay)** permissions.
3. **Verify License Key:**
   - Tap **`START`**, enter your `MG-XXXX-XXXX-XXXX-XXXX` key, and tap **`Verify & Start`**.
   - Need a key? Use **`Get Free Key`** (`@Magisk_God`) or **`Buy Key`** (`@MrJasonGod`) inside the license dialog.
4. **Configure & Play:**
   - Open your game, tap the floating **`MG`** toolbar, select **`All` / `Colour` / `Texture`**, choose **`STap`** or **`Pt`**, set your **`Match %`**, and tap **Start**.

---

## 🔗 Official Links & Tutorials

- 📢 **Telegram Channel (Free Keys & Updates):** [t.me/Magisk_God](https://t.me/Magisk_God)
- 💎 **Buy Premium / Lifetime Key:** [t.me/MrJasonGod](https://t.me/MrJasonGod)
- ▶️ **YouTube Setup Guides & Gameplay:** [youtube.com/@magiskgod](https://youtube.com/@magiskgod)

---

<div align="center">
<sub>© 2026 Magisk God. All rights reserved.</sub>
</div>
