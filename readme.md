# Display Assi (Moviewind)

A simple static web page project built with HTML and CSS that displays movie and series cards in a CSS Grid layout.

## Project Structure

```text
├── index.html          # Main HTML file (cards and footer layout)
├── style.css           # CSS Grid, hover effects, and color styling
├── README.md           # Project documentation
└── images/             # Image assets used in the cards
    ├── alll of us are dead.jpg
    ├── black-adam.webp
    ├── doctor-strange-2.jpg
    ├── lucifer.jpg
    ├── money-heist.jpg
    ├── ms marvel.webp
    ├── post1.jpg
    ├── post2.jpg
    ├── post3.webp
    ├── red notice.jpg
    ├── sandman.webp
    └── spiderman no way home.jpg
```

## Features

* **6-Column Grid Layout:** Uses `display: grid` and `grid-template-columns: repeat(6, 1fr)` on `.main` to arrange 12 cards across 6 columns (2 rows).
* **Card Hover Effect:** Applies `transform: translate(3px, -4px)` and a blue `box-shadow` on `.card:hover` with a smooth `0.4s` `transition`.
* **Image Framing:** Sets `width: 100%`, `height: 240px`, and `object-fit: cover` on `.card .img img` so images fill each card neatly even with varying aspect ratios.
* **Footer:** Displays `Copyright ©2026 Moviewind All Rights Reserved` at the bottom of the page.

## How to Run

1. Keep `index.html`, `style.css`, and the `images/` folder in the same project directory.
2. Open `index.html` in any web browser (such as Chrome, Edge, or Firefox).

## Notes & Suggested Improvements

* **Image-to-Caption Alignment:** In the current `index.html`, some `<p>` captions do not match their image filenames (for example, `Avengers Endgame...` appears under `alll of us are dead.jpg`). Aligning each caption with its corresponding poster/title will make the page more accurate.
* **Spelling Fixes:** Check and fix typos such as `alll` (extra `l`) and `No Way Hone` (instead of `Home`).
* **Responsive Design:** Adding `@media` queries will let the grid adapt to fewer columns on tablet and mobile screens.
* **Accessibility:** Adding descriptive titles to the `alt` attributes of `<img>` tags improves accessibility.
