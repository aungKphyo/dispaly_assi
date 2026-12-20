✨ Features
6-Column Responsive Grid (style.css): Uses display: grid with grid-template-columns: repeat(6, 1fr), 17px gap, and 25px padding on a dark navy background (rgb(21, 23, 61)).

Interactive Cards:

Dashed white border (1px dashed white) with 10px border radius.

Smooth hover lift (transform: translate(3px, -4px)) and blue glow shadow (box-shadow: -3px 3px 100px rgb(25, 56, 234)).

Fixed 240px poster height with object-fit: cover so thumbnails stay uniform.

Title text turns blue on hover (p:hover).

Footer: Dark bar (rgb(14, 20, 30)) displaying Copyright ©2026 Moviewind All Rights Reserved.

🚀 How to Run
Make sure index.html, style.css, and the images/ folder are in the same directory (dispaly_assi/).

Open index.html directly in any web browser, or run it with a local server / Live Server extension in VS Code.

🛠️ Notes & Improvements You Can Make
Add alt text: Fill in descriptive alt attributes on each <img> tag for better accessibility.

Fix filenames & typos: Notice ./images/alll of us are dead.jpg (triple l) and "Spiderman No Way Hone" in the card text—renaming files without spaces (e.g., all-of-us-are-dead.jpg) also helps avoid broken paths across hosts.

Responsive columns: Add media queries in style.css (for example, repeat(3, 1fr) on tablets and repeat(2, 1fr) or 1fr on mobile) so 6 columns don't get cramped on smaller screens.

# Moviewind — Display Grid (`Display Assi`)

A movie and series card grid showcase built with **HTML5** and **CSS3** (CSS Grid) for **Moviewind**.

---

## 📁 Project Structure

```text
dispaly_assi/
├── images/
│   ├── alll of us are dead.jpg
│   ├── black-adam.webp
│   ├── doctor-strange-2.jpg
│   ├── lucifer.jpg
│   ├── money-heist.jpg
│   ├── ms marvel.webp
│   ├── post1.jpg
│   ├── post2.jpg
│   ├── post3.webp
│   ├── red notice.jpg
│   ├── sandman.webp
│   └── spiderman no way home.jpg
├── index.html
└── style.css