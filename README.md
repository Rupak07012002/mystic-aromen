# 🍽️ Mystic Aromen

> *Aesthetic flavors that are unforgettable.*

A food blog website featuring recipes, videos, and detailed guides across six cuisine categories.

---

## 📂 Project Structure

```
mystic-aromen/
├── index.html                  ← Main homepage (start here)
├── assets/
│   ├── css/
│   │   ├── titlepage.css       ← Homepage styles
│   │   ├── subpage.css         ← Shared styles for category pages
│   │   └── fonts.css           ← Google Fonts config
│   ├── images/                 ← Logo + homepage photos
│   └── videos/                 ← (unused — videos live beside HTML)
├── pages/
│   ├── street-food/            ← Street Food category page + media
│   ├── north-indian/           ← North Indian category page + media
│   ├── japanese-korean/        ← Japanese/Korean category page + media
│   ├── specials/               ← Specials category page + media
│   ├── desserts/               ← Desserts category page + media
│   └── drinks/                 ← Drinks category page + media
└── recipes/
    ├── street-food/            ← Burger, Sandwich detail pages
    ├── north-indian/           ← Tandoori Chicken, Paneer Tikka detail pages
    ├── japanese-korean/        ← Tteokbokki, Ramyeon detail pages
    ├── specials/               ← Macaroons, S'mores detail pages
    ├── desserts/               ← Chocolate Truffle Cake, Sundae detail pages
    └── drinks/                 ← Orange Crush Mocktail, Mango Cooler detail pages
```

---

## 🚀 How to Run Locally

### Option 1 — Open directly in your browser (simplest)
1. Download or clone this repository
2. Open `index.html` in your browser:
   - **Windows**: Double-click `index.html`
   - **Mac**: Right-click → Open With → Browser
   - **Linux**: `xdg-open index.html`

> ⚠️ **Note:** Videos may not autoplay when opening files directly due to browser security policies. Use Option 2 for the full experience.

### Option 2 — Run with a local server (recommended)

**Using Python** (most systems have this pre-installed):
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

**Using Node.js / npx:**
```bash
npx serve .
```
Then open the URL shown in your terminal.

**Using VS Code:**
- Install the **Live Server** extension
- Right-click `index.html` → **Open with Live Server**

---

## 🌐 Deploy on GitHub Pages

1. Push this repository to GitHub (see **GitHub Upload Instructions** below)
2. Go to your repo → **Settings** → **Pages**
3. Under *Source*, select **Deploy from a branch**
4. Choose **main** branch, **/ (root)** folder → click **Save**
5. Your site will be live at: `https://<your-username>.github.io/<repo-name>/`

---

## 📋 Pages Overview

| Page | URL | Description |
|------|-----|-------------|
| Home | `index.html` | Landing page with category grid |
| Street Food | `pages/street-food/index.html` | Burger & Sandwich |
| North Indian | `pages/north-indian/index.html` | Tandoori Chicken & Paneer Tikka |
| Japanese/Korean | `pages/japanese-korean/index.html` | Tteokbokki & Ramyeon |
| Specials | `pages/specials/index.html` | Macaroons & S'mores |
| Desserts | `pages/desserts/index.html` | Chocolate Truffle Cake & Sundae |
| Drinks | `pages/drinks/index.html` | Orange Crush Mocktail & Mango Cooler |

---

## 🛠️ Technologies Used

- HTML5
- CSS3 (CSS Grid, transitions, animations)
- JavaScript (vanilla)
- Font Awesome 4.7 (icons)
- Google Fonts (KoHo, Roboto Mono, Kaushan Script)

---

## 👥 Team

Built by the Mystic Aromen team — Amogha, Rupak, Likesh, Roshan, Manasa, Gayathri.
