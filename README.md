# Tao of Chef – website + menu

Live: https://taoofchef.github.io/ (GitHub Pages, main branch root)

- `index.html` – the website (home page). Original manga / pirate-adventure style: "Traži se" posters with dishes, treasure-map links into the menu, comic how-to panels, and the "Luka" info block (hours, address, contact are still placeholders marked `TODO(Yao)`).
- `jelovnik/index.html` – the menu guests read (images only, book page-turn, ☰ table of contents, two-finger zoom). Link to a page with `jelovnik/#s=5` (page 5).
- `pages/page-01.jpg` … `page-15.jpg` – menu pages. To change a page, replace its image; to add one, add the image and lines in `jelovnik/index.html` (page list and ☰ list).
- `img/` – dish photos for the posters (cropped from the menu pages).
- `logo.jpg` – restaurant logo.
- `fonts/` – Bangers font (SIL Open Font License, see `fonts/OFL.txt`).
- `vendor/page-flip.browser.js` – book page-turn effect (StPageFlip, MIT licence). Patched: flipNext/flipPrev ignored the book's left/top offset.
- `menu-qr.png`, `qr-card.html` – QR code (points to the site root) and a printable table card.

The printed QR codes open the home page; the big "Otvori jelovnik" button (and the floating "Jelovnik" button) is one tap to the menu.

When you change anything, update the `build` number in both `index.html` files (and the `?v=` on asset links) so phones that already opened the site reload the new version.
