# Local Community Event Portal

[![Repository](https://img.shields.io/badge/GitHub-Local--Community--Event--Portal-181717?style=flat&logo=github)](https://github.com/AChandana18/Local-Community-Event-Portal-HTML-)

A single-page community events website built with **HTML5**, **CSS**, and **JavaScript**. Browse local events, register online, find nearby activities with geolocation, and manage preferences in the browser.

**Repository:** [github.com/AChandana18/Local-Community-Event-Portal](https://github.com/AChandana18/Local-Community-Event-Portal-HTML-)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## Demo

Open `index.html` in your browser (Chrome recommended).

**GitHub Pages (optional):** Enable in repo **Settings** → **Pages** → Source: `main` branch → Save.  
Live site: [https://achandana18.github.io/Local-Community-Event-Portal/](https://github.com/AChandana18/Local-Community-Event-Portal-HTML-)

---

## Features

| Feature | Description |
|--------|-------------|
| **Navigation** | Sticky nav with Home, Events, Contact, and Help (opens in new tab) |
| **Welcome banner** | Blue gradient banner with promotional highlight text |
| **Event gallery** | 2×3 image table with captions; double-click to enlarge |
| **Registration form** | Name, email, phone, date, event type, message with validation |
| **Event fees** | Fee updates when event type changes |
| **Promo video** | HTML5 video with “ready to play” status |
| **Geolocation** | Find nearby events using device location (high accuracy) |
| **Storage** | Saves preferred event type in `localStorage`; clear button included |
| **Form safety** | Warns before leaving page with unfinished registration |

---

## Project structure

```
Local-Community-Event-Portal/
├── index.html       # Main portal (HTML + CSS + JavaScript)
├── help.html        # Help & FAQ page
├── images/          # Event gallery photos (load offline)
├── video/           # Local event promo video
└── README.md        # Project documentation
```

---

## How to run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/AChandana18/Local-Community-Event-Portal-HTML-.git
   cd Local-Community-Event-Portal-HTML-
   ```
2. Open `index.html` in **Google Chrome** (double-click or drag into the browser).
3. Open **DevTools** (F12) → **Console** to view debug logs.

> **Note:** Gallery images and the promo video are stored locally in `images/` and `video/` so they work offline without external links.

---

## Usage guide

### Register for an event
1. Go to the **Contact** section.
2. Fill in required fields (name, email, date, event type).
3. Select an event type to see the registration fee.
4. Click **Register Now** and confirm submission.
5. Confirmation appears in the output area below the form.

### Save preferences
- Your last selected **Event Type** is saved in `localStorage` and restored on reload.
- Click **Clear Preferences** to reset `localStorage` and `sessionStorage`.

### Find nearby events
1. Go to the **Events** section.
2. Click **Find Nearby Events**.
3. Allow location access when prompted.
4. Latitude, longitude, and accuracy are displayed.

### Other interactions
- **Double-click** a gallery image to enlarge it.
- Type in **Message** to see the live character counter (max 300).
- **Phone** field validates on blur (10 digits).

---

## Technologies used

- HTML5 semantic elements (`nav`, `main`, `section`, `footer`, `figure`, `form`, `video`, `output`)
- Internal CSS (responsive layout, custom properties)
- Vanilla JavaScript (DOM events, `localStorage`, Geolocation API)
- No frameworks or build tools required

---

## Browser support

| Browser | Supported |
|---------|-----------|
| Google Chrome | Yes (recommended) |
| Microsoft Edge | Yes |
| Firefox | Mostly (geolocation may vary on `file://`) |
| Safari | Mostly |

Geolocation works best on **HTTPS** or **localhost**. On `file://`, some browsers may block location access.

---

## Author

**A.Chandana**  
- GitHub: [@AChandana18](https://github.com/AChandana18)
- Project: [Local-Community-Event-Portal](https://github.com/AChandana18/Local-Community-Event-Portal-HTML-)

---

## License

This project is for educational use. Feel free to fork and improve.
