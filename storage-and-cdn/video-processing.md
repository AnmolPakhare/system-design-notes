# Video Processing and Streaming at Scale

Video is the dominant form of internet traffic. Processing, encoding, and streaming video at scale requires specialized pipelines combining codec knowledge, adaptive streaming protocols, and massive distributed infrastructure. This document covers video encoding pipelines, codec fundamentals, adaptive bitrate streaming, and how Netflix achieves high-quality encoding at scale.

---

## Video Encoding Pipeline

Raw video from cameras or recording software goes through multiple stages before reaching end users.

### Stage 1: Ingest
- Raw video arrives in source format: camera-native (ProRes, RAW, XAVC), consumer formats (H.264 MP4, MOV), or broadcast formats (MXF).
- Ingest systems validate: file completeness, codec detection, resolution, frame rate, audio tracks, metadata.
- Large files uploaded via chunked upload (resumable), S3 multipart, or Aspera high-speed transfer.
- Source file stored durably (S3 Glacier or equivalent) — it is the master source for all future re-encodes.
- Probe stage: `ffprobe` or similar tool extracts complete codec/container metadata.
- Ingest workers must handle: corrupt files, partial uploads, unsupported codecs, malformed containers.

### Stage 2: Transcode
- The compute-intensive stage: decode source, apply processing, re-encode to target codec and bitrate.
- Multiple output renditions created in parallel: 4K, 1080p, 720p, 480p, 360p, 240p.
- Each rendition may be encoded at multiple bitrates (ladder).
- Transcoding is embarrassingly parallel: each segment/rendition can be processed independently.
- Cloud transcoding: AWS MediaConvert, Azure Media Services, Google Transcoder API.
- Open source: FFmpeg (ubiquitous), Handbrake (GUI wrapper), GStreamer.
- GPU acceleration: NVENC (NVIDIA), VCE (AMD), VideoToolbox (Apple) dramatically speed up H.264/H.265 encoding.

### Stage 3: Package
- Transcoded renditions packaged into streaming format (HLS, DASH, CMAF).
- Segmenting: continuous video split into segments (2–10 seconds each).
- Manifest generation: HLS `.m3u8` master playlist + per-rendition playlists; DASH `.mpd` manifest.
- DRM encryption: Widevine (Google/Chrome), FairPlay (Apple), PlayReady (Microsoft).
- Just-in-time (JIT) packaging: some platforms package at serve time from a single encoded source (reduces storage).
- CMAF (Common Media Application Format): single encoded stream compatible with both HLS and DASH.

### Stage 4: Deliver
- Packaged segments uploaded to object storage (S3/GCS).
- CDN pulls and caches segments.
- Player downloads manifest, selects appropriate rendition based on bandwidth, requests segments.
- For live video: encoder (RTMP/SRT/WebRTC) → ingest server → real-time transcoding → CDN → players. Latency: traditional HLS is 30–60s; Low-Latency HLS (LL-HLS) achieves 2–5s.

---

## Codec Fundamentals

A video codec compresses raw video (uncompressed 4K@60fps ≈ 25 GB/min) to manageable sizes using temporal and spatial redundancy.

### Spatial Compression
- Within a single frame: block-based DCT (Discrete Cosine Transform), similar to JPEG.
- 8×8 or 16×16 pixel macroblocks; transform to frequency domain, quantize (discard high-frequency detail), entropy code.
- Intra-frame (I-frame / keyframe): compressed using only data within that frame. Largest in size.

### Temporal Compression
- Between frames: most video changes very little frame to frame.
- **P-frames (Predictive)**: encoded as difference from previous reference frame. Much smaller than I-frames.
- **B-frames (Bi-directional)**: encoded as difference from both previous and future reference frames. Smallest. Require frame reordering; adds decoder complexity and latency.
- **GOP (Group of Pictures)**: sequence from one I-frame to the next. Example: I P P B P B P ... (GOP size = 30 for 30fps = 1 second).
- Short GOP: more I-frames → easier seeking, more resilient to errors, higher bitrate.
- Long GOP: better compression, harder to seek, used for delivery (not editing).
- Keyframe interval in streaming: typically set to segment duration for clean segment boundaries.

### H.264 / AVC (Advanced Video Coding)
- Released 2003. Universally supported: every browser, device, smart TV, phone.
- Profiles: Baseline (mobile), Main, High (web/streaming).
- Very mature encoder ecosystem; excellent hardware support.
- Typical bitrates: 4K@60fps ≈ 20–40 Mbps; 1080p ≈ 4–8 Mbps; 720p ≈ 1.5–4 Mbps.
- Patent portfolio (MPEG LA + Via Licensing) — royalty-bearing.

### H.265 / HEVC (High Efficiency Video Coding)
- Released 2013. ~40–50% better compression than H.264 at same quality.
- Larger coding blocks (CTUs up to 64×64 vs H.264's 16×16), more flexible partition shapes.
- Higher computational complexity — slower to encode and decode.
- Support: newer devices, smart TVs, Safari; limited Firefox support (patent issues).
- Patent situation complex (multiple patent pools) — adoption fragmented.
- Used by Netflix, Apple TV+, Blu-ray UHD.

### AV1
- Released 2018 by Alliance for Open Media (Google, Netflix, Amazon, Apple, Mozilla, etc.).
- Royalty-free; open standard.
- ~30% better compression than H.265 at same quality; ~50% better than H.264.
- Encoder is very slow (2018-era: 100x slower than H.264) — improving rapidly with new encoders (SVT-AV1).
- Hardware decode: now in modern phones, GPUs, Apple Silicon, new smart TVs.
- Used by: YouTube (default for new uploads), Netflix (new content), Vimeo, Twitch.
- Will likely dominate within 5 years as hardware support matures.

### VP9
- Google's predecessor to AV1. Royalty-free.
- ~30–50% better compression than H.264.
- Widely supported: Chrome, Android, Smart TVs. Not Safari (pre-2024).
- Used by YouTube for 1080p+ on desktop (H.264 for mobile, AV1 on capable devices).

### Bitrate Control Modes
- **CQP (Constant Quantization Parameter)**: fixed quality; bitrate varies. Good for archiving.
- **CBR (Constant Bitrate)**: fixed bitrate; quality varies. Needed for streaming protocols with fixed bandwidth (traditional broadcast).
- **VBR (Variable Bitrate)**: target average bitrate with allowed peaks. Better quality than CBR.
- **CRF (Constant Rate Factor)**: perceptual quality target; bitrate varies to maintain quality. Best for file-based encoding (FFmpeg default for quality encodes).
- **2-pass VBR**: analyze entire video in pass 1; optimal bit allocation in pass 2. Best quality/size but requires 2x encoding time. Not suitable for live.
- **VMAF-guided encoding**: encode until target VMAF score is reached (see Netflix section).

---

## Adaptive Bitrate Streaming (ABR)

ABR allows players to dynamically switch video quality based on available bandwidth, ensuring smooth playback without buffering.

### HLS — HTTP Live Streaming
- Developed by Apple; de facto standard for iOS, tvOS, Safari.
- Manifest: `.m3u8` playlist file listing segment URLs and their durations.
- Master playlist: lists all renditions (resolution + bitrate) → player selects one.
- Segments: `.ts` (MPEG-TS) or `.mp4` (fMP4 in HLS v7+) files, typically 2–10 seconds.
- Segment-based: player downloads complete segments, buffers ahead, switches rendition at segment boundaries.
- Latency: standard HLS ≈ 20–45 seconds. Low-Latency HLS (Apple, 2019): ~2 seconds using partial segments and playlist blocking.
- Widely supported: every Apple device, Android (via ExoPlayer), desktop browsers (via MSE).

### DASH — Dynamic Adaptive Streaming over HTTP
- MPEG standard, widely adopted by Netflix, YouTube, Amazon Prime.
- Manifest: `.mpd` (Media Presentation Description) XML file.
- More flexible than HLS: supports multiple profiles, trick play, better DRM flexibility.
- Segments: fMP4 (ISO BMFF fragmented MP4). Better than TS for alignment with modern tooling.
- DASH is codec-agnostic; supports H.264, H.265, AV1, VP9.
- Not supported natively by Safari; requires JavaScript player (dash.js, Shaka Player).

### CMAF — Common Media Application Format
- Builds on fMP4 to create a common encrypted format readable by both HLS and DASH players.
- Goal: one set of encoded/encrypted segments, two manifests (HLS + DASH).
- Reduces storage and CDN bandwidth (one segment file instead of two per rendition).
- Low-latency CMAF: supports chunked transfer encoding within segments for sub-second chunk delivery.
- Adopted by major CDNs and streaming platforms; the future of streaming delivery.

### Bandwidth Estimation in ABR Players
- **Buffer-based ABR**: switch up when buffer is healthy; switch down when buffer drains. Simple, resilient to bandwidth fluctuations.
- **Throughput-based ABR**: measure download speed of recent segments; choose bitrate ≤ measured throughput.
- **BOLA (Buffer Occupancy based Lyapunov Algorithm)**: utility maximization using buffer level. Used in dash.js.
- **Netflix Pensieve**: ML-based ABR using reinforcement learning. Learns optimal policy per network condition.
- Hysteresis: avoid excessive quality switching (annoying to users). Require throughput significantly above next rendition before switching up.

### Bitrate Ladder
- The set of renditions available for ABR selection.
- Example ladder: 240p@300kbps, 360p@600kbps, 480p@1.2Mbps, 720p@2.5Mbps, 1080p@5Mbps, 1440p@9Mbps, 2160p@18Mbps.
- One-size-fits-all ladder is inefficient: simple animation doesn't need 5 Mbps at 1080p; action film may need 8 Mbps.
- Per-title encoding (Netflix) customizes the ladder per content type.

---

## Netflix Encoding at Scale

Netflix is the gold standard for large-scale video encoding. Their engineering blog describes innovations that have dramatically improved quality and efficiency.

### Scale and Challenge
- Netflix encodes thousands of hours of content.
- Content must work across: 4K OLED TVs, 1080p tablets, 720p phones, slow mobile connections.
- Goal: best possible quality at every bitrate for every device.
- Netflix uses their own encoding pipeline built on FFmpeg with extensive custom modifications.

### Per-Title Encoding
- **Problem**: a single fixed bitrate ladder wastes bandwidth for simple content (animation, static shots) and looks bad for complex content (fast action, film grain) at the same bitrates.
- **Solution**: analyze each title to find its complexity, then generate a custom bitrate ladder.
- Process:
  1. Encode the title at multiple resolutions and bitrates (probe encodes).
  2. Measure quality of each probe encode using VMAF.
  3. For each resolution, find the bitrate where quality reaches the target VMAF score.
  4. Remove renditions dominated by better quality/lower bitrate combinations (convex hull).
  5. The result: a custom per-title bitrate ladder.
- Example: simple animation (Bojack Horseman) can achieve the same VMAF at 1080p with 1 Mbps that complex live action needs 4 Mbps for.
- Savings: 20% average bitrate reduction across the catalog.
- Published: 2015 Netflix Tech Blog.

### Shot-Based Encoding (Optimized Shot-Based Encodes)
- **Problem**: per-title encoding uses whole-title statistics. A film with mostly dark quiet scenes but occasional loud action (fireworks, explosions) averages out and both scene types are suboptimally encoded.
- **Solution**: detect shot boundaries; encode each shot independently; optimize bitrate per shot.
- Process:
  1. Scene/shot detection: identify boundaries where visual complexity changes significantly.
  2. Per-shot complexity analysis: measure spatial complexity (detail), temporal complexity (motion), grain.
  3. Per-shot bitrate allocation: complex shots get higher bitrate, simple shots get lower.
  4. Segments aligned to shot boundaries where possible.
- Result: high-motion shots look crisp; low-motion shots are more compressed. Viewers get higher perceived quality.
- Published: 2018 Netflix Tech Blog ("Optimized Shot-Based Encodes: Now Streaming").
- Significantly more complex pipeline: thousands of segment-level encodes per title.

### VMAF — Video Multimethod Assessment Fusion
- Perceptual video quality metric developed by Netflix. Open-sourced in 2016.
- Combines multiple low-level quality metrics (VIF, DLM, motion) using a support vector machine trained on human viewer ratings.
- Correlates much better with human perception than PSNR or SSIM.
- Score range: 0–100. Netflix targets VMAF ≥ 93 for HD content.
- Use: deciding bitrate for each rendition in per-title/shot-based encoding. Instead of "encode at 4 Mbps," encode at "whatever bitrate achieves VMAF=93."
- Now widely adopted: FFmpeg, VLC, AWS MediaConvert, cloud transcoding services.

### Dynamic Optimizer
- Netflix's content-aware encoding system that dynamically adjusts encoding parameters (not just bitrate) per shot.
- Goes beyond bitrate: adjusts quantizer, reference frames, preset, film grain synthesis.
- Film grain: complex, noisy, hard to compress. Dynamic optimizer uses film grain synthesis: remove grain from source (easier to compress), add synthetic grain back at decode time. Massive bitrate savings for grainy film content.
- AV1 has built-in film grain synthesis support in the codec specification.

### Netflix Infrastructure
- Encoding runs on AWS (Netflix is cloud-native on AWS).
- Uses spot instances for cost efficiency (encoding is interruption-tolerant with checkpointing).
- Encoding workers pull jobs from a priority queue (video importance, user engagement, release date).
- Output stored in S3; packaged for multiple DRM systems (Widevine, FairPlay, PlayReady).
- CDN: Netflix Open Connect — their own CDN with boxes placed directly in ISP networks (not just IXPs).

---

## Transcoding Architecture Patterns

### Worker Pool with Priority Queue
- Jobs submitted to a queue (SQS, Kafka, Redis Sorted Set).
- Workers poll queue, acquire job, transcode, report result.
- Priority: new content > re-encodes > A/B test variants.
- Scaling: auto-scale worker pool based on queue depth.
- Failure handling: visibility timeout or heartbeat; job returns to queue if worker dies.

### Segmented Parallel Encoding
- Split source video into N segments; encode segments in parallel across N workers.
- Much faster wall-clock time for a single video.
- Complexity: must split on keyframe boundaries to avoid visual artifacts at join points.
- Reassemble: concatenate encoded segments into final output.
- Used by: Netflix (Archer workers), Zencoder, cloud transcoding services.

### Output Caching
- Avoid re-encoding the same source at the same parameters twice.
- Cache key: hash of (source file hash + encoding parameters).
- On cache hit: return existing output directly.
- Important for: A/B testing different encoding parameters (only encode variants not yet cached), re-packaging without re-encoding.

### Transcoding vs Transmuxing
- **Transcoding**: decode and re-encode. CPU-intensive. Changes codec, bitrate, resolution.
- **Transmuxing**: change container format without re-encoding. Very fast (just repackage). E.g., MPEG-TS → fMP4 for HLS v7+.
- Just-in-time transmuxing: store one format, transmux to client-requested format at serve time. Reduces storage costs.

---

## Key Takeaways

1. **Video encoding pipeline** — ingest → transcode → package → deliver — must handle each stage independently and at scale; storing the original source indefinitely enables re-encoding as codecs improve.
2. **I/P/B frame hierarchy** underpins all modern video codecs; understanding GOP structure is essential for setting keyframe intervals correctly in streaming (segment duration = keyframe interval for clean ABR).
3. **AV1 will dominate** the next decade: royalty-free, 30–50% better than H.265, and rapidly gaining hardware decode support; encoding speed has improved dramatically with SVT-AV1.
4. **HLS vs DASH**: HLS for Apple ecosystem; DASH for more flexibility and non-Apple; CMAF is the convergence point — one set of segments, two manifests.
5. **ABR works at segment boundaries**: all quality switches happen between segments, which is why segment duration (and keyframe alignment) directly affects how fast the player can adapt to bandwidth changes.
6. **Per-title encoding** (Netflix 2015) is a landmark innovation: instead of one bitrate ladder for all content, analyze each title and generate a custom ladder. 20% average bitrate savings with better quality.
7. **Shot-based encoding** extends per-title encoding to the shot level — complex action shots get more bits; simple static shots get fewer. The result is higher perceptual quality within the same total bitrate.
8. **VMAF** replaced PSNR/SSIM as the industry quality metric because it correlates with human perception; quality targets expressed as VMAF scores ensure consistent viewer experience regardless of content complexity.
9. **Film grain synthesis** (remove then re-add) is a powerful technique for grainy content — grain is incompressible, but synthetic grain added at decode time is free; AV1 has this built into the spec.
10. **Spot instances** are ideal for transcoding workloads: jobs are checkpointable and retryable, and spot pricing is 60–90% cheaper than on-demand.
