Changes School website (v5) - how to put it online
====================================================

This folder is a complete static website. Upload the WHOLE folder (keep the
"assets" folder next to index.html) to any web host:

  - GitHub Pages: create a repository, upload everything in this folder,
    then Settings > Pages > Deploy from branch (main, / root).
  - Netlify / Cloudflare Pages: drag and drop this folder.
  - Any cPanel host: upload into public_html.

Before the school goes live on its own domain:
  1. Remove the line  <meta name="robots" content="noindex">  from index.html
     and delete robots.txt (both stop search engines indexing this preview).
  2. In index.html, change og:image to the full address, for example
     https://changes.school/og-image.jpg, so link previews show the picture.

Contents
  index.html            the page
  assets/img            photos (from the school's Facebook page), map, logo
  assets/video          dance-class video (720p, 480p for phones, 360p for slow connections)
  assets/fonts          the two typefaces
  favicon.svg, apple-touch-icon.png, og-image.jpg   icons and share image

Map data (c) OpenStreetMap contributors.
Website concept by Ahad Islam Tasin.
