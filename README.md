# Vocipher

Self-hosted voice chat and high-quality screen sharing for a group of friends.
Open source, no accounts, no company in the middle.

**Status: restarting from scratch (2026-08-09).** Everything before this point
was two divergent prototypes built on a design we have since rejected; see
[DESIGN.md](./DESIGN.md) for what we are building instead and why.

## Why this exists

Not to compete with Discord. To replace it for one small group of friends who
are unhappy with it for two specific reasons:

1. **The Discord client is heavy** and has been unreliable lately.
2. **Screen sharing is deliberately crippled** unless you pay: without a
   subscription you are capped around 720p, which is useless for reading code
   or watching someone play.

Both are business decisions, not technical limits. WebRTC does 1080p60 screen
sharing perfectly well. That gap is the entire product.

## Shape

- **Voice is table stakes. Screen sharing is the product.** If the shared
  screen is not sharp enough to read text on, nothing else matters.
- **Small groups** (roughly 5 to 15 people), not Discord-sized servers.
- **Peer-to-peer by default.** Audio and video go directly between
  participants; the server is signalling and a safety net, never a middleman
  for your media.
- **No accounts.** A room is a link. You type a name and you are in.

## Architecture in one paragraph

A single Go binary on your own VPS does signalling (WebSocket), STUN/TURN, and
an optional SFU fallback. Clients are Flutter apps talking standard WebRTC.
The default path is a peer-to-peer mesh; the server only carries media when a
participant cannot establish a direct connection, or when the person sharing
their screen does not have the upload for a mesh fan-out.

Full reasoning, including the alternatives we rejected and why, is in
[DESIGN.md](./DESIGN.md).
