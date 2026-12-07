# WILD CO-OP

Browser-based low-poly 3D survival game for 1–4 players.

## Play without installing Node.js

The game is a static website. It uses Three.js and PeerJS from public CDNs.
Open the published GitHub Pages website in a modern browser.

## Publish the game

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Push to the `main` branch (or run the workflow manually in **Actions**).
4. Open the URL shown by the **Deploy to GitHub Pages** workflow.

## Multiplayer

Online rooms use PeerJS Cloud for signalling and WebRTC data channels for peer-to-peer player updates. The player who creates a room must stay in the game as the host. Up to four players can join using the same room code. Network restrictions or strict NAT settings may prevent some peer-to-peer connections.

## Controls

- WASD — move
- Mouse — look
- Shift — sprint
- E — gather nearby resources

The ZIP artifact in GitHub Actions is a browser build; it does not require Node.js.
