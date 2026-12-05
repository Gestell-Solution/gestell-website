# Gestell website

Static site. No build step. Open `index.html` in a browser, or upload the whole folder to GitHub Pages.

## Where to edit

| What | File |
|---|---|
| Texts, sections, project cards, links | `index.html` (search for the project or section name) |
| Look and feel (animations, form fields, nav, stats) | `css/style.css` |
| Behavior (sticky nav, projects slider, stat counters, contact form) | `js/main.js` |
| Images | `assets/img/` (replace a file, keep the same name) |
| Browser tab icon | `favicon.ico` and `assets/icons/` (generated from the G logo) |

## Common edits

- **Brand green:** `#B4FF2E`. Search and replace it in `index.html` and `css/style.css`.
- **Slider speed:** in `js/main.js`, find `},4000)` (milliseconds).
- **Email address:** search `mailto:` in `index.html` and `js/main.js`.
- **Replace a concept image with a real photo:** save the photo with the same file name in `assets/img/` and delete the small "Concept illustration" label next to it in `index.html`.

## Notes

- Fonts load from Google Fonts, so they need an internet connection.
- The contact form opens the visitor's email app. It does not send messages by itself.
