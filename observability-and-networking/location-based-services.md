# Location-Based Services

Geospatial indexing is one of the most elegant problem domains in computer science. Finding "drivers near a rider," "restaurants within 2km," or "all points in a polygon" requires specialized data structures that are fundamentally different from standard key-value or relational indices. This document covers geohashing, Google S2 geometry, quadtrees, R-Trees, and real-world LBS system design.

---

## Geohashing

### The Core Problem

Geographic coordinates are 2-dimensional: (latitude, longitude). Most database indices are 1-dimensional (B-trees, hash indices). Geohashing converts 2D coordinates into a 1D string such that nearby points have similar (prefix-matching) geohashes.

### How Geohashing Works

Geohashing recursively divides the world into grid cells:

1. **Divide the world in half** — first bit: 0 = western hemisphere (lon < 0), 1 = eastern hemisphere (lon >= 0)
2. **Divide the selected half in half again** (latitude: 0 = southern, 1 = northern)
3. **Alternate between longitude and latitude** divisions
4. After N bits, encode the bit string as **base32** characters (0-9, b-z except a, i, l, o)

**Base32 alphabet:** `0123456789bcdefghjkmnpqrstuvwxyz` (32 characters = 5 bits per character)

### Geohash Precision Levels

| Length | Cell size | Typical use case |
|--------|-----------|-----------------|
| 1 | 5,000 km × 5,000 km | Country-level |
| 2 | 1,250 km × 625 km | Regional |
| 3 | 156 km × 156 km | City-level |
| 4 | 39 km × 20 km | Urban area |
| 5 | 4.9 km × 4.9 km | Neighborhood |
| 6 | 1.2 km × 0.6 km | City block |
| 7 | 153 m × 153 m | Street-level |
| 8 | 38 m × 19 m | Building-level |
| 9 | 4.8 m × 4.8 m | Door-level |

**Example:** The Eiffel Tower (48.8584° N, 2.2945° E) → geohash `u09tun`

### Prefix Proximity

The key property: two geohashes share a prefix if and only if they are in the same geohash cell.

```
u09tu    ← 5-character cell containing Paris (~5km × 5km)
u09tun   ← 6-character cell (specific neighborhood)
u09tun4  ← 7-character cell (specific street)
```

**Querying nearby points:**
1. Compute the geohash of the query point at precision P
2. Find all 8 neighboring geohashes (the query cell + 8 surrounding cells form a 3×3 grid)
3. Query: `WHERE geohash LIKE 'u09tu%'` for each of the 9 cells
4. Post-filter by actual distance (to handle cells being larger than the radius)

### The Edge Problem

Geohashing has a critical flaw: two points close in physical space can have very different geohash prefixes.

**Example:** Two points on either side of a cell boundary:
```
Point A: geohash u09t...  (just west of boundary)
Point B: geohash u09s...  (just east of boundary)
```
They are physically adjacent but their geohashes differ at position 4.

**Solution:** Always query the 8 surrounding cells in addition to the cell the query point is in. This is why "find the 9 neighbors" is the standard geohash proximity query pattern.

**Another edge case:** Two points near the antimeridian (±180° longitude) or poles may have completely different geohashes despite being close.

### Database Implementation

```sql
-- PostgreSQL example
CREATE TABLE drivers (
    id BIGINT PRIMARY KEY,
    latitude DOUBLE PRECISION,
    longitude DOUBLE PRECISION,
    geohash_6 VARCHAR(6) GENERATED ALWAYS AS (geohash(latitude, longitude, 6)) STORED,
    updated_at TIMESTAMP
);

CREATE INDEX idx_geohash ON drivers(geohash_6);

-- Find drivers within ~600m of (37.7749, -122.4194)
SELECT * FROM drivers
WHERE geohash_6 IN (
    'select', '9q8yy', '9q8yz',  -- neighboring cells
    '9q8yt', '9q8yu', '9q8yv',
    '9q8yw', '9q8yx', '9q8yy'
)
AND ST_Distance(
    ST_MakePoint(longitude, latitude)::geography,
    ST_MakePoint(-122.4194, 37.7749)::geography
) < 600;  -- exact distance filter
```

### Redis GEO Commands (Geohash-based)

Redis implements geospatial indexing using geohash internally, exposed via:
```
GEOADD drivers -122.4194 37.7749 "driver:123"
GEORADIUS drivers -122.4194 37.7749 1 km WITHCOORD WITHDIST COUNT 10 ASC
GEOSEARCH drivers FROMLONLAT -122.4194 37.7749 BYRADIUS 1 km ASC
```

Redis stores geo members in a sorted set with the geohash as the score. `GEORADIUS` queries all cells covering the radius and applies exact distance filtering.

---

## Google S2 Geometry

### Overview

Google S2 is a library for spherical geometry that indexes points, polylines, and polygons on the sphere (Earth) using a hierarchy of cells. It is used by Google Maps, MongoDB, Foursquare, Uber, and others.

S2 stores cells as 64-bit integers, providing "every cm² of the Earth can be represented by a 64-bit integer."

### Mapping the Sphere to a Cube

S2's first step is projecting the sphere onto a cube:
1. The sphere is projected onto the faces of a circumscribed cube (6 faces)
2. Each face is a 2D square
3. Within each face, (u, v) coordinates in [-1, 1] × [-1, 1]

**Projection correction:** The naive projection distorts cells near the edges and corners of each cube face. S2 applies a quadratic transformation to equalize cell areas:
```
u = (2/3) * tan(x * π/4)    (quadratic → more uniform cell sizes)
```

### Hilbert Curve Space-Filling

Within each cube face, S2 maps the 2D (u, v) coordinates to a 1D value using the **Hilbert curve** — a space-filling curve that visits every point in a 2D grid exactly once.

**Why Hilbert curve (not Z-order/Morton curve)?**
- Hilbert curve has better locality preservation: points close in 2D are generally close in the 1D Hilbert index
- Z-order curves have "jumps" at certain positions (poor locality near quadrant boundaries)
- Hilbert curve never jumps more than one step in any 2D direction

**Space-filling curve property:** The curve visits every grid cell exactly once, mapping the entire 2D space to a 1D sequence. Points close in the 1D sequence are almost always close in 2D (not guaranteed, but statistically true for Hilbert curves).

### Cell Hierarchy (30 Levels)

S2 organizes cells into 30 levels of refinement:

- **Level 0:** 6 cells (one per cube face) — each covers ~85M km²
- **Level 1:** 24 cells
- **Level k:** 6 × 4^k cells
- **Level 30:** ~6 × 10^18 cells — each covers ~1 cm²

Each cell at level k is subdivided into 4 cells at level k+1 (quadtree structure within each cube face).

**Cell representation in 64 bits:**
- Bits 63-61: cube face (0-5) — stored in first 3 bits
- Bits 60-1: Hilbert curve position at level 30
- Bit 0: always set to 1 (marks the level — trailing 1 bit after the level's last significant bit)

**Level extraction:** The level of a cell is `30 - (trailing zeros of the 64-bit integer) / 2`. The trailing "1" bit convention makes parent-child relationships computable without storing the level separately.

### Containment via Prefix Comparison

Because of the Hilbert curve encoding, **parent cells are prefixes of their child cells** (in the 64-bit integer representation):

```
Parent cell:  1000101000...10  (level 5 cell)
Child cell 1: 1000101000...1000  (level 6)
Child cell 2: 1000101000...1001  (level 6)
Child cell 3: 1000101000...1010  (level 6)
Child cell 4: 1000101000...1011  (level 6)
```

**Containment query:** "Is point P inside cell C?" → Check if C's token is a prefix of P's token (at C's level). This is O(1).

**Database indexing:** S2 cell tokens can be indexed in a B-tree. Containment queries become prefix range scans: `WHERE cell_id BETWEEN cell_range_min AND cell_range_max`.

### Covering: Approximating Regions with Cells

To search for "all points within 1km of coordinate X":
1. Compute the circular region as a cap on the sphere
2. Use S2's **region coverer** to approximate the region with S2 cells
3. The coverer outputs a set of S2 cells that cover the region (no point in the region is outside all cells)
4. Query: `WHERE s2_cell_id IN (covered_cells)`

**Covering parameters:**
- `max_cells`: Maximum number of cells in the covering (more cells = tighter fit, fewer false positives)
- `min_level` / `max_level`: Cell level range (coarser cells = fewer but larger, finer cells = more but precise)
- `level_mod`: Restrict to every Nth level (e.g., even levels only)

**Interior covering:** Only cells fully inside the region → no false positives, may miss boundary points. Used when overcounting is bad.
**Outer covering:** All cells that intersect the region → no false negatives, has false positives. Used for proximity queries (then filter exactly).

### Advantages of S2 over Geohash

| Aspect | Geohash | S2 |
|--------|---------|-----|
| Shape accuracy | Rectangular Mercator cells (distorted at poles) | Equal-area-ish cells on the sphere |
| Locality | Good within a cell, poor at boundaries | Better (Hilbert curve beats Z-order) |
| Polar regions | Severely distorted | Handled correctly (sphere projection) |
| Region covering | Manual neighbor computation | Built-in region covering API |
| Containment query | Prefix match | Bit prefix / range scan |
| Language support | Widely available | C++, Java, Go, Python bindings |
| Complexity | Simple to implement | More complex |

---

## Quadtrees

### Recursive Spatial Subdivision

A quadtree divides 2D space into four equal quadrants recursively. Each node represents a rectangular region; leaf nodes contain points (or a list of points if there are few enough).

```
World [(-180,-90) to (180,90)]
├── NW [(-180,0) to (0,90)]
│   ├── NW_NW
│   ├── NW_NE
│   ├── NW_SW
│   └── NW_SE
├── NE [(0,0) to (180,90)]
├── SW [(-180,-90) to (0,0)]
└── SE [(0,-90) to (180,0)]
```

### Point Insertion

```
insert(point P):
  if current node is a leaf and has room:
    add P to this node's point list
  elif current node is a leaf but full:
    subdivide: create 4 children
    redistribute existing points to children
    insert P into the appropriate child
  else:
    recurse into the child quadrant containing P
```

**Bucket capacity:** Leaf nodes hold up to K points (e.g., K=4). When a leaf overflows, it subdivides.

**Degenerate case:** Many identical or very close points cause deep trees. Cap the maximum depth (e.g., 20 levels) and allow leaf nodes to exceed K at max depth.

### Range Queries

"Find all points within a bounding box [lat1, lon1, lat2, lon2]":

```
query(node, bbox):
  if node.region does not intersect bbox:
    return []   (prune this subtree entirely)
  if node is a leaf:
    return [p for p in node.points if bbox.contains(p)]
  else:
    results = []
    for child in node.children:
      results += query(child, bbox)
    return results
```

**Pruning:** The quadtree's power is that most subtrees can be pruned — if the node's bounding box doesn't intersect the query box, skip the entire subtree.

### Radius Query

For a circle query (center C, radius R):
1. Compute a bounding box around the circle (square of side 2R × 2R centered on C)
2. Use the bounding box query to get candidates
3. Post-filter: keep only points where `haversine(C, point) <= R`

### Dynamic Updates

Quadtrees support dynamic inserts and deletes efficiently:
- **Insert:** O(log N) for balanced trees, O(depth) worst case
- **Delete:** Remove from leaf; if parent has few enough total points, merge children back
- **Update (moving object like a driver):** Delete old position, insert new position — O(log N)

**For Uber-style driver location updates:**
- Drivers update location every 4 seconds
- 1M active drivers × 1 update / 4s = 250K updates/second
- In-memory quadtree can handle this (no disk I/O)
- Shard by geographic region (e.g., one quadtree per city)

### Comparison with Geohash for Uber Dispatch

| Aspect | Geohash | Quadtree |
|--------|---------|----------|
| Storage | String index in DB | In-memory tree |
| Update latency | DB write latency | In-memory, microseconds |
| Query | SQL prefix scan | Pointer traversal |
| Custom boundaries | Not supported | Natural (irregular regions possible) |
| Adaptive density | Fixed cell size at a level | Subdivides only where points are dense |

**Adaptive density is key:** Geohash cells are fixed size — a busy city and a rural area at the same geohash level have the same cell size. Quadtrees subdivide deeply in Manhattan (high driver density) and shallowly in Montana (low density). This results in leaf nodes always containing a manageable number of points regardless of geographic density.

---

## R-Trees

### Spatial Indexing for Polygons and Polylines

Quadtrees work well for points. For complex shapes (restaurant polygon, delivery zone boundary, road segment polyline), R-trees (Rectangle Trees) are the standard.

**Core idea:** Group nearby objects by their minimum bounding rectangles (MBRs). Build a tree where each internal node contains the MBR of all objects in its subtree.

### Structure

```
Root MBR: [entire world]
├── Node MBR A: [eastern USA]
│   ├── Leaf MBR 1: [Massachusetts polygon]
│   ├── Leaf MBR 2: [Connecticut polygon]
│   └── Leaf MBR 3: [Rhode Island polygon]
├── Node MBR B: [western USA]
│   ├── Leaf MBR 4: [California polygon]
│   └── ...
```

**Properties:**
- All leaves at the same depth (balanced)
- Each leaf node contains M to 2M rectangles (entries)
- Each internal node has M to 2M children
- The MBR of a child node is contained within its parent's MBR

### Query Types

**Bounding box query:** "Find all polygons that intersect this rectangle"
- Traverse tree from root
- At each node, check if the node's MBR intersects the query rectangle
- If yes, recurse into children; if no, prune

**Containment query:** "Find all polygons that contain this point"
- Similar traversal
- At leaf nodes, do precise point-in-polygon test

**Nearest neighbor:** "Find the K closest polygons to this point"
- Best-first search using min-distance to each node's MBR as priority
- Priority queue ordered by min-distance to MBR

### Split Strategies (R-tree variants)

When a node overflows (more than 2M entries), it must split. Different strategies:

- **R-tree (Guttman 1984):** Quadratic split algorithm — tries all pairs of entries, picks the pair with the worst overlap as seeds for two groups
- **R*-tree:** More sophisticated insertion that minimizes overlap (reinsertion algorithm). Better query performance at cost of slower insertion
- **R+-tree:** Avoids overlapping MBRs by duplicating objects across nodes. Faster queries, more storage

**PostGIS uses R-trees (GIST index)** for spatial queries.

### R-Tree vs Quadtree

| Aspect | R-Tree | Quadtree |
|--------|--------|----------|
| Object type | Points, lines, polygons | Primarily points |
| Overlapping regions | Supported | Not applicable |
| MBR vs fixed grid | Adaptive MBRs | Fixed grid divisions |
| Balance | Always balanced | May be unbalanced |
| Implementation | DB (PostGIS, SQLite) | In-memory or custom |
| Dynamic updates | Supported | Supported |

---

## Real-World LBS Systems

### Uber Driver Dispatch

**Problem:** Match a rider's request to the nearest available driver in real time.

**Architecture:**
1. **Driver location service:** All active drivers send GPS updates every 4 seconds via WebSocket or UDP. Written to Redis GEO or an in-memory quadtree sharded by city.

2. **Dispatch service:**
   - On ride request, query the driver location service for drivers within R km (start with 1km, expand)
   - Filter by: available status, vehicle type, estimated time of arrival (ETA)
   - Rank by ETA (not just raw distance — accounts for traffic via routing engine)
   - Send offer to top candidate driver, wait up to 10 seconds for acceptance
   - If declined or timeout, send to next candidate

3. **Supply-demand matching:**
   - Surge pricing is triggered when demand/supply ratio in a geohash cell exceeds threshold
   - Cell level 6 (1.2km × 0.6km) is used for hyperlocal supply-demand analysis

**Why Uber uses geohash for surge pricing but potentially quadtree for dispatch:**
- Surge pricing is a batch operation (every minute) — geohash SQL queries work fine
- Dispatch is real-time (sub-second) — in-memory quadtree with faster updates

### Lyft Driver Matching

Similar to Uber, Lyft adds:
- **Driver heading / direction:** Don't match a driver going the wrong way on a one-way street
- **ETA from routing engine:** Use Google Maps / Mapbox API for real ETAs vs. straight-line distance
- **Simultaneous offers (Express Pool):** Multiple drivers offered simultaneously, first to accept gets the ride

### Google Maps

**Spatial data storage:**
- Road network as a graph (nodes = intersections, edges = road segments with attributes)
- Polygons (buildings, parks, bodies of water) stored in PostGIS or custom spatial DB
- Indexed with S2 cells for fast bounding box retrieval

**Routing (Dijkstra/A\* at scale):**
- Hierarchical routing: precompute shortest paths at different granularity levels (city roads → highways → interstate → long-distance highways)
- Contraction hierarchies: "shortcut" edges bypass intermediate nodes for fast long-distance routing
- Real-time traffic incorporated as edge weight modifications

**Map tiles:**
- World is divided into tiles at each zoom level (Mercator projection)
- Z/X/Y tile coordinate system: zoom level Z has 2^Z × 2^Z tiles
- Tiles prerendered and cached in CDN
- Vector tiles (modern): send raw geographic data, render client-side (smooth zoom, custom styling)

### PostGIS

PostgreSQL extension for geographic objects. Essential knowledge for backend engineers working with spatial data.

**Data types:**
- `GEOMETRY`: Planar/Cartesian coordinates (SRID: coordinate reference system)
- `GEOGRAPHY`: Spherical coordinates (lat/lng) — distance calculations account for Earth's curvature

**Spatial functions:**
```sql
-- Find all restaurants within 1km of a point
SELECT name, ST_Distance(location::geography, ST_MakePoint(-122.4, 37.8)::geography) AS dist_m
FROM restaurants
WHERE ST_DWithin(location::geography, ST_MakePoint(-122.4, 37.8)::geography, 1000)
ORDER BY dist_m
LIMIT 20;

-- Find all delivery zones containing a customer's location
SELECT zone_name
FROM delivery_zones
WHERE ST_Contains(boundary, ST_MakePoint(-122.4, 37.8));

-- Count restaurants per neighborhood polygon
SELECT n.name, COUNT(r.id)
FROM neighborhoods n
JOIN restaurants r ON ST_Contains(n.boundary, r.location)
GROUP BY n.name;
```

**Spatial index (GIST):**
```sql
CREATE INDEX idx_restaurants_loc ON restaurants USING GIST(location);
CREATE INDEX idx_zones_boundary ON delivery_zones USING GIST(boundary);
```

GIST (Generalized Search Tree) index in PostGIS uses an R-tree structure for spatial queries.

---

## Comparing Spatial Indexing Approaches

| Approach | Best For | Weakness | Used By |
|----------|----------|----------|---------|
| Geohash | Simple proximity queries, Redis, quick implementation | Edge effects, distortion at poles | Redis GEO, many apps |
| S2 Geometry | Accurate spherical geometry, complex regions, covering | More complex API | Google Maps, Uber, MongoDB |
| Quadtree | In-memory driver tracking, adaptive density | Not ideal for polygons | Uber dispatch (in-memory) |
| R-Tree | Polygon queries, road networks, arbitrary shapes | Complex insertion/split | PostGIS, SQLite, spatial DBs |
| KD-Tree | Static spatial data, nearest neighbor in k dimensions | Not good for dynamic data | Machine learning libraries |

---

## Key Takeaways

1. **Geohash converts 2D to 1D for easy B-tree indexing** — the base32 encoding means any standard database can do proximity queries with a prefix scan. Always query 9 cells (the point's cell + 8 neighbors) to handle edge effects.

2. **S2 uses the Hilbert curve for better locality than geohash's Z-order** — Hilbert curves have no "jumps" and preserve 2D proximity better in the 1D encoding. This matters for query accuracy.

3. **S2's containment is O(1) via 64-bit prefix comparison** — parent cells are literally prefixes of child cells in the 64-bit integer. Containment checks are just bit operations.

4. **Quadtrees' adaptive subdivision is critical for geographically uneven data** — Manhattan has 1000x more drivers per km² than Montana. Fixed-grid approaches (geohash) give tiny cells in rural areas; quadtrees give deep trees in cities and shallow trees in rural areas automatically.

5. **R-Trees are the standard for polygon spatial indexing** (PostGIS, SQLite R*Tree) — for delivery zones, restaurant boundaries, or road polygons, R-trees support efficient point-in-polygon and intersect queries.

6. **Uber's surge pricing and dispatch use different indexing strategies** — surge pricing (batch, per-cell statistics) uses geohash; real-time dispatch uses in-memory structures for sub-millisecond driver lookup.

7. **PostGIS GEOGRAPHY type handles spherical Earth distance automatically** — use GEOMETRY for local/planar coordinate systems, GEOGRAPHY for latitude/longitude to get accurate kilometer distances without manual spherical math.

8. **Redis GEO is geohash under the hood** — `GEOADD` stores in a sorted set with geohash as the score. `GEORADIUS` expands to the covering cells and applies exact distance filtering. Understand this to know when Redis GEO is appropriate vs. a full spatial database.

9. **Region coverings trade precision for cell count** — more cells in the covering = tighter fit to the actual region = fewer false positives in the query. The `max_cells` parameter controls this tradeoff.

10. **For 1M driver updates at 250K/second, in-memory spatial indexing is the only option** — database writes at this rate are impractical. Shard by city, keep spatial index in memory, persist asynchronously for recovery.
