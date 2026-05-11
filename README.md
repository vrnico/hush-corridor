# Hush Corridor

A single-page landing site for a future tool that helps people step out of algorithmic echo chambers on YouTube — by merging feeds with a friend, or asking AI for the opposite of what they'd normally watch.

This repo is also a small, copyable template for **heart-driven projects** — passion work that needs a quiet, considered home on the internet without the overhead of a framework, a build pipeline, or a hosting bill.

---

## What's in here

```
.
├── index.html      ← the whole site, one file
└── README.md       ← this
```

That's it. No build step, no `node_modules`, no deploys to configure. One file you can edit by hand and one form on [Tally](https://tally.so).

---

## Running it locally

There's nothing to compile — it's plain HTML, CSS, and a touch of JS, all in one file. Pick whichever feels right:

### Open it directly

Double-click `index.html`, or from a terminal:

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

It will load in your default browser via the `file://` protocol.

### Serve it with a tiny static server

Some browsers behave a little differently with `file://` (mostly around fonts and the Tally embed script). For the cleanest preview, run any static server from inside the project folder:

```bash
# Python (almost certainly already on your machine)
python3 -m http.server 8000

# Node
npx serve

# PHP
php -S localhost:8000
```

Then visit <http://localhost:8000>.

---

## Making it yours

This template is a starting point, not a brand. The whole point is to bend it toward whatever you're building. Here's a tour of the knobs:

### 1. The words

Open `index.html` and edit these blocks — they're the only things you really need to change:

| Where | What it is |
| --- | --- |
| `<title>` and `<meta>` tags | Page title, social preview text |
| `.corridor-mark` | The small all-caps label at the top |
| `<h1>` | The main headline (the italic word inside `<em>` gets the warm accent color) |
| `.tagline` | The italic subhead |
| The two `<p>` paragraphs | Your pitch |
| `.pillars` list | Three short feature/value bullets |
| `.cta` | The box around the form button |
| `<footer>` | Tiny mood line at the bottom |

### 2. The Tally form

The form button uses [Tally](https://tally.so) — free, no backend, no signup wall on the visitor side.

```html
<a
  href="https://tally.so/r/YOUR_FORM_ID"
  data-tally-open="YOUR_FORM_ID"
  data-tally-layout="modal"
  class="btn"
>Join the waitlist</a>
```

Replace `YOUR_FORM_ID` (in **both** places) with the short code at the end of your Tally form URL — the part after `tally.so/r/`. The `data-tally-open` attribute makes it open as a modal over the page; the `href` is a graceful fallback if the embed script fails to load.

### 3. The colors

All colors live as CSS variables at the top of the `<style>` block:

```css
:root {
  --bg: #0c0d0c;                              /* page background */
  --ink: #d8d2c4;                             /* body text */
  --dim: #6a665a;                             /* quiet labels, dividers */
  --warm: #c9a76b;                            /* the accent */
  --warm-soft: rgba(201, 167, 107, 0.08);     /* CTA box fill */
  --warm-border: rgba(201, 167, 107, 0.28);   /* CTA box border */
}
```

Change those values and the whole page shifts mood. Cooler, warmer, higher-contrast — try things until it feels like *your* project, not this one.

### 4. The font

The headline uses [Fraunces](https://fonts.google.com/specimen/Fraunces), a variable serif loaded from Google Fonts. Body text uses your system font stack (so it stays fast and feels native). Swap the `<link>` tag in `<head>` and the `font-family: "Fraunces"...` declarations for anything you like.

### 5. The favicon

The little browser-tab icon is an inline SVG data URL — a single vertical line in a dark square, the "corridor" mark. Edit the `<link rel="icon">` tag near the top of `<head>` if you want a different glyph. Keeping it as a data URL means no extra file to manage.

---

## Deploying

Anywhere that serves static files. A non-exhaustive list, easiest first:

- **[Netlify Drop](https://app.netlify.com/drop)** — drag the folder onto the page. Live URL in seconds.
- **GitHub Pages** — push to a repo, enable Pages in settings.
- **Vercel** — run `vercel` in the folder, follow the prompts.
- **Cloudflare Pages, Surge.sh, Render, Fly.io** — all work the same way.
- **Your own server** — copy `index.html` into your web root via `scp`, `sftp`, or `rsync`.

If you point a real domain at it, that's the whole launch.

---

## A note on the spirit of this template

This is a quiet template for things you care about. It's deliberately small — one file, one form, no framework — because heart-driven projects rarely need more than that to find their first hundred people.

Resist the urge to add a build step before you have an audience. Resist the urge to make it look like every other startup. Use the words *you* would use, the colors that feel like the thing you're making, and let the rest stay still.

If you build something with this, the corridor is wide.
