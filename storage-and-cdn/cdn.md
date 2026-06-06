# Content Delivery Networks (CDN)

A Content Delivery Network is a geographically distributed network of proxy servers and their data centers, designed to serve content to end-users with high availability and low latency. This document covers CDN architecture, caching strategies, AWS CloudFront configuration, CDN for dynamic content, and performance impact.

---

## CDN Architecture

### Points of Presence (PoPs)
- A PoP is a physical data center location where CDN edge servers are deployed.
- Major CDNs (Cloudflare, Akamai, CloudFront) have hundreds of PoPs globally.
- Each PoP contains: edge servers (cache servers), networking equipment, and peering infrastructure.
- Goal: place a PoP within a few milliseconds of the majority of internet users in a region.
- Smaller, more numerous PoPs = lower latency. Fewer, larger PoPs = more cache capacity per location.

### Edge Servers
- Cache content close to end users.
- On a cache miss, fetch content from the origin server (or parent cache in a tiered hierarchy).
- Serve cached content on subsequent requests (cache hits) without going back to origin.
- Run application logic in some CDNs (Lambda@Edge, Cloudflare Workers).
- Typically store content on SSD/NVMe for fast serving.

### Origin Servers
- The authoritative source of content: web servers, S3 buckets, load balancers.
- Only contacted on cache miss; CDN shields origin from the full request volume.
- Can be a single origin or an origin group (failover).
- Origin pull: edge fetches from origin on first request to a given PoP.

### Anycast Routing
- CDNs use BGP anycast to route users to the nearest PoP.
- The same IP address is announced from multiple PoPs simultaneously.
- BGP routing protocols on the internet automatically direct traffic to the topologically closest PoP.
- Benefits: automatic failover (if one PoP goes down, traffic routes to next nearest), DDoS absorption (attack traffic is spread across all PoPs instead of concentrated).
- Contrast with DNS-based routing (used by Route 53, Cloudflare also supplements with anycast): DNS returns different IPs per region; can have stale DNS cache issues.

### BGP and Peering
- CDNs establish peering agreements with ISPs and IXPs (Internet Exchange Points).
- Direct peering reduces hops, latency, and transit costs.
- Tier-1 CDNs (Akamai, Cloudflare) have peering at nearly every major IXP globally.
- Traffic exchange without transit fees when ISP and CDN peer directly.

### CDN Tiered Caching
- Two-tier architecture: edge PoPs + regional/shield PoPs.
- On edge miss, check regional cache before going to origin.
- Collapses many edge misses into fewer origin requests.
- CloudFront calls this "Origin Shield."
- Reduces origin load significantly for low-traffic content.

---

## Pull CDN vs Push CDN

### Pull CDN
- Edge servers fetch content from origin on first request (lazy population).
- Content cached after first pull; subsequent requests served from cache until TTL expires.
- Best for: websites, web apps, large catalogs of content not all of which will be requested.
- Pros: zero pre-staging work, only popular content is cached (efficient cache usage), simple to set up.
- Cons: first user after TTL expiration experiences origin latency (cache miss); during traffic spike on cold cache, origin gets full load.
- Thundering herd: multiple concurrent first requests for same content can result in many simultaneous origin requests — mitigated by request coalescing (only one request goes to origin, others wait).

### Push CDN
- Content explicitly pushed to edge servers before it is requested (eager population).
- Used for: software downloads, video files, known popular content.
- Pros: no first-request latency; origin not contacted during user requests; can pre-warm for known launch events.
- Cons: storage used even if content is never requested; need to manage distribution; complex invalidation (must push update to all PoPs).
- Examples: Akamai NetStorage, some custom streaming workflows.

### Hybrid Approach
- Most modern CDNs use pull by default but allow pre-warming (push) for specific scenarios.
- CloudFront has no native push; you use Lambda or SDKs to pre-warm by triggering requests.

---

## Cache Invalidation Strategies

Getting cache invalidation right is critical. Phil Karlton: "There are only two hard things in computer science: cache invalidation and naming things."

### TTL (Time to Live)
- Every cached object has a TTL. After TTL expires, the next request is a cache miss (or a conditional revalidation).
- Set via `Cache-Control: max-age=<seconds>` or `Expires` header from origin.
- CDN may also have its own default TTL if origin doesn't specify.
- Short TTL (seconds/minutes): fresher content, more origin load.
- Long TTL (hours/days): stale content risk, efficient caching.
- Best practice: long TTL + versioned URLs (fingerprinting). Example: `style.abc123.css`. On change, URL changes, so new object is fetched; old URL remains cached but is no longer referenced.

### Purge API
- Explicit, immediate invalidation of cached objects by URL or pattern.
- CloudFront: `CreateInvalidation` API. Charges per-path (first 1,000/month free).
- Cloudflare: Purge Cache API, purge by URL, tag, hostname, or everything.
- Use case: emergency content fix, removing GDPR-requested data from edge caches.
- Limitations: propagation to all PoPs takes seconds to minutes; eventual purge, not instant.
- Wildcard purge (e.g., `/images/*`) is supported by most CDNs but more expensive.

### Cache-Control Headers
Full control over caching behavior via HTTP headers:
- `Cache-Control: no-store` — do not cache at all (e.g., sensitive data).
- `Cache-Control: no-cache` — cache but revalidate with origin before serving (uses ETag/Last-Modified).
- `Cache-Control: private` — browser can cache but CDN/proxies must not.
- `Cache-Control: public, max-age=3600` — cache at CDN and browser for 1 hour.
- `Cache-Control: s-maxage=3600, max-age=0` — CDN caches for 1 hour, browser does not cache.
- `Cache-Control: stale-while-revalidate=60` — serve stale content for up to 60 seconds while fetching fresh copy asynchronously.
- `Cache-Control: stale-if-error=86400` — serve stale content if origin returns error, for up to 1 day.
- `ETag` + `If-None-Match`: origin returns ETag (hash/version); browser/CDN sends ETag in conditional request; origin returns 304 Not Modified if unchanged (saves bandwidth).
- `Last-Modified` + `If-Modified-Since`: time-based conditional request.

### Surrogate Keys / Cache Tags
- Attach metadata tags to cached objects (not in HTTP response to users).
- On invalidation: purge all objects with a given tag in one API call.
- Example: tag all product images for product ID 12345 with `product-12345`. On product update, purge tag `product-12345`.
- Cloudflare calls these "Cache Tags"; Fastly uses "Surrogate-Key" header.
- CloudFront has no native surrogate keys; workarounds via Lambda@Edge.
- Extremely powerful for CMS/e-commerce invalidation workflows.

### Versioned URLs (Cache Busting)
- Embed content hash or version in the URL: `/js/app.v2.3.1.js` or `/js/app.abc123.js`.
- Set very long TTL (1 year = `max-age=31536000`).
- On change: build system generates new URL; HTML references new URL.
- Old URL remains cached but becomes unreachable (no links to it).
- Works perfectly with content-addressable storage (hash = content).

---

## AWS CloudFront

CloudFront is AWS's CDN, tightly integrated with other AWS services. As of 2024, it has 600+ PoPs in 90+ cities across 47 countries.

### Distributions and Behaviors
- **Distribution**: the top-level CloudFront configuration unit. Has a domain name (e.g., `d1a2b3.cloudfront.net`).
- **Origins**: where CloudFront fetches content. Can be: S3 bucket, ALB, EC2, API Gateway, custom HTTP server.
- **Behaviors**: URL path pattern → caching rules + origin mapping. Example: `/api/*` → no cache → ALB origin; `/*` → cache 1 day → S3 origin.
- Behaviors are evaluated in order by path pattern specificity.
- Per-behavior settings: cache policy, origin request policy, response headers policy, function associations.

### Cache Policies
- Define what is included in the cache key: URL path, query strings, headers, cookies.
- More cache key components = more cache misses (more unique keys).
- Best practice: include only what actually varies the response.
- Managed cache policies: CachingOptimized (for S3), CachingDisabled (for APIs), etc.

### Origins and OAC (Origin Access Control) with S3
- **OAI (deprecated)**: Origin Access Identity — special CloudFront identity added to S3 bucket policy.
- **OAC (current)**: Origin Access Control — uses SigV4 signing; supports all S3 operations including SSE-KMS encrypted buckets.
- OAC configuration: CloudFront signs requests to S3 with AWS credentials; S3 bucket policy allows only CloudFront service principal.
- Result: S3 bucket can be fully private; only CloudFront can read from it.
- Example bucket policy condition: `aws:SourceArn = arn:aws:cloudfront::123456789:distribution/ABCDEF`.

### Lambda@Edge
- Run Node.js or Python Lambda functions at CloudFront edge locations.
- Four trigger points:
  1. **Viewer Request**: runs before checking cache; can modify request, auth, redirect.
  2. **Origin Request**: runs on cache miss before fetching from origin; can rewrite URL, add headers.
  3. **Origin Response**: runs after origin response, before caching; can modify response.
  4. **Viewer Response**: runs before returning to user; can add security headers.
- Use cases: A/B testing, authentication/authorization, URL rewrites, dynamic content generation at edge, bot detection.
- Limitations: max 128 MB memory, 5–30 second timeout, no VPC access.
- Alternative: **CloudFront Functions** — lightweight JS functions at Viewer Request/Response only. Faster, cheaper, but no network access.

### Signed URLs and Signed Cookies
- **Signed URLs**: grant time-limited access to a specific URL. Good for: individual file access, download links.
- **Signed Cookies**: grant access to multiple files under a path pattern. Good for: authenticated streaming, premium content areas.
- Both require: CloudFront key pair (RSA), policy document (resource + expiry + IP optional), signature.
- Canned policy (simple) or custom policy (flexible with date range and IP restriction).
- Use case: paid video streaming — user logs in, server generates signed URL or cookie, CloudFront validates signature at edge before serving video.

### Geo-Restriction
- Allowlist or blocklist countries.
- CloudFront uses MaxMind GeoIP database to determine user's country.
- On block: CloudFront returns 403 Forbidden.
- Limitations: IP geolocation is not 100% accurate; VPNs bypass it.
- Use case: licensing restrictions, regulatory compliance, reducing attack surface.

### CloudFront and API Gateway / ALB
- CloudFront in front of API Gateway: caching for GET responses, WAF integration, custom domain, reduced API Gateway data transfer costs.
- CloudFront in front of ALB: hides ALB behind CDN, adds HTTPS termination at edge, protects origin IP.
- Use `X-Forwarded-For` or custom headers to pass client info to origin.
- Origin custom headers: set a secret header that ALB checks to ensure requests come only from CloudFront.

---

## CDN for Dynamic Content

Not all content is static. CDNs provide strategies for caching and accelerating dynamic content.

### Edge Side Includes (ESI)
- Markup language (`<esi:include>`) that allows different parts of a page to have different cache TTLs.
- Example: page header (user-specific, no cache) + news article body (same for all users, cache 1 hour).
- CDN assembles the page at the edge by combining cached fragments.
- Supported by: Varnish, Akamai, Fastly (partially). Not natively in CloudFront.
- Reduces origin load without requiring fully static pages.

### Vary Header
- `Vary: Accept-Encoding` — cache separate versions for gzip vs identity encoding (standard practice).
- `Vary: Accept-Language` — cache separate versions per language.
- `Vary: Cookie` — generally avoided; creates unique cache entries per cookie value, effectively disabling caching.
- CDNs may ignore or handle `Vary` differently; CloudFront supports `Vary: Accept-Encoding` natively.
- Best practice: avoid `Vary: Cookie` or `Vary: Authorization` for any CDN-cached resource.

### Stale-While-Revalidate
- Serve stale content immediately while asynchronously fetching fresh copy from origin.
- User gets immediate response (no latency); next user gets fresh content.
- `Cache-Control: max-age=300, stale-while-revalidate=60` — serve fresh for 5 min; serve stale for 1 min while revalidating.
- Excellent for high-traffic pages where content changes infrequently.

### Request Coalescing / Collapsing
- When multiple concurrent requests hit the edge for the same cache-miss resource, the CDN sends only one request to origin and waits.
- All waiting requests are served when origin responds.
- Prevents thundering herd on cold starts or after TTL expiry.
- Also called "request collapsing" or "origin shield collapsing."

### Dynamic Content Acceleration
- Even for uncached content, CDN can accelerate by:
  1. **Persistent connections**: CDN maintains keep-alive pool of connections to origin; reduces TCP+TLS setup for each request.
  2. **Protocol optimization**: CDN uses HTTP/2 or HTTP/3 to users; may use optimized routing to origin.
  3. **Route optimization**: CDN uses private backbone (not public internet) from edge to origin, reducing latency and packet loss.
  4. **TCP optimization**: CDN tunes TCP parameters (window size, congestion control) for high-throughput long-haul connections.
- AWS Global Accelerator provides non-CDN version of route optimization.

---

## Performance Impact

### Latency Reduction
- CDN reduces latency by serving content from a geographically close PoP.
- Typical improvement: 50–200 ms reduction in Time to First Byte (TTFB) for users far from origin.
- TLS handshake moved to edge: saves 1-2 RTTs of TLS negotiation at full origin distance.
- HTTP/2 and HTTP/3 multiplexing at edge: reduces head-of-line blocking.
- Measurement: use WebPageTest from multiple global locations to measure CDN effectiveness.

### Bandwidth Savings
- Cache hit ratio is the key metric: what fraction of requests are served from cache.
- For static assets with long TTL: cache hit ratio can be 90–99%.
- Each cache hit = one request not sent to origin = reduced origin compute and egress costs.
- CDN-to-user bandwidth often cheaper than origin egress: especially significant with S3 + CloudFront (no S3 egress charges when using CloudFront together).

### DDoS Mitigation
- Anycast spreads volumetric attack traffic (L3/L4) across all PoPs — each PoP absorbs a fraction.
- CDN has massive capacity (Cloudflare: 200 Tbps+) — volumetric attacks are absorbed.
- Application layer (L7) attacks: rate limiting, bot detection, WAF rules at edge.
- AWS Shield Advanced: enhanced DDoS protection for CloudFront distributions.
- Origin IP hidden behind CDN: direct-to-origin attacks become harder.
- Challenge: sophisticated attackers can discover origin IP from DNS history, TLS certificates, email servers — use origin custom header secret + ALB rule to block non-CDN requests.

### Cache Hit Ratio Optimization
- Normalize query strings: if `?color=red&size=L` and `?size=L&color=red` are the same, normalize before caching.
- Vary on fewer headers: only vary on headers that actually change the response.
- Set appropriate TTLs: too short → many misses; too long → stale content.
- Warm cache after deployment: pre-fetch popular URLs from multiple regions.
- Monitor: CloudFront provides `CacheHitRate` metric in CloudWatch.

### Real User Monitoring (RUM) for CDN
- Instrument pages with JavaScript to measure actual user TTFB, page load time by geography.
- Compare pre/post CDN deployment.
- Tools: CloudFront Real-time Metrics, Datadog, New Relic, SpeedCurve.

---

## Key Takeaways

1. **Anycast routing** is what allows CDNs to simultaneously provide geographic proximity and DDoS resilience — the same IP from hundreds of locations means both users and attack traffic are absorbed locally.
2. **Pull CDN** is appropriate for most websites; Push CDN is used for large files with known demand (game downloads, software releases).
3. **Cache invalidation** is hard: prefer versioned URLs with long TTLs over short TTLs for static assets. Use surrogate keys/cache tags for content-management-driven invalidation.
4. **Cache-Control headers** are the primary mechanism for CDN behavior control — `s-maxage` controls CDN TTL independently from browser TTL.
5. **OAC (Origin Access Control)** is the current best practice for protecting S3 origins behind CloudFront; it supports SSE-KMS and all S3 operations, unlike the deprecated OAI.
6. **Lambda@Edge** enables powerful edge logic but comes with cold start latency, memory limits, and no VPC access; use CloudFront Functions for simple header manipulation.
7. **Stale-while-revalidate** provides excellent UX for frequently updated content by serving cached responses immediately while refreshing in background.
8. **Request coalescing** prevents thundering herd on cache expiry — critical for high-traffic sites where TTL expiry can flood the origin.
9. **CDN + S3**: CloudFront + S3 eliminates S3 egress charges while improving global latency — a near-free performance win for static content.
10. **Dynamic content can also be CDN-accelerated** via persistent origin connections, private backbone routing, and TCP optimization, even when content cannot be cached.
