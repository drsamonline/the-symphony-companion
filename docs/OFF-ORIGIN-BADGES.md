# What the landing page loads from other origins, or asks for and does not have

Found by `node gate-kit.js links` on 2026-12-21. Recorded rather than fixed, because part of the
fix is a decision only the owner can make.

## 7 images from img.shields.io

| `https://img.shields.io/badge/Live%20app-online-2ea44f?logo=githubpages&amp;logoColor=white` |
| `https://img.shields.io/badge/License-Personal%20use%20only-b31b1b` |
| `https://img.shields.io/badge/PWA-installable-0e6b76?logo=pwa&amp;logoColor=white` |
| `https://img.shields.io/badge/Works-offline-2f96a1` |
| `https://img.shields.io/badge/Privacy-no%20accounts%2C%20no%20tracking-0e6b76` |
| `https://img.shields.io/badge/Tabs-pure%20CSS-d9a24b` |
| `https://img.shields.io/badge/Made%20with-HTML%20%26%20CSS%20%26%20JS-0e6b76` |

Some of these are claims this repository owns (licence, version, tests, offline) and `badge-kit`
can draw them locally. The ones it does not own - stars, last commit, issues, a release that has not
happened - cannot be drawn locally without freezing a number on the day it was drawn, which is the
false claim badge-kit exists to prevent.

## 2 files the page asks for and does not have

| `assets/support-portrait.jpg` |
| `assets/upi-qr.svg` |

## The decision

1. **Drop the counters this repository does not own.** The page then states nothing it cannot check.
2. **Keep them, off the page.** A README badge is not fetched until someone reads the README.
3. **Keep them and accept the exception**, declared in `GATE.json`'s `ignore` list.

Until one is chosen, `links` stays red. **A blocked red beats a false green.**
