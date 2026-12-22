# LAN Beam

Send files and text directly between two devices on the same Wi-Fi, from the browser.

**Open it:** https://maram-hemavardhan-reddy.github.io/lanbeam/

## How to use
1. On device A, open the page and tap **Create code**.
2. On device B, open the page and type the code (or scan the QR).
3. Tap **Choose files** or **Choose folder** (or drop files/folders, or paste text) on either side. Transfers go both ways.

## Folders
- **Choose folder** opens the folder by its path (Chrome/Edge on desktop and Android): nothing is pre-loaded, each file is opened and streamed one after another, subfolders included. Older browsers fall back to the classic picker, which lists the whole folder first.
- On Android, pick a folder such as `DCIM/Camera` or `Pictures`; Android doesn't let browsers open the whole internal storage or the `Download` folder itself.

## Where received items go
- **Choose a folder…** (receiver): every incoming file is written straight into that folder as it arrives, folders and subfolders recreated, existing files never overwritten (`name (1).ext`). On Android, create a folder inside Download (e.g. `LAN Beam`) and pick it.
- Otherwise items go to **Downloads**: single files download automatically; folders arrive as one ZIP (keeps subfolders) or as separate files — your choice.

## How it works
- WebRTC data channel, peer-to-peer. Files are never uploaded anywhere.
- LAN-only by default: no STUN/TURN servers, so the only possible route is a direct link inside your network.
- The free PeerJS server is used only for the pairing handshake (a few KB).
- 256 KB chunks, 8 MB read-ahead, buffer back-pressure, and screen wake lock while a transfer runs.

## If it won't connect
- Both devices must be on the same Wi-Fi (not a guest network; turn off VPNs).
- Some routers block device-to-device traffic ("AP / client isolation").
- Tick **Allow a STUN fallback** on both devices and pair again.
