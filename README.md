# Blockcraft-
# 🧱 BLOCKCRAFT

A lightweight, browser-based 3D sandbox and voxel building game inspired by Minecraft. Built entirely with standard web technologies, **BLOCKCRAFT** lets you explore, mine, and construct blocky worlds directly in your web browser or as a standalone Android application.

---

## 📖 Table of Contents
- [About the Game](#-about-the-game)
- [Features](#-features)
- [Controls](#-controls)
  - [Desktop (Keyboard & Mouse)](#desktop-keyboard--mouse)
  - [Mobile / Touch Controls (APK & Web)](#mobile--touch-controls-apk--web)
- [Getting Started](#-getting-started)
  - [Playing in a Browser](#playing-in-a-browser)
  - [Running as an Android App (APK)](#running-as-an-android-app-apk)
- [Project Structure](#-project-structure)
- [Customization & Modding](#-customization--modding)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎮 About the Game

**BLOCKCRAFT** brings the classic block-building sandbox experience into a portable, single-file HTML5 package. Designed for fast loading and smooth performance without heavy installation requirements, players can jump straight into a procedurally generated terrain, break blocks, select materials from their hotbar, and build anything they imagine.

---

## ✨ Features

* **3D Voxel Engine:** Smooth first-person rendering of blocky terrain, lighting, and textures.
* **Multiple Block Types:** Build with a variety of classic materials including Grass, Dirt, Stone, Wood, Planks, Cobblestone, Glass, and more.
* **Procedural Terrain Generation:** Explore rolling hills, flat plains, and varied elevation every time you load a new world.
* **Cross-Platform Support:** Playable on desktop browsers with mouse/keyboard or on Android devices via WebView/APK packaging with on-screen touch controls.
* **Lightweight & Portable:** Packaged cleanly in HTML5/JavaScript, making it easy to host online, share offline, or wrap into a mobile app.
* **Day/Night & Skybox Environment:** Dynamic sky and lighting atmosphere for an immersive sandbox feel.

---

## 🕹️ Controls

### Desktop (Keyboard & Mouse)

| Action | Key / Input |
| :--- | :--- |
| **Move Forward / Back** | `W` / `S` or `Up` / `Down` Arrows |
| **Strafe Left / Right** | `A` / `D` or `Left` / `Right` Arrows |
| **Look Around** | Move Mouse (Pointer Lock) |
| **Jump** | `Spacebar` |
| **Break / Mine Block** | `Left Click` |
| **Place Block** | `Right Click` |
| **Select Hotbar Slot** | Number Keys `1` – `9` or `Mouse Scroll Wheel` |
| **Pause / Release Cursor** | `ESC` |

### Mobile / Touch Controls (APK & Web)

| Action | Gesture / Button |
| :--- | :--- |
| **Move** | On-Screen Virtual D-Pad / Joystick |
| **Look Around** | Swipe / Drag across the screen |
| **Jump** | On-Screen Jump Button |
| **Break Block** | Tap and Hold / Break Button |
| **Place Block** | Quick Tap / Place Button |
| **Switch Block** | Tap directly on the bottom Hotbar icons |

---

## 🚀 Getting Started

### Playing in a Browser
Because **BLOCKCRAFT** is built as an HTML game, no complex setup or build tools are required:

1. Download or clone the repository to your computer:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project folder.
3. Double-click `index.html` (or `blockcraft.html`) to open it directly in any modern browser (**Chrome**, **Edge**, **Firefox**, or **Brave**).
   > **Note:** If your browser restricts local texture loading due to CORS policies, run a quick local server using Python or VS Code Live Server:
   > ```bash
   > python -m http.server 8000
   > ```
   > Then open `http://localhost:8000` in your browser.

### Running as an Android App (APK)
If you are using the packaged Android version of **BLOCKCRAFT**:
1. Download the `Blockcraft.apk` file from the **Releases** section (or Google Play Store).
2. Enable **Install from Unknown Sources** in your Android settings if sideloading.
3. Install and launch **BLOCKCRAFT**—works completely offline!

---

## 📂 Project Structure

```text
BLOCKCRAFT/
├── Blockcraft-Sunlit kindom(2).html         # Main game file (HTML structure, CSS UI, & Game Logic)
├── README.md           # Project documentation
├── LICENSE             # License information
└── assets/             # (Optional) External textures, icons, and sound effects
    └── icon.png        # App launcher thumbnail
```

*(Note: If your build is self-contained inside a single HTML file, all scripts, styles, and base64 textures live directly inside `index.html`.)*

---

## 🛠️ Customization & Modding

Want to tweak the world or add your own blocks? Open the HTML file in any code editor and look for the configuration variables:

* **World Size & Render Distance:** Adjust the chunk or grid dimensions to boost FPS on older devices or expand the horizon on high-end PCs.
* **Gravity & Jump Height:** Modify the player physics constants to enable high-jump or low-gravity moon mode.
* **Block Palette:** Add new textures or colors to the block array and bind them to new hotbar slots.

---

## 🗺️ Roadmap

- [x] Core 3D block placement and destruction mechanics
- [x] Hotbar block selection system
- [x] Mobile APK packaging & touch support
- [ ] World Save & Load functionality (`localStorage` / JSON export)
- [ ] Sound effects for footsteps, mining, and placing blocks
- [ ] Water physics and tree generation
- [ ] Creative Flying Mode (`Double-tap Space`)

---

## 🤝 Contributing

Contributions, bug reports, and feature ideas are always welcome!

1. Fork the project.
2. Create your feature branch (`git checkout -b feature/NewBlockType`).
3. Commit your changes (`git commit -m 'Add glowing lava block'`).
4. Push to the branch (`git push origin feature/NewBlockType`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

*Built with passion for web gaming and voxel sandboxes.*
