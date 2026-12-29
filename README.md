<div align="center">

# The Symphony Companion

<!-- visual:start -->
<p align="center">
  <img src="assets/readme/card.svg" alt="the-symphony-companion: A pocket PWA companion to The Symphony of the Present - the book's ideas as cards, its practices as a checklist, a breathing timer and a gratitude journal." width="100%">
</p>
<!-- visual:end -->

<!-- shot:start -->

![Screenshot](docs/shot.png)

<!-- shot:end -->

**A pocket companion to _The Symphony of the Present: Waking Up from the Illusion of Tomorrow_ by Dr. Sohil Momin.**

Not the book — a companion. The book's ideas as cards, its practices as a checklist, a breathing timer, a gratitude journal, and its attributed quotations.

[![Landing page](https://img.shields.io/badge/Landing%20page-online-2ea44f)](https://drsamonline.github.io/the-symphony-companion/)
[![All projects](https://img.shields.io/badge/All%20projects-hub-4c1d95)](https://drsamonline.github.io/)
[![Live demo](https://img.shields.io/badge/Live%20demo-play-4c1d95)](https://drsamonline.github.io/the-symphony-companion/play/)
[![License](https://img.shields.io/badge/License-Personal%20use%20only-b31b1b)](https://github.com/drsamonline/the-symphony-companion/blob/main/LICENSE)
[![PWA](https://img.shields.io/badge/PWA-installable-0e6b76)](https://drsamonline.github.io/the-symphony-companion/play/)
![Works offline](https://img.shields.io/badge/Works-offline-2f96a1)
![Privacy](https://img.shields.io/badge/Privacy-no%20accounts%2C%20no%20tracking-0e6b76)
![Pure CSS tabs](https://img.shields.io/badge/Tabs-pure%20CSS-d9a24b)

</div>

---

<div align="center">
<p>
<a href="https://drsamonline.github.io/the-symphony-companion/play/"><img src="https://img.shields.io/badge/Live%20app-online-2ea44f" alt="Live app"></a> &nbsp;·&nbsp; <a href="https://github.com/drsamonline/the-symphony-companion/releases/latest/download/the-symphony-companion-portable.exe">Download for Windows (.exe)</a> &nbsp;·&nbsp; <a href="https://github.com/drsamonline/the-symphony-companion/releases/latest/download/the-symphony-companion.apk">Download for Android (.apk)</a>
<img src="https://img.shields.io/badge/Made%20with-HTML%20%26%20CSS%20%26%20JS-0e6b76" alt="Made with HTML, CSS and JS">
</p>
<p>
<img src="docs/screenshot-today.png" width="200" alt="Today screen">
<img src="docs/screenshot-chapters.png" width="200" alt="Chapters screen">
<img src="docs/screenshot-breathe.png" width="200" alt="Breathe screen">
</p>
</div>

---

## Use it

| | |
|---|---|
| **Online** | Open **[drsamonline.github.io/the-symphony-companion/play/](https://drsamonline.github.io/the-symphony-companion/play/)** |
| **Install (phone)** | Open the link, then **Share ▸ Add to Home Screen** (iOS) or **⋮ ▸ Install app** (Android). It then works offline. |
| **Offline / local** | Download `index.html` and open it in any browser. The whole app is one self-contained file — fonts, sigils and script are inlined, so it needs no server and no network. |

## What's inside

| Tab | What it does |
|---|---|
| **Today** | a daily quote and the day's practice (both rotate by date), plus a day-streak counter |
| **Chapters** | the book as cards: sigil, one-line idea, key points, *Your one move*, and an honest limit |
| **Practice** | every chapter's one move as a checklist |
| **Breathe** | an animated breathing timer — Box 4-4-4-4, Calm 4-7-8, Simple 5-5 |
| **Journal** | gratitude and notes, saved privately on your device, exportable as text |
| **Quotes** | the book's attributed lines |
| **About** | the book, the author, and a note on wellbeing |

<p align="center"><img src="docs/screenshot-desktop.png" width="620" alt="Chapters on desktop"></p>

## Documentation

- **[DOCUMENTATION.md](DOCUMENTATION.md)** — full guide: features, how it works, running and deploying it, customising it, privacy, accessibility, credits, FAQ.
- **[CHANGELOG.md](CHANGELOG.md)** — version history.
- **[LICENSE](LICENSE)** — the personal-use licence.

<a id="offline--installable"></a>
## Offline & installable

It's a Progressive Web App. A tiny service worker caches the app so it opens
offline after the first visit, and the manifest lets phones install it to the home
screen with its own icon. No app store, no build step.

<a id="privacy"></a>
<!-- support:sweep -->
## Support

| | |
|---|---|
| UPI (India) | `drsohilboi@ybl` — payee Dr Sohil Momin, open amount, or scan [the QR](docs/assets/upi-qr.svg) |
| GitHub Sponsors | [github.com/sponsors/drsamonline](https://github.com/sponsors/drsamonline) |
| Ko-fi | [ko-fi.com/matneo](https://ko-fi.com/matneo) |
| PayPal | [paypal.me/drsohilmomin](https://paypal.me/drsohilmomin?locale.x=en_GB&country.x=IN) |
| My books | [Amazon author store](https://www.amazon.com/stores/author/B08ZT331LY/allbooks?ccs_id=aed72b9f-71d9-41dc-adee-e9368a317acc) |
| More apps | [drsamonline.github.io](https://drsamonline.github.io/) |
| Email | [sohilmomin2000@gmail.com](mailto:sohilmomin2000@gmail.com) |

## Privacy

There is **no account, no analytics and no network call**. Your streak and journal
live in your browser's local storage, on your own device. Nothing is uploaded, and
nothing is shared.

<a id="accessibility"></a>
## Accessibility

The tabs are built with **pure CSS** (hidden radio inputs and labels), so the app
is fully navigable even with JavaScript turned off. Everything else degrades
gracefully — if a script is blocked, the content is shown rather than hidden.

<a id="how-it-works"></a>
## How it works

One self-contained `index.html` (HTML + CSS + a little vanilla JavaScript, no
frameworks, no dependencies, no build). Fonts and the chapter sigils are inlined,
so the file works entirely offline. See
[DOCUMENTATION.md](DOCUMENTATION.md#how-it-works) for the details.

<a id="the-book"></a>
## The book

> We are taught from childhood to sprint towards a future that exists only in our
> imagination. _The Symphony of the Present_ is an invitation to stop running.

**_The Symphony of the Present: Waking Up from the Illusion of Tomorrow_** —
**Dr. Sohil Momin**. Drawing on Alan Watts, Gabor Maté, Louise Hay and voices from
Freddie Mercury to Jim Carrey.

## A note on wellbeing

This companion offers general reflections on attention, identity and wellbeing. It
is **not** medical or psychological advice and is not a substitute for diagnosis or
treatment by a qualified professional. If you are in distress, please reach out to
a licensed clinician or a trusted person.

<a id="licence"></a>
## Licence

**Personal Use Only.** Copyright © 2026 Dr. Sohil Momin. All rights reserved.

Free for **personal, non-commercial use**. **Not for commercial use.** See
[LICENSE](LICENSE) for the full terms.

Brief quotations from Alan Watts, Gabor Maté, Louise Hay, G. K. Chesterton, Jim
Carrey and Freddie Mercury remain the property of their respective rights holders
and are used briefly and with attribution.

<div align="center"><sub>MATNEO · The Symphony of the Present</sub></div>

## Tests

```
node test-node.js
18 passed, 0 failed
```
