<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Nearest-neighbor (NN) search underlies countless robotics algorithms, but many state spaces are not Euclidean: orientations live on SO or SO and poses on SE or SE, and a Euclidean KD-tree on their raw coordinates returns wrong neighbors. We present a header-only, dependency-free C++ KD-tree library for exact NN search on user-defined product manifolds declared at compile time: the space is composed from base manifolds (R^(n), SO, SO, S^(n); products SE, SE, tori) with a single type alias, and the library synthesizes a metric whose pruning is provably admissible, wrap-aware for circular coordinates and double-cover-aware for unit quaternions. Experiments confirm exactness (recall 1.0 vs an exhaustive scan under the same product metric), where the Euclidean-on-raw shortcut collapses to recall approx 0.5^(m) for m rotation blocks, with up to three orders of magnitude speedup over brute force.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

We further contribute an incremental, self-balancing single-tree index for points under heavy churn (e.g. sliding-window LiDAR maps) or SE trajectories: bounded memory and faster updates than prior work, with an optional asynchronous tail-latency-bounding mode.

<!-- chunk {"id": "body-0004", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

Nearest-neighbor (NN) search is a foundational primitive in mobile robotics: it underlies the data association of point-cloud registration and LiDAR odometry, the nearest-keyframe and loop-closure lookups of SLAM, and the steering queries of sampling-based motion planners. Issued millions of times per second, these queries are almost always answered by a $k$-dimensional (KD) tree, which is frequently the performance bottleneck of the whole system.

<!-- chunk {"id": "body-0005", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

A recurring but under-served need is that many robotics quantities do *not* live in a Euclidean space: a heading is a point on the circle $S^{1}\cong SO$, a 3D orientation an element of $SO$, a rigid-body pose lives on $SE$ or $SE$. The shortest distance between two such elements is a geodesic, and the spaces wrap around (the angles $+\pi$ and $-\pi$ coincide) or double-cover (the unit quaternions $\mathbf{q}$ and $-\mathbf{q}$ denote the same rotation). Feeding their raw coordinates to a Euclidean KD-tree therefore returns *wrong* neighbors: the metric is wrong and, what is worse, the tree's branch-and-bound pruning silently discards true neighbors that lie across a wrap-around seam.

<!-- chunk {"id": "body-0006", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

Adapting KD-trees to such topologies is itself not new: Yershova and LaValle showed that an axis-aligned tree can answer *exact* geodesic NN on products of $\mathbb{R}$, $S^{1}$, and $\mathbb{R}P^{3}$ by making the point-to-region bound topology-aware, and later work refined this for $SO$/$SE$. These results live in planning-specific libraries that hard-code a fixed set of spaces and store topological state per node. Our goal is different: to bring exact manifold NN to a mainstream, general-purpose KD-tree as a *drop-in* capability. The user declares the search space *topology* at compile time, as a product of arbitrary base manifolds, and we synthesize from that declaration a distance functor whose pruning bound is *admissible* for each coordinate's topology, i.e. it never over-estimates the distance from the query to a subtree's region, and therefore never prunes a subtree that could hold a true neighbor (formalized and proved in Lemma 1.

<!-- chunk {"id": "body-0007", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds")). Admissibility is what makes branch-and-bound exact, so the search returns the same neighbors as an exhaustive scan under the same metric. Table I positions this work against the existing NN libraries and methods, including those without a known public reference implementation.

<!-- chunk {"id": "body-0008", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

Euclidean KD-tree / NN libraries pico_tree, libkdtree++ General-metric (manifold as a black box) and approximate VP-tree / cover tree Exact manifold KD-trees TABLE I: Feature comparison of NN libraries and methods (✓ yes, ∼ partial, – no). Non-Eucl. spaces: “any” = arbitrary metric as a black box; “fixed” = a hard-coded factor set chosen at run time (MPNN: ℝ, S1, ℝP3; nigh: ℝn, SO, SO, SE, weighted Cartesian products); “general” = arbitrarily nested compile-time products of base manifolds, adding Sn (n ≥ 2). The proposed library supports the manifold metric in both the static and the incremental single-tree index.

<!-- chunk {"id": "body-0009", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

The contributions of this work are: A *compile-time, composable* product-manifold abstraction for KD-trees: base spaces ($\mathbb{R}^{n}$, $SO$, $SO$, the unit sphere $S^{n}$) and arbitrary products ($SE$, $SE$, $n$-tori, $SO^{k}$, $\mathbb{R}^{3}\times S^{2}$ for oriented points, $\ldots$) declared with a single C++ type alias, generalizing the fixed space sets of prior work.

<!-- chunk {"id": "body-0010", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

A *coordinate-separable* admissible bound (wrap-aware for circular coordinates, double-cover-aware for quaternion blocks) that keeps the manifold tree's node layout and memory *identical* to the ordinary KD-tree, unlike prior schemes that store per-node box projections. It suffices for all linear and circular coordinates ($\mathbb{R}^{n}$, $SO$, $S^{n}$, $SE$, tori) and enables the $O$ per-level update. For quaternion blocks it is too loose, and we reuse MPNN's block-level chordal bound *(not our contribution)*; ours is its *storage-free realization*, reconstructing the block's intervals from the split scalars the tree already stores. Exactness is proved for any weighted product metric with a per-block-monotone combination (Lemma 1.

<!-- chunk {"id": "body-0011", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds")).

<!-- chunk {"id": "body-0012", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

The adapted query algorithms (Sec. IV), including a region-carrying exact search that *reconstructs* child intervals from the stored split values, handling the circle's $\pm\pi$ seam with no extra per-node storage.

<!-- chunk {"id": "body-0013", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

An open-source implementation, an evaluation of exactness and of *when* manifold KD-trees beat brute force, and a loop-closure case study on real trajectories where the common workarounds lose precisely the loop-closure candidates.

<!-- chunk {"id": "body-0014", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

An *incremental self-balancing single-tree index* (Sec. V) for point sets under heavy churn: a from-scratch re-implementation of the published ikd-Tree algorithms with weight-balanced partial rebuilds, box-trim deletion, bounded memory and an optional asynchronous rebalancing thread; its per-subtree boxes also supply the region supersets making it exact on product manifolds under churn.

<!-- chunk {"id": "body-0015", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

Composing metrics across a product is *not* itself new (MPNN and nigh do it); the novelty is in the storage-free bound above, the extra base spaces ($S^{n}$, hence $\mathbb{R}^{3}\times S^{2}$), and in delivering both inside a general-purpose KD-tree. An alternative Bentley--Saxe forest implementation is also provided for comparison, covering Euclidean-only spaces.

<!-- chunk {"id": "body-0016", "role": "body", "section": "KD-tree and NN libraries", "weight": 1.0} -->

The KD-tree and its branch-and-bound search remain the workhorse for low-dimensional exact NN. FLANN popularized *approximate* NN for high-dimensional data, ANN provides exact and $\epsilon$-approximate search with provable bounds, and in robotics libnabo, PCL (a thin layer over FLANN) and Open3D serve point clouds. All operate on Euclidean coordinates. For data that changes over time, the Bentley--Saxe transform makes a static structure insertion-friendly at the cost of querying $O(\log N)$ sub-trees and of unbounded memory under deletion churn, while the ikd-Tree, an incrementally rebalanced single tree with lazy deletion and box-wise trimming, underpins LiDAR-inertial odometry in works such as FAST-LIO2; this work presents a re-implementation of its published design from scratch (Sec. V), including further optimizations, and compares it against the original in Sec. VI-E.

<!-- chunk {"id": "body-0017", "role": "body", "section": "General-metric data structures", "weight": 1.0} -->

VP-trees and cover trees answer exact NN in *any* metric space by treating the metric as a black box, but every pruning test then needs a full metric evaluation, with no coordinate-separable incremental bound; on the low-dimensional spaces of robotics they are typically slower than an axis-aligned KD-tree by orders of magnitude.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Exact NN on manifolds with KD-trees", "weight": 1.0} -->

Adapting axis-aligned KD-trees to the topologies of robotics configuration spaces originates with Yershova and LaValle: their MPNN library builds an ANN-style tree on the raw coordinates and, at query time, uses topology-aware point-to-rectangle distances on Cartesian products of $\mathbb{R}$, $S^{1}$, and $\mathbb{R}P^{3}$ (i.e. $SE$, $SE$, tori, $SO^{k}$), handling the quaternion double cover with the per-node block bound $\min(d(p,R),d(-p,R))$ and proving exact pruning. Ichnowski and Alterovitz later gave an intrinsic $SO$ scheme that partitions $S^{3}$ with four KD-trees over projected quaternion faces, extended to $SE$ and to concurrent search (nigh); both ship as planning-specific libraries that hard-code their space sets and store per-node topological state.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Exact NN on manifolds with KD-trees", "weight": 1.0} -->

Exact manifold KD-tree NN and the composition of per-factor metrics over a product are both established, and the block-level quaternion bound we use is due to. Three deltas remain: (i) that bound is applied with *no* per-node storage, reconstructing the block's intervals from the split scalars the tree already keeps; (ii) the factor set is open and resolved at compile time, adding $S^{n}$ ($n\geq 2$) and products containing it, $n$-tori and $SO^{k}$; (iii) it ships in a general-purpose dependency-free KD-tree and an incremental index, not a planning-specific library. Sampling-based planners provide the motivating use cases for non-Euclidean nearest-neighbor queries.

<!-- chunk {"id": "body-0020", "role": "body", "section": "III-A Construction", "weight": 1.0} -->

$N$ points in $\mathbb{R}^{D}$ are indexed by a permutation array and the tree is built top-down, splitting each node by an axis-aligned plane (an in-place partition of that array) until a leaf holds at most maxLeafSize points. The split dimension is the one of largest spread; the cut is the midpoint of the node's box along it, clamped so neither child is empty. An interior node stores only the split dimension and two scalars divLow, divHigh, the two edges of the empty slab separating the children; no per-node bounding box is kept, only the root box. These suffice both to bound the distance to a pruned subtree and, as Sec. IV shows, to *reconstruct* the per-coordinate node regions exact manifold search requires.

<!-- chunk {"id": "body-0021", "role": "body", "section": "III-B Query with incremental distance bound", "weight": 1.0} -->

A $k$-NN query is a branch-and-bound descent. At an interior node with split dimension $c$ it visits the near child first, and the far child only if a lower bound $B$ on the squared distance from the query $v$ to that child's region is below the pruning threshold $\tau$ (the $k$-th smallest squared distance so far). $B$ is maintained *incrementally*: the search keeps each dimension's contribution to the distance from $v$ to the current region (initialized from the root box) and $B$ is their running sum, so entering the far child updates only the split dimension's term, $B\leftarrow B+g_{c}-\rho_{c}$, in $O$ rather than recomputing a $D$-dimensional distance.

<!-- chunk {"id": "body-0022", "role": "body", "section": "III-B Query with incremental distance bound", "weight": 1.0} -->

Correctness rests on $g_{c}$ being an *admissible* lower bound of the distance from $v$ to the far region along $c$; in Euclidean space it is simply $(v_{c}-s_{c})^{2}$, the squared gap to the split value $s_{c}$. Generalizing this single quantity to non-Euclidean topologies is the core contribution of this work.

<!-- chunk {"id": "body-0023", "role": "body", "section": "EXACT NN ON PRODUCT MANIFOLDS", "weight": 1.0} -->

The user declares the search-space topology *at compile time* as a product manifold $M=M_{1}\times\cdots\times M_{b}$ of base spaces ($\mathbb{R}^{n}$, $SO$, $SO$ as unit quaternions, the sphere $S^{n}$; products yield $SE$, $SE$, the $n$-torus, $SO^{2}$, $\mathbb{R}^{3}\times S^{2}$), and we synthesize a distance functor making the tree of Sec. III honor that metric while keeping the search *exact*. The declaration is flattened at compile time into a table mapping each scalar coordinate to its topology tag, Linear, Circular, or Quaternion; this table is the only thing the metric and the search consult, and it costs no run-time storage. Angles are assumed normalized to $[-\pi,\pi]$.

<!-- chunk {"id": "body-0024", "role": "body", "section": "EXACT NN ON PRODUCT MANIFOLDS", "weight": 1.0} -->

Unit-norm quaternions are assumed wherever a chordal distance is read back as a rotation angle; the bounds and the proof below never use the norm, so a uniformly scaled block (Sec. VI-D) is equally valid.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-A Product metric", "weight": 1.0} -->

For unit $p,q$ it satisfies the elementary identity $\min(\lVert p-q\rVert^{2},\lVert p+q\rVert^{2})=2-2|\langle p,q\rangle|=4\sin^{2}(\theta/4)$ with $\theta=2\arccos|\langle p,q\rangle|$ the geodesic angle, so it is a strictly increasing function of $\theta$ on $[0,\pi]$ and induces the same nearest-neighbor ranking; it is the standard quaternion chordal metric, the quaternion form of the chordal rotation distance, while the $\min$ accounts for the antipodal double cover $q\sim-q$. Being the ambient Euclidean metric of $\mathbb{R}^{4}$ restricted to $S^{3}$, it keeps axis-aligned splits and per-coordinate interval bounds valid: the sphere constraint is never used in the bound, which only makes it conservative (a true lower bound), never inadmissible.

<!-- chunk {"id": "body-0026", "role": "body", "section": "IV-A Product metric", "weight": 1.0} -->

This is what lets a *linear* KD-tree serve $SO$ exactly. This is also why we index quaternions rather than rotation matrices: the matrix chordal distance $\lVert R_{1}-R_{2}\rVert_{F}=2\sqrt{2}\sin(\theta/2)$ is a fixed monotone function of the quaternion one, so both induce the *same* ranking, but a matrix tree would spread a $3$-dimensional manifold over $9$ axes instead of $4$, weakening every axis-aligned bound. Callers holding matrices convert once, in $O$.

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-A Product metric", "weight": 1.0} -->

The unit sphere $S^{n}$ (3D directions for $n=2$) follows the same embedding: unit vectors with chordal distance $\lVert p-q\rVert^{2}=4\sin^{2}(\theta/2)$, monotone in the geodesic angle $\theta$ and *literally* the ambient $\mathbb{R}^{n+1}$ metric, so $S^{n}$ coordinates reduce to Linear ones with no new bound and, unlike $SO=\mathbb{R}P^{3}$, no double cover. Only $S^{1}=SO$ is handled *intrinsically* (one wrapped angle), since it alone admits a global separable chart.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B Exact pruning via an admissible coordinate bound", "weight": 1.0} -->

A subtree whose region is the axis-aligned box $R=\prod_{i}I_{i}$ ($I_{i}=[\ell_{i},h_{i}]$) is pruned when an incrementally maintained lower bound on the distance from the query to $R$ exceeds the current $k$-th best distance. Correctness thus reduces to supplying, per coordinate, an *admissible* (never over-estimating) lower bound of its distance contribution. We define where, for a circular coordinate, $\delta(v,I_{i})=0$ if $v\in I_{i}$ and otherwise the smaller of the two *wrapped* distances from $v$ to the endpoints $\ell_{i},h_{i}$; and for a quaternion coordinate $b^{+}_{i},b^{-}_{i}$ are the linear bounds of $v$ and $-v$ against $I_{i}$.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B Exact pruning via an admissible coordinate bound", "weight": 1.0} -->

The whole region bound is the running sum $\sum_{i}g_{i}$, updated one coordinate at a time exactly as in the Euclidean case.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

Three building blocks of Sec. III change: the leaf distance, the per-coordinate bound, and the descent.

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

The *leaf distance* walks the topology table and accumulates each coordinate's contribution, processing a quaternion block jointly so the antipodal cover is exact rather than coordinate-wise. The *bound* $g_{i}$ implements per topology (pointToIntervalDist in Algorithm ).

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

The *descent* needs one change specific to the circle: one cut value does not suffice, since a far child wrapping across $\pm\pi$ can be closer than its near edge suggests, so the Euclidean single-edge bound over-prunes (Fig. 1). The adapted search carries the running per-coordinate region down the recursion, splitting it at the node's slab, and evaluates $g_{i}$ against the *full* child interval; near/far choice and far bound both use $g_{i}$, so the descent is uniform across topologies. For linear coordinates the full-interval bound equals the Euclidean single-edge value, so the only added cost is an $O$ save/restore per level, incurred solely by manifold metrics. Since the root box is a real interval and every split yields real sub-intervals, each carried interval is a *non-wrapping* arc, licensing the containment test.

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

MPNN *stores* the box per node; we *reconstruct* it from the split values, and the same region supplies each quaternion block's four intervals for the tight bound of Sec. IV-B. [⬇](data:text/plain;base64,IGZ1bmN0aW9uOiBtZlNlYXJjaCgpCiBpbnB1dDogbm9kZSwgcXVlcnkgdiwgbWluZGlzdCwgZGlzdHNbXSwgcmVnaW9uW10KIGJlZ2luCiAgIGlmIChub2RlIGlzIGxlYWYpCiAgICAgZm9yZWFjaCBwIGluIG5vZGU6IGFkZFJlc3VsdChwLCBkaXN0KHYscCkpCiAgICAgcmV0dXJuCiAgIGVuZAogICBjICRcZ2V0cyQgbm9kZS5kaXZEaW0gOyB2YWwgJFxnZXRzJCB2W2NdIDsgY3VyICRcZ2V0cyQgcmVnaW9uW2NdCiAgICMgQ2hpbGQgaW50ZXJ2YWxzLCByZWJ1aWx0IGZyb20gdGhlIHNwbGl0IHNjYWxhcnM6CiAgIGxvICRcZ2V0cyQgW2N1ci5sbywgZGl2TG93XSA7IGhpICRcZ2V0cyQgW2RpdkhpZ2gsIGN1ci5oaV0KICAgZExvICRcZ2V0cyQgcG9pbnRUb0ludGVydmFsRGlzdCh2YWwsIGxvLCB0b3BvW2NdKQogICBkSGkgJFxnZXRzJCBwb2ludFRvSW50ZXJ2YWxEaXN0KHZhbCwgaGksIHRvcG9bY10pCiAgIGlmIChkTG88PWRIaSkgbmVhcixmYXIsblIsZlIgJFxnZXRzJCBsZWZ0LHJpZ2h0LGxvLGhpCiAgIGVsc2UgICAgICAgICAgbmVhcixmYXIsblIsZlIgJFxnZXRzJCByaWdodCxsZWZ0LGhpLGxvCiAgIGVuZAogICByZWdpb25bY10gJFxnZXRzJCBuUgogICBtZlNlYXJjaChuZWFyLCB2LCBtaW5kaXN0LCBkaXN0cywgcmVnaW9uKQogICBjdXRkICRcZ2V0cyQgcG9pbnRUb0ludGVydmFsRGlzdCh2YWwsIGZSLCB0b3BvW2NdKQogICBtaW5kaXN0ICRcZ2V0cyQgbWluZGlzdCArIGN1dGQgLSBkaXN0c1tjXQogICBzYXZlICRcZ2V0cyQgZGlzdHNbY10KICAgZGlzdHNbY10gJFxnZXRzJCBjdXRkIDsgcmVnaW9uW2NdICRcZ2V0cyQgZlIKICAgIyBHYXRlIG9ubHkgKEVxLiAzKTogdGlnaHRlbiB0aGUgcXVhdGVybmlvbiBibG9ja3MuCiAgIGdhdGUgJFxnZXRzJCBtaW5kaXN0CiAgIGZvcmVhY2ggcXVhdGVybmlvbiBibG9jayBCOgogICAgIGdhdGUgJCt7PX0kIGJsb2NrQm91bmQodixyZWdpb24sQikgJC0kICRcc3VtX3tpIFxpbiBCfSRkaXN0c1tpXQogICBpZiAoZ2F0ZSA8PSB3b3JzdERpc3QpCiAgICAgbWZTZWFyY2goZmFyLCB2LCBtaW5kaXN0LCBkaXN0cywgcmVnaW9uKQogICBkaXN0c1tjXSAkXGdldHMkIHNhdmUgOyAgcmVnaW9uW2NdICRcZ2V0cyQgY3VyCiBlbmQ=){download=""} input: node, query v, mindist, dists, region foreach p in node: addResult(p, dist(v,p)) c \$\\gets\$ node.divDim; val \$\\gets\$ v\[c\]; cur \$\\gets\$ region\[c\] \# Child intervals, rebuilt from the split scalars: lo \$\\gets\$ \[cur.lo, divLow\]; hi \$\\gets\$ \[divHigh,

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

cur.hi\] dLo \$\\gets\$ pointToIntervalDist(val, lo, topo\[c\]) dHi \$\\gets\$ pointToIntervalDist(val, hi, topo\[c\]) if (dLo\<=dHi) near,far,nR,fR \$\\gets\$ left,right,lo,hi else near,far,nR,fR \$\\gets\$ right,left,hi,lo mfSearch(near, v, mindist, dists, region) cutd \$\\gets\$ pointToIntervalDist(val, fR, topo\[c\]) mindist \$\\gets\$ mindist + cutd - dists\[c\] save \$\\gets\$ dists\[c\] dists\[c\] \$\\gets\$ cutd; region\[c\] \$\\gets\$ fR \# Gate only (Eq. 3): tighten the quaternion blocks.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

gate \$\\gets\$ mindist foreach quaternion block B: gate \$+{=}\$ blockBound(v,region,B) \$-\$ \$\\sum_{i \\in B}\$dists\[i\] mfSearch(far, v, mindist, dists, region) dists\[c\] \$\\gets\$ save; region\[c\] \$\\gets\$ cur Fig. 1: Why a Euclidean KD-tree mis-prunes on non-Euclidean spaces. (a) On SO the query and its true nearest neighbor lie a short geodesic arc apart across the ±π seam but at opposite ends of the split coordinate, so the Euclidean point-to-cut bound prunes the far child, whereas the wrap-aware bound measures the wrapped distance and explores it.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-C Algorithms adapted to non-Euclidean groups", "weight": 1.0} -->

(b) A quaternion block, on a cross-section of S3: the node box RB covers the arc its subtree occupies and is far from v but close to the antipode −v, the same rotation, so pruning on d(v, RB) alone would discard it. The bound is the smaller of the two ambient point-to-box distances, GB = min (d2(v, RB), d2(−v, RB)), reflecting the query, never the box; it is admissible because every p ∈ RB has d2(v, p) ≥ d2(v, RB) and d2(−v, p) ≥ d2(−v, RB). Products follow blockwise, and for Sn (n ≥ 2), its chordal metric is the ambient one.

<!-- chunk {"id": "body-0037", "role": "body", "section": "INCREMENTAL SELF-BALANCING INDEX", "weight": 1.0} -->

Real-time LiDAR mapping needs a KD-tree over a point set that changes every frame: insert the new scan, delete what leaves the window, query heavily in between. Rebuilding the static tree each frame scales with the whole map, and the Bentley--Saxe forest multiplies query cost by the number of sub-trees and never reclaims deleted points. Following the design pioneered by the ikd-Tree, the incremental index keeps a *single* self-balancing tree with one point per node, augmented with subtree size, tombstone count and a subtree AABB. Inserts attach in amortized $O(\log N)$; deletes are lazy tombstones; the AABB lets removeOutsideBox drop whole subtrees in $O$ as the window slides. Balance comes from weight-balanced (BB\[$\alpha$\]) *partial rebuilds*, triggered on the insertion unwind or when a subtree's tombstone fraction exceeds a threshold; rebuilds reclaim tombstoned nodes through a pooled allocator with a free-list, bounding steady-state memory under churn.

<!-- chunk {"id": "body-0038", "role": "body", "section": "INCREMENTAL SELF-BALANCING INDEX", "weight": 1.0} -->

The core is synchronous; an optional wrapper offloads large near-root rebuilds to a background thread, bounding the update-latency tail at the price of temporarily less-balanced queries and roughly twice the memory (as in ikd-Tree). Exactness under asynchrony needs no locking on the query path, since the background thread never mutates the queried tree: a rebuild snapshots the live indices and builds a *separate* tree off-thread, while each foreground insertion or deletion is applied to the current tree *and* appended to an operation log, which the foreground replays onto the fresh tree before swapping it. Queries thus always see one complete index whose subtree AABBs are supersets of their contents, the sole precondition of Lemma 1.

<!-- chunk {"id": "body-0039", "role": "body", "section": "INCREMENTAL SELF-BALANCING INDEX", "weight": 1.0} -->

‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds"); a partially built tree is unreachable, so exactness holds for every interleaving, not merely the tested ones, at the cost of two trees during a rebuild.

<!-- chunk {"id": "body-0040", "role": "body", "section": "INCREMENTAL SELF-BALANCING INDEX", "weight": 1.0} -->

The bound of Sec. IV-B carries over at no extra cost: each per-subtree AABB already maintained is exactly the raw-coordinate region $R$ Lemma 1. ‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds") requires. Evaluating against each child's box, in place of the Euclidean cut distance, makes the incremental index exact on the product manifolds of Sec. IV too, under churn and background rebuilds, enabling growing $SE$ keyframe databases (loop-closure retrieval, RRT^∗^).

<!-- chunk {"id": "body-0041", "role": "body", "section": "EXPERIMENTAL RESULTS", "weight": 1.0} -->

The evaluation covers Euclidean performance (Sec. VI-A); exactness where the Euclidean shortcut fails (Sec. VI-B); comparison with prior exact-manifold libraries (Sec. VI-C); loop-closure retrieval on real $SE$ trajectories (Sec. VI-D); and updates under sliding-window churn (Sec. VI-E).

<!-- chunk {"id": "body-0042", "role": "body", "section": "EXPERIMENTAL RESULTS", "weight": 1.0} -->

*Setup.* AMD Ryzen 7 2700X (8C/16T, 3.7 GHz), 48 GB RAM, Ubuntu 24.04, GCC 13.3, -O3 -march=native. Timings are single-threaded except where a method's background thread is named (thread counts are then stated); every index uses maximum point count per leaf node of $10$; each time is a mean over $2000$ queries after warm-up, ${<}3\%$ spread over $5$ repetitions. Data: KITTI, MulRan; baselines (pico_tree, FLANN, libnabo, PCL, HNSW, MPNN, nigh, ikd-Tree) pinned to the commits listed in the benchmark repository,

<!-- chunk {"id": "body-0043", "role": "body", "section": "VI-A Euclidean baseline and library comparison", "weight": 1.0} -->

We first confirm the library is a competitive, drop-in Euclidean KD-tree, benchmarking build and exact $1$-NN query on KITTI Velodyne scans against seven widely used C++ implementations (FLANN plain and randomized, PCL, libnabo, pico_tree, libkdtree++, brute force).

<!-- chunk {"id": "body-0044", "role": "body", "section": "VI-A Euclidean baseline and library comparison", "weight": 1.0} -->

On 3D LiDAR data the index builds and queries on par with the fastest across four orders of magnitude of $N$: at $N=2\times 10^{6}$ it answers exact queries in $1.17\,\mu$s (pico_tree $1.08$, FLANN $1.18$) and builds in $0.22$ s (pico_tree $0.19$ s) versus $3.6$ ms per brute-force query, while header-only and dependency-free. pico_tree's small build edge reflects its lighter box-midpoint split versus the proposed spread-based axis choice, a build-time-versus-split-tightness trade-off.

<!-- chunk {"id": "body-0045", "role": "body", "section": "VI-A Euclidean baseline and library comparison", "weight": 1.0} -->

The high-dimensional regime inverts this: at $d=128$ every exact KD-tree, ours included ($1.9$ ms/query), approaches brute force ($7.3$ ms) and only approximate methods stay fast ($46$--$169\,\mu$s at recall $\approx 0.99$), so exact KD-trees suit low-dimensional state spaces, not descriptor matching.

<!-- chunk {"id": "body-0046", "role": "body", "section": "VI-B Exact nearest neighbors on non-Euclidean spaces", "weight": 1.0} -->

We validate the index on $SO$, $S^{2}$, $SO$, $SE$ and $SO^{2}$, with uniformly random data and queries (angles, unit vectors/quaternions, translations in a $\pm 10$ box). Quaternions are drawn uniformly on $S^{3}$ and stored with *random* (uncanonicalized) signs, the worst case for the double cover. The ground truth is an exhaustive search using the same product metric, whose rotational factor is chordal (Sec. IV); for the pure-rotation spaces this ordering coincides with the geodesic one; $k=1$ throughout.

<!-- chunk {"id": "body-0047", "role": "body", "section": "VI-B Exact nearest neighbors on non-Euclidean spaces", "weight": 1.0} -->

*Correctness.* For every space and size up to $N=10^{6}$ the index returns distances identical to brute force (recall $=1.0$, machine precision), confirming Lemma 1. ‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds"). Feeding the same raw coordinates to a Euclidean KD-tree (the common workaround) is *not* exact: recall collapses as $\approx 0.5^{m}$ in the number $m$ of quaternion blocks ($0.50$ for $SO$, $0.49$ for $SE$, $0.26$ for $SO^{2}$), the signature of the double cover $q\sim-q$ that handles and a Euclidean metric ignores. For $SO$, naive recall rounds to $1.0$ only because at $N=10^{6}$ few queries have their true neighbor across the $\pm\pi$ seam.

<!-- chunk {"id": "body-0048", "role": "body", "section": "VI-B Exact nearest neighbors on non-Euclidean spaces", "weight": 1.0} -->

Restricting queries to a band around $\pm\pi$ of ten times the mean nearest-neighbor gap exposes it: the naive tree drops to recall $0.97$, $0.99$ and $0.88$ at $N{=}10^{3},10^{5},10^{6}$, while ours stays at $1.00$. The failure is not rare but *localized*, which is why it survives uniform-query averages yet concentrates where revisits happen (Sec. VI-D).

<!-- chunk {"id": "body-0049", "role": "body", "section": "VI-B Exact nearest neighbors on non-Euclidean spaces", "weight": 1.0} -->

*Sign convention.* The naive baseline is strongly sign-dependent: on $SO$ at $N{=}10^{5}$ its recall is $0.49$ with random signs but $0.99$ with canonicalized ($q_{w}\geq 0$) ones, canonicalization moving the seam to $q_{w}{=}0$ rather than removing it. Ours is insensitive in correctness and cost: recall $1.00$ and $16.9$/$17.9$/$17.6\,\mu$s under random, canonicalized and sign-continuous conventions (${<}6\%$ spread).

<!-- chunk {"id": "body-0050", "role": "body", "section": "VI-B Exact nearest neighbors on non-Euclidean spaces", "weight": 1.0} -->

*Efficiency.* Table II reports the $N=10^{6}$ point; the ordering is stable across $N\in[10^{3},10^{6}]$. On the spaces dominating robotics practice the tree is far faster than exhaustive search, up to $\sim\!10^{3}\times$ for $SO$ and $\sim\!55\times$ for $SE$, where the translation block prunes strongly. Pure rotation is hardest (the double cover doubles the branching), but the block-level bound keeps it clear of brute force: $\sim\!28\times$ for $SO$, $\sim\!9\times$ for $SO^{2}$, where the looser per-coordinate bound was near or below parity. This is the false-positive cost of the separable form: on rotation-heavy spaces it inflates query time ${\sim}30\times$ ($SO$ at $N{=}10^{5}$: $450\,\mu$s vs $15\,\mu$s with ).

<!-- chunk {"id": "body-0051", "role": "body", "section": "VI-B Exact nearest neighbors on non-Euclidean spaces", "weight": 1.0} -->

Without a quaternion block the separable bound already gives the speedups above, and the correction is compiled out. The unit sphere $S^{2}$ prunes like a $3$D cloud ($\sim\!500\times$): its chordal metric *is* ambient $\mathbb{R}^{3}$ distance, so the naive shortcut is exact there too.

<!-- chunk {"id": "body-0052", "role": "body", "section": "VI-C Comparison with prior exact-manifold libraries", "weight": 1.0} -->

The relevant baselines are the existing exact-manifold KD-tree libraries. We compare against MPNN and nigh, the maintained successor of the Ichnowski-Alterovitz $SE$ tree, on $SO$ and $SE$ for $N\in[10^{3},3\times 10^{5}]$, $k=1$ (Fig. 2, Table III).

<!-- chunk {"id": "body-0053", "role": "body", "section": "VI-C Comparison with prior exact-manifold libraries", "weight": 1.0} -->

*$SO$ is metric-neutral:* geodesic angle, chordal distance and the quaternion dot product are all strictly monotone in the rotation angle, so all three libraries induce the same ordering and cross-validate against one geodesic ground truth; every method attains recall $1.0$ at every $N$. nigh's intrinsic partition of $S^{3}$ is fastest on pure rotation ($2$--$3\,\mu$s, near flat). With the block-level bound the present tree prunes in the same regime: ${\sim}3\times$ faster than MPNN ($15$ vs $45\,\mu$s at $N{=}10^{5}$) and within $6$--$9\times$ of nigh ($29$ vs $3.3\,\mu$s at $N{=}3\times 10^{5}$), where the per-coordinate bound trailed by over an order of magnitude ($\sim\!450\,\mu$s).

<!-- chunk {"id": "body-0054", "role": "body", "section": "VI-C Comparison with prior exact-manifold libraries", "weight": 1.0} -->

*On $SE$ the two libraries do not optimize the same objective.* Ours minimizes the squared chordal-product metric of, $\lVert\Delta t\rVert^{2}+w_{R}^{2}d^{2}_{\mathrm{chordal}}$; nigh's SE3Space is a Cartesian space whose distance is the *unsquared sum* of its factors, $\lVert\Delta t\rVert+\theta$, with $\theta$ the geodesic rotation angle. Neither is a monotone function of the other: on uniform data the two select the same neighbor in only $0.53$--$0.58$ of queries ($N{=}10^{3}$--$10^{5}$). Each is exact for its own metric (recall $1.00$ against a per-metric ground truth, Table III), so this row compares two exact solvers of two *different* problems on an identical workload, and we draw no ranking conclusion from it.

<!-- chunk {"id": "body-0055", "role": "body", "section": "VI-C Comparison with prior exact-manifold libraries", "weight": 1.0} -->

With that caveat, ours answers those queries in $4.2\,\mu$s vs nigh's $9.5\,\mu$s at $N{=}10^{5}$ ($16.1$ vs $17.1\,\mu$s at $3\times 10^{5}$) and builds ${\sim}2\times$ faster.

<!-- chunk {"id": "body-0056", "role": "body", "section": "VI-C Comparison with prior exact-manifold libraries", "weight": 1.0} -->

Fig. 2: Head-to-head vs. prior exact-manifold NN libraries (single thread, k = 1). All methods are exact for their own metric. On pure SO, where all three share one ground truth, nigh’s intrinsic bound is fastest, but the proposed block-level bound now beats MPNN and stays within a small factor of nigh. The SE panel compares two exact solvers of different product metrics (see Table III) on the same workload, so it reports cost, not ranking quality.

<!-- chunk {"id": "body-0057", "role": "body", "section": "VI-D Application: loop-closure candidate retrieval", "weight": 1.0} -->

We next evaluate a task where $SE$ NN is critical: loop-closure candidate retrieval over SLAM keyframes, using ground-truth trajectories with revisits from KITTI and MulRan ( decimated to a keyframe every $1$ m). For each keyframe we retrieve the $k=8$ nearest outside a $100$-frame temporal exclusion window, under $d^{2}=\lVert\Delta t\rVert^{2}+w_{R}^{2}d^{2}_{\mathrm{chordal}}(q)$. The rotation weight $w_{R}$ (meters per unit chordal distance) favors same-heading candidates and is applied by scaling the quaternion coordinates. This is exactly the weighted metric of: scaling a quaternion block by $w_{R}$ multiplies its chordal contribution by $w_{R}^{2}$ and commutes with the antipodal map, so Lemma 1.

<!-- chunk {"id": "body-0058", "role": "body", "section": "VI-D Application: loop-closure candidate retrieval", "weight": 1.0} -->

‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds") applies unchanged (generalization (i) of its proof). The scaled block leaves the unit sphere, which is immaterial: unit norm is needed only to read a chordal value back as an angle. Ground truth is an exhaustive scan with the same metric and exclusion. We compare against two workarounds common in practice: (i) a *naive* Euclidean KD-tree on the raw 7-D coordinates, with quaternions either canonicalized ($q_{w}\geq 0$, as published) or sign-continuous (as produced by integrating odometry); and (ii) a 3-D translation-only tree fetching $32$ candidates and re-ranking by the full pose metric.

<!-- chunk {"id": "body-0059", "role": "body", "section": "VI-D Application: loop-closure candidate retrieval", "weight": 1.0} -->

The manifold index returns the exact candidate set on every sequence, weight and $k$, at $1.1$--$3.6\,\mu$s per query, $3$--$25\times$ faster than exhaustive scan and only marginally slower than the (incorrect) naive tree: *exactness costs essentially nothing*. Both workarounds lose candidates. The naive tree falls to $0.44$ (sign-continuous) and $0.92$--$0.99$ (canonicalized; canonicalization merely moves the seam), with errors concentrated on revisited streets ($25\%$ of KITTI 00 and $65\%$ of queries get a wrong candidate set, Fig. 3). The translation-only re-rank has no exactness guarantee and degrades as orientation matters ($0.71$ recall at $w_{R}{=}50$ on KITTI 08).

<!-- chunk {"id": "body-0060", "role": "body", "section": "VI-D Application: loop-closure candidate retrieval", "weight": 1.0} -->

Fig. 3: Loop-closure retrieval, KITTI 00 top-down: markers are keyframes whose candidate set from the naive (sign-continuous) tree is wrong (wR = 15). The failures concentrate on the revisited streets, i.e. exactly where loop closures are found. Only the proposed index is exact, at every wR (Table IV).

<!-- chunk {"id": "body-0061", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

Finally we evaluate the incremental index on a sliding-window LiDAR-mapping workload: KITTI scans accumulate into a world map trimmed each frame to a cube around the sensor (removeOutsideBox), interleaved with $k$-NN query batches, measuring update and query latency and stored vs. live points against per-frame static rebuild, the Bentley--Saxe forest and the original ikd-Tree. Parameters: $80$ frames of KITTI seq-00, a $120$ m keep cube advancing $1.5$ m/frame, $300$ queries/frame at $k{=}5$, $(\alpha_{\mathrm{bal}},\alpha_{\mathrm{del}})=(0.85,0.5)$.

<!-- chunk {"id": "body-0062", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

ikd-Tree spawns its rebuild thread unconditionally in its constructor (not switchable off), so it is measured *with* parallel rebuilding, using the FAST-LIO2 defaults $(\delta_{\mathrm{del}},\alpha,\ell_{\mathrm{box}})=(0.5,0.7,0.2)$. The proposed *synchronous* index thus uses strictly fewer threads than its baseline (one, no helper); the asynchronous variant uses two. Fig. 4 reports results on a $4.8$ M-point persistent map ($\sim$$122$ k points/scan).

<!-- chunk {"id": "body-0063", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

The synchronous tree achieves the best median update among bounded-memory exact methods ($93$ ms; ikd-Tree $261$ ms, per-frame rebuild $605$ ms) at single-tree query speed ($7.3\,\mu$s vs. the forest's $17.5\,\mu$s); its weakness is the update tail (p95 $830$ ms, the near-root rebuild), closed by the asynchronous variant (p95 $110$ ms), which beats ikd-Tree on median, tail and query at once. Memory stays bounded ($1.3\times$ live points, $241$ B per live point vs ikd-Tree's $380$), whereas the forest grows with *total* inserts ($2\times$ and rising).

<!-- chunk {"id": "body-0064", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

*Ablation.* Disabling one element at a time attributes this cleanly. Box-wise deletion is what makes the update fast: without it, trimming must test every live point and the median rises from $93$ ms to $12.0$ s ($129\times$). Partial rebuilds instead *cost* update latency and buy the rest: without them the median is unchanged ($95$ ms) and the tail even shortens (p95 $125$ ms), but queries slow $2.4\times$ ($5.0$ vs $2.1$ ms) and memory grows to $295$ B/point. The pooled free-list is latency-neutral ($94$ ms) but worth $4.2\times$ in footprint ($1005$ vs $241$ B/point). The asynchronous variant supplies essentially all the tail gain ($7.5\times$) at $1.9\times$ memory.

<!-- chunk {"id": "body-0065", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

Since ikd-Tree also trims box-wise, its remaining $2.8\times$ median gap is a constant factor, not an algorithmic one: the ${\sim}122$ k insertions per frame dominate, and we attribute it mostly to smaller, pool-allocated nodes ($241$ vs $380$ B/point, hence fewer cache misses per descent) and a lock-free synchronous update path, though these were not ablated individually across the two code bases.

<!-- chunk {"id": "body-0066", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

*Incremental *and* manifold.* The two compose, as in RRT/RRT^∗^ over a configuration tree growing by thousands of poses. On an $SE$ RRT^∗^ run ($2\times 10^{4}$ nodes, all structures grown over one identical node sequence) the index answers every nearest and near-set query and insertion in $0.19$ s against $20.3$ s for rebuilding a static tree each step ($\sim\!108\times$), both exact, while a Euclidean tree on raw $(x,y,\theta)$ returns a non-nearest node for $5.7\%$ of queries. nigh, which also inserts incrementally here, finishes in $0.11$ s ($1.7\times$ faster than ours) under its own Cartesian metric $\lVert\Delta t\rVert+|\Delta\theta|$, which agrees with on only $0.83$ of these queries; each is exact for its own metric.

<!-- chunk {"id": "body-0067", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

On this insert-only workload a planner-specialized structure is faster; our deletion and box trimming under churn are never exercised here.

<!-- chunk {"id": "body-0068", "role": "body", "section": "VI-E Incremental index vs. ikd-Tree", "weight": 1.0} -->

Fig. 4: Incremental index vs. alternatives on the sliding-window KITTI workload (4.8 M-point map, k = 5; single thread except the async variant’s background rebuild and ikd-Tree’s, which is always on). Top: CDF of per-frame update latency (steady state). Bottom: physically stored points; the synchronous tree stays within 1.3× the live set, while the Bentley–Saxe forest never reclaims trimmed points.

<!-- chunk {"id": "body-0069", "role": "body", "section": "CONCLUSIONS", "weight": 1.0} -->

We presented a header-only, dependency-free KD-tree library performing *exact* NN search on user-defined product manifolds declared at compile time. The base library is already a de-facto building block in open-source robotics (e.g. SLAM Toolbox ); the extension lets the same deployed tree serve queries on a group: pose/orientation retrieval, orientation-aware place recognition, and nearest-configuration planning. Exactness is w.r.t. the product metric, whose rotational factor is chordal; for a single rotation or sphere factor that ordering is the geodesic one. The key enabler is an admissible point-to-interval lower bound (Lemma 1.

<!-- chunk {"id": "body-0070", "role": "body", "section": "CONCLUSIONS", "weight": 1.0} -->

‣ IV-B Exact pruning via an admissible coordinate bound ‣ IV EXACT NN ON PRODUCT MANIFOLDS ‣ nanoflann: A Header-Only KD-Tree Library for Exact Nearest-Neighbor Search on Compile-Time Product Manifolds")), wrap-aware for circular coordinates and double-cover-aware for quaternion blocks (tightened by the block-level chordal bound of, applied here at no extra storage), so pruning stays valid on $SO$, $SO$, $S^{n}$, $SE$, $SE$, tori and their products, in both single-tree indices. Experiments confirm exactness where the common Euclidean workaround is provably wrong, large speedups on the spaces most relevant to robotics, and that on real trajectories the workarounds lose precisely the loop closures the queries exist to find. Unlike prior planning-specific trees, the abstraction is compile-time composable, admits base spaces they do not ($S^{n}$, hence $\mathbb{R}^{3}\times S^{2}$), and adds no per-node storage.

<!-- chunk {"id": "body-0071", "role": "body", "section": "CONCLUSIONS", "weight": 1.0} -->

The release also adds an incremental self-balancing index for sliding-window LiDAR maps that beats the ikd-Tree on update latency at single-tree query speed and bounded memory, accepting the same manifold metrics under churn.
