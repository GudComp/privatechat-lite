# PrivateChat Lite

Experimental installable two-person WebRTC chat. No account, own chat server or persistent message storage.

## Invitation flow
1. The inviter creates an invitation and copies the link. Share it privately via a trusted authenticated channel.
2. The recipient opens the link, verifies the sender and accepts the invitation. The conversation panel is not visible yet.
3. The recipient copies the answer and returns it privately. The inviter replaces the connection data field with the answer and clicks Connect using answer.
4. Only an established live data channel exposes the conversation. Either may end the session; local chat clears after 30 minutes from connection.

New invitation envelopes expire within five minutes; the inviter enforces its own deadline and accepts at most one answer for its invitation. Old-format links and expired links are rejected. Reloading an invitation after its fragment has been removed displays a closed screen. An unused, unexpired link may still open the invitation screen on another browser: static hosting has no global consumption registry. Anyone can open the public home page and start a separate invitation. The UI gate is not a security boundary against a modified client. An invitation alone cannot retrieve old messages.

Google STUN is used for discovery; some NAT/firewall combinations require TURN and will fail without it. WebRTC encrypts transport, but validating the peer depends on trusted signaling exchange. No independent audit, dependable forensic erasure, privacy against endpoints or metadata anonymity is promised. Do not send sensitive messages until the real-device test and independent review are complete.

## Publish and install
Use GitHub Pages from main / (root). All assets are static. In a supported browser use Install app / Add to Home Screen. No persistent chat data is cached by the service worker.
