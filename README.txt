Mona Elsayed — portfolio site (static, no build step)
=====================================================

Open index.html in any browser, or upload the whole folder to any static host.

Files
  index.html   the whole page
  style.css    all styling
  fonts.css    @font-face for the bundled Arabic font
  assets/      70 project images (jpg) + 6 font files (woff2)

Notes
  - Arabic RTL, mobile first. No JavaScript framework; one small inline script
    powers the click-to-zoom image viewer.
  - All images are shown at their natural aspect ratio (never cropped or stretched).
  - No external requests: the font is bundled, so the page works offline.
  - The only outbound links are the seven client store/site URLs.
  - To host: drag the folder into Netlify Drop / Cloudflare Pages, or push it to a
    GitHub repo and turn on Pages (Settings > Pages > branch main > root).
