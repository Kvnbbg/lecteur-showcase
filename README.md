# Lecteur — Showcase

[Project map](PROJECT_MAP.md): entry points, change boundaries, interactions and checks.

## First contribution

[Start with the mobile reading-position check](https://github.com/Kvnbbg/lecteur-showcase/issues/2). You can contribute a result or improve these instructions without access to the private reader source. Use text you can share. [How these projects review contributions](https://github.com/Kvnbbg/kvnbbg/blob/main/CONTRIBUTING.md).

A public showcase for **Lecteur**, a reading and study experience for long-form documents.

**Try the live product:** [techandstream.com/lecteur](https://techandstream.com/lecteur)

> This repository is documentation only. It contains no Lecteur source code, no credentials or secrets, and no personal data. The product itself remains private.

**Status:** public documentation for a live product. The dated checks below are a snapshot, not an automated release or browser-store status.

## Feedback and collaboration

If something is hard to use, open an issue with the browser and device, the steps you took, and what you expected. For a reading bug, use a short public-domain or made-up sample. Please do not attach private documents. This repository accepts documentation and accessibility feedback; it does not contain the product source.

[Browse related projects on the Kvnbbg profile](https://github.com/Kvnbbg).

## The problem

Reading and studying a long document in another language is harder than it should be:

- the original text and its translation are usually kept apart, so readers keep losing their place;
- fixed typography makes long sessions tiring, especially on a small screen;
- listening while following the text normally means juggling a separate audio tool;
- progress, bookmarks and display preferences are easy to lose between sessions.

Lecteur was built to keep the text, its translation, listening and reading comfort in one focused place.

## What was built

A browser-based reader designed for sustained reading and study, with:

- **Original and translation together** — read them side by side or overlaid, show or hide the original text, and switch the translation on or off without leaving the page.
- **Comfortable typography** — adjust the text size and display to suit the device and the reader.
- **Listen while you read** — start listening from the reader, with playback speed and voice controls.
- **Reading flow controls** — page navigation, a scroll mode, bookmarks and visible reading progress.
- **Flexible layout** — automatic, vertical or horizontal presentation, including optional voice commands for changing layout. The microphone only opens after a click, and the interface explains how the browser handles voice input.

This showcase intentionally describes the experience at product level only. Implementation details and proprietary code are not published here.

## How to test it

1. Open [techandstream.com/lecteur](https://techandstream.com/lecteur) in a browser.
2. Read a page, then use the text controls to change the text size and display.
3. Toggle the translation and the original text, and compare the side-by-side and overlaid layouts.
4. Start the listening control and try a different playback speed.
5. Move between pages, try scroll mode, and set a bookmark to check that your place is easy to find again.
6. Resize the browser window, or open the page on a phone, and check that the layout adapts.

### Report what you actually observe

- **On a phone:** enlarge the text and reopen the same passage in full screen. Note the device, browser and whether the same sentence stays visible.
- **For audio:** check for silence before you press play. Record exactly what happened after play or resume; do not attach your private document.
- [Open a report in this showcase](https://github.com/Kvnbbg/lecteur-showcase/issues/new) using a public-domain text or a short fictional example if reproduction requires text.

## Verified

Checked on 15 December 2026:

- [x] The live Lecteur page loads at [techandstream.com/lecteur](https://techandstream.com/lecteur).
- [x] The reader shows page progress together with navigation, scroll, translation, text-adjustment, bookmark and listening controls.
- [x] This showcase repository is public and contains documentation only — a README, with no product source code.
- [x] No secrets, credentials or personal data are included in this repository.
- [x] No deployment is configured from this showcase repository; it exists to explain and link to the product, not to publish it.

## What is not in this repository

- Lecteur source code or proprietary implementation details
- Credentials, tokens, environment files or other secrets
- Personal data or private user content
- Deployment configuration

Screenshots, when added, will be curated product views only and will follow the same rule: explain the experience without exposing private code or data.
