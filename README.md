# 🇰🇭 Cambodia Geo Location Selector

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Data Source](https://img.shields.io/badge/data-Pumi-orange)
![Made With](https://img.shields.io/badge/built%20with-HTML%2C%20CSS%2C%20JS-lightgrey)

A minimal client-side web app for selecting **Province → District → Commune → Village** in Cambodia and generating formatted Khmer location text.

The project is lightweight, uses zero build tools, and relies on official geo-administrative data from the excellent **Pumi** dataset.

---

## 🖼 Preview Screenshot

![preview](./assets/images/app.png)

---

## 🚀 Features

* Select **Province → District → Commune → Village**
* Generates full Khmer location text in proper administrative order
* One-click **copy to clipboard**
* Fully client-side — **single HTML file**
* No backend, no frameworks, no dependencies
* Uses official dataset via the **Pumi** ES module
* Minimalist and mobile-friendly UI

---

## 📦 Project Structure

```
/
├── index.html        # Entire web app (HTML + CSS + JS)
└── README.md
```

---

## 🌐 Live Demo (GitHub Pages)

If deployed with GitHub Pages, your URL will look like:

```
https://YOUR_USERNAME.github.io/cambodia-geo-location/
```

Replace `YOUR_USERNAME` with your GitHub username.

Live demo: [click here](https://cly1st.github.io/simple-cambodia-geo/)

---

## 🛠 How It Works

The app imports Cambodian geo-administrative data directly from the **Pumi** dataset CDN:

```js
import {
  provinces,
  districts,
  communes,
  villages
} from "https://unpkg.com/pumi@1.0.3/dist/main.mjs";
```

Benefits:

* Always up-to-date administrative data
* No manual JSON files or database needed
* Small project footprint
* Fast load time

> **Huge thanks** to the Pumi maintainers and contributors for making high-quality Khmer administrative data available and easy to use.

---

## ▶️ Running Locally

Because ES modules cannot be loaded through the `file://` protocol, you must run a local web server.

### **Option 1 — Python (Recommended)**

```bash
python3 -m http.server 8000
```

Open in browser:

```
http://localhost:8000
```

### **Option 2 — Node.js Static Server**

```bash
npx serve
```

### **Option 3 — VS Code Live Server**

Right-click `index.html` → **Open with Live Server**

---

## 🚀 Deploying with GitHub Pages

1. Create a GitHub repository
2. Upload `index.html`
3. Go to **Settings → Pages**
4. Under **Source**, select:

   * Branch: `main`
   * Folder: `/ (root)`
5. Save

Your site will become publicly available shortly.

---

## ✨ Recommended Enhancements

Here are optional improvements you may add later:

### ✔️ Add search functionality

* Search villages or communes by Khmer or Latin name

### ✔️ Add English + Khmer mixed output

* Example: `Village X (ភូមិX), Commune Y (ឃុំY), District Z (ស្រុកZ)`

### ✔️ Add output formatting presets

* Short format
* Long administrative format
* CSV-ready format

### ✔️ Add dark mode UI

### ✔️ Make it a PWA (Offline App)

* Allow offline geo lookups
* Add "Install App" button

### ✔️ Add share button

* Copy + share as text or link

### ✔️ Bundle for mobile webview

* Useful for internal mobile apps or field data collection teams

If you'd like, I can help implement any of these.

---

## 👍 Acknowledgements

Special thanks to:

### **Pumi (ពូមិ)**

For providing high-quality, structured administrative data for Cambodia.
The project can be found here:

* [https://github.com/seanghay/pumi](https://github.com/seanghay/pumi)

Without this dataset, this app would require a large static JSON and much more manual work.

---

## 📄 License

This project is released under the **MIT License**.
