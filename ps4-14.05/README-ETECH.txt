E-TECH GAME - PS4 Firmware 14.05 standalone host
=================================================

This is a separate static website package for PS4 firmware 14.05.
It is based on the uploaded exl-main.zip project. The exploit implementation
and its local payload files are retained; visible page branding was changed
to E-TECH GAME. No external host redirect is added.

Files:
- index.html       launcher page
- cache.html       offline-cache setup page
- cache.appcache   legacy Application Cache manifest
- f.ttf           exploit font asset
- rpc_worker.js    exploit worker
- assets/etech-logo.png    E-TECH shop logo
- assets/goldhen-logo.png  GoldHEN logo image
- goldhen.bin      GoldHEN payload supplied in the source archive
- nexhen.bin       nexHEN payload supplied in the source archive

Publish all files and folders at the ROOT of a separate GitHub repository,
then enable GitHub Pages from the main branch / root folder. Open the resulting
HTTPS Pages URL on the PS4 browser.

Important:
- Intended firmware: PS4 14.05 only, as identified by the source project.
- This package has not been tested on a physical PS4 by the packager.
- The source README explicitly warns that nexHEN compatibility is not verified.
- Application Cache is obsolete browser technology. GitHub Pages MIME handling
  and PS4 browser support may affect offline caching; do not assume it works
  until tested on the actual console.
- Keep every file together in the same directory; do not rename payloads/assets.
