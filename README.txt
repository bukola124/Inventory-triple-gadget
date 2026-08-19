# Gadget Inventory — PWA

This version is configured as an installable Progressive Web App.

Files:
- index.html — your inventory app
- manifest.json — app name, icon, theme and install settings
- sw.js — offline/service-worker support
- icons/ — Android PWA icons

IMPORTANT:
A PWA must be served from HTTPS (or localhost). Opening index.html directly from
a phone as a content:// file will NOT provide normal PWA installation.

To install on Android:
1. Put these files on an HTTPS web host.
2. Open the HTTPS address in Chrome.
3. Open Chrome's ⋮ menu.
4. Choose "Install app" or "Add to Home screen".
5. Tap Install/Add.

Your inventory is still stored in localStorage, so existing browser data is
kept for the same browser origin. If the old version was opened as a local
content:// file, its data may not automatically transfer to the new HTTPS site.
