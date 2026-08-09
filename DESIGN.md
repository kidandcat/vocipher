# Vocipher — design decisions

Decided 2026-08-09. This records not just what we chose but what we rejected
and why, so we do not relitigate it in six months.

## 1. What this is, and what it is not

**It is** a tool for Jairo and his friends to talk and share screens, replacing
Discord for that group.

**It is not** a Discord competitor, a startup, or a product with users to
acquire. That framing was considered and dropped: competing head-on with
Discord means fighting a network effect and free hosting, and we would lose.
Reframing it as "a tool for us" gives it a guaranteed user, an unambiguous
success test, and a scope that fits a few weekends.

**Success test:** do we stop opening Discord? Nothing else counts.

**Kill criterion:** if it is not being used weekly within a month of the first
working version, it is a hobby rather than a tool. That is fine, but then the
domain does not get renewed (`vocipher.com` renews 2027-03-01).

## 2. Priorities, in order

1. **Screen share quality.** 1080p60, sharp enough to read a terminal on.
2. **Lightweight.** The complaint about Discord is that it is a heavy Electron
   app. Whatever we ship must not repeat that.
3. **Voice that does not annoy anyone.** No echo, no stutter on bad wifi.
4. Everything else.

## 3. Topology: peer-to-peer mesh, with the server as a floor

**Decision: mesh by default, server-side fallback per participant.**

The usual objection to mesh is that it collapses past about five people. That
intuition comes from video, not voice:

- Opus at ~32 kbps is transparent for speech. A 15-person mesh is ~450 kbps of
  upload, which any reasonable connection handles.
- With **VAD + DTX**, a silent participant transmits essentially nothing. In a
  real conversation one or two people talk at a time, so typical upload is one
  or two streams regardless of room size.
- **Selective subscription** (only receive the K most recent speakers) bounds
  the download side too.

Screen sharing is where mesh actually hurts, and the asymmetry matters: **only
one person shares at a time, and that person pays the whole fan-out.** At
1080p60 on desktop content that is roughly 6–8 Mbps per receiver, so sharing to
four people costs ~25–30 Mbps upload. Symmetric domestic fibre handles that;
a bad upload does not.

**Mesh scales with concurrent participants in one room, not with community
size.** A 5,000-member community with eight people in a voice room is a mesh
problem of size eight. The two numbers are unrelated, and conflating them is
what makes people reject mesh too early.

**Audio and screen share have very different ceilings, so they get different
thresholds.** Voice mesh is comfortable to ~15 with DTX. Screen share is not:
at ~7 Mbps per receiver for 1080p60, sharing to five people costs ~35 Mbps of
upload (fine on symmetric fibre) but ten people costs ~70 Mbps (painful even
on good fibre). **Screen share mesh is comfortable to roughly 4–6 receivers.**

The screen, not the voice, sets the real ceiling of the product. The two paths
should also be able to disagree: audio stays a direct mesh between everyone
while the screen goes through the server. It is not all-or-nothing.

So the server exists as a **per-participant, per-media floor**, not as an
architecture:

- Room grows past the *audio* threshold → server relays audio.
- Screen share exceeds the (much lower) *video* threshold → server fans out
  the screen while audio stays peer-to-peer.
- One participant cannot get a direct connection → that participant relays;
  everyone else stays direct.
- The screen sharer has poor upload → they send one stream to the server.

**Out of scope by design:** a single room with 50+ simultaneous participants,
and one-to-many broadcast (a talk with 100 listeners). The latter is not a
conversation, it is streaming, and it wants a different architecture entirely.
Serving communities of thousands means an SFU fleet, moderation, roles and
scale operations — it means becoming Discord, which is the thing we are
explicitly not doing. **Being for small groups is the product definition, not
a limitation.**

**Embedded TURN is non-negotiable.** Roughly 10–20% of connections fail to
find a direct route because of symmetric NAT, and those users simply hear
nobody. Ship TURN inside the binary rather than making anyone configure
coturn: removing that setup step is exactly what makes this feel modern next
to Mumble and TeamSpeak.

**Measure early:** the percentage of peer pairs that connect directly is the
one number that cannot be estimated from a chair. It decides whether the
peer-to-peer premise holds.

## 4. Server: Go + Pion

One binary: signalling over WebSocket, STUN/TURN, optional SFU, HTTP, SQLite.
Pion is pure Go, so `CGO_ENABLED=0` cross-compilation and the usual
scp-to-VPS deploy flow both keep working. Caddy in front, Litestream for the
database, systemd unit. This is the standard personal stack, unchanged.

Pion's **transport** (ICE, DTLS, SRTP) is excellent and is the right choice.

## 5. Client: Flutter

**Decision: Flutter, via `flutter_webrtc`.**

The deciding factor is not the UI toolkit, it is the media stack. A voice and
screen-share client needs far more than transport: capture, encoders, and
critically **acoustic echo cancellation, noise suppression, automatic gain
control and a jitter buffer (NetEQ)**. Without echo cancellation everyone
hears themselves and the app is unusable — that is a decade of Google's DSP
work, not a weekend of ours.

`flutter_webrtc` wraps Google's libwebrtc, so all of that comes for free,
along with hardware-accelerated encoding and desktop screen capture on
Windows, macOS and Linux. Mobile comes along for the ride. Flutter is also
genuinely good at the modern, game-adjacent look we want (shaders, custom
paint, animation), which toolkit-style frameworks are not.

### Rejected: a native Go client

Not because Fyne / Gio / Ebitengine are bad at drawing. Because
`pion/mediadevices` — the capture and encode layer — advertises 720p30
measured on a Raspberry Pi 3 in 2020, has open issues around Opus audio, and
has no echo cancellation. Choosing it means reimplementing libwebrtc.

### Rejected: Wails

This looked ideal: Go underneath, webview on top, browser WebRTC for free.
It fails on the single feature that *is* the product. Wails embeds the OS
webview, not a browser: `getDisplayMedia` support is partial in WKWebView on
macOS, and WebView2 crops the window-picker dialog when the control is smaller
than the window.

### Rejected: browser-only as the final client

Still the fastest way to validate, and worth keeping in mind, but the decision
is to go straight to Flutter. Note the server does not care: both a browser
and a Flutter client speak standard WebRTC, so this can be revisited without
touching the server.

## 6. Screen share quality: the levers that actually matter

Most homegrown WebRTC screen sharing looks worse than Discord for three
avoidable reasons. Get these right from the first commit:

1. **`contentHint = 'text'` (or `'detail'`) on the video track.** Tells the
   encoder to favour sharpness over frame rate. Without it the encoder treats
   a terminal like camera footage and smears text whenever anything moves.
2. **Raise `maxBitrate` via `RTCRtpSender.setParameters()`.** WebRTC defaults
   are conservative and will throttle the stream to a couple of Mbps. Target
   8–15 Mbps. This is the number one reason DIY screen sharing looks soft.
3. **Ask for resolution and frame rate explicitly in `getDisplayMedia`, and
   prefer VP9.** Browsers downscale aggressively when unconstrained, and VP9
   has screen-content coding tools that H.264 lacks, which matters for text.

## 7. Known gotcha to resolve early

`flutter_webrtc` on desktop **does not capture system audio** on Windows or
macOS — microphone only. Sharing gameplay would show the game without its
sound, which Discord does capture on Windows. Verify how much this matters
before building far on top of it; it may force a platform-specific capture
path.

## 8. Scope of v1

**In:** a room reachable by link with a random id; no accounts, no
registration, no passwords; type a name, talk, share your screen; mesh
peer-to-peer; embedded TURN.

**Explicitly out:** text chat history, video (webcams), roles and permission
matrices, bots, federation, native non-Flutter clients.

Dropping accounts deletes an entire subsystem — sessions, hashing, CSRF — that
an earlier design had. For a group of friends it buys nothing.

## 9. Rejected: AI in the channel

An agent in the voice channel (live transcription, catch-up summaries, search
over what was said) was considered as the differentiator against Mumble. It is
dropped: it requires an API key, which means either hosting it as a service or
asking every self-hoster to bring their own key. Both contradict "open source,
self-hosted, no company in the middle". If this ever comes back it is a
separate optional module, not part of the core.

## 10. Rejected: an official hub / server directory

Proposed and **dropped the same day (2026-08-09)**, for a cleaner reason than
the liability one below: **a directory exists so strangers can find large
public communities.** If the product is groups of friends, nobody discovers
your server from a list — the link arrives from a friend. The directory solves
a problem this product does not have.

What survives from the idea is the half that carries the actual value, and it
needs no hub at all:

- **Deep links** (`vocipher://` or `https://vocipher.com/j/<server>`) that open
  the app already pointed at a server. This is what makes Discord feel
  effortless — not discovery, but that a link puts you inside.
- **A per-user server list in the app** (favourites, like any IRC or Mumble
  client). Paste a server once and it stays in your sidebar: the "Discord
  server list" feel, stored locally on each client.

The original proposal and its risks are kept below, because if this ever comes
back the reasons it was dropped should come back with it.

---

The idea as proposed: we run an official hub that
lists every self-hosted server. You bring up your own server, it auto-registers,
and anyone can join it in one click from the hub. "Like a Discord server, but
100% yours — we only provide visibility and easy access."

**What is genuinely right about it:** discovery and onboarding friction is the
real weakness of self-hosted software, and this is the model that works for
Minecraft server lists. The hub never carries media, so it stays cheap and is
not a middleman for content.

**What makes it dangerous:**

- **Moderation liability.** Running a public index of third-party voice servers
  makes us the discovery layer for whatever gets hosted on them. Expect
  takedown requests and EU DSA-shaped obligations, borne by one person.
- **Auto-registration is an abuse vector**: spam listings, impersonation of an
  "official" server, bait-and-switch registrations. Preventing that is work.
- **It inverts the privacy promise.** The pitch is "no company in the middle",
  but a hub that every server registers with knows each server's address, name
  and activity — metadata about people who self-hosted precisely to avoid it.
- **It recentralises** the single point of failure the design avoids.
- **It is a different product** from the one in section 1, and arrives before
  the first one works.

If the public directory ever happens, it should be **opt-in and off by
default**, dumb (name, description, join link, self-reported user count; no
accounts, no media, no chat), and built only once there are servers worth
listing. A directory with zero servers is worse than none.

## 11. Sequencing

1. Signalling plus two clients hearing each other over peer-to-peer. Measure
   mouth-to-ear latency.
2. N peers with VAD, DTX and selective subscription. Measure real upload with
   ten connected and two talking.
3. Screen sharing with the three levers above. Measure legibility at 1080p60.
4. Embedded TURN. **Measure the direct-connection rate** — this is the number
   that validates or kills the peer-to-peer premise.
5. SFU fallback by threshold.
6. One-command install.
