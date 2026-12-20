# PassGen — Secure Password Generator

[![Live Demo](https://img.shields.io/badge/Live-Demo-0f766e?style=flat-square)](https://9gkc.github.io/PassGen/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

> **Live demo:** [https://9gkc.github.io/PassGen/](https://9gkc.github.io/PassGen/)

## Overview

PassGen is a privacy-first password generator built with vanilla HTML, CSS, and JavaScript. It creates passwords locally using the Web Crypto API, supports configurable character groups, estimates strength, and keeps history disabled by default.

## Interface preview

![PassGen live interface showing the length and character-set controls, a generated demonstration value, and local-history protections](docs/images/passgen-live-preview.webp)

**[Open PassGen](https://9gkc.github.io/PassGen/)**. Treat every generated value as sensitive: do not share it, do not reuse it, and save it only in the intended account or a trusted password manager.

## Features

- **Customizable length** — generate passwords from 8 to 64 characters.
- **Secure randomness** — uses `crypto.getRandomValues()` instead of `Math.random()`.
- **Character options** — optionally include numbers (0–9) and special characters.
- **Strength estimate** — shows a strength indicator for the generated password.
- **Keyboard support** — press Enter to generate a new password.
- **One-click copy** — copy the value through the Clipboard API when browser permissions allow.
- **Privacy-first history** — local history is opt-in, limited to 10 values, and cleared when disabled.
- **Responsive design** — works on desktop and mobile layouts.

## Tech stack

- HTML5, CSS3, and JavaScript (ES6+)
- Web Crypto API and Clipboard API
- Browser `localStorage` for optional history
- GitHub Pages deployment via GitHub Actions

## Run locally

```bash
git clone https://github.com/9gkc/PassGen.git
cd PassGen
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or use HTTPS) so Web Crypto and Clipboard APIs work reliably. No build step or dependency installation is required.

## Security guidance

- Keep history disabled unless you explicitly accept the risk of storing generated passwords in this browser.
- Never reuse a generated password across important accounts.
- Generated passwords never leave the browser and are not sent over the network.
- For production credentials, prefer a dedicated password manager.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing, and follow [SECURITY.md](SECURITY.md) for private vulnerability reports.

## License

Licensed under the [MIT License](LICENSE).

## Contact

Ali Al-Karrar — [LinkedIn](https://linkedin.com/in/9gkc) · [Email](mailto:alkarara70cys@gmail.com)
