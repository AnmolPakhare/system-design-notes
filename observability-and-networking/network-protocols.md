# Network Protocols

Understanding how data actually travels across the network is fundamental to designing high-performance distributed systems. This document covers the evolution of HTTP from 1.1 to 3, WebSockets, WebRTC, and TCP congestion control — all of which are tested directly in senior system design interviews.

---

## HTTP/1.1

HTTP/1.1 was standardized in 1997 (RFC 2616, updated in 2014 with RFC 7230-7235). It is the workhorse of the web for decades and understanding its limitations explains why HTTP/2 and HTTP/3 were created.

### Connection Management

**Persistent connections (keep-alive):** HTTP/1.0 opened a new TCP connection for every request/response. HTTP/1.1 introduced persistent connections by default — the TCP connection is reused for multiple requests.

**Connection header:**
```
Connection: keep-alive   (HTTP/1.1 default, keep the connection open)
Connection: close        (close after this response)
```

**Pipelining:** HTTP/1.1 allows sending multiple requests before receiving responses, without waiting for each response. However:
- Responses must arrive in the same order as requests (server must respond in order)
- If one request takes long, all subsequent responses are held up → head-of-line blocking

In practice, most browsers disabled pipelining because of HOL blocking, proxy incompatibilities, and server bugs.

### Head-of-Line Blocking (HOL)

**Definition:** A sequence of items is held up because the first item cannot proceed.

In HTTP/1.1 over a single TCP connection:
- Request A is sent (slow, generates a large response)
- Request B is sent
- Response B is ready at the server, but must wait for response A to be sent first
- Result: Request B has high latency even though it could be served instantly

**Workaround — domain sharding:** Browsers open 6-8 TCP connections per domain. Pages with 100+ assets create parallel connections. This wastes socket resources and saturates connection limits.

**Workaround — asset bundling:** Combine many JS files into one large bundle to reduce the number of requests. This is why webpack/rollup bundlers became essential in the HTTP/1.1 era.

### Request/Response Format

```
GET /api/users HTTP/1.1
Host: api.example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer eyJhb...
Connection: keep-alive
```

Headers are plain ASCII text, verbose and uncompressed. The same headers (User-Agent, Accept-Encoding, cookies) are sent with every single request — significant overhead for APIs making frequent small requests.

### Limitations Summary

| Issue | Impact |
|-------|--------|
| Head-of-line blocking | High latency for parallel resources |
| Verbose uncompressed headers | ~500-800 bytes overhead per request |
| No server push | Client must request every asset explicitly |
| No stream multiplexing | Must use multiple TCP connections |
| No request prioritization | Browser can't hint which resource is critical |

---

## HTTP/2

HTTP/2 (RFC 7540, 2015) was designed by Google as SPDY and standardized to address HTTP/1.1's fundamental inefficiencies. It is a binary protocol (vs. HTTP/1.1's text protocol).

### Binary Framing Layer

HTTP/2 divides all communication into small **frames** with a common header:
- `HEADERS` frame: carries HTTP headers
- `DATA` frame: carries the message body
- `SETTINGS` frame: negotiates connection parameters
- `WINDOW_UPDATE` frame: flow control
- `RST_STREAM` frame: cancel a stream
- `GOAWAY` frame: graceful shutdown

Each frame has a **stream identifier** — a 31-bit integer identifying which logical request/response it belongs to.

### Multiplexing

**HTTP/2 multiplexing** allows multiple streams to coexist on a single TCP connection simultaneously.

```
TCP Connection:
  Stream 1: GET /api/user  → [H][D][D][D]
  Stream 3: GET /logo.png  →     [H][D][D]
  Stream 5: POST /analytics→       [H][D]
```

Frames from different streams are interleaved on the same TCP connection. The receiver reassembles frames by stream ID. No need to wait for one response to finish before starting another.

**Result:** Domain sharding and asset bundling workarounds become unnecessary. A single connection handles all requests.

### HPACK Header Compression

HTTP/2 uses **HPACK** (RFC 7541) to compress headers:

1. **Static table:** 61 common headers predefined (e.g., `:method: GET` is entry 2, `:status: 200` is entry 8)
2. **Dynamic table:** Both client and server maintain a synchronized table of recently seen headers
3. **Huffman encoding:** Variable-length encoding for literal strings

**Result:** A header like `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)...` sent on the first request is indexed. Subsequent requests reference the index rather than repeating the string. Headers reduce from 500+ bytes to 10-20 bytes for repeated requests.

**Security note:** HPACK was designed carefully to avoid CRIME/BREACH attacks (which exploit TLS compression of cookies). HPACK only compresses headers, not the TLS layer.

### Server Push

HTTP/2 allows servers to push resources to the client proactively before they're requested.

**Use case:** Client requests `index.html`. Server knows the client will need `app.js` and `style.css` next, so it pushes them immediately rather than waiting for the client to parse the HTML and request them.

```
Client: GET /index.html
Server: PUSH_PROMISE stream 2 → /app.js
Server: PUSH_PROMISE stream 4 → /style.css
Server: HEADERS + DATA (stream 1) ← index.html response
Server: DATA (stream 2) ← app.js
Server: DATA (stream 4) ← style.css
```

**Reality check:** Server push is rarely effective in practice:
- If the resource is already in the browser cache, the push wastes bandwidth
- Client can reject pushes with `RST_STREAM`
- Chrome removed support for HTTP/2 server push in 2022 (poor real-world performance)

### Stream Prioritization

HTTP/2 lets the client set priorities on streams, allowing browsers to signal which resources are critical (render-blocking CSS) vs. low-priority (analytics scripts). Servers can use this to schedule bandwidth allocation.

### TCP Head-of-Line Blocking Still Exists

HTTP/2 eliminates **HTTP-layer** HOL blocking via multiplexing. However, it still runs over **TCP**, which has its own HOL blocking.

TCP delivers bytes in order. If a TCP packet is lost:
- All HTTP/2 streams are stalled waiting for retransmission
- Even streams with fully-received data can't be processed until the gap is filled

For lossy networks (mobile, WiFi), this makes HTTP/2 worse than multiple HTTP/1.1 connections (which have independent loss recovery per connection).

This is the primary motivation for HTTP/3 and QUIC.

---

## HTTP/3 + QUIC

HTTP/3 runs over **QUIC** (Quick UDP Internet Connections) instead of TCP. QUIC is a general-purpose transport protocol built on UDP, developed by Google and standardized as RFC 9000 (2021).

### QUIC on UDP

QUIC is implemented in user space on top of UDP. This has two advantages:
1. **No kernel changes required:** TCP changes require OS kernel updates (years for deployment). QUIC updates are part of the application.
2. **Faster innovation:** Google, Cloudflare, and others can iterate on QUIC rapidly.

UDP is connectionless and unreliable. QUIC adds on top of UDP:
- Reliability (packet acknowledgment and retransmission)
- Ordered delivery per stream (not globally)
- Congestion control
- Encryption (TLS 1.3 integrated, not bolt-on)
- Connection identifiers (connection migration)

### Eliminating HOL Blocking

QUIC implements streams at the transport layer. Each stream has independent loss recovery.

**Scenario:** Streams A, B, C are being multiplexed.
- Packet carrying data for stream B is lost
- TCP: streams A and C are stalled waiting for stream B's retransmission
- QUIC: only stream B stalls. Streams A and C continue processing their fully-received data

This is the fundamental advantage of QUIC for lossy networks.

### Connection Migration

**Problem:** TCP connections are identified by the 4-tuple: (src IP, src port, dst IP, dst port). When a mobile device switches from WiFi to LTE, its source IP changes → the TCP connection breaks → the application must reconnect, re-establish TLS, re-send the request.

**QUIC solution:** QUIC connections are identified by a **Connection ID** — a random token, not tied to the network path. When the device's IP changes:
- QUIC sends a PATH_CHALLENGE on the new path
- Server verifies the new path
- Connection continues seamlessly with no reconnection overhead

**Real-world impact:** YouTube on mobile has dramatically better streaming continuity when switching networks with QUIC.

### 0-RTT Connection Establishment

**TCP + TLS 1.2:** 3-way TCP handshake (1.5 RTT) + TLS handshake (2 RTT) = 3.5 RTT before first byte of application data.

**TCP + TLS 1.3:** TCP handshake (1.5 RTT) + TLS 1.3 handshake (1 RTT) = 2.5 RTT.

**QUIC (1-RTT):** QUIC combines transport and TLS handshakes into a single round trip. First connection = 1 RTT.

**QUIC (0-RTT):** For repeated connections to a known server, the client can include application data in the very first packet using a session ticket from the previous connection. 0 round trips before application data begins flowing.

**0-RTT security caveat:** 0-RTT data is vulnerable to replay attacks. Attacker can capture and resend the initial packet. Applications must treat 0-RTT data as idempotent (GET requests, read-only operations). POST/mutations should not be done in 0-RTT.

### Per-Stream Flow Control

HTTP/2 has both connection-level and stream-level flow control. However, since TCP has its own connection-level flow control, these interact in complex ways.

QUIC has flow control at both the connection and stream level, implemented entirely in QUIC:
- Stream-level: limits how much data can be sent on one stream
- Connection-level: limits total data across all streams
- When a stream's flow control window is exhausted, only that stream blocks — not the entire connection

### HTTP/3 vs HTTP/2

| Feature | HTTP/2 | HTTP/3 |
|---------|--------|--------|
| Transport | TCP | QUIC (UDP) |
| HOL blocking | TCP-level (packet loss stalls all streams) | Per-stream (packet loss stalls only that stream) |
| Connection setup | 2-3 RTT (TCP + TLS) | 1 RTT (or 0-RTT for known servers) |
| Connection migration | Not supported (tied to 4-tuple) | Supported (Connection ID) |
| Header compression | HPACK | QPACK (HPACK adapted for QUIC's ordering) |
| Encryption | TLS 1.2/1.3 on top | TLS 1.3 built-in, cannot be disabled |
| Middlebox compatibility | Good | Some issues (firewalls blocking UDP) |

### Deployment Considerations

**UDP port 443:** QUIC runs on UDP port 443. Many enterprise firewalls block all UDP (or rate-limit it). HTTP/3 must fall back to HTTP/2 when QUIC is blocked.

**Alt-Svc header:** Servers advertise QUIC support via: `Alt-Svc: h3=":443"; ma=86400`. The browser retries with QUIC on subsequent visits.

**Penetration:** As of 2024, ~30% of web traffic uses HTTP/3 (primarily Google, Meta, Cloudflare).

---

## WebSockets

### Full-Duplex Communication

HTTP is inherently request-response — the client initiates, the server responds. For real-time applications (chat, live dashboards, multiplayer games), the server needs to push data to the client without the client polling.

**Polling:** Client sends GET every N seconds asking "any new messages?" → high latency, wasteful.
**Long polling:** Client sends GET, server holds the connection open until data is available or timeout → better latency, but complex server-side, reconnects frequently.
**WebSockets:** Single persistent bidirectional connection, both sides can send anytime.

### The Upgrade Handshake

WebSocket connections start as an HTTP/1.1 request and are upgraded:

```
Client → Server:
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13

Server → Client:
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

`Sec-WebSocket-Accept` is computed as:
```
base64(SHA1(Sec-WebSocket-Key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))
```

This prevents cross-protocol attacks where an HTTP server is accidentally treated as a WebSocket server.

### Frame Format

WebSocket data is sent as **frames**:
- FIN bit: indicates this is the final frame of a message (messages can be split)
- Opcode: text (0x1), binary (0x2), close (0x8), ping (0x9), pong (0xA)
- Mask bit: client-to-server frames must be masked (XOR with a random masking key)
- Payload length: variable (7-bit, 16-bit, or 64-bit encoding)

**Masking requirement:** Prevents cache poisoning attacks where WebSocket data could be interpreted as HTTP responses by intermediaries.

### Use Cases

| Application | Why WebSockets |
|-------------|----------------|
| Chat (Slack, WhatsApp Web) | Low-latency message delivery both ways |
| Live sports scores | Real-time score updates |
| Collaborative editing (Google Docs) | Instant cursor/change propagation |
| Multiplayer games | Sub-100ms latency for game state |
| Stock tickers / trading | Market data streaming |
| Live notifications | Push alerts without polling |

### WebSockets vs Server-Sent Events (SSE)

| Aspect | WebSockets | SSE |
|--------|-----------|-----|
| Direction | Bidirectional | Server-to-client only |
| Protocol | WS/WSS | HTTP |
| Reconnect | Manual | Automatic (browser built-in) |
| Message format | Binary or text | Text only |
| Proxy support | Can be tricky | Works over HTTP |
| Use case | Chat, games | Notifications, feeds |

SSE is simpler when the client doesn't need to send data (push notifications, live feeds).

### Scaling WebSockets

WebSocket connections are **stateful** — a specific client is connected to a specific server. This creates scaling challenges:

1. **Sticky sessions:** Load balancer routes all requests from a client to the same server (by IP or cookie). Risk: server becomes overloaded.

2. **Pub/Sub broker:** Servers subscribe to a Redis Pub/Sub or Kafka topic. When a message must be sent to a client on server B, server A publishes to the broker, server B receives and forwards to the client.

3. **Horizontal scaling example:**
   - User A connected to server-1
   - User B connected to server-2
   - User A sends message to User B
   - server-1 publishes to Redis channel `user:B`
   - server-2 subscribed to `user:B`, receives the message
   - server-2 sends the message over User B's WebSocket connection

---

## WebRTC

### Peer-to-Peer Real-Time Communication

WebRTC (Web Real-Time Communication) enables direct browser-to-browser audio, video, and data channels without a server relay. Standardized by W3C and IETF.

**Key use cases:** Video calls (Google Meet, Discord), screen sharing, P2P file transfer, online gaming.

### ICE, STUN, and TURN

The challenge: both peers are behind NATs (Network Address Translators). They don't know each other's public IP:port pairs.

**STUN (Session Traversal Utilities for NAT):**
- Client sends a request to a STUN server on the internet
- STUN server replies with the client's public IP:port as seen from the internet
- Client includes this "reflexive candidate" in the SDP offer

**ICE (Interactive Connectivity Establishment):**
ICE is the framework for collecting and testing candidate pairs:
1. **Host candidates:** Local IP addresses
2. **Server reflexive candidates:** Public IP from STUN
3. **Relay candidates:** TURN server addresses (last resort)

ICE tries all candidate pairs (local-local, reflexive-reflexive, relay-relay) and selects the one with the best connectivity.

**TURN (Traversal Using Relays around NAT):**
When direct P2P fails (symmetric NATs, corporate firewalls), TURN provides a relay server. The media flows through the TURN server. This is expensive (you pay for all the bandwidth) — TURN is the fallback of last resort (~15-20% of calls).

### SDP (Session Description Protocol)

SDP is a text format describing media capabilities:
```
v=0
o=alice 2890844526 2890844526 IN IP4 host.atlanta.example.com
m=audio 49170 RTP/AVP 97 98
a=rtpmap:97 iLBC/8000
a=rtpmap:98 telephone-event/8000
m=video 51372 RTP/AVP 31 32
a=rtpmap:31 H261/90000
a=rtpmap:32 MPV/90000
```

**Offer/Answer model:**
1. Caller creates an SDP "offer" (list of codecs, ICE candidates)
2. Offer sent to callee via signaling server (WebSocket or HTTP)
3. Callee creates an SDP "answer" (selected codecs, ICE candidates)
4. Answer sent back to caller
5. ICE negotiation begins, P2P connection established

**Signaling server:** WebRTC doesn't define how to exchange SDPs. Applications use their own signaling (WebSocket server). The signaling server is needed only to establish the connection, not to relay media.

### Media Negotiation

WebRTC supports:
- **Audio codecs:** Opus (preferred — adaptive bitrate 6-510 kbps), G.711
- **Video codecs:** VP8, VP9, H.264, H.265, AV1
- **DTLS:** All media streams encrypted (DTLS-SRTP)

**Adaptive bitrate:** WebRTC automatically adjusts quality based on available bandwidth and packet loss (REMB — Receiver Estimated Maximum Bitrate feedback).

---

## TCP Congestion Control

### The Problem

If every sender transmits as fast as possible, routers become overwhelmed and drop packets. TCP congestion control is the mechanism that prevents network collapse.

### Core Variables

- **cwnd (congestion window):** How many bytes can be in-flight (unacknowledged) at once
- **ssthresh (slow start threshold):** The cwnd value at which to transition from slow start to congestion avoidance
- **RTT (round-trip time):** Measured continuously; used to time out unacknowledged packets

### Slow Start

When a connection is first established (or after a timeout):
1. cwnd = 1 MSS (Maximum Segment Size, ~1460 bytes)
2. For each ACK received, cwnd += 1 MSS (exponential growth)
3. After each RTT, cwnd doubles: 1, 2, 4, 8, 16...
4. Continue until cwnd reaches ssthresh, or packet loss detected

Despite the name "slow start," exponential growth is actually fast. A connection starting at 1 MSS reaches 1 MB in just 9 RTTs (2^9 * 1460 bytes ≈ 750KB).

### Congestion Avoidance (AIMD)

Once cwnd reaches ssthresh, switch to linear growth:
```
cwnd += MSS * MSS / cwnd  (per ACK)
≈ cwnd += 1 MSS per RTT
```

This is **Additive Increase** — cwnd grows by 1 MSS per RTT.

### Multiplicative Decrease

**On packet loss (triple duplicate ACKs — fast retransmit):**
```
ssthresh = cwnd / 2
cwnd = ssthresh           (TCP Reno)
```
This is **Multiplicative Decrease** — cwnd is halved.

**On timeout (more severe):**
```
ssthresh = cwnd / 2
cwnd = 1 MSS   (restart slow start)
```

### Fast Retransmit and Fast Recovery

**Fast Retransmit:** When the sender receives 3 duplicate ACKs (same ACK number repeated), it retransmits the likely-lost segment immediately without waiting for a timeout.

**Fast Recovery (TCP Reno):** After fast retransmit, instead of going back to slow start (cwnd = 1), set cwnd = ssthresh (new threshold after halving) and continue in congestion avoidance. This is much faster recovery.

### TCP Cubic (Modern Default)

TCP Reno performs poorly on high-bandwidth, high-latency links (e.g., 10Gbps transatlantic link). TCP Cubic (RFC 8312) is the default in Linux:

- cwnd growth follows a cubic function of time since the last congestion event
- After a congestion event, cwnd quickly recovers to the previous max, then probes more cautiously
- More aggressive on high-BDP (bandwidth-delay product) links
- Does not reduce cwnd for every ACK (more efficient)

### Google BBR (Bottleneck Bandwidth and RTT)

BBR (Bandwidth and Bottleneck Round-trip time) is Google's congestion control algorithm (2016), deployed in production for YouTube and Google.com.

**Key insight:** Traditional algorithms (Reno, Cubic) are loss-based — they only back off when they detect packet loss. By the time loss occurs, the buffer is already full → high latency even during "normal" operation.

BBR is model-based:
1. Continuously estimates available bandwidth (max throughput seen without loss)
2. Continuously estimates min RTT (RTT without queuing delay)
3. Sets the sending rate to match bandwidth estimate
4. Periodically probes for more bandwidth

**Benefits:**
- Much lower latency (doesn't fill buffers)
- 2-25x higher throughput on lossy links (e.g., submarine cables with 0.01% loss kill CUBIC but BBR handles gracefully)
- Better fairness between flows

---

## Key Takeaways

1. **HTTP/1.1 HOL blocking is application-layer** — pipelining means responses must be ordered. The workaround was domain sharding and bundling.

2. **HTTP/2 multiplexing eliminates HTTP HOL but not TCP HOL** — streams share a single TCP connection. One lost TCP packet stalls all streams. This is why HTTP/3 was needed.

3. **QUIC's per-stream loss recovery is the key innovation over TCP** — packet loss on stream B doesn't stall streams A and C. This matters most on mobile/lossy networks.

4. **0-RTT comes with replay attack risk** — only idempotent operations should use 0-RTT. Never use 0-RTT for state-changing operations.

5. **Connection migration (QUIC) is transformative for mobile** — switching from WiFi to LTE is seamless. TCP connections must be rebuilt on every IP change.

6. **WebSocket scaling requires a pub/sub layer** — because connections are stateful per-server, you need Redis or Kafka to route messages between servers.

7. **WebRTC's TURN server cost is the 20% problem** — 80% of calls succeed P2P; 20% need TURN relay. Budget accordingly; TURN bandwidth is expensive.

8. **TCP slow start explains why small HTTP connections are slow** — a fresh TCP connection must ramp up from 1 MSS. HTTP/2's persistent connections avoid this; HTTP keep-alive in HTTP/1.1 also helps.

9. **BBR outperforms CUBIC on lossy links** — BBR's model-based approach avoids the CUBIC behavior of filling buffers to capacity before backing off. Critical for global WAN traffic.

10. **HPACK header compression in HTTP/2 is context-dependent** — it works best for repeated requests (same headers reused from the dynamic table). A connection making one-off requests sees less benefit.
