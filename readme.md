# Password Generator

![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-manifest%20%2B%20service%20worker-5a0fc8?style=flat)
[![Live Demo](https://img.shields.io/badge/Live_Demo-green?style=for-the-badge)](https://password-generatorx.vercel.app)
![License](https://img.shields.io/github/license/TechTronixx/PasswordGenerator)
![Issues](https://img.shields.io/github/issues/TechTronixx/PasswordGenerator)
![Stars](https://img.shields.io/github/stars/TechTronixx/PasswordGenerator)
![Last commit](https://img.shields.io/github/last-commit/TechTronixx/PasswordGenerator)

A client-side password generator with random and passphrase modes, a live strength tester, and a dark-first responsive UI. No frameworks, no build step, no dependencies.

## Preview

| Dark mode | Light mode |
| :---: | :---: |
| ![Dark mode](./screenshot-dark.png) | ![Light mode](./screenshot-light.png) |

## Demo

**https://password-generatorx.vercel.app**

## Features

- **Random mode** — generate 12- or 16-character passwords with numbers, uppercase, lowercase, and symbols.
- **Passphrase mode** — hyphen-separated words from a built-in word list: 3 words at length 12, 4 words at length 16.
- **No ambiguous characters** — removes visually similar glyphs such as `O`/`0` and `l`/`1`.
- **Three passwords at once** — generate a full set, reroll a single password, and copy each one with toast feedback.
- **Space shortcut** — regenerates when focus is outside inputs and buttons.
- **Strength tester** — live scoring for length thresholds and character variety, with Weak / Medium / Strong / Very Strong levels.
- **Dark and light themes** — dark by default; the toggle persists in `localStorage` and updates the `theme-color` meta tag.
- **FAQ and illustration** — accordion with password guidance and a decorative credential-card illustration.
- **Responsive layout** — breakpoints at 768px, 639px, and 479px stack the cards for smaller screens.
- **PWA assets** — manifest, install-prompt banner, and service worker registration.

## Tech Stack

- **Core**: HTML5, CSS3 custom properties, 3D transforms and `backdrop-filter`, vanilla JavaScript (ES6+).
- **Icons**: [Iconify](https://iconify.design) web component (`iconify-icon`).
- **Fonts**: Outfit and JetBrains Mono from Google Fonts.
- **PWA**: `manifest.json`, `ServiceWorker.js`, and `PWA/script.js`.
- **Build**: none — open the page directly or serve the folder.

## Project structure

| Path | Contents |
| --- | --- |
| `index.html` | Header, generator cards, strength tester, illustration, FAQ accordion, footer, PWA banner |
| `css/style.css` | Dark-first design system, light theme override, isometric card styling, responsive breakpoints |
| `js/password-generator.js` | Random and passphrase generation, copy/refresh actions, strength scoring, theme persistence |
| `PWA/script.js` | Service worker registration and install-prompt handling |
| `ServiceWorker.js` | Cache-first static asset service worker |
| `manifest.json` | PWA metadata and icons |
| `assets/` | Favicon and PWA icons |
| `screenshot-dark.png`, `screenshot-light.png` | README previews |

## Quick start

Open `index.html` directly in a browser, or serve the folder locally:

```bash
git clone https://github.com/TechTronixx/PasswordGenerator.git
cd PasswordGenerator
python -m http.server 8000
```

Open http://localhost:8000.

## Requirements

- A modern browser: Chrome, Firefox, Edge, or Safari.
- No Node.js, package install, or build step.
- Use localhost or HTTPS to test the service worker and PWA install prompt.

## Usage

1. Choose **Random** or **Passphrase** mode.
2. Pick a length: **12** or **16**.
3. In random mode, select character sets and optionally enable **No ambiguous**.
4. Click **Generate** or press **Space** to regenerate the three passwords.
5. Use the per-row refresh and **Copy** buttons, or test a password in the strength tester.

## Notes

- Passwords are generated locally in the browser and are never sent anywhere.
- Generation uses `Math.random()` for character selection; it is not cryptographically secure. Use a password manager for high-value credentials.
- Icons and fonts load from external CDNs; the core generator works without them.
- Theme preference is stored in `localStorage` under `pg-theme`.
- The service worker is cache-first, so clear site data or bump the cache name when testing asset changes.

## License

Apache License 2.0 — see [LICENSE](./LICENSE).
