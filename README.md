# Tao of Chef – menu + website

- Menu (what the printed QR codes open): https://taoofchef.github.io/
- Website: https://taoofchef.github.io/web/ (meant for its own domain, taoofchef.hr, later)

## Menu (repo root)
- `index.html` – the menu guests read (images only, book page-turn, ☰ table of contents, two-finger zoom, "⚓ Web" button to the website). Open a page directly with `/#s=5` (page 5).
- `pages/page-01.jpg` … `page-15.jpg` – menu pages. To change a page, replace its image; to add one, add the image and lines in `index.html` (page list and ☰ list).
- `logo.jpg` – restaurant logo.
- `vendor/page-flip.browser.js` – book page-turn effect (StPageFlip, MIT licence). Patched: flipNext/flipPrev ignored the book's left/top offset.
- `menu-qr.png`, `qr-card.html` – QR code (points to the menu) and a printable table card.

## Website (`web/`, self-contained)
- `web/index.html` – original manga / pirate-adventure style: "Traži se" posters, treasure-map links into the menu, comic panels, and "Luka" info (hours, address, contact are placeholders marked `TODO(Yao)`).
- `web/img/` dish photos (cropped from the menu pages), `web/logo.jpg`, `web/fonts/` (Bangers, SIL Open Font License).
- Links into the menu are absolute (`https://taoofchef.github.io/#s=N`), so the folder can move to its own repo/domain unchanged.

When you change anything, update the `build` number in the page you changed (and the `?v=` on its asset links) so phones that already opened it reload the new version.
