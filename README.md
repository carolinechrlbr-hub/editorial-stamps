# Editorial Stamps Design System (ESDS)

An open visual standard for professional editorial review — a digital stamp library for **Adobe Acrobat**, **PDF-XChange Editor**, and other PDF review tools, plus the design system that supports it.

Created for proofreaders, copyeditors, text editors, layout designers, editorial designers, editorial QA professionals, producers, localizers, and PNLD teams.

**Public, free, and open resource.**

---

## 🌐 Site / Demo

Open `index.html` (language selector) or go directly to:

* **Português:** `pt/index.html`
* **English:** `en/index.html`

Each language includes three pages: the **home page**, the **stamp library** (270+ stamps across 14 disciplines), and the complete **design system**.

## 📁 Structure

```text
index.html          → language selector (PT / EN)
pt/                  → Portuguese version
  index.html        → home
  biblioteca.html   → stamp catalog
  sistema.html      → design system
  support.js        → runtime
en/                  → English version (same structure)
```

## 🏷️ The stamps

There are 14 editorial disciplines, each with its own hue (built in OKLCH, all WCAG AA approved): Language Review, Copyediting, Layout, Editorial Production, QA, References, Images, Tables, Charts, Accessibility, Approval, Pending Issues, Critical Error, and PNLD.

In the catalog, you can **search**, **filter by discipline**, switch **density** modes (compact / standard / expanded), **copy the ID** (e.g., `REV_Crase`), and **download** each stamp as **SVG**, **transparent PNG**, or **PDF** — individually or in bulk (`.zip`).

### Importing into Adobe Acrobat

1. Download the stamp as a **PDF** (the format Acrobat uses for custom stamps).
2. In Acrobat: **Tools ▸ Stamp ▸ Custom Stamps ▸ Create ▸ Browse** → select the PDF.
3. The stamp will be available in your palette. The transparent PNG also works in tools that accept image files.

## 🚀 Publishing with GitHub Pages

In **Settings ▸ Pages**, select the `main` branch and the `/ (root)` folder. In about one minute, the site will be live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## 📄 License

Documentation and stamps under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** — use, adapt, and redistribute, including commercially, provided attribution is given. See [`LICENSE`](LICENSE).

Typography: **IBM Plex** (SIL OFL) · Icons: **Material Symbols** (Apache 2.0).

## ✍️ Credits

Developed by **Caroline Chiarelli**
✉️ [carolinechrlbr@gmail.com](mailto:carolinechrlbr@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/carolinechiarelli/)

Contributions are welcome.
