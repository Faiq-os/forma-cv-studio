# Forma — Resume & CV Studio

Forma is a free, browser-based editor for creating and styling resumes and CVs. It provides a step-by-step form, a live document preview, and design controls so people can shape a polished draft without starting from a blank page.

**Use Forma:** [faiq-os.github.io/folio-cv-studio](https://faiq-os.github.io/folio-cv-studio/)

## Features

- Create a focused resume or a comprehensive CV draft.
- Add personal details, a profile photo, summary, experience, education, and skills.
- Preview changes beside the editor as you work.
- Choose from 12 layouts, 30 color palettes, and 25 heading/body font pairings.
- Search the included font pairings or enter another Google Font name.
- Browse themes by style, industry, color, ATS support, and favorites.
- Adjust typography and spacing, or use Surprise me to explore a combination.
- Automatically save drafts in the current browser and export resume data as JSON.
- Use the responsive interface on desktop or mobile.

## Run locally

The app is a static HTML page and does not need a build step.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

Or serve the folder locally with Python:

```bash
python -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

## Privacy and storage

Resume content, design settings, and the optional profile photo are stored in the browser's local storage. They are not sent to a Forma account or application server. The page requests Google Fonts when a font pairing is selected, so those font requests go to Google Fonts.

Use **Export JSON** to save a copy of the current resume data. Clearing browser storage or using another browser/device will not carry the draft over automatically.

## Current status

Forma is a static editor and live-preview prototype. It does not currently generate PDF files, offer server-side storage, or provide user accounts. The preview is HTML text and is not yet a print-ready PDF export.

## Deployment

The public site is hosted with GitHub Pages from this repository. Updates to `index.html` are published by the repository's Pages workflow.

## Feedback

For a bug report or feature idea, [open a GitHub issue](https://github.com/Faiq-os/folio-cv-studio/issues).
