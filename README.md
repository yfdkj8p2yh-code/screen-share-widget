# Chromebook Screen Share for Streamlabs Console

A lightweight, free-to-host WebRTC screen-share sender and receiver.

## Files
- `sender.html`: open this in Side Stage and press **Share Chromebook Screen**.
- `widget.html`: add this URL as the Streamlabs Console widget/browser panel.

## Netlify setup
Import this GitHub repository into Netlify and publish from the repository root. No build command is needed; publish directory is `.`.

After deployment, use the same room ID on both pages. Your existing room ID is `oImmXtCPk5J6QWcttOmIwL`:
- Sender: `https://YOUR-SITE.netlify.app/sender.html?id=oImmXtCPk5J6QWcttOmIwL`
- Streamlabs widget: `https://YOUR-SITE.netlify.app/widget.html?id=oImmXtCPk5J6QWcttOmIwL`

## Important limitations
The pages use PeerJS's public signaling service and WebRTC. This avoids running your own server and has no app hosting cost, but public signaling availability and network compatibility are not guaranteed. Some networks require a TURN relay, which this setup does not provide. Screen capture requires HTTPS and a user click. Keep the sender page open while streaming.
