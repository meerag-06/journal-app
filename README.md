# 🌙 Inkwell — Digital Journal App

A beautiful, full-stack digital journal with a dark celestial aesthetic.
No server required — everything runs in your browser with localStorage as the backend.

---

## 🚀 How to Run in VS Code

### Option 1: Live Server (Recommended)
1. Open the `digital-journal` folder in VS Code
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel
3. Right-click on `index.html` → **Open with Live Server**
4. The app opens at `http://127.0.0.1:5500`

### Option 2: Simple HTTP Server (Python)
Open a terminal in the `digital-journal` folder and run:
```bash
# Python 3
python -m http.server 8080

# Then open: http://localhost:8080
```

### Option 3: Node.js
```bash
npx serve .
# Then follow the URL shown in terminal
```

> ⚠️ **Do not open index.html directly as a file:// URL** — the page navigation between index.html and app.html requires a local server.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🔐 Auth | Register & login with username/password (localStorage) |
| 🎭 Avatars | 8 emoji avatars to personalize your account |
| ✍️ Rich Editor | Bold, italic, underline, bullet lists, dividers |
| 😌 Mood Tracking | Log your mood per entry, bar chart + 30-day calendar |
| 🔍 Search | Full-text search across title, body, mood, tags |
| 🏷️ Tags | Add comma-separated tags to each entry |
| 📊 Stats | Total entries, writing streak, total word count |
| 📤 Export | Download your entire journal as JSON |
| ⌨️ Shortcuts | `Ctrl+N` new entry, `Esc` close modals |

---

## 📁 File Structure

```
digital-journal/
├── index.html        ← Login / Register page
├── app.html          ← Main journal app
├── css/
│   ├── login.css     ← Login page styles
│   └── app.css       ← App styles
├── js/
│   ├── db.js         ← "Backend" (localStorage API)
│   ├── login.js      ← Auth logic
│   └── app.js        ← Journal app logic
└── README.md
```

---

## 🎨 Design

- **Palette**: Deep space navy · Ink violet · Gold accent
- **Typography**: Playfair Display (headings) · Inter (UI) · Space Mono (dates/code)
- **Signature element**: Animated floating journal preview cards on the login screen
- **Animations**: Starfield background, particle canvas, floating cards, smooth modal transitions
