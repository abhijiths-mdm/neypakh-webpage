<div align="center">

# 🕊️ NayePankh Foundation
### *New Wings for Every Child*

[![Website](https://img.shields.io/badge/🌐_Official_Site-nayepankh.in-2D7D6E?style=for-the-badge&logoColor=white)](https://nayepankh.in)
[![License](https://img.shields.io/badge/📄_License-MIT-F4A340?style=for-the-badge)](LICENSE)
[![NGO](https://img.shields.io/badge/🏛️_Registered-UP_Govt._NGO-E85D4E?style=for-the-badge)](https://nayepankh.in)
[![12A & 80G](https://img.shields.io/badge/✅_Certified-12A_%26_80G-1B3A4B?style=for-the-badge)](https://nayepankh.in)

<br/>

> *"Every child deserves new wings to rise."*
> — NayePankh Foundation

<br/>

![NayePankh Banner](https://img.shields.io/badge/🌟_Youth--Led_Movement_Uplifting_Communities_Across_India-FFF8EC?style=for-the-badge&color=1B3A4B)

</div>

---

## 🌟 About This Project

This is a **premium, fully animated single-page website** built for the **NayePankh Foundation** — a youth-led NGO dedicated to uplifting underprivileged communities across India through food, education, menstrual health awareness, and warmth.

The project transforms a basic webpage into a **visually stunning, modern web experience** with glassmorphism, scroll-linked animations, 3D hover effects, and a responsive dark/light theme.

---

## ✨ Features at a Glance

| 🎨 Feature | 📝 Description |
|---|---|
| 🌗 **Light / Dark Mode** | Seamless theme switching with `localStorage` persistence |
| 🪟 **Glassmorphic Nav** | Sticky header with `backdrop-filter: blur(12px)` + magnetic underline |
| 📊 **Scroll Progress Bar** | Gradient color bar at top showing current scroll depth |
| 🕊️ **Flying Dove Animation** | SVG flight path draws on scroll with a dove flying along it |
| 📅 **Dynamic Timeline** | About Us milestone line fills with color as you scroll |
| 🃏 **3D Card Tilt** | Program cards tilt in 3D with neon glow on hover |
| 🏷️ **Floating Form Labels** | Input labels float up & shrink when focused/filled |
| 🎯 **FAQ Accordions** | Smooth height transitions with rotating ± icons |
| 💸 **Donate Selector** | Interactive donation amount cards with impact previews |
| 📱 **Fully Responsive** | Hamburger menu + fluid layouts for all screen sizes |
| 🔗 **Main Website Link** | Connected to official `nayepankh.in` via nav & footer |

---

## 🛠️ Tech Stack

```
🧱  HTML5          —  Semantic structure & accessibility
🎨  Vanilla CSS    —  Design tokens, animations, themes
⚙️  Vanilla JS     —  Scroll logic, interactions, state
🔤  Google Fonts   —  Fraunces (headings) + Inter (body)
🌐  Zero deps      —  No frameworks, no build step needed
```

---

## 🗂️ Project Structure

```
📁 neypakh/
├── 📄 index.html              ← Main website (enhanced redesign)
├── 📄 nayepankh-preview.html  ← Original preview version
├── 📄 nayepankh-website.md   ← Content & copy reference
└── 📄 README.md               ← You are here! 👋
```

---

## 🚀 Getting Started

No build tools required! Just open in a browser:

```bash
# Option 1 — Open directly
📂 Double-click index.html in your file explorer

# Option 2 — Via terminal
start index.html          # Windows
open index.html           # macOS
xdg-open index.html       # Linux

# Option 3 — Live Server (VS Code)
🔌 Install "Live Server" extension → Right-click index.html → Open with Live Server
```

> ⚡ Works in all modern browsers: Chrome, Firefox, Edge, Safari

---

## 🎨 Design System

### 🎨 Color Palette

| Token | Color | Usage |
|---|---|---|
| `--navy` | `#1B3A4B` | 🟦 Primary text, logo |
| `--cream` | `#FFF8EC` | 🟡 Light mode background |
| `--marigold` | `#F4A340` | 🟠 Highlight, accents |
| `--terracotta` | `#E85D4E` | 🔴 CTAs, active states |
| `--wing-green` | `#2D7D6E` | 🟢 Official site links, success |

### 🔤 Typography

| Role | Font | Weight |
|---|---|---|
| 📰 Display / Headings | **Fraunces** (Serif) | 300 – 700 |
| 📝 Body / UI | **Inter** (Sans-serif) | 400 – 700 |

---

## 🖼️ Pages & Sections

### 🏠 Home Page
- 🦅 Animated hero with SVG wing arc + scroll-linked dove
- 📈 Live impact stats (lives touched, meals, districts)
- 🃏 Program cards with 3D tilt & neon hover glow
- 🤝 Partner / credential strip

### 📖 About Us Page
- 📜 Scrollable milestone timeline (dynamically fills on scroll)
- 👥 Team cards with hover reveal
- 🏅 Certifications & credentials

### 💙 Get Involved Page
- 💸 **Donate Tab** — Interactive amount selector with impact preview
- 🙋 **Volunteer Tab** — Floating-label form with submit animation
- 🤝 **Partner Tab** — CSR & institutional partnership info

---

## ⚙️ Configuration & Customization

### 🌗 Changing the Default Theme

In `index.html`, find the inline script in `<head>`:

```js
// Change "light" to "dark" to default to dark mode
document.documentElement.setAttribute(
  "data-theme",
  localStorage.getItem("theme") || "light"   // ← change here
);
```

### 🎨 Editing Color Tokens

All design tokens live in the `:root` block at the top of the `<style>` tag:

```css
:root {
  --marigold:    #F4A340;   /* 🟠 Change accent color */
  --terracotta:  #E85D4E;   /* 🔴 Change CTA color    */
  --wing-green:  #2D7D6E;   /* 🟢 Change link color   */
}
```

### 🔗 Updating the Main Website Link

Search for `nayepankh.in` and replace with your domain:

```html
<a href="https://nayepankh.in" target="_blank">Official Site</a>
```

---

## 🌐 Live Connections

The website is connected to the following official channels:

| Platform | Link |
|---|---|
| 🌐 Official Website | [nayepankh.in](https://nayepankh.in) |
| 📸 Instagram | [@nayepankhfoundation](https://www.instagram.com/nayepankhfoundation) |
| 💼 LinkedIn | [nayepankh-foundation](https://www.linkedin.com/company/nayepankh-foundation) |
| 📘 Facebook | [nayepankhfoundation](https://www.facebook.com/nayepankhfoundation) |
| 📧 Email | [partnerships@nayepankh.com](mailto:partnerships@nayepankh.com) |

---

## 🌍 Programs & Impact

NayePankh Foundation runs **4 core impact programs**:

```
🍱  Aahar Seva        —  Fighting hunger, one meal at a time
📚  Shiksha Daan      —  Free education & stationery drives
🌸  Suraksha Abhiyan  —  Menstrual health & hygiene awareness
🧥  Warmth Drive      —  Blankets & warm clothing in winters
```

**Impact Numbers (as of 2025):**
- 👦👧 **5,000+** Lives Directly Touched
- 🍱 **18,000+** Meals Distributed
- 🗺️ **12** Districts Reached

---

## 📱 Responsive Breakpoints

| Screen | Behavior |
|---|---|
| 🖥️ Desktop `> 900px` | Full navigation, multi-column grids |
| 💻 Tablet `600–900px` | Collapsed nav, 2-col cards |
| 📱 Mobile `< 600px` | Hamburger menu, single-column layout |

---

## 🤝 Contributing

We welcome contributions! Here's how to get started:

```bash
# 1️⃣  Fork the repository
# 2️⃣  Create your feature branch
git checkout -b feature/amazing-feature

# 3️⃣  Make your changes in index.html
# 4️⃣  Test in browser (no build step needed!)
# 5️⃣  Commit your changes
git commit -m "✨ Add amazing feature"

# 6️⃣  Push and open a Pull Request
git push origin feature/amazing-feature
```

### 💡 Ideas for Contributions
- 🌐 Internationalization (Hindi / regional languages)
- ♿ Accessibility (ARIA labels, keyboard navigation)
- 📊 Adding a real donation payment gateway
- 🎥 Video background section for the hero
- 🗺️ Interactive map showing districts reached

---

## 📄 License

```
MIT License — Free to use, modify & distribute.
© 2026 NayePankh Foundation. All rights reserved.
```

---

<div align="center">

## 💛 Support the Mission

**Every rupee counts. Every volunteer matters.**

[![Donate](https://img.shields.io/badge/💸_Donate_Now-nayepankh.in-E85D4E?style=for-the-badge)](https://nayepankh.in)
[![Volunteer](https://img.shields.io/badge/🙋_Volunteer-Join_Us-2D7D6E?style=for-the-badge)](https://nayepankh.in)

<br/>

*Built with ❤️ for the NayePankh Foundation*
*🕊️ New Wings for Every Child*

---

⭐ **Star this repo** if you believe every child deserves a chance to rise!

</div>
