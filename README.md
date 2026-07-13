# 🎓 College Routine / TimeTable

A modern, interactive **College Timetable & Courses** web application built as a **Progressive Web App (PWA)**. Designed for B.Tech Computer Science students to manage their class schedule and access curated YouTube learning playlists.

## 📸 Preview

![Timetable Preview](icon-192.png)

## ✨ Features

### 📅 Class Schedule
- **Full weekly timetable** (Monday–Friday) with 6 periods (P1–P6)
- **8 Subjects** with color-coded gradient cards:
  - **SE** — Software Engineering
  - **MLC** — Machine Learning Concepts
  - **DAA** — Design & Analysis of Algorithms
  - **DAAL** — DAA Lab
  - **AI** — Artificial Intelligence
  - **OB** — Organisational Behaviour
  - **CN** — Computer Networks
  - **CNL** — Computer Networks Lab
- **Faculty names, room numbers, and locations** for each session
- **"Free" indicators** for empty periods
- **Click any subject card** to view detailed info (Subject, Faculty, Location, Time, Day, Type)

### 📚 Courses & Playlists
- **8 course cards** with faculty information
- **2 handpicked YouTube playlists per subject** (16 total links)
- Direct links to top educational playlists:
  - Abdul Bari, Gate Smashers, Andrew Ng, CodeWithHarry, CodeBasics, Easy Engineering
- **YouTube icons** with video counts and descriptions

### 📊 Dashboard Stats
- Subjects Enrolled: **8**
- Hours / Week: **23**
- Faculty Members: **6**
- Attendance Rate: **82%**

### 📱 PWA (Progressive Web App)
- ✅ Installable on **Android & iPhone**
- ✅ Works **offline** (cached via Service Worker)
- ✅ **Full-screen** mode — no browser chrome
- ✅ App icon on home screen
- ✅ Fast loading from cache

## 🗓️ Timetable Structure

| Period | Time | Monday | Tuesday | Wednesday | Thursday | Friday |
|--------|------|--------|---------|-----------|----------|--------|
| **P1** | 8:00–9:00 | SE - Dr. Raghunath Dey (A207) | Free | MLC - Dr. Biranchi Rath (A315) | CN - Dr. Bhaswati Sahoo (B113) | DAA - Mrs. Lipika Mohanty (A101) |
| **P2** | 9:00–10:00 | MLC - Dr. Biranchi Rath (A207) | DAAL - Mrs. Lipika Mohanty (B302) | SE - Dr. Raghunath Dey (A315) | CNL - Dr. Bhaswati Sahoo (B314) | OB - Dr. Jayalaxmi Samal (A101) |
| **P3** | 10:00–11:00 | DAA - Mrs. Lipika Mohanty (A207) | DAAL - Mrs. Lipika Mohanty (B302) | AI - Prof. Madhabananda Das (A315) | CNL - Dr. Bhaswati Sahoo (B314) | AI - Prof. Madhabananda Das (A101) |
| **P4** | 11:00–12:00 | AI - Prof. Madhabananda Das (A207) | OB - Dr. Jayalaxmi Samal (A218) | OB - Dr. Jayalaxmi Samal (A315) | DAA - Mrs. Lipika Mohanty (B215) | SE - Dr. Raghunath Dey (A101) |
| **P5** | 12:00–1:00 | Free | MLC - Dr. Biranchi Rath (A218) | Free | SE - Dr. Raghunath Dey (B215) | CN - Dr. Bhaswati Sahoo (A101) |
| **P6** | 1:00–2:00 | Free | CN - Dr. Bhaswati Sahoo (A218) | Free | Free | Free |

## 🛠️ Technologies Used

- **HTML5** — Semantic structure
- **CSS3** — Flexbox, Grid, Animations, Responsive design
- **JavaScript** — Interactive modals, Service Worker registration
- **PWA** — `manifest.json`, `sw.js` (Service Worker)
- **Font Awesome** — Icons
- **Google Fonts** — Inter font family

## 📂 Project Structure

```
📁 Routine/
├── 📄 index.html          # Main application (timetable + courses)
├── 📄 manifest.json       # PWA configuration
├── 📄 sw.js               # Service Worker (offline caching)
├── 📄 install-mobile.html # Phone installation guide
├── 📄 README.md           # This file
├── 🖼️ icon-192.png        # App icon (192x192)
├── 🖼️ icon-512.png        # App icon (512x512)
```

## 🚀 How to Use

### Desktop
Simply open **`index.html`** in any modern browser.

### Mobile (Install as App)

**Android (Chrome):**
1. Open `index.html` in Chrome
2. Tap ⋮ menu → **"Add to Home screen"** → **"Install"**
3. App icon appears on home screen

**iPhone (Safari):**
1. Open `index.html` in Safari
2. Tap Share button 📤 → **"Add to Home Screen"** → **"Add"**
3. App icon appears on home screen

### Offline Support
The first time you load the page with internet, the Service Worker caches all files. On subsequent visits, the app works **completely offline**.

## 🎓 Subjects & Playlists

| Code | Subject | Faculty | Best YouTube Playlist |
|------|---------|---------|----------------------|
| SE | Software Engineering | Dr. Raghunath Dey | [Full Course](https://www.youtube.com/playlist?list=PLfNKAsmI385KRt6W0Qmp3Z0QPnpsuOsJr) |
| MLC | Machine Learning Concepts | Dr. Biranchi Narayan Rath | [Andrew Ng](https://www.youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU) |
| DAA | Design & Analysis of Algorithms | Mrs. Lipika Mohanty | [Abdul Bari](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O) |
| DAAL | DAA Lab | Mrs. Lipika Mohanty | [CodeWithHarry](https://www.youtube.com/playlist?list=PLeo1K3hjS3uu_n_a__MI_KktGTLYopZ12) |
| AI | Artificial Intelligence | Prof. (Dr.) Madhabananda Das | [Gate Smashers](https://www.youtube.com/playlist?list=PLzs7q4LSx_lRtpw45Rw8MOFLl_oqljz26) |
| OB | Organisational Behaviour | Dr. Jayalaxmi Samal | [Complete Course](https://www.youtube.com/playlist?list=PLsh2FvSr3n7de4MNZdEb3WMePB4zSMnPa) |
| CN | Computer Networks | Dr. Bhaswati Sahoo | [Easy Engineering](https://www.youtube.com/playlist?list=PLqleLpAMfxGAkXyW-QIwBPYDXpxAmb5La) |
| CNL | Computer Networks Lab | Dr. Bhaswati Sahoo | [Lab Practicals](https://www.youtube.com/playlist?list=PLletCzWRuhgg_Z9p5USL9DshJ1bwU02Ff) |

## 🎨 Color Scheme

| Subject | Color |
|---------|-------|
| SE | Indigo (`#6366f1`) |
| MLC | Emerald (`#10b981`) |
| DAA | Amber (`#f59e0b`) |
| DAAL | Orange (`#f97316`) |
| AI | Violet (`#8b5cf6`) |
| OB | Cyan (`#06b6d4`) |
| CN | Red (`#ef4444`) |
| CNL | Rose (`#f43f5e`) |

## 📄 License

MIT — Free to use and modify for educational purposes.

---

**Built with ❤️ for B.Tech CSE Students**