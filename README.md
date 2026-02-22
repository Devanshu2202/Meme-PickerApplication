# 🐱 Pumpkin's Purrfect Meme Picker

A fun, interactive web app that serves up cat memes based on your current mood! Select an emotion, optionally filter for animated GIFs only, and get a random matching cat image displayed in a sleek modal.

---

## ✨ Features

- **Emotion-based filtering** — Choose from 9 emotions: moody, insomniac, confused, sad, dominant, happy, relaxed, hungry, and scared
- **GIF toggle** — Check "Animated GIFs only" to filter results to animated images
- **Random selection** — If multiple memes match your emotion, one is picked at random
- **Modal display** — Matching meme appears in a smooth fade-in modal overlay
- **Responsive controls** — Highlighted radio selections and hover effects for a polished UX

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Semantic page structure |
| **CSS3** | Styling, gradients, animations (`fadeIn` keyframe), transitions |
| **Vanilla JavaScript (ES Modules)** | DOM manipulation, filtering logic, event handling |
| **Vite** | Dev server & build tooling |
| **Google Fonts (Karla)** | Typography |

---

## 📁 Project Structure

```
Meme Picker App/
├── index.html        # Main HTML page
├── index.css         # All styles (layout, controls, modal, animations)
├── index.js          # App logic (filtering, rendering, event listeners)
├── data.js           # Cat meme dataset (28 entries with emotion tags)
├── images/           # 31 cat meme images (JPEG & GIF)
│   └── pumpkin.png   # Header mascot image
├── package.json      # Project config & scripts
├── vite.config.js    # Vite configuration
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher recommended)

### Installation

```bash
npm install
```

### Run Development Server

```bash
npm start
# or
npm run dev
```

The app will be available at `http://localhost:5173` (default Vite port).

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

---

## 🎮 How It Works

1. **Emotion radios are generated dynamically** from the `catsData` array — unique emotion tags are extracted and rendered as radio buttons
2. **Select an emotion** and optionally check the "Animated GIFs only" checkbox
3. **Click "Get Image"** — the app filters the dataset by the selected emotion (and GIF flag if checked), picks a random match, and displays it in a modal
4. **Close the modal** by clicking the ✕ button

---

## 📊 Meme Dataset

The app includes **28 cat meme entries** in `data.js`, each with:

- `emotionTags` — Array of emotions the meme represents
- `isGif` — Boolean flag (`true` for GIFs, `false` for static images)
- `image` — Filename in the `images/` directory
- `alt` — Accessible alt text description

**Emotions covered:** moody · insomniac · confused · sad · dominant · happy · relaxed · hungry · scared

---

## 📄 License

This project is for educational purposes, originally from [Scrimba](https://scrimba.com).