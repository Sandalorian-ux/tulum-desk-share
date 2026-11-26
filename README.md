# tulum-desk-share

A single self-contained page (`index.html`, no build step) you open in Chrome on the **Blade** to share its
screen into the **Tulum venue** DESK panel over **peer-to-peer WebRTC** on your home LAN.

- **Role:** `sharer` (the venue is `viewer`).
- **Signaling:** a persistent WebSocket relay, `wss://desk-signal.saturo-tulum.com`. It only forwards the
  offer/answer/ICE handshake. The **video is P2P and never touches the relay.** No polling anywhere.
- **STUN:** `stun:stun.l.google.com:19302` and `stun:stun1.l.google.com:19302` (same as the venue) for LAN
  candidate gathering.

## Use

1. Open `index.html` in Chrome on the Blade — over **`http://localhost`** (or https). `getDisplayMedia` needs a
   secure context; a bare `file://` may block it in some Chrome builds, so prefer serving it:
   ```bash
   cd ~/Projects/tulum-desk-share && python3 -m http.server 8000
   # then open http://localhost:8000/
   ```
2. On the headset, enter the venue and press **A** to cycle to **DESK** mode (mode 5). The venue opens its own
   socket to the relay and keeps it open for the whole DESK session, waiting for a share.
3. Pick **TEXT** or **VIDEO** (see below; TEXT is the default), click **Share Screen** and pick a screen/window.
   The page opens the relay socket, sends the offer straight away, and your screen appears on the panel once the
   P2P connection is up.
4. **Stop** (or the browser's own "Stop sharing" bar) tears everything down. Click **Share Screen** to share again.

If no connection is made within **45 s** of the offer, the page gives up and asks you to click Share Screen again
(`?connectTimeoutMs=<ms>` overrides the 45 s for testing). The status line and the on-page step log show each
handshake step.

## TEXT / VIDEO quality toggle

Two profiles, switchable at any time, including **live while sharing** (applied to the running track and sender;
no renegotiation, the call never drops). Both capture at 2560×1440 ideal (frame rate capped at 60).

| Profile | For | Track `contentHint` | Frame rate | Sender cap | Degradation preference |
|---|---|---|---|---|---|
| **TEXT** (default) | reading terminals and pages | `text` | 15 fps | 10 Mbps / 15 fps | `maintain-resolution` |
| **VIDEO** | smooth motion | `motion` | 30 fps | 12 Mbps / 30 fps | `maintain-framerate` |

The line under the buttons shows the active profile, the actual capture size and frame rate, and the sender cap.

## How the handshake flows

Every message is JSON `{ type, data }` over one WebSocket per side.

```
sharer (this page)                          relay                  viewer (venue DESK)
                                                         <-------  ws open, {type:"hello", role:"viewer"}  (on DESK-on)
  getDisplayMedia (Share Screen)
  ws open, {type:"hello", role:"sharer"}  ------->
  createOffer, setLocalDescription
  {type:"offer", data:{type,sdp}}         ------------------------>  setRemoteDescription, createAnswer
  setRemoteDescription  <------------------------------------------  {type:"answer", data:{type,sdp}}
  {type:"ice"} <---------------------------------------------------> {type:"ice"}   (trickle both ways)
  RTCPeerConnection connected → sharer closes its socket → video track flows P2P → rendered on the panel
```

- **Offer first:** ICE candidates gathered before the offer is sent are buffered, then trickled right after it,
  so the offer is always the sharer's first message. Viewer ICE that arrives before the answer is queued and
  applied once the answer is set.
- **Socket lifetime (sharer):** opens on Share Screen; closes as soon as the peer connection is connected (no
  further signaling is needed), on the 45 s connect timeout, on Stop / the share track ending, or when the tab
  closes.
- **`peer-left`:** the relay sends it when the venue viewer disconnects; the page logs it.
- If the socket fails to open, closes before the connection is up, or the peer connection fails, the page tears
  down and asks you to click Share Screen again.
