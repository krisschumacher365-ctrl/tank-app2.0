# Mobile Web App Blueprint — Android/iOS Home-Screen Deployment

> **Purpose:** This document is an AI-readable reference for building single-file web apps that deploy as home-screen apps on Android and iOS. Hand this file to any AI coding assistant at the start of a new project to skip setup research and get a fully mobile-ready app from the first commit.

---

## 1. Required HTML Meta Tags

These go in `<head>` and are **mandatory** for the app to behave like a native app when added to the home screen.

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">

<!-- PWA / Home Screen App Settings -->
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="APP_NAME_HERE">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#0a0e14">
<meta name="application-name" content="APP_NAME_HERE">
```

### What each does:
| Meta Tag | Purpose |
|----------|---------|
| `viewport` with `viewport-fit=cover` | Makes the app fill the entire screen including notch/status bar areas |
| `maximum-scale=1.0, user-scalable=no` | Prevents pinch-zoom so it feels like a native app |
| `apple-mobile-web-app-capable` | Tells iOS Safari the app can run in standalone (full-screen) mode |
| `apple-mobile-web-app-status-bar-style` | Controls iOS status bar appearance; `black-translucent` lets your app extend behind it |
| `apple-mobile-web-app-title` | The name shown under the icon on iOS home screen |
| `mobile-web-app-capable` | Android Chrome equivalent of the iOS standalone flag |
| `theme-color` | Colors the browser toolbar / status bar on Android |
| `application-name` | The name used by Android when adding to home screen |

---

## 2. App Icon (No External Files)

Use inline SVG data URIs so the icon is embedded in the HTML — no separate image files needed.

```html
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%230a0e14'/><text x='50' y='55' text-anchor='middle' font-size='24' font-weight='bold' fill='%23ffffff' font-family='sans-serif'>APP</text></svg>">

<link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%230a0e14'/><text x='50' y='55' text-anchor='middle' font-size='24' font-weight='bold' fill='%23ffffff' font-family='sans-serif'>APP</text></svg>">
```

### Notes:
- `rel="icon"` — standard favicon for browsers and Android
- `rel="apple-touch-icon"` — iOS home screen icon
- Colors in SVG data URIs must be URL-encoded: `#` becomes `%23`
- Keep the SVG simple — complex icons may not render on all devices
- For a higher quality icon, replace with a base64-encoded PNG: `href="data:image/png;base64,..."`

---

## 3. CSS Requirements for Mobile App Feel

### 3a. Safe Area Insets (Notch / Rounded Corners)

Modern phones have notches, dynamic islands, and rounded screen corners. Use CSS `env()` to respect them:

```css
:root {
    --safe-top: env(safe-area-inset-top, 0px);
    --safe-bottom: env(safe-area-inset-bottom, 0px);
}

/* Add a spacer at the top of the body */
.safe-area-top {
    height: var(--safe-top);
    background: var(--bg);
}

/* Add bottom padding to the last scrollable section */
body {
    padding-bottom: env(safe-area-inset-bottom, 0px);
}
```

And in the HTML body, add: `<div class="safe-area-top"></div>` as the first child.

### 3b. Reset Mobile Browser Quirks

```css
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    -webkit-tap-highlight-color: transparent;  /* Removes blue/gray tap flash on links/buttons */
}

html {
    height: 100%;
}

body {
    min-height: 100%;
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;   /* Smooth momentum scrolling on iOS */
    -webkit-font-smoothing: antialiased; /* Cleaner text rendering */
}
```

### 3c. Input & Button Fixes

Mobile browsers apply heavy default styling to inputs and buttons. Override them:

```css
input, select, textarea {
    -webkit-appearance: none;  /* Removes iOS default input styling */
    appearance: none;
    border-radius: 0;         /* iOS adds rounded corners by default */
    font-size: 16px;          /* IMPORTANT: below 16px, iOS auto-zooms on focus */
}

input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
    -webkit-appearance: none;
    margin: 0;
}

input[type="number"] {
    -moz-appearance: textfield;  /* Firefox: hides spin buttons */
}

button {
    -webkit-appearance: none;
    cursor: pointer;
    border: none;
}
```

### 3d. Recommended Font Stack

```css
font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
```

This uses the native system font on every platform — looks right on iOS, Android, Windows, and Mac.

---

## 4. HTML Input Attributes for Mobile

These attributes control what keyboard appears and how navigation works:

```html
<input type="number" inputmode="decimal" enterkeyhint="next">
<input type="number" inputmode="decimal" enterkeyhint="done">
<input type="text" inputmode="text" enterkeyhint="search">
```

| Attribute | Values | Purpose |
|-----------|--------|---------|
| `inputmode` | `decimal`, `numeric`, `text`, `email`, `tel`, `url`, `search` | Controls which keyboard layout appears |
| `enterkeyhint` | `next`, `done`, `go`, `search`, `send` | Changes the label on the Enter/Return key |
| `autofocus` | (boolean) | Auto-focuses the first input when app opens |

### Important:
- Use `inputmode="decimal"` instead of `type="number"` quirks when you want a number pad with decimal point
- `enterkeyhint="next"` shows a "Next" button that's more intuitive for form navigation
- `enterkeyhint="done"` on the last input tells the user they can dismiss the keyboard

---

## 5. JavaScript: Standalone Detection

Detect whether the app is running from the home screen (standalone) vs. in a browser tab:

```javascript
var isStandalone = window.navigator.standalone || window.matchMedia('(display-mode: standalone)').matches;

if (isStandalone) {
    // Hide install instructions, browser-specific UI, etc.
    document.getElementById('installTip').style.display = 'none';
}
```

| Check | Platform |
|-------|----------|
| `window.navigator.standalone` | iOS Safari |
| `matchMedia('(display-mode: standalone)')` | Android Chrome |

---

## 6. JavaScript: Keyboard Navigation Between Inputs

Wire up Enter key to move between fields instead of submitting a form:

```javascript
var inputs = document.querySelectorAll('input');
inputs.forEach(function(input, i) {
    input.addEventListener('keydown', function(e) {
        if (e.key === 'Enter') {
            if (i < inputs.length - 1) {
                inputs[i + 1].focus();  // Move to next input
            } else {
                input.blur();  // Last input: dismiss keyboard
            }
        }
    });
});
```

---

## 7. Data Persistence with localStorage

For saving user data without a backend:

```javascript
// Save
localStorage.setItem('appData', JSON.stringify(data));

// Load
var data = [];
try { data = JSON.parse(localStorage.getItem('appData') || '[]'); } catch(e) {}
```

### Notes:
- localStorage persists across sessions, even when the app is closed
- Data survives as long as the user doesn't clear browser data
- ~5MB limit per origin — plenty for most app data
- Always wrap in try/catch — some browsers block it in private mode

---

## 8. Responsive Layout Pattern

Center content on tablets/desktop while filling the screen on phones:

```css
.container {
    max-width: 480px;
    margin: 0 auto;
}
```

And wrap all body content in `<div class="container">...</div>`.

---

## 9. Touch Feedback (Micro-Interactions)

Make tappable elements feel responsive:

```css
.card:active {
    transform: scale(0.98);
}

button:active {
    transform: scale(0.96);
}

/* Pop animation for value updates */
@keyframes pop {
    0%   { transform: scale(1); }
    50%  { transform: scale(1.02); }
    100% { transform: scale(1); }
}

.pop { animation: pop 0.2s ease; }
```

Trigger in JS:
```javascript
element.classList.remove('pop');
void element.offsetWidth;  // Force reflow to restart animation
element.classList.add('pop');
```

---

## 10. Single-File Architecture

The entire app should be **one HTML file** with everything inlined:

```
index.html
├── <style>  (all CSS)
├── <body>   (all HTML)
└── <script> (all JS)
```

### Why single-file:
- No build tools, no bundler, no npm, no dependencies
- Transfer to phone by opening a single URL
- Works offline once loaded
- Can be hosted anywhere (GitHub Pages, any static host, even opened from a file)

---

## 11. Deployment Path: Local Dev → Phone

### Step 1: Serve locally for testing
```bash
python -m http.server 8765 --directory .
```
Then open `http://localhost:8765` on the same machine to verify.

### Step 2: Push to GitHub & enable GitHub Pages
```bash
git init
git add .
git commit -m "Initial release"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin master
```

Enable Pages via API or GitHub Settings → Pages → Source: master, folder: `/`.

### Step 3: Install on phone
- **Android:** Open the GitHub Pages URL in Chrome → tap ⋮ menu → "Add to Home screen"
- **iPhone:** Open in Safari → tap Share ↑ → "Add to Home Screen"

The app now launches full-screen from the home screen icon.

---

## 12. Complete Starter Template

Copy this as a starting point for any new mobile web app:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="My App">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#0a0e14">
    <meta name="application-name" content="My App">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%230a0e14'/><text x='50' y='55' text-anchor='middle' font-size='24' font-weight='bold' fill='%23fff' font-family='sans-serif'>APP</text></svg>">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%230a0e14'/><text x='50' y='55' text-anchor='middle' font-size='24' font-weight='bold' fill='%23fff' font-family='sans-serif'>APP</text></svg>">
    <title>My App</title>
    <style>
        :root {
            --bg: #0a0e14;
            --card: #141922;
            --border: #1e2530;
            --accent: #e94560;
            --text: #e8edf4;
            --text-dim: #8892a0;
            --text-faint: #464f5e;
            --safe-top: env(safe-area-inset-top, 0px);
            --safe-bottom: env(safe-area-inset-bottom, 0px);
        }
        * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
        html { height: 100%; background: var(--bg); }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            background: var(--bg); color: var(--text);
            min-height: 100%; overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            -webkit-font-smoothing: antialiased;
            padding-bottom: env(safe-area-inset-bottom, 0px);
        }
        .safe-area-top { height: var(--safe-top); background: var(--bg); }
        .container { max-width: 480px; margin: 0 auto; padding: 20px 16px; }
        input, button { -webkit-appearance: none; appearance: none; font-family: inherit; }
    </style>
</head>
<body>
    <div class="safe-area-top"></div>
    <div class="container">
        <!-- App content goes here -->
    </div>
    <script>
    (function () {
        // Standalone detection
        var isStandalone = window.navigator.standalone || window.matchMedia('(display-mode: standalone)').matches;

        // App logic goes here
    })();
    </script>
</body>
</html>
```

---

## 13. Checklist Before Deployment

- [ ] All meta tags present in `<head>`
- [ ] `viewport-fit=cover` set
- [ ] Safe area insets handled in CSS
- [ ] Input font size >= 16px (prevents iOS zoom)
- [ ] `-webkit-appearance: none` on all inputs and buttons
- [ ] `inputmode` and `enterkeyhint` on every input
- [ ] Tap highlight disabled globally
- [ ] Touch feedback (`:active` transforms) on interactive elements
- [ ] localStorage wrapped in try/catch
- [ ] Standalone detection working
- [ ] Tested on localhost before deployment
- [ ] Single HTML file, zero external dependencies
