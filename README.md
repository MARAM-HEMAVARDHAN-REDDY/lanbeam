# LAN Beam

Send files and text directly between two devices on the same Wi-Fi, from the browser.

**Open it:** https://maram-hemavardhan-reddy.github.io/lanbeam/

## How to use
1. On device A, open the page and tap **Create code**.
2. On device B, open the page and type the code (or scan the QR).
3. Drop files or paste text on either side. Transfers go both ways.

## How it works
- WebRTC data channel, peer-to-peer. Files are never uploaded anywhere.
- LAN-only by default: no STUN/TURN servers, so the only possible route is a direct link inside your network.
- The free PeerJS server is used only for the pairing handshake (a few KB).
- 256 KB chunks, 8 MB read-ahead, buffer back-pressure, and screen wake lock while a transfer runs.

## If it won't connect
- Both devices must be on the same Wi-Fi (not a guest network; turn off VPNs).
- Some routers block device-to-device traffic ("AP / client isolation").
- Tick **Allow a STUN fallback** on both devices and pair again.
