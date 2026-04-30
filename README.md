# PMTP Travel Information

A library of client-facing travel guides published by **Point Me to Paradise Travel**.

These guides exist to make travel planning easier for our clients, our agents, and anyone who lands here looking for clear, practical information about cruising, destinations, and the logistics that come with both.

---

## Live Site

Once GitHub Pages is enabled, this repository publishes to:

**https://pointmetoparadise.github.io/pmtp-travel-information/**

---

## Current Guides

| Guide | File | Topic |
|---|---|---|
| The Insider's Guide to Cruise Parking in Galveston | [`index.html`](./index.html) | Every cruise parking option in Galveston, TX, with prices, websites, and how to choose |

More guides in development. New ones will be added as we publish them.

---

## How This Repository Is Organized

Right now this is a single-page guide. As more guides are added, the structure will expand. The likely shape:

```
pmtp-travel-information/
├── index.html                       Landing page (currently the parking guide)
├── parking/
│   └── galveston/
│       └── index.html               Future home of the parking guide
├── destinations/
│   ├── oahu/
│   ├── rome/
│   └── ...
└── README.md
```

When that move happens, the parking guide URL will shift from the root to `/parking/galveston/`, and the root `index.html` will become a directory of all available guides.

---

## How to Add a New Guide

1. Create a new HTML file (or folder with an `index.html`) in the appropriate section
2. Use the existing parking guide as a styling reference for brand consistency
3. Commit and push to `main`
4. GitHub Pages will redeploy automatically within a minute or two

### Brand colors used in these guides

| Token | Hex |
|---|---|
| White | `#FFFFFF` |
| Off-white | `#FBFBF9` |
| Paper | `#F7F6F2` |
| Aqua mist | `#E5F0EE` |
| Aqua soft | `#D0E5E0` |
| Aqua medium | `#B0D4CD` |
| Aqua deep | `#6FA59C` |
| Sand soft | `#F0E7D6` |
| Sand medium | `#E2D4B8` |
| Gold soft | `#D4B97A` |
| Gold deep | `#B89556` |
| Ink | `#2A3640` |
| Ink soft | `#5A6670` |

### Typography

- Display headings: **Cormorant Garamond** (Google Fonts)
- Body text: **DM Sans** (Google Fonts), with Calibri / Arial fallback

---

## Deploying with GitHub Pages

1. Repository settings → **Pages**
2. Source: **Deploy from branch**
3. Branch: `main`, folder: `/ (root)`
4. Save. The site builds in 1–2 minutes.

Custom domain mapping is optional and can be added later under the same Pages settings.

---

## About Point Me to Paradise Travel

A boutique travel agency based in Galveston, Texas, specializing in cruise, luxury, and group travel. We work primarily with leisure clients and corporate incentive groups, with deep specialization in cruises departing from the Texas coast.

For booking inquiries: [pointmetoparadise.com](https://pointmetoparadise.com)

---

*The world is your oyster. We are your pearl.*
