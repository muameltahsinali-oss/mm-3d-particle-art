# M&M — Hand-Controlled 3D Particle Art

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Three.js](https://img.shields.io/badge/Three.js-0.160.0-black?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-4285F4?logo=google&logoColor=white)](https://developers.google.com/mediapipe)
[![Live Demo](https://img.shields.io/badge/demo-Netlify-00C7B7?logo=netlify&logoColor=white)](https://gleeful-florentine-63209d.netlify.app/)

An interactive browser experience where **12,000+ 3D particles** respond to your hand gestures, music, and movement — powered by Three.js, MediaPipe, and the Web Audio API.

> **M&M** — *Me and My World* · *Cause You Own My Heart*

---

## ✨ Features

- 🖐️ **Real-time hand tracking** via MediaPipe Hands (up to 2 hands)
- 🌊 **7 interaction modes** — Flow, Freeze, Text, Heart, Hug, Sun & Moon, and Idle
- ✨ **Unreal Bloom** post-processing for a cinematic glow
- 🎵 **Audio-reactive visuals** — bloom intensity and particle jitter sync to music
- 🎨 **Dynamic color transitions** per gesture mode
- 🌐 **Bilingual UI** — English and Arabic loading/status messages
- 📷 **Webcam picture-in-picture** preview
- ⚡ **Zero build step** — single HTML file, CDN dependencies, deploy anywhere

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| **Markup & Style** | HTML5, CSS3 |
| **Language** | JavaScript (ES Modules) |
| **3D Engine** | [Three.js](https://threejs.org/) 0.160.0 |
| **Post-processing** | EffectComposer, UnrealBloomPass |
| **Hand Tracking** | [@mediapipe/hands](https://github.com/google/mediapipe) |
| **Audio** | Web Audio API + HTML5 `<Audio>` |
| **Hosting** | Static (Netlify) |
| **Build Tools** | None |

**Runtime CDN dependencies:**

- `cdn.jsdelivr.net` — Three.js, MediaPipe
- `cdn.pixabay.com` — Background music (royalty-free)

---

## 🏗️ Architecture

This is a **100% client-side** static web app. All logic lives in a single `index.html` file — no backend, database, or environment variables.

```
┌─────────────────────────────────────────────────────────┐
│                     Browser (client-only)                │
├─────────────────────────────────────────────────────────┤
│  index.html                                              │
│    ├── UI overlay (start screen, controls, webcam PIP)   │
│    ├── Three.js scene (particles + bloom composer)       │
│    ├── MediaPipe Hands (webcam → landmarks)              │
│    └── Web Audio API (music + frequency analysis)        │
└─────────────────────────────────────────────────────────┘
         │                    │
         ▼                    ▼
   jsDelivr CDN          Pixabay CDN (MP3)
   (Three.js, MediaPipe)
```

**Gesture → Mode mapping:**

| Gesture | Mode | Effect |
|---------|------|--------|
| Open hand / index follow | **Flow** 🌊 | Particles attract to your finger |
| Closed fist | **Freeze** 🧊 | Particles slow near your hand |
| Index + middle up | **Text** ✍️ | Particles form "M&M" |
| All fingers up | **Heart** ❤️ | Particles form a heart shape |
| Pinch (thumb + index) | **Hug** 🫂 | Particles show a hug message |
| Two hands detected | **Sun & Moon** ☀️🌙 | Sun sphere with orbiting moon |
| No hand detected | **Idle** | Gentle ambient drift |

---

## 📁 Folder Structure

```
mm-3d-particle-art/
├── index.html      # Complete app (HTML, CSS, JavaScript)
├── README.md       # Project documentation
├── LICENSE         # MIT License
├── CHANGELOG.md    # Version history
└── .gitignore      # Git ignore rules
```

---

## 📦 Installation

### Prerequisites

- A modern browser with **WebGL**, **Webcam**, and **Web Audio** support
- A local web server (camera API requires HTTPS or `localhost`)

### Clone the repository

```bash
git clone https://github.com/muameltahsinali-oss/mm-3d-particle-art.git
cd mm-3d-particle-art
```

No `npm install` or build step is required.

---

## 🔐 Environment Variables

**None required.** This project has no `.env` file or server-side configuration.

All runtime settings are defined in the `CONFIG` object inside `index.html`:

| Setting | Default | Description |
|---------|---------|-------------|
| `particleCount` | `12000` | Number of particles |
| `camZ` | `100` | Camera Z position |
| `attractionSpeed` | `0.15` | Particle follow speed |
| `musicUrl` | Pixabay CDN URL | Background music source |
| `colorFlow` | `#00d2ff` | Flow mode color |
| `colorHeart` | `#ff0055` | Heart mode color |
| `colorText` | `#ffcc00` | Text mode color |

---

## 🚀 Running Locally

Choose any static file server:

### Option 1 — XAMPP (current setup)

1. Place the project in `htdocs/3d/`
2. Start Apache in XAMPP
3. Open [http://localhost/3d/](http://localhost/3d/)

### Option 2 — npx serve

```bash
npx serve .
```

Open [http://localhost:3000](http://localhost:3000)

### Option 3 — Python

```bash
python -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080)

### Option 4 — VS Code Live Server

Right-click `index.html` → **Open with Live Server**

> **Note:** Click **Enter** on the start screen and allow **camera** and **audio** permissions when prompted.

---

## 🔨 Build

**No build step.** Deploy `index.html` directly to any static host.

---

## 🌐 Deployment

### Netlify (recommended — live demo)

1. Push this repo to GitHub
2. In [Netlify](https://www.netlify.com/), click **Add new site → Import an existing project**
3. Connect the GitHub repo
4. Build settings: leave empty (no build command, publish directory = `/`)
5. Deploy

### GitHub Pages

1. Go to repo **Settings → Pages**
2. Source: **Deploy from branch** → `main` → `/ (root)`
3. Save — site will be at `https://muameltahsinali-oss.github.io/mm-3d-particle-art/`

### Vercel

```bash
npx vercel
```

### Important

Camera access requires **HTTPS** in production. `localhost` is exempt. Plain HTTP will block `getUserMedia`.

---

## 📸 Screenshots

Screenshots can be added to `docs/screenshots/` and linked here:

```
docs/screenshots/
├── flow-mode.png
├── heart-mode.png
├── text-mode.png
├── sun-moon-mode.png
└── start-screen.png
```

<!-- Uncomment and update paths after adding screenshots:
![Flow Mode](docs/screenshots/flow-mode.png)
![Heart Mode](docs/screenshots/heart-mode.png)
-->

---

## 🔗 Live Demo

**[https://gleeful-florentine-63209d.netlify.app/](https://gleeful-florentine-63209d.netlify.app/)**

---

## 🔮 Future Improvements

- [ ] Extract inline JavaScript into `src/` modules
- [ ] Add npm bundler (Vite) for reproducible dependency versions
- [ ] Wire up the unused CLIMAX (galaxy) animation mode
- [ ] Self-host background audio to reduce CDN dependency
- [ ] Add PWA support for offline shell
- [ ] Add screenshot gallery and gesture tutorial overlay
- [ ] Performance presets for low-end devices

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

**Third-party assets** have their own licenses:

- [Three.js](https://github.com/mrdoob/three.js) — MIT
- [MediaPipe](https://github.com/google/mediapipe) — Apache 2.0
- Background music — [Pixabay License](https://pixabay.com/service/license/)

---

## 👤 Author

**muameltahsinali-oss**

- GitHub: [https://github.com/muameltahsinali-oss](https://github.com/muameltahsinali-oss)

---

<p align="center">
  Made with ❤️ · M&M — Me and My World
</p>
