# DT-EmoSys — Daet Tourism Feedback & Sentiment Analysis System

A web-based tourist feedback platform for Daet, Camarines Norte that uses emoji-based sentiment analysis to help locals and tourists share their experiences.

## 📸 Live Preview (Static Demo)

This repository contains a **fully static version** of the project that works without any server or database.  
Just open `index.html` in your browser — no setup needed.

👉 **[View Live Demo on GitHub Pages](#)** *(enable GitHub Pages in repo Settings → Pages → main branch)*

## 🌟 Features

- Browse tourist spots, accommodations, and restaurants in Daet
- Emoji-based reaction system (😃 🙂 😐 😒 😡)
- View feedback and sentiment summaries per spot
- Visitor tracking per location
- User authentication (Login / Sign Up UI)
- Submit and report feedback
- Add new tourist spots
- User profile management

## 🗂️ Project Structure

```
DTF-static/
├── index.html          ← Main app (open this in browser)
├── css/
│   └── style.css       ← All styles
├── media/
│   ├── logo.png
│   ├── bg.mp4
│   └── default-profile.jpg
└── uploads/
    └── spots/          ← Tourist spot images
```

## 🚀 Running Locally

No server required for this static version:

```bash
# Option 1: Just double-click index.html
# Option 2: Use VS Code Live Server extension
# Option 3: Python quick server
python -m http.server 8000
# Then open http://localhost:8000
```

## 🛠️ Full Version (with Database)

The full version uses **PHP + MySQL** and requires XAMPP/WAMP:

1. Copy project to `C:\xampp\htdocs\DTF`
2. Import `dtf.sql` into phpMyAdmin
3. Start Apache & MySQL in XAMPP
4. Open `http://localhost/DTF/home.php`

## 📚 Tech Stack

- HTML5, CSS3, JavaScript (ES6 Modules)
- PHP (backend — full version only)
- MySQL (database — full version only)
- Google Fonts (Poppins)

## 👨‍💻 Developed by

Aceron & Espanol — System Proposal Project

---
> ⚠️ This static demo uses mock data for layout/UI preview purposes.
