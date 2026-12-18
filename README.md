# Video Feed UI Demo

![Stack](https://img.shields.io/badge/Stack-HTML%20%2F%20CSS%20%2F%20JavaScript-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Video%20layout%20demo-0f3cb0?style=flat-square)

[Prerequisites](#prerequisites) · [Walkthrough](#step-by-step-walkthrough) · [File flow](#how-the-files-fit-together) · [Troubleshooting](#troubleshooting)

---

A static frontend exercise inspired by the layout of a video platform. It is not affiliated with YouTube and does not implement video hosting or user accounts.

Open `index.html` in a browser. `styles.css` holds the presentation, and `index.js` contains browser interactions. Some thumbnails and icons are loaded from external services and may not appear offline.

## Prerequisites

A modern browser; an internet connection helps load remote thumbnails and icons.

## Step-by-step walkthrough

1. Clone or download the files together.
2. Open `index.html` locally.
3. Review the video-card grid and navigation layout at wide and narrow viewport widths.
4. Check the console and local asset paths after editing `styles.css` or `index.js`.

## How the files fit together

| Path | Role |
| --- | --- |
| [`index.html`](index.html) | Video feed layout |
| [`styles.css`](styles.css) | Presentation |
| [`index.js`](index.js) | Browser behavior |
| [`profile.png`](profile.png) | Bundled image |

`index.html` defines the UI, `styles.css` lays it out, and `index.js` contains the small browser behavior. `profile.png` is a bundled image.

## Troubleshooting

<details>
<summary>Common preview and setup issues</summary>

Some thumbnails are externally hosted. If they fail offline, verify local layout independently of remote images.

</details>

## Scope and limitations

> [!NOTE]
> Static interface exercise; no upload, streaming backend, or login is provided.
