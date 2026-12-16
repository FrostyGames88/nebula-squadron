# Nebula Squadron

Family co-op space shooter for 1-4 players. Plain HTML + JavaScript, no build step.

## Files
- `index.html` - the game (open this on the laptop)
- `controller.html` - the phone controller page
- `lib/peerjs.min.js` - PeerJS 1.5.5 (MIT), links phones to the laptop through the free PeerJS cloud service
- `lib/qrcode.js` - qrcode-generator (MIT), draws the QR code for phones

## Run it
Any static web host works (GitHub Pages, itch.io HTML upload). Phone controllers need the game served over https
from a real website: they do not work when index.html is opened as a file or inside claude.ai.
Keyboards and gamepads work everywhere.

## Testing phones with your own PeerJS server
Add `?peerhost=HOST:PORT` to the game URL; the QR code passes it on to the phones.
