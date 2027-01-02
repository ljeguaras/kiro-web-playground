# Screenshots

Screenshots were not captured during this audit run.

The Playwright browser automation tool runs in a separate process from the Next.js development server. In this sandbox environment, the browser process cannot reach `localhost:3000` due to network isolation between processes.

## Screenshots that would be captured in a full run

| Filename | Description |
|---|---|
| `homepage-desktop-1280.png` | Homepage at 1280×800 (desktop) |
| `homepage-mobile-375.png` | Homepage at 375×667 (iPhone SE) |
| `homepage-tablet-768.png` | Homepage at 768×1024 (iPad) |
| `homepage-dark-mode.png` | Homepage with prefers-color-scheme: dark |
| `focus-ring-deploy-button.png` | Keyboard focus state on Deploy Now link |
| `focus-ring-docs-button.png` | Keyboard focus state on Documentation link |
| `404-page.png` | Default Next.js 404 page |
| `mobile-padding-overflow.png` | Heavy py-32 padding visible on small screen |

## How to capture screenshots manually

```bash
# Install Playwright
npx playwright install chromium

# Capture desktop
npx playwright screenshot --browser=chromium http://localhost:3000 screenshots/homepage-desktop-1280.png

# Capture mobile
npx playwright screenshot --browser=chromium --viewport-size=375,667 http://localhost:3000 screenshots/homepage-mobile-375.png
```
