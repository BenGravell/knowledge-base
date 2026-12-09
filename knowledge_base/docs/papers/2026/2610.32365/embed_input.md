<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Graphs of Trajectory Bundles for Nonlinear Motion Planning

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

We present the Graphs of Trajectory Bundles (GTB) method for motion planning of systems with nonlinear and black-box dynamics, combining sampling-based motion planning with trajectory optimization and graph search. Based on a graph-of-convex-sets decomposition of the workspace, GTB iteratively constructs a graph of trajectory bundles that captures the local dynamics of the system at any vertex. By solving a shortest-path problem on this graph, we find maximally dynamically feasible iterates that satisfy the system's dynamics in the limit and any constraints such as collision avoidance or additional safety or specification constraints by construction of the underlying graph. As a result, GTB can handle highly nonlinear, unstable, and even black-box dynamics with complex collision and specification constraints, making it a powerful tool for motion planning of complex systems.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

We are interested in solving the general motion planning problem of the form | | $\displaystyle\min_{x,u}$ | $\displaystyle\sum_{k=0}^{N}J(x_{k},u_{k})$ | | \(1\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle x_{k+1}=f(x_{k},u_{k})$ | | | | | | $\displaystyle x_{k}\in\mathcal{W}_{free}$ | | | | | | $\displaystyle u_{k}\in\mathcal{U},\quad x\in\mathcal{C},$ | | | where $\mathcal{W}_{free}$ denotes a (non-convex) collision-free set, $\mathcal{U}$ is a convex actuation set, and $\mathcal{C}$ is an additional constraint set that, e.g., encodes final state, safety constraints, or logic specifications.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

The system's dynamics, $f(x_{k},u_{k}):\mathcal{X}\times\mathcal{U}\to\mathcal{X}$, are assumed continuous but otherwise permitted to be nonlinear or *black-box*: required to only be available as a forward map (a numerical integrator, a physics engine, or a learned model) as Jacobians may be unavailable, unreliable, or non-smooth.\The nonconvexities from 1) collision avoidance constraints and 2) nonlinear or black-box dynamics make this problem especially difficult to solve. The first challenge can be reasoned over efficiently by considering collision-avoidance as traversal over a graph of convex, collision-free sets, which has been shown to yield globally optimal solutions for differentially flat systems. While this method is not applicable for systems that are differentially flat with actuation constraints, general nonlinear, or black-box since the dynamic constraints are not convex, its decision-making over sequences of sets via convex optimization is still extremely powerful.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

We build upon this idea to reason about the second challenge by collecting sampled trajectories into *bundles* and constructing a *graph of trajectory bundles* over which we can reason about the dynamics in a convex manner via interpolation over the sampled trajectories. This sampling- and optimization-based approach iteratively refines the trajectory by resampling around the current solution, yielding solutions that satisfy collision-avoidance and specification constraints by construction, and dynamic feasibility in the limit of full algorithm convergence.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Concretely, we formulate Eq. 1 as a *graph of trajectory bundles* through which we iteratively seek the path of minimal accumulated dynamic infeasibility, i.e., the shortest path in dynamics space from start to goal, while iteratively resampling and refining the dynamics approximation.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: The Graph of Trajectory Bundle (GTB) method poses the motion planning problem as a shortest path problem in dynamics space. On each vertex of a graph of convex sets (shaded blue), states are sampled (shaded red) and transported through the dynamics f(x, u) to form a bundle (shaded green), themselves being convex sets. At each iteration, GTB finds the interpolators of the sequence of bundles. (b) a high-dimensional underwater robot through a 3D maze with iterations of GTB taking different paths.

<!-- chunk {"id": "body-0008", "role": "body", "section": "I-A Contributions", "weight": 1.0} -->

This work makes the following specific contributions: Graphs of Trajectory Bundles: We propose a novel formulation of the problem in Eq. 1 as a graph-planning problem over sampled trajectory bundles.

<!-- chunk {"id": "body-0009", "role": "body", "section": "I-A Contributions", "weight": 1.0} -->

Sequential Convex Solution Approach: We solve the Graphs-of-Trajectory-Bundles problem with a sequential convex programming approach on a graph of sampled trajectories.

<!-- chunk {"id": "body-0010", "role": "body", "section": "I-B Related Work", "weight": 1.0} -->

The problem in Eq. 1 is incredibly general and has been studied extensively in many shapes and forms. Arguably its most fundamental challenge relates to nonconvexities, making it difficult to find optimal or even feasible solutions.

<!-- chunk {"id": "body-0011", "role": "body", "section": "I-B Related Work", "weight": 1.0} -->

Popular approaches that maintain a global perspective over the solution space include graph-based planning methods such as Probabilistic Roadmaps (PRM) or A\*. These methods search for a path over a graph of feasible states. By constructing vertices of feasible states and edges of feasible transitions, these methods can find globally optimal solutions, limited by the resolution of the graph. Recently, the Graph of Convex Sets (GCS) method has been proposed to solve Eq. 1 for differentially flat dynamics. GCS generalizes discrete graph search to problems where vertices and edges can be convex sets and convex costs, respectively. Extensions have been proposed to enable non-convex constraints of Bézier trajectory optimization and piecewise affine approximations of nonlinear edge costs, hybrid contact modes for manipulation, and forward search for contact-implicit decision-making. Yet none tackle explicit nonlinear or black-box dynamics.

<!-- chunk {"id": "body-0012", "role": "body", "section": "I-B Related Work", "weight": 1.0} -->

Trajectory optimization methods, such as nonlinear programming and sequential convex programming, have been widely used to find locally optimal solutions to Eq. 1. These methods rely on gradient-based optimization of a differentiable model; they are sensitive to initial conditions, may converge to local minima, and do not apply when $f$ is non-smooth or available only through simulation.

<!-- chunk {"id": "body-0013", "role": "body", "section": "I-B Related Work", "weight": 1.0} -->

Derivative-free optimization and sampling-based trajectory optimization can optimize trajectories without requiring gradient information or explicit dynamics. The most popular example in robotics is likely Model Predictive Path Integral control (MPPI). These methods naturally deal with nonlinear dynamics and, with advances in simulators and parallelization, can scale to high-dimensional problems and multi-modal reasoning. Single-shooting methods are, however, unsuitable for long-horizon planning and cannot deal with explicit state constraints. Additionally, for planning in complex geometry, the *tail-wagging-the-dog* problem can lead to infeasible solutions. The Trajectory Bundle Method (TBM) generalizes MPPI by using a sequence of sample trajectories, referred to as trajectory bundles. This allows constraint satisfaction at every knot point, making it suitable for long-horizon problems with more complex constraints. However, it is still a local method, requiring a good initial guess to converge to local minima.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-A Graphs of Convex Sets", "weight": 1.0} -->

Graph of Convex Sets (GCS) generalizes the shortest-path problem by constraining vertices to convex sets and defining convex costs between them. Let $\mathcal{G}=(\mathcal{V},\mathcal{E})$ be a directed graph in which every vertex $v\in\mathcal{V}$ is equipped with a compact convex set $\mathcal{X}_{v}$ and a variable $x_{v}\in\mathcal{X}_{v}$, and every edge $e=(v,v^{\prime})\in\mathcal{E}$ a convex cost $\ell_{e}(x_{v},x_{v^{\prime}})$.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-A Graphs of Convex Sets", "weight": 1.0} -->

Fixing $x_{v}$ makes a standard shortest path problem with a known Linear Programming (LP) formulation, while fixing the path $p$ makes it a convex program in $x_{v}$.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-A Graphs of Convex Sets", "weight": 1.0} -->

The bilinear product $\phi_{e}\,\ell_{e}(x_{u},x_{v})$ can be written in a relaxed convex form via a binary relaxation, $\phi_{e}\in$, and a perspective transformation. We refer to for details. The GCS formulation is, empirically, a tight relaxation meaning that can be solved efficiently via a single second-order cone program (SOCP).

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-A Graphs of Convex Sets", "weight": 1.0} -->

GCS is applied to motion planning by letting $\mathcal{G}$ be a coverage of the collision-free space with convex regions $\mathcal{Q}_{k}$, one per vertex, and letting $\mathcal{X}_{v}$ hold the control points of a Bézier curve constrained to $\mathcal{Q}_{k}$. This requires the trajectory to be an affine function of the vertex variables: the curve is planned in a differentially flat output and dynamic feasibility is assumed to follow from flatness. This assumption means that nonlinear or black-box dynamics of are excluded; moreover, even for a flat model, actuation limits and state-dependent couplings can leave the planned flat-output path infeasible for the real system.

<!-- chunk {"id": "body-0018", "role": "body", "section": "II-B Function approximation by interpolation", "weight": 1.0} -->

To enable (sequential) convex motion planning on the aforementioned nonlinear and black-box systems requires a convex approximation of the dynamics and constraint functions. An affine approximation can be obtained by Taylor expansion, but requires Jacobians, which may be expensive, unreliable, or unavailable. An alternative is derivative-free approximation by interpolating sampled function values. Following the notation, a weight vector in the simplex $\alpha\in\Delta^{M_{s}}=\{\alpha\in\mathbb{R}^{M_{s}}_{\geq 0},\ \mathbf{1}^{\top}\alpha=1\}$ can interpolate over $M_{s}$ samples of a function $p:\mathbb{R}^{n_{y}}\to\mathbb{R}^{n_{p}}$.

<!-- chunk {"id": "body-0019", "role": "body", "section": "II-B Function approximation by interpolation", "weight": 1.0} -->

For any $p$, we can form an affine approximation around $\bar{y}$ by drawing samples around $\bar{y}$ and placing it in a data matrix where the affine approximation follows This derivative-free approximation is exact at every sample and an affine approximation in between.

<!-- chunk {"id": "body-0020", "role": "body", "section": "II-C The Trajectory Bundle Method", "weight": 1.0} -->

The Trajectory Bundle Method (TBM) applies this construction to trajectory optimization. The trajectory is discretized at $N$ *knots*, $i=0,\ldots,N-1$. Suppose we draw $M_{s}$ state-control samples $(x_{i}^{(m)},u_{i}^{(m)})$ at every knot $i$.

<!-- chunk {"id": "body-0021", "role": "body", "section": "II-C The Trajectory Bundle Method", "weight": 1.0} -->

$\bigl(W_{x}^{(i)},W_{f}^{(i)}\bigr)$ is a *bundle* at knot $i$: a sampled, local approximation of the dynamics (the green-red pair in Fig. 1; formed per region and knot in Fig. 2c).

<!-- chunk {"id": "body-0022", "role": "body", "section": "II-C The Trajectory Bundle Method", "weight": 1.0} -->

If the weight vector $\alpha_{i}$ is shared by all data matrices of knot $i$, trajectory optimization can be approximated by the convex program where $\mu\in\mathbb{R}_{>0}$ is a penalty weight. This is a convex problem and an affine approximation of the original problem and returns a trajectory that minimizes the dynamics residual, $\|s_{i}\|_{1}$, and constraint violation, $\|w_{i}\|_{1}$, while minimizing the cost. Solving Eq. 5, resampling around the new trajectory and re-solving gives a derivative-free SCP method that converges to a local minimum of the original problem.

<!-- chunk {"id": "body-0023", "role": "body", "section": "II-C The Trajectory Bundle Method", "weight": 1.0} -->

Fig. 2: The workspace graph of convex sets (a) and one iteration of the Graphs of Trajectory Bundles (GTB) algorithm (b,c,d). In (b) we perturb the current vertex solution x̄i, k (red samples) and project onto the region 𝒬k (blue) to form the projected bundle Ŵx(i, k). In (c) each projected sample is rolled through the dynamics to form the forward bundle Wf(i, k) (green); the two together are the bundle 𝒲i, k at vertex (i, k) of $\hat{\mathcal{G}}_{\sigma}$. The vertex variables are the weights αi, k, chosen in (d) to minimize dynamic infeasibility (red lines) along a path (black curves) from Source to Target.

<!-- chunk {"id": "body-0024", "role": "body", "section": "The Graphs of Trajectory Bundles Algorithm", "weight": 1.0} -->

We solve with a sequential, sampling-based scheme that we call the *Graphs of Trajectory Bundles* (GTB) method, summarized in Algorithm 1 and depicted in Fig. 2. We start with a *workspace* graph of convex sets, $\mathcal{G}$, whose vertices are feasible convex regions at each time knot. On this *workspace* graph, we construct, iteratively, a graph of sampled dynamics which, for each vertex in $\mathcal{G}$, approximate the dynamics with an implicit trust region. In other words, each vertex in $\mathcal{G}$ is replaced by a *projected bundle*: the convex hull of samples projected onto that region and propagated through the dynamics (Section IV). GTB therefore solves a sampled, inner approximation of the workspace GCS that considers the dynamics and is refined over the iterations of the algorithm via a contracting process. Each iteration $i$ executes four steps: Sample & project --- perturb the current per-vertex solution at every knot and every region and project the samples onto that region, Fig. 2b.

<!-- chunk {"id": "body-0025", "role": "body", "section": "The Graphs of Trajectory Bundles Algorithm", "weight": 1.0} -->

Build bundles --- propagate every sample through the dynamics to obtain forward states, durations and cost residuals, Fig. 2c, 5.

<!-- chunk {"id": "body-0026", "role": "body", "section": "The Graphs of Trajectory Bundles Algorithm", "weight": 1.0} -->

GTB region selection & trajectory --- solve a Graph of Convex Sets problem whose vertices are projected bundles, finding a shortest path with respect to *dynamic infeasibility* by interpolating between the samples in each bundle, Fig. 2d, 6.

<!-- chunk {"id": "body-0027", "role": "body", "section": "The Graphs of Trajectory Bundles Algorithm", "weight": 1.0} -->

Fractional flow updates --- update the vertex solutions for subsequent iterations and compute edge- and vertex probabilities for graph cutting, 8.

<!-- chunk {"id": "body-0028", "role": "body", "section": "The Graphs of Trajectory Bundles Algorithm", "weight": 1.0} -->

1: workspace graph 𝒢, source xs, target xt 2: Initialize sampling scale σ 3: Set initial vertex solutions (x̄i, k, ūi, k) 5: Build projected bundles on each vertex, 𝒲i, k 6: Construct sampled graph $\hat{\mathcal{G}}_{\sigma}$, solve relaxation 7: Obtain vertex probabilities from (ϕe, αe), ∀e ∈ ℰ 8: Overwrite vertex solutions (x̄i, k, ūi, k) and σ 9: until dynamic infeasibility ≤ tol 10: return path p and trajectory (x, u) rounded from ϕ Algorithm 1 Graphs of Trajectory Bundles (GTB) The sample scaling is annealed across iterations, so that the bundles contract around the persistent vertex solutions; this annealing improves the local estimates of the dynamics and drives the relaxation towards tightness.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Trajectory Bundles as sets in a graph", "weight": 1.0} -->

We now describe the *workspace* graph and the sampled inner approximation used in GTB.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-A Directed Acyclic Graph of Convex Sets", "weight": 1.0} -->

Let $\{\mathcal{Q}_{k}\}_{k=1}^{K}$ be connected convex regions that sufficiently covers $\mathcal{W}_{\text{free}}$. We build a layered Directed Acyclic Graph (DAG) $\mathcal{G}=(\mathcal{V},\mathcal{E})$ with i.e. one *layer* per knot $i$ and one vertex per region $k$ within each layer, plus a source $s$ and a target $t$. Edges only connect consecutive layers, where $j\cap k\neq\emptyset$ denotes intersection of region $j$ and $k$, permitting self-transitions ($j=k$).

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-A Directed Acyclic Graph of Convex Sets", "weight": 1.0} -->

The source connects to the source regions $\mathcal{S}_{s}=\{k:x_{s}\in\mathcal{Q}_{k}\}$ at layer $0$ and the target regions $\mathcal{S}_{t}=\{k:x_{t}\in\mathcal{Q}_{k}\}$ at layer $N{-}1$ connect to the target, so that any $s\!\to\!t$ trace is a valid region sequence $(k_{0},\dots,k_{N-1})$ from source to target. In GTB, the graph topology is fixed but the convex sets themselves can change; each iteration creates new bundles, providing a new (improved) approximation of the dynamics.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-B Vertex solutions", "weight": 1.0} -->

We let every core vertex $(i,k)$ in $\mathcal{G}$ carry a persistent *vertex solution* $(\bar{x}_{i,k},\bar{u}_{i,k})$ (Fig. 2b): the state and control the planner currently expects at knot $i$ *if* the trajectory passes through region $k$. At the first iteration there is no trajectory information, so they are initialized to the center of $\mathcal{Q}_{k}$ and $\mathcal{U}$. Every later iteration overwrites $(\bar{x}_{i,k},\bar{u}_{i,k})$ with the flow-weighted bundle point $(\hat{W}_{x}^{(i,k)}\alpha_{i,k},\,\hat{W}_{u}^{(i,k)}\alpha_{i,k})$ (Section V).

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-B Vertex solutions", "weight": 1.0} -->

It is around these vertex solutions that the sampling procedure creates a sampled inner approximation of $\mathcal{G}$, creating a new graph $\hat{\mathcal{G}}_{\sigma}$ whose vertices are the projected bundles.

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-C Bundle Construction", "weight": 1.0} -->

At each vertex $(i,k)$ we draw $M_{s}$ perturbation samples around the vertex solution, and analogously sample controls $u_{i,k}^{(m)}$ around $\bar{u}_{i,k}$. Here, $\mathcal{S}(\sigma)$ denotes a perturbation scheme with scale $\sigma$. This includes, e.g., isotropic Gaussian sampling $\mathcal{S}(\sigma)=\mathcal{N}(0,\sigma^{2}I)$, uniform sampling on the hypercube $\mathcal{S}(\sigma)=\mathcal{U}([-\sigma,\sigma]^{n_{x}})$, or deterministic (pointwise) perturbations on a grid of radius $\sigma$.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-C Bundle Construction", "weight": 1.0} -->

These samples are then projected onto the corresponding convex set, creating projected bundles (Fig. 2b); Because each $\hat{x}_{i,k}^{(m)}\in\mathcal{Q}_{k}$ by construction, the bundle requires *no* additional region-membership constraints downstream (Section IV).

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-C Bundle Construction", "weight": 1.0} -->

Each projected state/control sample $(\hat{x}_{i,k}^{(m)},\hat{u}_{i,k}^{(m)})$ is propagated through the dynamics with duration $t_{i,k}^{(m)}$ (via e.g. integrating known dynamics or inferring a simulator or black-box dynamics model). This leads to a forward state $f_{i,k}^{(m)}=f(\hat{x}_{i,k}^{(m)},\hat{u}_{i,k}^{(m)},t_{i,k}^{(m)})$, all of which are collected into a forward bundle and a duration bundle. together with residual bundles. Bundles now live at vertices $(i,k)$ of the graph rather than at knots as.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-C Bundle Construction", "weight": 1.0} -->

Collision avoidance at knot $i{+}1$ is guaranteed by the projected bundle $\hat{W}_{x}^{(i+1,k)}$, not by $W_{f}^{(i,k)}$. The vertex bundles represent the local, sampled approximation of $f(x,u)$ at $(i,k)$ around which the convex subproblem is built.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-D A Graph of Trajectory Bundles", "weight": 1.0} -->

The workspace graph $\mathcal{G}$ of Section IV-A is a graph of convex sets in the classical sense: each vertex carries a convex region $\mathcal{Q}_{k}$. Solving a GCS over those regions directly would require a representation of the nonlinear dynamics valid over all of $\mathcal{Q}_{k}$, which we do not have. Instead we solve a GCS over the *projected bundles*.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-D A Graph of Trajectory Bundles", "weight": 1.0} -->

First, we stack the projected state, control, duration, cost,and forward state of every sample into a *lifted generator* $g_{i,k}^{(m)}\in\mathbb{R}^{2n_{x}+n_{u}+2}$, We then define a V-polytope from these lifted generators with vertices $V_{i,k}=\bigl[g_{i,k}^{}\ \cdots\ g_{i,k}^{(M_{s})}\bigr]$ yielding $\mathcal{W}_{i,k}$ which is the convex hull of *lifted generators* in which any interior point is implicitly a convex combination of the generators, i.e. a weight vector $\alpha_{i,k}\in\Delta^{M_{s}-1}$ exists implicitly, Although $f$ is nonlinear, each generator $g_{i,k}^{(m)}$ is fixed data so $V_{i,k}\alpha_{i,k}$ is

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-D A Graph of Trajectory Bundles", "weight": 1.0} -->

The nonlinearity is absorbed at sampling time, leaving the vertex set, and every edge cost built from it, convex. This convex set represents an inner, sampled, approximation of the dynamics in $\mathcal{Q}_{k}$ at step $i$. A weight vector $\alpha_{i,k}$ fixes a state $x$, control input $u$, propagation $f$, duration $t$, and cost $r$ through the bundle matrices,. To construct the iteration's graph, we replace each region $\mathcal{Q}_{k}$ at knot $i$ by its projected bundle $\mathcal{W}_{i,k}$, keeping the edge set $\mathcal{E}$ of Section IV-A unchanged: $\hat{\mathcal{G}}_{\sigma}=(\mathcal{W}_{(i,k)},\mathcal{E})$.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-D A Graph of Trajectory Bundles", "weight": 1.0} -->

Recall that $\mathcal{E}$ contains only forward, single-step edges between consecutive time layers, and only between regions that overlap ($j\cap k\neq\emptyset$); an edge is thus a candidate one-step transition from region $j$ at knot $i$ to a spatially adjacent region $k$ at knot $i{+}1$.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-D A Graph of Trajectory Bundles", "weight": 1.0} -->

Fig. 3: Iterations of GTB for a path planning problem for a car model navigating around an obstacle, showing the projected bundles (shaded red) and forward bundles (shaded green) of the highest-probability path. Early iterations explore modes via the coarse approximation of the dynamics while later iterations focus on refining the trajectory (d) shows the final trajectory and a comparison to (dynamically infeasible) results of GCS initializing an NLP solver, which gets stuck on the shortest-path local minima and the Trajectory Bundle Method which gets stuck on the local minima of the initial guess.

<!-- chunk {"id": "body-0043", "role": "body", "section": "The GTB Relaxation", "weight": 1.0} -->

We now describe how GTB formulates iterative shortest path problems in dynamics space via $\hat{\mathcal{G}}_{\sigma}$ and how, analogously to, it can be relaxed to a convex program. We then show that the iterative nature of GTB, which contracts the bundles around the vertex solutions, drives the relaxation towards tightness.

<!-- chunk {"id": "body-0044", "role": "body", "section": "V-A The dynamic-infeasibility edge cost", "weight": 1.0} -->

For an interior edge $e=\bigl((i,j)\!\to\!(i{+}1,k)\bigr)\in\mathcal{E}_{\text{int}}$ we assign the convex *consensus* (dynamic-infeasibility) cost between the forward block of the source vertex and the state block of the destination vertex, The boundary edges carry the matching endpoint costs | | $\displaystyle\ell_{s\to(0,k)}$ | $\displaystyle=\bigl\|\hat{W}_{x}^{(0,k)}\alpha_{0,k}-x_{s}\bigr\|,$ | | \(10\) | | | $\displaystyle\ell_{(N-1,k)\to t}$ | $\displaystyle=\bigl\|\hat{W}_{x}^{(N-1,k)}\alpha_{N-1,k}-x_{t}\bigr\|.$ | | | A valid trace

<!-- chunk {"id": "body-0045", "role": "body", "section": "V-A The dynamic-infeasibility edge cost", "weight": 1.0} -->

of the graph is then a sequence of regions from $x_{s}$ to $x_{t}$ whose accumulated cost -- is small: the final state reaches the target and, at every layer, the one-step image of the chosen point in $\mathcal{W}_{i,j}$ coincides with the chosen point in the next vertex $\mathcal{W}_{i+1,k}$ (minimal dynamic infeasibility).

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-A The dynamic-infeasibility edge cost", "weight": 1.0} -->

This is a shortest-path problem in *dynamics space* as opposed to a shortest path, e.g., Euclidean space. The "length" of a path is therefore not how far the system traveled (as in GCS) but how badly a sequence of interpolators fail to create a dynamically feasible trajectory.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-B A GTB shortest-path iteration", "weight": 1.0} -->

Collecting the convex vertex sets and the dynamic-infeasibility edge costs -- into a single shortest path problem over $\hat{\mathcal{G}}_{\sigma}$, Rather than an abstract path variable $p\in\mathcal{P}$, the region sequence is now a *flow encoding*: a binary edge flow $\phi_{e}$ held on the $s$--$t$ path polytope by the flow-conservation and degree constraints of. Here $h_{e}(\alpha_{i,j})$ is an additional running cost, e.g. $W_{r}^{(i,j)}\alpha_{i,j}$, and $\bigl\|\alpha_{i,j}\bigr\|$ is a regularization term as $M_{s}>n_{x}$; $(\mu,\nu)\geq 0,(\mu,\nu)\ll 1$ are small weights.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-B A GTB shortest-path iteration", "weight": 1.0} -->

A solution to selects both the flow (a region sequence) and the interpolators $\alpha_{i,k}$ along it, shown schematically in Fig. 2c. We solve its perspective-form relaxation, relaxing $\phi_{e}\in\{0,1\}$ to $\phi_{e}\in$ and rewriting each bilinear $\phi_{e}\,\ell_{e}$ through the perspective transform.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Norms", "weight": 1.0} -->

Different norms can be used. The $\ell_{2}$ and $\ell_{2}^{2}$ norms are originally presented in GCS. The $\ell_{1}$ norm, used in TBM, is also a valid choice and promotes sparsity. Additionally its perspective relaxation is a (larger) LP rather than an SOCP. We note in Section VI that the $\ell_{2}$ norm is most robust for iterative GTB solves, while the $\ell_{1}$ norm is more sensitive to the initial bundle sampling and can lead to suboptimal paths.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-C Fractional Flow Solutions", "weight": 1.0} -->

The relaxed solution provides, for every vertex carrying flow, the points $\bar{x}_{i,k}=\hat{W}_{x}^{(i,k)}\alpha_{i,k}$ and $\bar{u}_{i,k}=\hat{W}_{u}^{(i,k)}\alpha_{i,k}$ (the new vertex solution of Section IV-B), shown in Fig. 2d.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-C Fractional Flow Solutions", "weight": 1.0} -->

Convex relaxations of GCS shortest-path problems are often *tight*: the optimal flow $\phi$ is integral and traces a single $s\!\to\!t$ path. The relaxation of is not, particularly in early iterations, where bundles are wide, sets overlap, and no single region sequence dominates. This is not a failure mode that should be rounded away: the fractional flow is a convex combination of integral flows so returns a *weighted* set of candidate paths with a vertex solution for each region along those paths.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Resampling live vertices", "weight": 1.0} -->

Any vertex solution $(\bar{x}_{i,k},\bar{u}_{i,k})$ on an edge with $\phi_{e}>0$ is a candidate for the next iterate, and we therefore resample around this solution to create the next bundle $\mathcal{W}_{i,k}$. This is the powerful aspect of GTB where, rather than committing to a single path, the fractional flow and GCS construction keeps track of a graph of possible paths. Fig. 3 shows how early iterations explore different paths while later iterations focus on refining the selected path.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Marginals over regions", "weight": 1.0} -->

The magnitudes of the fractional flow admit a probabilistic interpretation. For every edge flow $\phi_{e}\in$, satisfying flow conservation, the edge flow is a probability mass over transitions, The marginal probability that a path then visits region $k$ at layer $i$ is obtained from the incoming flow and by flow conservation, $\sum_{k}p_{i,k}=1$ at every layer $i$. We accumulate these marginals over iterations in order to disregard vertices that are consistently unlikely, lowering the computational complexity of subsequent iterations.

<!-- chunk {"id": "body-0054", "role": "body", "section": "V-D Tightness, Guarantees, and Limitations", "weight": 1.0} -->

A critical point for a convex relaxation, which is solved as in Eq. 11 for every GTB iteration, is its tightness or integrality gap $\Delta$, measuring the degree to which the optimal value of the GCS relaxation, $p_{CP}$, matches the original (non-convex) problem of the binary GCS formulation, $p_{IP}$, for a specific GTB iteration. While we cannot prove convergence of GTB, we can show that the relaxation is tight in the limit: $\Delta(\sigma)=p_{IP}(\sigma)-p_{CP}(\sigma)=0$ as $\sigma\rightarrow 0$.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Remark 1", "weight": 1.0} -->

The converse of Proposition 1. ‣ V-D Tightness, Guarantees, and Limitations ‣ V The GTB Relaxation ‣ Graphs of Trajectory Bundles for Nonlinear Motion Planning") explains the behavior and the power of GTB solving sequential sampled GCS subproblems. In early iterations, the interpolators show a convex combination of paths as a suitable candidate of the overall solution. Rather than treating this as a failure, GTB interprets it probabilistically, keeping track of promising solution candidates and updating vertex solutions accordingly.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Remark 2 (Guarantees and limitations)", "weight": 1.0} -->

GTB inherits the guarantees of sequentially convex methods. Each iteration solves an inner, sampled approximation of, so the method reaches at best a local minimum; we *cannot* certify global optimality, tightness of the relaxation at a given $\sigma>0$, or that the dynamic-infeasibility cost vanishes as $\sigma\to 0$. What GTB adds over standard SCP and TBM is a global perspective (the fractional flow keeps several region sequences alive rather than committing to one linearization point) and support for black-box $f$. GTB also removes sensitivity to the initial *trajectory* guess, but a weaker dependence on the convex decomposition $\{\mathcal{Q}_{k}\}$ remains.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Graph cutting", "weight": 1.0} -->

The marginals -- are used to accumulate evidence: every edge $e$ carries a persistent probability $P_{e}$ which is updated after each solve by a log-odds increment of that iteration's marginal. A region transition has to be *persistently* unused before its probability falls below a threshold $\delta$ and it is dropped from the next relaxation. Since the number of variables and cones in scales with $|\mathcal{E}_{\text{int}}|$, this progressively shrinks the conic program as the run converges, without altering the formulation on the edges that remain.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Annealing the bundle scale", "weight": 1.0} -->

The bundle scale (and hence the trust region) is annealed via an *exploration* and *exploitation* phase. First, the bundles are wide enough to explore several region sequences in parallel, and the fractional flow is used to refine the vertex solutions of all live vertices. When the rounded path settles, the bundles are re-bloated to a trust region wide enough to allow the continuous refinement to still move the trajectory, and then contracted again to polish the solution.

<!-- chunk {"id": "body-0059", "role": "body", "section": "Annealing the bundle scale", "weight": 1.0} -->

Fig. 4: Comparisons of GTB against the Trajectory Bundle Method and the GCS solve with an NLP refinement. On top the physical trajectories and early iterations of the GTB algorithm highlighting the different paths that are considered. On the bottom the tolerance as a function of the wall clock time. Dotted vertical lines denote the average computation time. The orange and purple x-axis denote the different scales to highlight that GTB converges approximately equally rapid to infeasible solutions, but converges to lower tolerances afterwards. While GTB almost always finds feasible solutions, both TBM and GCS+NLP often fail and are stuck in local minima.

<!-- chunk {"id": "body-0060", "role": "body", "section": "Results", "weight": 1.0} -->

We demonstrate GTB on motion planning problems for systems with nonlinear or black-box dynamics, satisfying complex collision- and specification constraints. For all scenarios we sample with a Gaussian distribution and report average results over 20 random seeds. We solve all scenarios on a desktop with an AMD Ryzen 7 9800X3D CPU and 64 Gb of RAM.\We compare GTB solved with Mosek against the Trajectory Bundle Method (TBM) solved with Clarabel and using GCS as an initial guess for a nonlinear trajectory problem (GCS+NLP) solved with Mosek and IPOPT sequentially. In the TBM benchmark, we use the same $\sigma$-annealing and sampling scheme and run the same number of iterations. Collision avoidance is enforced via a penalty term in the cost function which is satisfied if any bundle is in at least one convex region. For GCS+NLP, the GCS solution is used as an initial guess for a nonlinear solver which enforces collision avoidance for the set that GCS allocated to the segment.

<!-- chunk {"id": "body-0061", "role": "body", "section": "Results", "weight": 1.0} -->

The car and drone models are analytic so that GCS+NLP can be compared against; for the MuJoCo cartpole, which GTB and TBM treat as black-box, GCS+NLP is handed an analytic model. Details on the scenarios are shown in Table I.

<!-- chunk {"id": "body-0062", "role": "body", "section": "Results", "weight": 1.0} -->

As both GTB and TBM are iterative sampling-based methods, neither are guaranteed to find a feasible solution and there are always seeds and scenarios where optimal solutions can be found. The results highlight that GTB is able to, much more reliably, find feasible solutions on a variety of graph-based motion planning problems, while TBM and GCS+NLP often get stuck in local minima.

<!-- chunk {"id": "body-0063", "role": "body", "section": "VI-A Car through a maze", "weight": 1.0} -->

We consider the bicycle model with Ackermann steering, which is a common model for car-like vehicles where heading change is coupled to the forward velocity with $x=[x,y,v,\theta,\delta]^{T}\in\mathcal{W}_{free}$ and $u=[u_{a},u_{\delta}]^{T}\in\mathcal{U}$. The dynamics are given by The bicycle model is differentially flat in the position $(x,y)$, so a GCS planner can trace a geometric path through the maze. That path, however, ignores input bounds $\mathcal{U}$ on $(u_{a},u_{\delta})$. The GTB method in the corridor scenario is shown in Fig. 3 and Fig. 4a showing the evolution of the trajectory bundle over iterations and the tolerance over wall-clock time. Fig. 4b shows the car through a more complicated maze, substantiating the capability of GTB yet highlighting the additional computation time required to iteratively solve the GCS subproblems.

<!-- chunk {"id": "body-0064", "role": "body", "section": "VI-A Car through a maze", "weight": 1.0} -->

GTB finds feasible solutions, satisfying the dynamics, input, and the collision constraints in 20 and 18 out of 20 seeds respectively. For both scenarios, TBM and GCS+NLP fail to find dynamically feasible solutions. The initial guess (straight-line interpolation) or the shortest path formulation respectively bring the system to an infeasible local minimum.

<!-- chunk {"id": "body-0065", "role": "body", "section": "VI-B Planar drone through a thin gap", "weight": 1.0} -->

We consider a planar drone with $x=[x,y,\dot{x},\dot{y},\theta,\omega]^{T}\in\mathcal{W}_{free}$ and $u=[u_{1},u_{2}]^{T}\in\mathcal{U}$ being the thrusts of the two propellors. The dynamics are given by The drone needs a non-zero orientation, $\theta$, to travel horizontally. The considered scenario has two gaps: a narrow one where collisions can only be avoided if the orientation is severly limited, and a thick one where the drone can orient itself more freely. GTB reasons over all possible sequences of regions to find one which permits a dynamically feasible trajectory, finding a path through a sequence of convex sets that permits the required orientation in 19 out of 20 seeds. The results are shown in Fig. 4c where GTB finds a feasible solution, satisfying the dynamics and the collision constraints, while both TBM and GCS+NLP fail to find feasible solutions and are again stuck in local (shortest-path) minima.

<!-- chunk {"id": "body-0066", "role": "body", "section": "VI-C Simulated Cartpole with Temporal Logic", "weight": 1.0} -->

While GTB permits state-space decomposition to solve maze-like scenarios, we can also use the DAG structure to encode temporal logic specifications, as. As the GTB method permits explicit constraints via set-containment, it goes beyond single-shooting methods such as MPPI, encoding temporal logic specifications by construction. This makes it possible for unstable nonlinear systems to satisfy temporal logic specifications, which is not possible with TBM or GCS+NLP. We consider a cartpole defined in Mujoco that, from a downward position, has to satisfy the Linear Temporal Logic (LTL) specification $\phi$, encoding that we either visit *top left* or *top right* after which we visit both *down left* and *down right*; and finally end upright in the middle. Fig. 4d shows the GTB method finds a feasible solution, satisfying the dynamics and the temporal logic specification explicitly via the product graph of this unstable black-box system. In contrast, TBM and GCS+NLP fail to consistently find feasible solutions. While the GCS+NLP method finds a satisfying solution for the specification, but the shortest path formulation limits segments to infeasible transitions when swing-up needs to be considered.

<!-- chunk {"id": "body-0067", "role": "body", "section": "VI-C Simulated Cartpole with Temporal Logic", "weight": 1.0} -->

The average computation time is 250 seconds.

<!-- chunk {"id": "body-0068", "role": "body", "section": "VI-D Autonomous Underwater Vehicle", "weight": 1.0} -->

We finally show how GTB can also be applied to more complex and learned dynamics models. The SAM Autonomous Underwater Vehicle (AUV) is a torpedo-like robot often modelled via Fossen's model. A challenge for this model is an accurate representation of the damping matrix, which models complex hydrodynamic effects. We learn this damping matrix via a physics-informed neural network (PINN), inspired, modelling the damping matrix $D$ as $L^{T}L$ where $L$ is a 2 layer, 64 neuron model. The state of the AUV is the position, orientation, and linear/angular velocities, plus two internal states for the pitch and depth actuation; $N_{x}=15$. The control inputs are the propellors, propeller pitch and yaw, as well as pitch and depth actuation; $N_{u}=6$. Details can be found. Fig. 1 shows a collision-free trajectory through a maze-like environment while satisfying the dynamics and actuation constraints, even on a complex, high-dimensional system as SAM.

<!-- chunk {"id": "body-0069", "role": "body", "section": "VI-D Autonomous Underwater Vehicle", "weight": 1.0} -->

The total computation time is 544 seconds with an overall success rate of 19/20, dominated by several early full-maze solves to discover the feasible sequence of regions.

<!-- chunk {"id": "body-0070", "role": "body", "section": "Conclusion and Future Work", "weight": 1.5} -->

We presented the Graph of Trajectory Bundles (GTB) method for graph-based motion planning for nonlinear or black-box systems. GTB relies on constructing a sampled inner approximation of a workspace GCS that considers the dynamics via convex hulls of sampled trajectories. Minimizing the dynamics residual can then be formulated as a shortest path problem over the graph which is solved iteratively, converging to feasible trajectories in the limit.

<!-- chunk {"id": "body-0071", "role": "body", "section": "Conclusion and Future Work", "weight": 1.5} -->

Future work is on improving the solution times of GTB. The sequential/iterative nature of the algorithm, where large but sparse graph-structured second-order cone programs need to be solved, could lend itself to custom solvers that utilize e.g. distributed consensus, warm-starting, or tailored factorization methods. Tailored solvers can then open the door to the line-graph construction of $\hat{\mathcal{G}}$, richer specifications, more complex environments, and hardware implementation.
