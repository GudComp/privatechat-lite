# PrivateChat Lite

Experimental installable two-person WebRTC chat. No account, own chat server or persistent message storage.

## Try it
1. Open the hosted app on both devices. A creates an invitation and copies its link (or manually copies the offer JSON).
2. B opens the link or pastes the offer JSON, then clicks **Accept invitation**.
3. B sends the answer JSON back via an authenticated channel. A must paste it into the connection field and choose **Connect using answer**.
4. Exchange non-sensitive test messages. Either may end the session; the local chat also clears after 30 minutes from connection.

The link contains connection metadata in the URL fragment. Share it through a trusted channel, not publicly. The answer must still be exchanged manually. Google STUN is used for discovery; some NAT/firewall combinations require TURN and will fail without it. WebRTC encrypts transport, but validating the peer depends on trusted signaling exchange. No independent audit, dependable forensic erasure, privacy against endpoints or metadata anonymity is promised.

## Publish and install
Use GitHub Pages from the main branch, / (root). All assets are static. In a supported browser use Install app / Add to Home Screen; the manifest is included. No persistent chat data is cached by the service worker.
