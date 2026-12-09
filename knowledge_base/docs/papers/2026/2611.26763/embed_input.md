<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Kinodynamic motion planning in large-scale, cluttered environments remains challenging, as dynamically feasible, collision-free trajectories must be computed efficiently over long horizons. Monte Carlo Tree Search (MCTS) can strategically explore long-horizon alternatives but faces large branching factors in continuous control spaces and often relies on random default-policy rollouts, whereas Model Predictive Path Integral (MPPI) efficiently optimizes local trajectories yet remains susceptible to obstacle-induced local minima. To overcome these challenges, we propose Search-Informed MPPI (SI-MPPI), a unified framework that embeds MPPI trajectory optimization within MCTS-based tree search. The core concept is to fuse the expansion and default-policy simulation stages of MCTS into a single MPPI expansion stage guided by structured intermediate targets, termed baits. During each expansion, an adaptive bait-handling rule retains geometrically valid baits as local targets for GPU-batched MPPI optimizations that generate dynamically feasible candidate motion segments.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Feasibility gating then checks these candidates for collision safety and sufficient progress, and top-k selection admits the lowest-cost accepted candidates as tree edges, yielding sparse, directed tree growth; thereafter, effective sample size (ESS)-guided adaptation warm-starts subsequent expansions, while cost-based backpropagation updates tree statistics. Extensive simulations across four large-scale, cluttered 2D occupancy-grid maps demonstrate that SI-MPPI consistently produces the smallest search trees and smoothest angular control profiles compared with three kinodynamic baselines, while maintaining competitive planning times and path lengths. Ablation results further highlight the importance of GPU batching, adaptive bait handling, and retaining multiple expansion candidates for planning efficiency and robustness.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Autonomous mobile robots (AMRs) are increasingly transitioning from controlled laboratory settings to large-scale, highly structured, and cluttered environments, such as manufacturing floors, warehouses, complex hospital layouts, smart farms, and greenhouses, where they must navigate efficiently while avoiding obstacles and respecting their dynamic constraints. At the heart of this autonomy lies motion planning: the problem of computing a trajectory or path from one position to another while balancing reliability, computational efficiency, and trajectory quality. In these real-world scenarios, generating safe, dynamically feasible trajectories in real time is essential for reliable operation. Meeting this requirement through kinodynamic motion planning---wherein the robot must satisfy non-convex collision constraints alongside nonlinear dynamics---remains particularly challenging in complex, cluttered environments, as existing planners often struggle to efficiently couple high-level discrete decisions, such as selecting a narrow passage, with low-level continuous control under actuation limits.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Conventional sampling-based algorithms, most notably Rapidly-exploring Random Trees (RRTs), have demonstrated remarkable success in geometric path planning by offering probabilistic completeness guarantees. However, extending these methods to kinodynamic settings introduces substantial computational bottlenecks: generating dynamically feasible local connections typically requires either sequentially propagating control inputs through numerical integration, solving a challenging two-point boundary value problem (BVP) to connect exact states, linearizing the system dynamics around local operating points, approximating steering or local path generation using learning-based methods, or utilizing flat-output representations to derive algebraic trajectory rollouts. Yet, despite these alternatives, the underlying randomized sampling strategies can still expend substantial computation on regions irrelevant to the global task. This untargeted exploration can slow convergence in cluttered environments containing narrow passages. Consequently, although recent advances in learned, guided, biased, and bidirectional sampling improve exploration efficiency, the computational cost of randomized global exploration and repeated kinodynamic edge generation can still hinder real-time performance in large-scale, obstacle-dense scenarios.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Search-based approaches offer an alternative by structuring motion planning as a search over long-horizon decision sequences and can be broadly divided into graph-search methods and stochastic tree-search methods such as Monte Carlo Tree Search (MCTS). Within the graph-search branch, classical planners such as Dijkstra and A^∗^, their anytime and incremental/replanning variants, and kinodynamic planners based on state lattices or motion primitives reason over discrete state--action representations and can provide guarantees with respect to the chosen graph, lattice, or primitive set. Their performance, however, depends strongly on graph resolution, lattice discretization, and primitive-set design; as the state dimension or planning horizon grows, the number of discrete states and admissible actions can increase rapidly, substantially increasing the computational burden of graph-based planning. To mitigate this burden, recent methods have explored two complementary strategies: compact geometric representations of collision-free space and hybrid search--optimization planners that combine discrete search with continuous trajectory refinement.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Yet such methods often rely on environment-specific structure, precomputed geometric or convex decompositions, simplified dynamics, analytical steering, or repeated trajectory optimization and repair, thereby limiting their direct applicability to large-scale, cluttered occupancy-grid environments, where planners must generate continuous, dynamically feasible motion segments under nonlinear dynamics.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Within the stochastic tree-search branch, MCTS offers a complementary mechanism for long-horizon planning by using tree-search statistics to adaptively allocate computation among promising decisions. Despite its success in large discrete decision-making domains such as Go and general game playing, its direct extension to continuous kinodynamic planning remains challenging: continuous control spaces induce large effective branching factors and rapid tree growth; stochastic rollouts introduce variance into finite-sample value estimates; and unguided tree expansion can be inefficient for long-horizon planning and collision-aware robotic navigation. Recent robotics work has addressed aspects of these challenges through specialized tree representations, task-specific formulations for constrained and multi-objective planning, optimization-coupled MCTS for manipulation and locomotion, and continuous-space search mechanisms. In a separate line of work, Model Predictive Path Integral (MPPI) control has emerged as an effective sampling-based trajectory optimizer for nonlinear systems, leveraging massively parallel rollouts to optimize control sequences in real time. MPPI naturally accommodates nonlinear dynamics, state-dependent costs, and control limits, making it attractive for real-time local trajectory optimization in agile robot navigation.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Yet MPPI remains a local finite-horizon optimizer; without an informative nominal control sequence or reference trajectory, it can become trapped in obstacle-induced local minima or fail to make consistent global progress in cluttered, non-convex environments.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

Motivated by these complementary capabilities and limitations, we propose Search-Informed MPPI (SI-MPPI), a kinodynamic motion planning framework that tightly integrates MCTS-based tree search with GPU-batched MPPI optimization---an integration that, to the best of the authors' knowledge, has not previously been reported for collision-aware kinodynamic navigation in cluttered environments. The key insight is to replace the conventional expansion and default-policy simulation stages of MCTS with a unified MPPI expansion stage guided by structured intermediate targets, termed baits (see Fig. 1). Within SI-MPPI, MCTS and MPPI serve complementary functions: MCTS adaptively allocates computation among competing long-horizon alternatives, whereas MPPI generates cost-informed local motion segments under the robot's nonlinear dynamics. The primary contributions of this work are as follows: Unified search--optimization framework: Rather than relying on exact BVP steering, predefined motion primitives, or purely random control propagation, our proposed framework constructs an asymmetric search tree from admitted MPPI-optimized motion segments, thereby coupling long-horizon global search with local nonlinear trajectory optimization.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

Bait-guided MPPI expansion: We develop a GPU-batched expansion mechanism that optimizes finite-horizon control sequences toward multiple retained baits in parallel and incorporates adaptive bait handling, feasibility gating, and top-$k$ selection, enabling computationally efficient, sparse, and directed tree growth in continuous state--action spaces.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

ESS-guided adaptation and backpropagation: We leverage the effective sample size (ESS) to adapt the MPPI nominal control mean, providing informed warm starts for subsequent expansions, while cost-based backpropagation updates the tree statistics to guide global search.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

Comparative and ablation studies: We evaluate our proposed framework through comparative simulations against three representative sampling- and search-based kinodynamic planners, complemented by an ablation study, with performance assessed in terms of mission success, search complexity, and trajectory quality in complex, large-scale, cluttered environments.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Introduction", "weight": 1.5} -->

The remainder of this paper is organized as follows. Section II reviews related work, followed by the formal kinodynamic motion-planning problem formulation in Section III and an overview of MPPI and MCTS in Section IV. Building on these foundations, Section V Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") presents the proposed SI-MPPI framework, detailing Upper Confidence Bound (UCB)-guided tree selection, bait-guided GPU-batched MPPI expansion, candidate admission, and ESS-guided adaptation with cost-based backpropagation. Section VI then presents the comparative offline planning evaluation, ablation study, and discussion, followed by the conclusions and future research directions in Section VII.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-A Sampling-Based Kinodynamic Motion Planning", "weight": 1.0} -->

Sampling-based motion planning methods---most notably Probabilistic Roadmaps (PRM), Rapidly-exploring Random Trees (RRTs), and asymptotically optimal variants such as RRT^∗^ ---approximate continuous configuration or state spaces through randomly generated samples and local connections, making them foundational tools for high-dimensional planning due to their probabilistic completeness and avoidance of explicit state-space discretization. In kinodynamic settings, however, the central bottleneck shifts from deciding where to sample to determining how to connect sampled states with dynamically feasible edges; this local connection procedure is commonly referred to as the edge-extension or steering operator. Early kinodynamic planners addressed this challenge through random control propagation, where control inputs are sampled and the system dynamics are integrated forward over a short horizon. Later methods such as Stable Sparse-RRT (SST) and SST^∗^ retain random forward propagation while maintaining a sparse set of representative states.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-A Sampling-Based Kinodynamic Motion Planning", "weight": 1.0} -->

Although random propagation avoids solving a BVP, it provides no direct control over the terminal state and may require many tree expansions to make directed progress, which can yield irregular trajectories and inefficient exploration in cluttered environments. Conversely, exact point-to-point steering based on closed-form analytical solutions---such as Dubins curves for forward-only car-like motion or Reeds--Shepp curves for forward-and-backward car-like motion ---can produce highly directed connections between prescribed poses. However, these closed-form steering functions are limited to specific vehicle kinematics, while general nonlinear systems typically require numerical BVP solvers or approximate steering methods.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-A Sampling-Based Kinodynamic Motion Planning", "weight": 1.0} -->

To handle complex nonlinear dynamics without relying on exact analytical steering or repeated numerical BVP solutions, the literature has explored several approximate steering strategies. LQR-RRT^∗^ approximates locally optimal steering by linearizing the nonlinear dynamics around local operating points and applying a Linear Quadratic Regulator (LQR), whereas Kinodynamic RRT^∗^ provides exact optimal connections for systems with controllable linear dynamics. Building upon LQR-based edge extension, LQR-CBF-RRT^∗^ incorporates Control Barrier Functions (CBFs) to enforce safety constraints, while Visibility-Aware RRT^∗^ builds on LQR-CBF steering by introducing an additional visibility-aware CBF for perception-limited robots in partially unknown environments. While these approaches provide significantly more directed edge expansions than random propagation, they share critical limitations for nonlinear systems: the required linearizations are valid only locally, and repeatedly solving Riccati or related optimal-control equations, computing first-order Taylor approximations, or evaluating constraints during tree expansion can introduce a sequential computational burden that grows with tree size and state dimensionality.

<!-- chunk {"id": "body-0018", "role": "body", "section": "II-A Sampling-Based Kinodynamic Motion Planning", "weight": 1.0} -->

An alternative line of work leverages differential flatness to transform the planning problem into a flat-output space, enabling ultrafast parallelized kinodynamic rollouts and reducing the need for expensive numerical steering. While highly efficient, this approach is limited to systems admitting a suitable flat-output representation. Learning-based methods offer another direction, using prior experience to bias sampling, generate paths, or provide learned local planners, as demonstrated by Neural RRT^∗^ for non-uniform sampling, Motion Planning Networks (MPNet) for path generation and their kinodynamic extension, and RL-RRT for learned steering and reachability estimation. Although these methods can accelerate planning, their practical performance depends on the quality and coverage of the training data and on the ability of the learned components to generalize to unseen conditions.

<!-- chunk {"id": "body-0019", "role": "body", "section": "II-A Sampling-Based Kinodynamic Motion Planning", "weight": 1.0} -->

In parallel, a significant line of research focuses on optimizing the global sampling distribution rather than the steering operator itself. For instance, Informed RRT^∗^ restricts sampling to an admissible ellipsoidal subset after an initial solution is found to accelerate convergence. Similarly, G-RRT^∗^ combines bidirectional search with greedy informed sampling, whereas ASD-RRT^∗^ uses adaptive sampling and densification and HB-RRT combines hybrid sampling with space optimization, thereby directing exploration toward regions more likely to improve the current solution or support collision-free progress. Despite these advances, these methods primarily improve where samples are generated rather than how dynamically feasible local motion segments are constructed. In contrast, SI-MPPI avoids the need for exact BVP steering, local linearization, learned steering functions, or purely random control propagation by employing MPPI as a cost-aware local expansion operator that forward-simulates the robot's dynamics directly within the search tree. Consequently, each tree edge represents an MPPI-generated, dynamically feasible motion segment that is admitted only after explicit feasibility and collision checks.

<!-- chunk {"id": "body-0020", "role": "body", "section": "II-B Graph-Search and Hybrid Kinodynamic Planning", "weight": 1.0} -->

Graph-search approaches offer an alternative paradigm by formulating planning as graph search over a discretized representation of the state--action space. Classical methods such as Dijkstra and A^∗^ compute shortest paths over weighted graphs, while anytime and incremental/replanning variants such as D^∗^ Lite, Anytime Repairing A^∗^ (ARA^∗^), Lifelong Planning A^∗^ (LPA^∗^), and Anytime Dynamic A^∗^ (AD^∗^) improve responsiveness under time constraints or changing environments. For kinodynamic systems, this formulation is commonly extended through state lattices or precomputed motion primitives, which encode feasible local maneuvers into the graph. These methods can provide guarantees with respect to the chosen graph, lattice, or primitive set, but their performance depends strongly on the resolution of the underlying graph or state lattice and on the quality and coverage of the motion-primitive library. To reduce this search burden, compact geometric representations of collision-free space have been explored, including convex obstacle-free regions, rectangular corridor decompositions, and graphs of convex sets.

<!-- chunk {"id": "body-0021", "role": "body", "section": "II-B Graph-Search and Hybrid Kinodynamic Planning", "weight": 1.0} -->

Such representations can compactly encode collision-free space and support efficient planning, with corridor-based decompositions enabling substantial search-space reduction and rapid online planning in structured environments. However, depending on the formulation, these approaches may require precomputed decompositions, environment-specific geometric structure, simplified dynamics, or analytical steering assumptions, thereby introducing additional preprocessing or modeling requirements for cluttered occupancy-grid environments with nonlinear kinodynamic constraints.

<!-- chunk {"id": "body-0022", "role": "body", "section": "II-B Graph-Search and Hybrid Kinodynamic Planning", "weight": 1.0} -->

Hybrid search--optimization planners attempt to bridge discrete topological reasoning and continuous dynamic feasibility by combining graph search with trajectory optimization. Frameworks such as INterleaved Search And Trajectory optimization (INSAT) and its parallel extension PINSAT interleave low-dimensional graph search with full-dimensional trajectory optimization to evaluate and refine partial trajectories during the search, while Iterative Discontinuity Bounded A^∗^ (iDb-A^∗^) searches over short motion primitives connected with bounded discontinuities and subsequently repairs the discontinuities in the resulting primitive sequence through local trajectory optimization. These methods demonstrate the value of coupling global search structure with local continuous optimization, but they face a practical trade-off: the search component depends on graph resolution or primitive-set coverage, whereas the optimization component can be sensitive to the quality of the search-generated initialization. SI-MPPI differs from these hybrid architectures by constructing its search tree directly from admitted MPPI-optimized motion segments in an occupancy-grid environment, thereby coupling global search with local continuous trajectory optimization throughout tree growth, without relying on fixed lattices, precomputed motion primitives, or environment-specific decompositions.

<!-- chunk {"id": "body-0023", "role": "body", "section": "II-C MCTS-Based Kinodynamic Planning", "weight": 1.0} -->

As a flexible alternative to fixed graph and lattice search, MCTS builds an asymmetric search tree, commonly using UCB-based selection and backpropagated statistics to adaptively balance exploration and exploitation, making it well suited for long-horizon robotic planning under complex constraints. This adaptive allocation mechanism has been applied in several domains, including Pareto MCTS for multi-objective informative planning, MCTS integrated with velocity obstacles for dynamic obstacle avoidance, Tensor Train Tree Search (TTTS) using tensor-factorized tree representations to reduce computation and storage complexity, parallel MCTS for constraint-aware multilegged contact planning, and MCTS coupled with trajectory optimization or Model Predictive Control (MPC) for manipulation and locomotion. Learned policy--value guidance and state-occupancy regularization have also been used to guide tree growth and improve long-horizon exploration. Collectively, these works illustrate how task-informed representations, learned guidance, feasibility constraints, and optimization modules can improve MCTS-based robotic planning.

<!-- chunk {"id": "body-0024", "role": "body", "section": "II-C MCTS-Based Kinodynamic Planning", "weight": 1.0} -->

In continuous kinodynamic settings, key difficulties include controlling tree growth and obtaining informative finite-sample rollout estimates. To manage the large effective branching factor induced by continuous state--action spaces, continuous-space MCTS variants often employ progressive or double progressive widening, in which new actions or successor states are gradually added as node visit counts increase. To improve continuous-action selection and exploit local smoothness, Value-Gradient UCT (VG-UCT) couples global exploration based on Upper Confidence bounds applied to Trees (UCT) with gradient-based local optimization. More recent approaches attempt to manage continuous dynamics through representation and clustering: Spectral Expansion Tree Search (SETS) constructs a low-complexity spectral representation from the locally linearized system, while Continuous Monte Carlo Graph Search (CMCGS) clusters similar states into stochastic action-bandit nodes that share action policies. Although these extensions broaden the applicability of MCTS beyond purely discrete domains, they manage complexity through widening rules, spectral representations, state clustering, learned guidance, or task-specific feasibility and optimization mechanisms.

<!-- chunk {"id": "body-0025", "role": "body", "section": "II-C MCTS-Based Kinodynamic Planning", "weight": 1.0} -->

Consequently, directly embedding a GPU-batched, sampling-based nonlinear trajectory optimizer as the MCTS edge-generation and rollout mechanism remains insufficiently studied for collision-aware kinodynamic navigation in non-convex, cluttered occupancy-grid environments.

<!-- chunk {"id": "body-0026", "role": "body", "section": "II-D MPPI-Based Trajectory Optimization", "weight": 1.0} -->

Recent MPPI research has sought to improve finite-horizon optimization through adaptive or biased sampling distributions and risk-aware trajectory evaluation, with broader developments, including learning-guided priors and open challenges, reviewed. Although these methods can improve exploration efficiency, robustness, or safety, they do not by themselves overcome the limited lookahead of finite-horizon MPPI, leaving the optimizer susceptible to obstacle-induced local minima in cluttered, non-convex environments. A longer optimization horizon can provide greater lookahead, but can also increase the dimension of the control-search space and the associated computational burden. To extend guidance beyond the immediate horizon, GP-MPPI uses a sparse Gaussian process (GP)-based local perception model to recommend subgoals for navigation in unknown environments; however, its guidance remains perception-driven and does not maintain a persistent search tree over competing long-horizon alternatives. More explicit global guidance has been introduced through hierarchical architectures. For instance, RRT-guided MPPI uses an RRT-generated geometric path to initialize the nominal control distribution, while a subsequent variant incorporates CBFs for safety-aware adaptation of the sampling distribution.

<!-- chunk {"id": "body-0027", "role": "body", "section": "II-D MPPI-Based Trajectory Optimization", "weight": 1.0} -->

Similarly, planning-tree value functions have been employed as terminal costs to approximate infinite-horizon behavior. Across these approaches, guidance remains structurally separate from local MPPI optimization and is supplied through a perception-derived subgoal, geometric path, or terminal cost. SI-MPPI instead embeds MPPI within the MCTS tree-expansion process: GPU-batched MPPI rollouts generate and score candidate motion segments from selected frontier states, admitted segments become tree edges, and rollout-derived costs are backpropagated to guide subsequent tree selection.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The system evolves according to the nonlinear, discrete-time stochastic dynamics where $f:\mathcal{X}\times\mathbb{R}^{n_{u}}\rightarrow\mathcal{X}$ denotes the system dynamics, $\mathbf{w}_{k}\in\mathbb{R}^{n_{u}}$ is the perturbed control input, and $\delta\mathbf{u}_{k}\sim\mathcal{N}(\mathbf{0},\boldsymbol{\Sigma}_{\mathbf{u}})$ is an injected zero-mean Gaussian control perturbation with covariance $\boldsymbol{\Sigma}_{\mathbf{u}}\in\mathbb{R}^{n_{u}\times n_{u}}$, used to model actuation uncertainty and to generate stochastic control rollouts during the sampling-based optimization described in Section IV-A. Equivalently,

<!-- chunk {"id": "body-0029", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The robot operates in a cluttered workspace $\mathcal{W}\subseteq\mathbb{R}^{d}$, where $\mathcal{O}\subset\mathcal{W}$ denotes the obstacle region and $\mathcal{A}(\mathbf{x})\subset\mathcal{W}$ the robot footprint at state $\mathbf{x}$. The collision-free state space is $\mathcal{X}_{\mathrm{free}}=\left\{\mathbf{x}\in\mathcal{X}\,\middle|\,\mathcal{A}(\mathbf{x})\cap\mathcal{O}=\emptyset\right\}$.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

Given an initial state $\mathbf{x}_{\mathrm{start}}\in\mathcal{X}_{\mathrm{free}}$ and a target $\mathbf{x}_{\mathrm{goal}}\in\mathcal{X}_{\mathrm{goal}}\subseteq\mathcal{X}_{\mathrm{free}}$, the finite-horizon stochastic optimal-control problem is to determine a feasible control sequence $\mathbf{U}$ and corresponding state trajectory $\tau$ that steer the robot toward the goal region $\mathcal{X}_{\mathrm{goal}}$ while minimizing the expected trajectory cost: where $q(\mathbf{x}_{k})\in\mathbb{R}_{\geq 0}$ and $\phi(\mathbf{x}_{N})\in\mathbb{R}_{\geq 0}$ denote the running and terminal state costs, respectively,

<!-- chunk {"id": "body-0031", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

It is worth noting that the conditions in hold for $k=0,\ldots,N-1$, while the collision-avoidance constraint $\mathbf{x}_{k}\in\mathcal{X}_{\mathrm{free}}$ in (2d) is additionally enforced at $k=N$ to ensure that the terminal state of the rollout is collision-free.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The goal region $\mathcal{X}_{\mathrm{goal}}$ may not be reachable from $\mathbf{x}_{\mathrm{start}}$ within a single prediction horizon $N$. Although repeated solutions of can extend the trajectory beyond this horizon, finite-horizon optimization remains locally informed and may become trapped in obstacle-induced local minima in cluttered, non-convex environments. The complete kinodynamic planning problem therefore requires coordinating a finite sequence of dynamically feasible, collision-free state--control trajectories whose ordered concatenation connects $\mathbf{x}_{\mathrm{start}}$ to $\mathcal{X}_{\mathrm{goal}}$. Let $S\in\mathbb{N}_{>0}$ denote the number of local motion segments, and let $\{(\tau^{(s)},\mathbf{U}^{(s)})\}_{s=1}^{S}$ denote the corresponding state and control sequences, each spanning $N$ control intervals.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The complete mission trajectory is defined by the ordered concatenation where $\oplus$ denotes temporal concatenation without duplicating shared boundary states, and $L=SN$ is the total number of control intervals in the completed mission.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The associated mission control sequence is The constituent trajectories must satisfy the mission boundary and intersegment continuity conditions | | $\displaystyle\mathbf{x}_{0}^{}$ | $\displaystyle=\mathbf{x}_{\mathrm{start}},\qquad\mathbf{x}_{N}^{(S)}\in\mathcal{X}_{\mathrm{goal}},$ | | \(5\) | | | $\displaystyle\mathbf{x}_{N}^{(s)}$ | $\displaystyle=\mathbf{x}_{0}^{(s+1)},\qquad\forall s\in\{1,\ldots,S-1\}.$ | | | where the mission boundary conditions initialize the first segment at $\mathbf{x}_{\mathrm{start}}$ and require the terminal state of the final segment, $\mathbf{x}_{N}^{(S)}$, to belong to

<!-- chunk {"id": "body-0035", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

$\mathcal{X}_{\mathrm{goal}}$, while the intersegment equalities identify the terminal state of segment $s$ with the initial state of segment $s+1$, thereby ensuring state continuity, i.e., $C^{0}$ continuity, at the segment boundaries.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

Moreover, each constituent pair $(\tau^{(s)},\mathbf{U}^{(s)})$, $s\in\{1,\ldots,S\}$, must satisfy the system dynamics, collision-avoidance requirements, admissible-control conditions, and additional state--control constraints.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

Let $\Pi_{\mathrm{feas}}$ denote the set of all finite state--control plans $\pi=(\Gamma,\mathbf{U}_{\Gamma})$ that satisfy -- and all segment-wise feasibility requirements, where the number of segments $S$ may vary across plans. Given a nonnegative trajectory-cost function $c:\Pi_{\mathrm{feas}}\rightarrow\mathbb{R}_{\geq 0}$, and assuming that $\Pi_{\mathrm{feas}}\neq\emptyset$ and that $c$ attains its minimum on $\Pi_{\mathrm{feas}}$, the optimal kinodynamic planning problem can be formulated as the search for a minimum-cost feasible plan

<!-- chunk {"id": "body-0038", "role": "body", "section": "Remark 1", "weight": 1.0} -->

Since $\Pi_{\mathrm{feas}}$ contains feasible plans with different numbers of motion segments, the minimization in implicitly ranges over plan lengths; thus, any minimizer $\pi^{\star}$ induces a number of segments $S^{\star}$ and a mission horizon $L^{\star}=S^{\star}N$, without $S$ or $L$ being treated as independent decision variables. In practice, planners operating under finite computational budgets generally seek feasible, low-cost approximations to the optimal plan $\pi^{\star}$.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-A MPPI Algorithm Overview", "weight": 1.0} -->

MPPI is a sampling-based stochastic optimal-control method for nonlinear dynamical systems based on the path-integral formulation. For the discrete-time dynamics, MPPI provides a sampling-based approximation to the finite-horizon stochastic optimal-control problem in by sampling perturbations about a nominal control sequence and forward-propagating $M$ trajectories under the dynamics $f$ over the prediction horizon $N$. The nominal control sequence $\mathbf{U}=\{\mathbf{u}_{k}\}_{k=0}^{N-1}$ is then iteratively updated using a cost-weighted sum of the sampled control perturbations: where $w_{m}$ denotes the normalized importance weight assigned to the $m$th sampled trajectory and is computed from its trajectory cost $J_{m}$ as with $J_{\min}=\min_{j\in\{1,\ldots,M\}}J_{j}$ and $\lambda>0$ controlling the sensitivity of the weighting to differences in trajectory cost.

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-A MPPI Algorithm Overview", "weight": 1.0} -->

The cost-to-go of the $m$th sampled trajectory is calculated as where the instantaneous running cost $\widetilde{q}$ is decomposed as Here, $q(\mathbf{x}_{k,m})$ denotes the task-dependent state cost, while the quadratic MPPI control cost $q_{\mathbf{u}}(\mathbf{u}_{k},\delta\mathbf{u}_{k,m})$ follows the standard formulation in and is given by where $\gamma_{\mathbf{u}}=\frac{1}{2}\frac{(\nu-1)}{\nu}$ and $\nu\geq 1$ is the exploration parameter. Repeating the update in refines the nominal control sequence using the costs of the sampled trajectories.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-A MPPI Algorithm Overview", "weight": 1.0} -->

Fig. 1: Classical MCTS (top) versus the proposed SI-MPPI pipeline (bottom). Both employ UCB-based selection and iterate until the goal region 𝒳goal is reached or the iteration budget Imax is exhausted. Classical MCTS follows the standard Selection → Expansion → Simulation → Backpropagation cycle. SI-MPPI instead proceeds through four stages: Selection returns a selected node ns under the UCB tree policy; Bait-Guided MPPI Expansion constructs the structured bait set ℬ = {b(j)}j = 1B, after which parallel MPPI optimizations are performed for the retained baits ℬret, each serving as a local target, yielding the potential-candidate set 𝒞 = {c(j)}j = 1Bret, where Bret = |ℬret| ≤ B and c(j) = (U(j), τ(j), J(j)); Candidate Admission maps 𝒞 → 𝒞Acc through feasibility gating and subsequently 𝒞Acc → 𝒞k through top-k ranking based on J(j); and Adaptation & Backup updates the MPPI nominal control mean μ using the candidate statistics and backpropagates the backup cost Jbp along the selected tree path to the root.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-B MCTS Algorithm Overview", "weight": 1.0} -->

MCTS is an anytime, sampling-based tree-search method that incrementally builds a partial search tree while balancing the exploitation of branches with high estimated value against the exploration of less-visited alternatives. In the classical formulation, each node represents a state of the underlying decision process, while each directed edge represents an action leading to a successor state. Following the classical pipeline in Fig. 1 (top), each MCTS iteration comprises four phases: Selection, Expansion, Simulation, and Backpropagation. Selection and Expansion constitute the *tree policy*, whereas Simulation follows a *default policy*.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-B MCTS Algorithm Overview", "weight": 1.0} -->

1\) Selection: Starting from the root node $n_{0}$, the algorithm descends through the existing tree by recursively selecting child nodes according to the tree policy until a terminal or expandable node is reached. A widely used MCTS tree-selection policy is UCT, which selects, at each internal node, the child node $n_{i}$ that maximizes the UCB score where $\bar{R}_{i}$ is the empirical average reward of node $n_{i}$, $V_{i}$ and $V_{p}$ are the visit counts of node $n_{i}$ and its parent, respectively, and $c_{\mathrm{ucb}}\in\mathbb{R}^{+}$ controls the exploration--exploitation trade-off.

<!-- chunk {"id": "body-0044", "role": "body", "section": "IV-B MCTS Algorithm Overview", "weight": 1.0} -->

2\) Expansion: When the selection phase terminates at an expandable node, the tree is enlarged by adding one or more child nodes corresponding to actions not yet represented among the node's outgoing branches.

<!-- chunk {"id": "body-0045", "role": "body", "section": "IV-B MCTS Algorithm Overview", "weight": 1.0} -->

3\) Simulation: From a newly added child node, a rollout, or play-out, is executed according to the default policy to estimate the reward of the corresponding branch. In classical MCTS, the default policy is commonly random and is applied until a terminal condition or a prescribed simulation horizon is reached.

<!-- chunk {"id": "body-0046", "role": "body", "section": "IV-B MCTS Algorithm Overview", "weight": 1.0} -->

4\) Backpropagation: The resulting reward is propagated from the expanded node to the root along the selected path. The visit counts and empirical reward estimates of the traversed nodes are then updated, thereby influencing subsequent tree-policy decisions.

<!-- chunk {"id": "body-0047", "role": "body", "section": "IV-B MCTS Algorithm Overview", "weight": 1.0} -->

By iterating this cycle, MCTS expands the search tree asymmetrically, using accumulated node statistics to prioritize promising branches while continuing to explore less-visited alternatives. The classical MCTS formulation is particularly well suited to settings in which the action set is finite or enumerable and default-policy simulations are inexpensive. Its direct application to continuous kinodynamic planning is more challenging because candidate actions are drawn from a continuous control space, while each rollout requires repeated dynamics propagation, constraint evaluation, and collision checking. Random default-policy simulations may therefore be computationally expensive and produce high-variance or weakly informative reward estimates. These limitations motivate a dynamics-aware expansion mechanism capable of generating informative, dynamically feasible local motion in continuous control spaces.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

To exploit the complementary strengths of MCTS and MPPI while addressing the limitations of classical MCTS in continuous kinodynamic planning, we develop a unified search--optimization framework that integrates UCB-guided tree search with GPU-batched MPPI trajectory generation for the long-horizon kinodynamic planning problem. As illustrated in the bottom panel of Fig. 1, SI-MPPI retains the MCTS selection and backpropagation stages while unifying the roles of expansion and simulation within a bait-guided MPPI stage. Specifically, at each selected tree node, strategically generated intermediate targets, termed *baits*, define a diverse set of local optimization objectives. GPU-batched MPPI then generates the corresponding control--trajectory candidates, which are evaluated and filtered before selected motion segments are admitted as tree edges. Candidate costs update the tree statistics, while the associated optimized control sequences provide warm-starts for subsequent MPPI expansions. Through this coupling, MCTS allocates computation among competing long-horizon alternatives, whereas MPPI generates cost-informed local motion segments consistent with the system dynamics.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

Tree Representation and Planning Cycle: SI-MPPI maintains a rooted directed tree $\mathcal{T}=(\mathcal{V},\mathcal{E})$, where $\mathcal{V}$ and $\mathcal{E}$ denote the sets of nodes and directed edges, respectively. The root node $n_{0}\in\mathcal{V}$ represents the mission start state $\mathbf{x}_{\mathrm{start}}$.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

The directed edge $e_{p,i}=(n_{p},n_{i})\in\mathcal{E}$ stores the pair $(\mathbf{U}^{(i)},\tau^{(i)})$ and is associated with the candidate cost $J^{(i)}$, thereby encoding the finite-horizon state--control transition from $n_{p}$ to $n_{i}$ and its corresponding cost. Since branching occurs only at the terminal states of admitted motion segments, every nonroot node is connected to the root through a sequence of dynamics-consistent state--control transitions. A root-to-goal path in $\mathcal{T}$ therefore corresponds to the concatenated plan $\pi=(\Gamma,\mathbf{U}_{\Gamma})$ defined in --. This node--edge representation enables the long-horizon planning problem to be posed as a search over sequences of MPPI-generated local motion segments.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

With this tree representation in place, our proposed planner incrementally expands $\mathcal{T}$ through the four-stage planning cycle depicted in the bottom panel of Fig. 1 and described as follows: 1\) Selection: The UCB tree policy traverses $\mathcal{T}$ to select a frontier node for expansion, balancing the exploitation of branches with lower estimated cost against the exploration of less-visited alternatives (Sec. V-A Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0052", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

2\) Bait-Guided MPPI Expansion: From the selected node, $B$ structured baits are generated and screened. Of these, $B_{\mathrm{ret}}\leq B$ baits are retained as local optimization targets for a GPU-batched MPPI stage, which generates the candidate set $\mathcal{C}=\{c^{(j)}\}_{j=1}^{B_{\mathrm{ret}}}$, where $c^{(j)}=(\mathbf{U}^{(j)},\tau^{(j)},J^{(j)})$ contains an optimized control sequence, its induced trajectory, and the corresponding candidate cost (Sec. V-B Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0053", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

3\) Candidate Admission and Tree Integration: Feasibility gating applies the prescribed collision-safety and progress criteria to obtain the accepted subset $\mathcal{C}_{\mathrm{Acc}}\subseteq\mathcal{C}$. At most $k_{b}$ of the lowest-cost accepted candidates form $\mathcal{C}_{k}\subseteq\mathcal{C}_{\mathrm{Acc}}$; their terminal states are added as child nodes, while the corresponding control sequences and trajectories are stored on the incoming tree edges and the child reward statistics are initialized from the associated candidate costs (Sec. V-C Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0054", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

4\) Proposal Adaptation and Backpropagation: Candidate-cost statistics are used to adapt the MPPI nominal control mean, thereby providing a warm start for subsequent expansions, while a cost-based backup statistic derived from the retained candidate set $\mathcal{C}_{k}$ is backpropagated along the selected tree path to update the visit counts and edge-cost-seeded reward statistics used by UCB selection (Sec. V-D Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0055", "role": "body", "section": "Search-Informed MPPI (SI-MPPI) Framework", "weight": 1.0} -->

The planning cycle continues until either the state represented by an admitted node $n_{i}$ lies in the goal region $\mathcal{X}_{\mathrm{goal}}$, i.e., $\mathbf{x}_{N}^{(i)}\in\mathcal{X}_{\mathrm{goal}}$, or the iteration budget $I_{\max}$ is exhausted.

<!-- chunk {"id": "body-0056", "role": "body", "section": "V-A Selection", "weight": 1.0} -->

The selection stage identifies the node from which the next bait-guided MPPI expansion is initiated. Starting from the root node $n_{0}$, the tree policy recursively descends $\mathcal{T}$ according to the following rule. If the current node has not yet undergone the bait-guided MPPI expansion described in Section V-B Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), the traversal terminates and that node is returned as the selected node $n_{\mathrm{s}}$. Otherwise, if the node has children, the traversal continues through the child node $n_{i}$ that maximizes the UCB score. If the node has already undergone expansion but has no children, the corresponding branch is treated as a dead end. For an unvisited child, i.e., $V_{i}=0$, we assign $\mathrm{UCB}(n_{i})=+\infty$, ensuring that each unvisited child is selected before previously visited siblings are reconsidered.

<!-- chunk {"id": "body-0057", "role": "body", "section": "V-A Selection", "weight": 1.0} -->

To align the UCT policy with the cost-minimization objective of kinodynamic planning, our proposed framework retains the standard exploration term in while adapting the exploitation term $\bar{R}_{i}$. Unlike classical MCTS, which typically estimates node values from default-policy simulation rewards, SI-MPPI forms the reward of each retained child from the cost of its incoming MPPI-generated motion segment and subsequently updates it through cost backpropagation. Let $J_{i}^{\mathrm{edge}}$ denote the candidate cost associated with the incoming edge of node $n_{i}$, and let $J_{\mathrm{bp},i}^{(\ell)}$ denote the expansion-level cost backpropagated through $n_{i}$ during its $\ell$th visit, as defined in Section V-D3 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0058", "role": "body", "section": "V-A Selection", "weight": 1.0} -->

For $V_{i}>0$, the edge-cost-seeded reward statistic $\bar{R}_{i}$ used as the exploitation term is defined as where $R_{i}$ denotes the cumulative reward stored at node $n_{i}$, and $J_{0}^{\mathrm{edge}}=0$ for the root node. Specifically, the incoming-edge cost $J_{i}^{\mathrm{edge}}$ provides a direct evaluation of the motion segment that created the node, whereas the accumulated backpropagated costs $J_{\mathrm{bp},i}^{(\ell)}$ reflect the outcomes of subsequent expansions along that branch.

<!-- chunk {"id": "body-0059", "role": "body", "section": "V-A Selection", "weight": 1.0} -->

The incorporation of $J_{i}^{\mathrm{edge}}$ into the node reward in (13 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is termed *edge-cost seeding*: when a retained child is inserted, its cumulative reward is initialized as $R_{i}=-J_{i}^{\mathrm{edge}}$ with $V_{i}=0$, as formalized in (30 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")); subsequent backpropagation updates $R_{i}$ beyond this seed. This construction is conceptually related to search seeding in MCTS, where newly created node statistics are initialized using heuristic knowledge; in SI-MPPI, however, the seed is obtained online from the cost of the retained motion segment rather than from an external heuristic.

<!-- chunk {"id": "body-0060", "role": "body", "section": "V-A Selection", "weight": 1.0} -->

It is worth noting that both cost contributions enter $R_{i}$ with negative signs, thereby expressing the cost-minimization objective in the reward-maximization form used by UCB; hence, larger values of $\bar{R}_{i}$ correspond to lower-cost branches. Nevertheless, since $\bar{R}_{i}$ is formed from unnormalized edge and backup costs whose magnitudes may vary considerably across the tree, using it directly in would make the selection sensitive to the absolute cost scale and could allow the exploitation term to overwhelm the exploration term.

<!-- chunk {"id": "body-0061", "role": "body", "section": "V-A Selection", "weight": 1.0} -->

To prevent this, when evaluating the UCB score, $\bar{R}_{i}$ is min--max normalized to $$ among the visited siblings, following the same procedure as in (32 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), so that both terms remain on comparable scales and $c_{\mathrm{ucb}}$ retains its role in controlling the exploration--exploitation trade-off. Consequently, maximizing the UCB score directs the tree traversal toward branches with lower estimated cost while preserving exploration of less-visited alternatives.

<!-- chunk {"id": "body-0062", "role": "body", "section": "V-B Bait-Guided MPPI Expansion", "weight": 1.0} -->

Given the selected node $n_{\mathrm{s}}$ returned by the selection stage and its associated state $\mathbf{x}_{s}\in\mathcal{X}$, the expansion stage aims to generate candidate finite-horizon motion segments through a unified bait-guided MPPI procedure, rather than through the discrete-action branching and random default-policy rollouts typical of classical MCTS. This procedure comprises two sequential steps: structured bait generation, which defines local optimization targets, and GPU-batched MPPI optimization, which optimizes a control sequence toward each retained bait.

<!-- chunk {"id": "body-0063", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

Let $\mathbf{p}_{s}\in\mathcal{W}\subseteq\mathbb{R}^{d}$ denote the task-relevant workspace position associated with $\mathbf{x}_{s}$, and let $\mathbf{d}_{s}\in\mathbb{S}^{d-1}$ denote the preferred local expansion direction determined by the system state and task geometry. For planar mobile robots, $\mathbf{d}_{s}$ is naturally defined by the unit heading direction. For vehicles operating in three-dimensional workspaces, such as aerial or underwater robots, it may be defined by the body-forward or velocity direction, whereas for other robotic systems, such as manipulators, it may be selected according to the task.

<!-- chunk {"id": "body-0064", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

To guide the local MPPI optimizations initiated from $n_{\mathrm{s}}$, we construct $B$ intermediate workspace targets, termed *baits*, forming the set Each bait $\mathbf{b}^{(j)}$ is placed on a local expansion shell of radius $r_{b}>0$ centered at $\mathbf{p}_{s}$: where $\mathbb{S}^{d-1}=\{\mathbf{d}\in\mathbb{R}^{d}\mid\|\mathbf{d}\|_{2}=1\}$ denotes the unit sphere in $\mathbb{R}^{d}$. The directional set $\{\mathbf{d}^{(j)}\}_{j=1}^{B}$ is distributed over a forward-oriented subset of $\mathbb{S}^{d-1}$ centered on $\mathbf{d}_{s}$, thereby biasing the expansion toward locally preferred motion while retaining directional diversity to support obstacle avoidance.

<!-- chunk {"id": "body-0065", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

For example, in planar workspaces ($d=2$), the directions may be distributed over a semicircular arc centered on $\mathbf{d}_{s}$, as illustrated in the *Structured Bait Generation* panel of Fig. 1. In three-dimensional workspaces ($d=3$), they may instead be sampled over a spherical cap whose symmetry axis is $\mathbf{d}_{s}$, thereby preserving lateral and vertical diversity. Alternative constructions may be adopted depending on the system and task geometry. The planar parameterization used in the experiments is specified in Section VI-A1 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0066", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

Following the bait construction in (15 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), we apply an adaptive bait-handling rule to screen geometrically invalid workspace targets prior to the GPU-batched MPPI stage. Since each bait $\mathbf{b}^{(j)}$ specifies only a workspace position in $\mathbb{R}^{d}$, pointwise validity alone does not guarantee collision-free placement of the robot footprint. Let $\mathcal{A}_{\mathrm{b}}(\mathbf{b}^{(j)})$ denote the robot footprint placed at $\mathbf{b}^{(j)}$ under the prescribed bait-screening orientation.

<!-- chunk {"id": "body-0067", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

The bait $\mathbf{b}^{(j)}$ is then considered valid only if its footprint $\mathcal{A}_{\mathrm{b}}(\mathbf{b}^{(j)})$ lies entirely within the workspace $\mathcal{W}$ and does not intersect the obstacle region $\mathcal{O}$, i.e., A bait that violates either condition is radially retracted toward the workspace position $\mathbf{p}_{s}$ of the selected node $n_{\mathrm{s}}$ according to where $\eta\in$ is the retraction factor. This radial contraction preserves the original exploration direction while reducing the bait's distance from $\mathbf{p}_{s}$.

<!-- chunk {"id": "body-0068", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

The retracted bait $\widetilde{\mathbf{b}}^{(j)}$ is then reevaluated under the validity conditions in (16 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). If valid, it replaces the original bait $\mathbf{b}^{(j)}$; otherwise, the bait is discarded before GPU-batched MPPI optimization. For notational simplicity, all baits retained after this screening, including valid unretracted baits and valid retracted replacements, are reindexed and denoted by $\mathbf{b}^{(j)}$, forming the retained bait set where $|\cdot|$ denotes the number of elements in a finite set.

<!-- chunk {"id": "body-0069", "role": "body", "section": "Structured Bait Generation", "weight": 1.0} -->

The effective expansion radius associated with each retained bait is defined as Accordingly, $r_{b,\mathrm{eff}}^{(j)}=r_{b}$ for an unretracted bait, whereas $r_{b,\mathrm{eff}}^{(j)}<r_{b}$ for a retained bait that has undergone retraction. Only the $B_{\mathrm{ret}}$ elements of $\mathcal{B}_{\mathrm{ret}}$ are supplied to the GPU-batched MPPI step. The progress criterion introduced in Section V-C Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") is evaluated relative to $r_{b,\mathrm{eff}}^{(j)}$, rather than the nominal shell radius $r_{b}$.

<!-- chunk {"id": "body-0070", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

For each retained bait $\mathbf{b}^{(j)}\in\mathcal{B}_{\mathrm{ret}}$, we formulate a local finite-horizon optimal-control problem of the form, initialized at $\mathbf{x}_{0}^{(j)}=\mathbf{x}_{s}$. Accordingly, each retained bait is augmented with the task-relevant state components to form a local bait state $\mathbf{x}_{\mathrm{b}}^{(j)}\in\mathcal{X}$. These components may include, where applicable, a target orientation selected to promote progress toward the goal region $\mathcal{X}_{\mathrm{goal}}$ while accounting for local obstacle clearance. MPPI, as reviewed in Section IV-A, then computes an approximate solution to each bait-conditioned problem and returns an optimized control sequence $\mathbf{U}^{(j)}$. Forward propagation of this sequence through the dynamics in generates the corresponding state trajectory $\tau^{(j)}$.

<!-- chunk {"id": "body-0071", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

Together with the associated candidate cost $J^{(j)}$, these quantities define the *potential candidate* $c^{(j)}$ as Following the instantaneous running-cost decomposition, each candidate is reevaluated by deterministically propagating its corresponding control sequence, yielding the candidate cost $J^{(j)}$ as Since no control perturbation is applied during candidate reevaluation, $\delta\mathbf{u}_{k}=\mathbf{0}$, and the quadratic control cost $q_{\mathbf{u}}$ in reduces to Consequently, the accumulated term in (21 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) retains the task-dependent state cost and nominal control-effort penalty of the MPPI formulation, while the perturbation-dependent terms vanish. The resulting accumulated running cost therefore provides a local, bait-conditioned evaluation of each candidate.

<!-- chunk {"id": "body-0072", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

However, since the retained baits span distinct local directions, two candidates may incur similar running costs while terminating at substantially different distances from the goal state $\mathbf{x}_{\mathrm{goal}}$. The running cost alone may therefore provide insufficient discrimination with respect to mission-level progress. Accordingly, we introduce the terminal cost $\phi_{\mathrm{term}}(\cdot)$ as where $\alpha>0$ is the terminal-cost weighting coefficient, $\mathbf{p}_{N}^{(j)}\in\mathcal{W}$ is the workspace position associated with the terminal state $\mathbf{x}_{N}^{(j)}$, and $\mathbf{p}_{\mathrm{goal}}\in\mathcal{W}$ is the workspace position associated with the goal state $\mathbf{x}_{\mathrm{goal}}$.

<!-- chunk {"id": "body-0073", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

Separating the local trajectory evaluation provided by the accumulated running cost from the goal-progress evaluation provided by $\phi_{\mathrm{term}}(\cdot)$ allows candidates to be compared and ranked using the complete candidate cost $J^{(j)}$ according to both their local trajectory quality and their contribution to mission-level progress.

<!-- chunk {"id": "body-0074", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

Beyond candidate-cost evaluation, two complementary design features contribute to the computational efficiency of this stage. First, unlike planners that rely on an exact steering operator to enforce terminal-state equality with a prescribed successor state, often through the solution of a BVP, the proposed expansion treats each bait state $\mathbf{x}_{\mathrm{b}}^{(j)}$ as a soft local reference in the running cost $\widetilde{q}(\cdot;\mathbf{x}_{\mathrm{b}}^{(j)})$ in (21 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), without imposing the hard terminal constraint $\mathbf{x}_{N}^{(j)}=\mathbf{x}_{\mathrm{b}}^{(j)}$.

<!-- chunk {"id": "body-0075", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

In this forward-shooting formulation, the optimized control sequence $\mathbf{U}^{(j)}$ is applied from $\mathbf{x}_{s}$ under the system dynamics, generating the candidate trajectory $\tau^{(j)}$. Consequently, the terminal state $\mathbf{x}_{N}^{(j)}$, which serves as the prospective child-node state (Section V-C Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), is determined by forward propagation rather than prescribed as a boundary condition. Such an approach avoids solving a separate BVP for each prospective tree edge, which can be computationally demanding for nonlinear systems subject to state and control constraints.

<!-- chunk {"id": "body-0076", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

Second, to exploit the inherent parallelism of MPPI sampling and the high-throughput capabilities of GPUs, the $B_{\mathrm{ret}}$ bait-conditioned problems associated with the retained bait set $\mathcal{B}_{\mathrm{ret}}$ in (18 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) are solved concurrently by GPU-batched MPPI rather than through sequential per-bait optimization. At each MPPI refinement iteration, the sampled rollouts associated with all retained baits are evaluated within a common GPU batch, thereby consolidating host--device data transfers and reducing CPU--GPU synchronization overhead.

<!-- chunk {"id": "body-0077", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

Together with the adaptive bait-handling rule in (17 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), which removes geometrically invalid targets before candidate generation, this GPU-batched expansion reduces the computational overhead of each tree expansion and improves GPU utilization. Collectively, these mechanisms support fast planning in large-scale, cluttered environments, as demonstrated in Section VI.

<!-- chunk {"id": "body-0078", "role": "body", "section": "GPU-Batched MPPI Optimization", "weight": 1.0} -->

At this stage, the resulting $B_{\mathrm{ret}}$ potential candidates form the set where each $c^{(j)}$ remains a transient candidate until the following candidate-admission stage, in which explicit feasibility screening and cost-based retention determine whether its associated motion segment is incorporated into $\mathcal{T}$. In this manner, the fused expansion--simulation stage produces cost-informed, dynamically feasible motion candidates rather than random default-policy rollouts.

<!-- chunk {"id": "body-0079", "role": "body", "section": "V-C Candidate Admission and Tree Integration", "weight": 1.0} -->

Given the transient candidate set $\mathcal{C}$ generated by the preceding expansion stage and defined in (23 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), the candidate-admission stage aims to determine which motion segments are eligible for incorporation into $\mathcal{T}$, thereby maintaining a sparse, physically valid search tree and directing subsequent growth toward promising branches. To this end, we process $\mathcal{C}$ through two sequential operations: feasibility gating, which maps $\mathcal{C}$ to an accepted subset $\mathcal{C}_{\mathrm{Acc}}$, followed by cost-based top-$k$ selection, which produces the subset $\mathcal{C}_{k}$ for tree integration.

<!-- chunk {"id": "body-0080", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Each potential candidate $c^{(j)}\in\mathcal{C}$, as defined in (20 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), is evaluated based on its induced trajectory $\tau^{(j)}$. As established in Section V-B Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), $\tau^{(j)}$ is obtained by propagating the system dynamics from $\mathbf{x}_{s}$ under the optimized control sequence $\mathbf{U}^{(j)}$, with $\mathbf{u}_{k}^{(j)}\in\mathcal{U}$ for all $k\in\{0,\ldots,N-1\}$. Candidate generation therefore establishes consistency with the system dynamics and admissibility of the applied controls.

<!-- chunk {"id": "body-0081", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

The feasibility gate subsequently verifies collision safety and significant progress before the associated motion segment becomes eligible for integration into $\mathcal{T}$.

<!-- chunk {"id": "body-0082", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Collision Safety: Although MPPI approximates the local finite-horizon problem in using an objective function that penalizes collisions with obstacles, the collision-avoidance constraint $\mathbf{x}_{k}^{(j)}\in\mathcal{X}_{\mathrm{free}}$ specified in (2d) is not imposed as a hard constraint during optimization. Consequently, the resulting candidate trajectory $\tau^{(j)}$ is not guaranteed to be collision-free and is subjected to a deterministic post-optimization collision check.

<!-- chunk {"id": "body-0083", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Specifically, the collision checker applies the conditions in (16 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) to the state-dependent robot footprint $\mathcal{A}(\mathbf{x}_{k}^{(j)})$ at selected states of $\tau^{(j)}$, i.e., where $\mathcal{K}_{\mathrm{chk}}\subseteq\{0,\ldots,N\}$ denotes the set of trajectory indices selected for collision checking. For a prescribed collision-checking stride $s_{\mathrm{chk}}\in\mathbb{N}_{>0}$, this set is defined as so that the terminal state $\mathbf{x}_{N}^{(j)}$ is always verified independently of the selected stride.

<!-- chunk {"id": "body-0084", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Significant Progress: In addition to satisfying (24 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), a candidate must demonstrate significant progress from the selected node $n_{\mathrm{s}}$ to prevent the insertion of stationary or negligible motion segments. We first evaluate this requirement using the terminal displacement normalized by the effective expansion radius $r_{b,\mathrm{eff}}^{(j)}$ of the assigned bait according to where $\eta_{\mathrm{dist}}\in(0,1]$ denotes the minimum accepted fraction of $r_{b,\mathrm{eff}}^{(j)}$. This displacement-based condition serves as the primary progress criterion, while the clearance-gain and heading-alignment tests introduced below provide optional supplementary criteria.

<!-- chunk {"id": "body-0085", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Using $r_{b,\mathrm{eff}}^{(j)}$ rather than the nominal shell radius $r_{b}$ ensures that the normalized progress criterion in (26 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is applied consistently to both unretracted and retracted baits.

<!-- chunk {"id": "body-0086", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Supplementary Progress Criteria: In cluttered regions, obstacle geometry may limit the translational displacement attainable by a candidate, even when its terminal state provides improved clearance or a more favorable orientation for subsequent expansion. To retain such locally useful motion segments when the displacement condition in (26 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is not satisfied, the feasibility gate can additionally evaluate clearance-gain and heading-alignment tests. When enabled, the clearance-gain test compares the obstacle clearance of the robot placement at the candidate endpoint with that at the selected node $n_{\mathrm{s}}$. A candidate satisfies the clearance-gain criterion if the obstacle clearance at its terminal position $\mathbf{p}_{N}^{(j)}$ exceeds that at the selected-node position $\mathbf{p}_{s}$ by at least a prescribed margin $\Delta_{\mathrm{clear}}>0$.

<!-- chunk {"id": "body-0087", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

The clearance values can be obtained, for example, from a Euclidean distance field (EDF) computed from the occupancy map via an exact Euclidean distance transform. Alternative geometric clearance measures may be used when an EDF is unavailable. Similarly, the heading-alignment test evaluates whether the terminal orientation reduces the angular error relative to the target orientation encoded in $\mathbf{x}_{\mathrm{b}}^{(j)}$, as defined in the expansion stage. This criterion discourages retrograde or poorly aligned terminal orientations while retaining candidates that establish a more favorable orientation for subsequent bait-guided expansions, even when their displacement under (26 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is limited.

<!-- chunk {"id": "body-0088", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

Let $\operatorname{Prog}(c^{(j)})$ denote the resulting progress decision. This condition is satisfied when the normalized-displacement criterion in (26 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is met or when at least one enabled supplementary criterion is satisfied. Regardless of the progress criterion used, collision safety in (24 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) remains mandatory. Accordingly, the accepted candidate set is defined as where $\operatorname{Safe}(\tau^{(j)})$ denotes satisfaction of (24 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). Candidates that fail either requirement are discarded.

<!-- chunk {"id": "body-0089", "role": "body", "section": "Feasibility Gating", "weight": 1.0} -->

If $\mathcal{C}_{\mathrm{Acc}}=\emptyset$, no child node is added from the current expansion, and the selected node $n_{\mathrm{s}}$ is treated as a dead end.

<!-- chunk {"id": "body-0090", "role": "body", "section": "Top-$k$ Selection", "weight": 1.0} -->

Following feasibility gating, top-$k$ selection restricts tree insertion to a limited number of low-cost candidates. Without this restriction, admitting every candidate in $\mathcal{C}_{\mathrm{Acc}}$ would create a wide set of sibling branches, including candidates with comparatively high costs. Moreover, since UCB-based selection assigns maximal priority to unvisited children, the search would initially allocate effort to each newly inserted sibling before revisiting previously explored branches. To control this breadth-oriented growth, we retain at most $k_{b}$ accepted candidates. Accordingly, for a nonempty accepted candidate set $\mathcal{C}_{\mathrm{Acc}}$ (i.e., $\mathcal{C}_{\mathrm{Acc}}\neq\emptyset$), we define the effective branching factor $k_{\mathrm{eff}}\in\mathbb{N}_{>0}$ as where $k_{b}\in\mathbb{N}_{>0}$ is the branching limit.

<!-- chunk {"id": "body-0091", "role": "body", "section": "Top-$k$ Selection", "weight": 1.0} -->

The retained candidate set $\mathcal{C}_{k}$ is selected according to where the minimization is taken over all subsets $\mathcal{S}\subseteq\mathcal{C}_{\mathrm{Acc}}$ satisfying $|\mathcal{S}|=k_{\mathrm{eff}}$. Accordingly, $\mathcal{C}_{k}$ contains $k_{\mathrm{eff}}\leq k_{b}$ accepted candidates with the lowest costs. For each $c^{(j)}\in\mathcal{C}_{k}$, the terminal state $\mathbf{x}_{N}^{(j)}$ is added as a child node $n_{j}$ of $n_{\mathrm{s}}$, while the associated pair $(\mathbf{U}^{(j)},\tau^{(j)})$ is stored on the corresponding incoming edge, consistently with the tree representation introduced above.

<!-- chunk {"id": "body-0092", "role": "body", "section": "Top-$k$ Selection", "weight": 1.0} -->

At insertion, the incoming-edge cost and initial node statistics are assigned as Since all $B_{\mathrm{ret}}$ potential candidates have already been generated and cost-evaluated within the same GPU batch, top-$k$ selection is performed directly on the costs of the accepted candidates without additional trajectory optimization. This rule decouples the number of candidates evaluated in parallel, $B_{\mathrm{ret}}$, from the number of branches permanently introduced into the tree, $k_{\mathrm{eff}}$. Consequently, it controls the branching factor, limits memory growth and subsequent UCB-selection overhead, and promotes asymmetric tree growth toward lower-cost branches. At the same time, choosing $k_{b}>1$ allows the search to retain multiple low-cost candidates associated with different bait directions, thereby preserving alternative local expansion directions for subsequent tree exploration.

<!-- chunk {"id": "body-0093", "role": "body", "section": "Top-$k$ Selection", "weight": 1.0} -->

The branching limit $k_{b}$ may either be held fixed at a prescribed value throughout the search (e.g., $k_{b}=4$) or, in variants that permit repeated expansion of a node, adapted online as a function of that node's visit count using progressive widening. In either case, (28 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) ensures that the selection remains well-defined when fewer than $k_{b}$ candidates pass feasibility gating.

<!-- chunk {"id": "body-0094", "role": "body", "section": "V-D Proposal Adaptation and Backpropagation", "weight": 1.0} -->

Following feasibility gating and top-$k$ selection, our proposed framework uses the candidate-cost statistics to perform two complementary updates. First, the normalized candidate weights and optimized control sequences are used to adapt the MPPI nominal control mean, thereby providing a warm start for subsequent expansions. Second, an expansion-level scalar backup cost formed from the candidates retained by top-$k$ selection, $\mathcal{C}_{k}$, is backpropagated along the selected tree path to update the visit counts and edge-cost-seeded reward statistics used by UCB selection. The following subsections define the statistical weighting, control-mean adaptation, and cost-based backpropagation operations.

<!-- chunk {"id": "body-0095", "role": "body", "section": "Cost Normalization and Statistical Weighting", "weight": 1.0} -->

Let $B_{\mathrm{Acc}}=|\mathcal{C}_{\mathrm{Acc}}|$ denote the number of accepted candidates, and assume $\mathcal{C}_{\mathrm{Acc}}\neq\emptyset$. We first define the minimum and maximum costs within the accepted candidate set as To improve numerical stability across expansion steps, we apply min--max normalization to the accepted candidate costs before computing their corresponding weights, as direct exponential weighting of raw costs with substantially different magnitudes and spreads may lead to numerical underflow and excessive concentration of the weight distribution.

<!-- chunk {"id": "body-0096", "role": "body", "section": "Cost Normalization and Statistical Weighting", "weight": 1.0} -->

Using the cost extrema $J_{\min}$ and $J_{\max}$ defined in (31 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), the normalized cost associated with each candidate $c^{(j)}\in\mathcal{C}_{\mathrm{Acc}}$ is then computed as where $\varepsilon>0$ is a small constant that prevents division by zero when the accepted candidate costs are identical and improves numerical stability when their range is very small. The corresponding normalized candidate weights are then computed as where $\beta_{\mathrm{w}}>0$, distinct from the MPPI temperature $\lambda$, is the candidate-level weighting temperature that controls selectivity. Specifically, smaller values of $\beta_{\mathrm{w}}$ concentrate the weights on lower-cost candidates, whereas larger values produce a more uniform distribution.

<!-- chunk {"id": "body-0097", "role": "body", "section": "Cost Normalization and Statistical Weighting", "weight": 1.0} -->

By construction, the weights satisfy $\sum_{c^{(j)}\in\mathcal{C}_{\mathrm{Acc}}}w^{(j)}=1,$ with lower-cost candidates receiving larger weights. Moreover, the min--max normalization in (32 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) makes the weighting depend on relative cost differences within the current expansion rather than on the absolute cost scale.

<!-- chunk {"id": "body-0098", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

As reviewed in Section IV-A, MPPI samples control perturbations $\delta\mathbf{u}_{k}$ about a nominal control sequence $\mathbf{U}=\{\mathbf{u}_{k}\}_{k=0}^{N-1}$ under the exploration covariance $\boldsymbol{\Sigma}_{\mathbf{u}}$ and iteratively refines $\mathbf{U}$ according to. In a conventional receding-horizon implementation, $\mathbf{U}$ is typically initialized using a default nominal sequence, commonly a zero-control sequence when no prior solution is available, and then warm-started across successive control cycles. Specifically, after the first control input $\mathbf{u}_{0}$ is applied to the robot, the remaining optimized controls are shifted forward and reused to initialize the next optimization, thereby exploiting the temporal continuity between successive closed-loop states.

<!-- chunk {"id": "body-0099", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

In the proposed framework, by contrast, MPPI is employed as a local trajectory optimizer at each selected node $n_{\mathrm{s}}$, rather than as the closed-loop controller that directly commands the robot. Starting from the associated state $\mathbf{x}_{s}$, the batched optimizer executes $N_{\mathrm{opt}}$ refinement iterations over the local optimization problems induced by the retained bait set $\mathcal{B}_{\mathrm{ret}}$, where $N_{\mathrm{opt}}\in\mathbb{N}_{>0}$ specifies the number of MPPI refinement iterations allocated to each tree expansion.

<!-- chunk {"id": "body-0100", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

In this context, the MPPI-based tree-expansion setting differs from conventional receding-horizon execution in two important respects. First, the optimized control sequences generated at $n_{\mathrm{s}}$ are not immediately applied to the robot. Consequently, neither an executed first control input nor a subsequent closed-loop state is available for constructing the usual shifted-horizon initialization. Second, all retained-bait optimizations are solved concurrently within a common GPU batch. Although sequential per-bait optimization could initialize each local problem using the solution obtained for the preceding bait, such an approach would introduce an arbitrary dependence on bait ordering and serialize the computation, thereby eliminating the computational benefits of batched execution discussed in Section V-B2 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0101", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

Accordingly, the proposed framework constructs a common warm-start sequence $\mathbf{U}_{\mathrm{ws}}$ using the optimized control sequences and cost-derived statistics of the accepted candidates $\mathcal{C}_{\mathrm{Acc}}$, and supplies it simultaneously to all retained-bait optimizations in the subsequent expansion. When no transferred control information is available, as in the initial tree expansion, $\mathbf{U}_{\mathrm{ws}}$ is initialized using the default nominal sequence. Thereafter, the adapted warm start shifts the nominal control sequence toward patterns associated with low-cost motion segments that advance toward the goal, while the fixed exploration covariance $\boldsymbol{\Sigma}_{\mathbf{u}}$ preserves stochastic exploration. Compared with repeated initialization from the default nominal sequence, the transferred control information provides a more informative warm start, enabling MPPI to generate higher-quality trajectories with a smaller refinement budget $N_{\mathrm{opt}}$.

<!-- chunk {"id": "body-0102", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

(a) Nearly uniform weights (high $\overline{\mkern-3.5muE\mkern-1.0mu}$; moment-matching regime).

<!-- chunk {"id": "body-0103", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

(b) Single dominant weight (low $\overline{\mkern-3.5muE\mkern-1.0mu}$; winner-step regime).

<!-- chunk {"id": "body-0104", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

Fig. 2: Illustration of the ESS-guided mean-update regimes for an accepted candidate set with BAcc = 4. In (a), the nearly uniform weights yield ESS ≈ 3.97 and $\overline{\mkern-3.5muE\mkern-1.0mu}\approx 0.99$, illustrating the moment-matching regime, in which information from multiple accepted candidates is aggregated. In (b), a single dominant weight yields ESS ≈ 1.46 and $\overline{\mkern-3.5muE\mkern-1.0mu}\approx 0.37$, illustrating the winner-step regime, in which the nominal control mean is updated toward the corresponding control sequence. The broken vertical axis in (b) magnifies the interval below 0.10 to improve the visibility of the smaller weights.

<!-- chunk {"id": "body-0105", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

To formalize this adaptation, let $\boldsymbol{\mu}_{k}^{-}\in\mathbb{R}^{n_{u}}$ and $\boldsymbol{\mu}_{k}^{+}\in\mathbb{R}^{n_{u}}$ denote the nominal control means before and after the current update, respectively, at discrete time index $k\in\{0,\ldots,N-1\}$. To determine whether the mean update should aggregate information from several accepted candidates or rely on a dominant low-cost candidate, we characterize the distribution of the normalized candidate weights in (33 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) using the ESS.

<!-- chunk {"id": "body-0106", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

Specifically, the ESS and its normalized form $\overline{\mkern-3.5muE\mkern-1.0mu}$ are defined as A value of $\overline{\mkern-3.5muE\mkern-1.0mu}$ near one indicates that the weights are nearly uniform across the accepted candidates, as illustrated in Fig. 2(a) ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), whereas smaller values indicate increasing dominance by one or a few candidates, as illustrated in Fig. 2(b) ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0107", "role": "body", "section": "ESS-Guided Control-Mean Adaptation", "weight": 1.0} -->

To supplement this distribution-level measure, we define the largest candidate weight as Together, $\overline{\mkern-3.5muE\mkern-1.0mu}$ and $w_{\max}$ indicate whether the candidate weights are distributed across several accepted candidates or dominated by a single low-cost candidate. Accordingly, we employ a hybrid mean-update mechanism comprising two regimes: a moment-matching regime that aggregates information from multiple accepted candidates and a winner-step regime that updates the nominal mean toward the control sequence of the dominant candidate. To select between these regimes, let $\eta_{\mathrm{ess}}\in(0,1]$ and $\eta_{w}\in(0,1]$ denote the normalized-ESS and maximum-weight thresholds, respectively. The update mode is then determined according to

<!-- chunk {"id": "body-0108", "role": "body", "section": "Moment-Matching Regime", "weight": 1.0} -->

When $\mathsf{mode}=\mathrm{moment}$, no single candidate dominates the weight distribution, as illustrated in Fig. 2(a) ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"). Accordingly, all accepted candidates contribute to the cost-weighted control mean The nominal control mean is then updated by exponential smoothing according to Here, $\alpha_{\mu}$ controls the influence of the cost-weighted control mean $\overline{\mathbf{u}}_{k}$ on the updated nominal mean $\boldsymbol{\mu}_{k}^{+}$. This moment-matching regime combines control information from multiple accepted candidates, assigning greater influence to lower-cost candidates while moderating changes relative to the prior mean $\boldsymbol{\mu}_{k}^{-}$.

<!-- chunk {"id": "body-0109", "role": "body", "section": "Moment-Matching Regime", "weight": 1.0} -->

The update in (38 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) can be interpreted as a cost-weighted moment-matching step related to those used in Cross-Entropy Method (CEM) formulations.

<!-- chunk {"id": "body-0110", "role": "body", "section": "Winner-Step Regime", "weight": 1.0} -->

When $\mathsf{mode}=\mathrm{winner}$, the accepted-candidate weight distribution favors a dominant low-cost candidate, as illustrated in Fig. 2(b) ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"). In this case, averaging over all accepted candidates may attenuate the corresponding low-cost control pattern. We therefore identify the minimum-cost candidate among those retained by top-$k$ selection as The nominal control mean is then updated toward the optimized control sequence of the winning candidate according to Here, $\eta_{\mu}$ controls the influence of the winning control $\mathbf{u}_{k}^{(j^{\star})}$ on the updated nominal mean $\boldsymbol{\mu}_{k}^{+}$.

<!-- chunk {"id": "body-0111", "role": "body", "section": "Winner-Step Regime", "weight": 1.0} -->

This winner-step regime preserves the dominant low-cost control pattern rather than averaging it with less competitive candidates, while limiting the deviation from the prior mean $\boldsymbol{\mu}_{k}^{-}$.

<!-- chunk {"id": "body-0112", "role": "body", "section": "Warm-Start Construction", "weight": 1.0} -->

After either update regime, the updated nominal means are assembled into the full-horizon sequence The warm-start sequence $\mathbf{U}_{\mathrm{ws}}$ supplied to the next MPPI expansion can be constructed in one of two forms. Specifically, the *full-sequence mode* retains the complete time-indexed mean sequence, whereas the *horizon-averaged mode* first computes its temporal average according to Accordingly, the warm-start sequence is defined as where $\mathbf{1}_{N}\in\mathbb{R}^{N}$ denotes a vector of ones. The two modes preserve different forms of information. The full-sequence mode transfers the complete temporal control structure learned during the preceding expansion and may therefore be advantageous when consecutive expansions have similar initial states and local objectives. However, its time-indexed structure may also encode timing information specific to the preceding selected state and bait geometry, which may not transfer effectively to a new expansion. By contrast, the horizon-averaged mode retains the aggregate low-cost control tendency while removing this expansion-specific timing information.

<!-- chunk {"id": "body-0113", "role": "body", "section": "Warm-Start Construction", "weight": 1.0} -->

Replicating $\overline{\boldsymbol{\mu}}^{+}$ across the prediction horizon therefore provides a common, stage-independent initialization from which each subsequent local MPPI optimization can construct a target-specific, time-varying control sequence through iterative refinement. For this reason, the horizon-averaged mode is used by default, while the full-sequence mode remains available as an alternative. In either mode, $\mathbf{U}_{\mathrm{ws}}$ initializes the iterative MPPI update, while the exploration covariance $\boldsymbol{\Sigma}_{\mathbf{u}}$ remains fixed.

<!-- chunk {"id": "body-0114", "role": "body", "section": "Cost-Based Backpropagation", "weight": 1.0} -->

Following control-mean adaptation, the costs of the candidates retained by top-$k$ selection are used to form an expansion-level scalar backup cost that is backpropagated along the selected tree path toward the root, thereby updating the visit counts and edge-cost-seeded reward statistics used by the UCB selection policy. To construct this backup cost, we consider two backpropagation modes: an *expected-cost mode*, which aggregates the costs of all retained candidates, and a *winner-cost mode*, which uses only the cost of the minimum-cost retained candidate.

<!-- chunk {"id": "body-0115", "role": "body", "section": "Expected-Cost Mode", "weight": 1.0} -->

The candidate weights $w^{(j)}$ in (33 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) are normalized over the accepted set $\mathcal{C}_{\mathrm{Acc}}$, whereas the expected-cost statistic is formed only from the retained set $\mathcal{C}_{k}$. Accordingly, for $\mathcal{C}_{k}\neq\emptyset$, the corresponding weights are renormalized over $\mathcal{C}_{k}$ as so that $\sum_{c^{(j)}\in\mathcal{C}_{k}}w_{\mathrm{ret}}^{(j)}=1$.

<!-- chunk {"id": "body-0116", "role": "body", "section": "Expected-Cost Mode", "weight": 1.0} -->

Using these weights, the expansion-level expected cost is computed at the selected parent $n_{\mathrm{s}}$ as Thus, $\widehat{J}$ provides a parent-level summary of the relative costs of all candidates retained from the current expansion.

<!-- chunk {"id": "body-0117", "role": "body", "section": "Winner-Cost Mode", "weight": 1.0} -->

The winner-cost mode instead uses the cost of the minimum-cost candidate in $\mathcal{C}_{k}$, Let $n_{+}$ denote the child node instantiated from the candidate attaining $J_{\mathrm{win}}$. Whereas $\widehat{J}$ summarizes the expansion rooted at $n_{\mathrm{s}}$, $J_{\mathrm{win}}$ is the individual cost assigned to the motion segment from $n_{\mathrm{s}}$ to $n_{+}$ and is therefore associated with that child rather than with the parent expansion as a whole.

<!-- chunk {"id": "body-0118", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

Let $\mathsf{mode}_{\mathrm{bp}}\in\{\mathrm{expected},\mathrm{winner}\}$ denote the selected backpropagation mode. The scalar backup cost used in the current search iteration is then defined as The two modes provide different summaries of the same retained set $\mathcal{C}_{k}$. Expected-cost backpropagation incorporates the relative costs of all retained candidates through the parent-level statistic $\widehat{J}$, whereas winner-cost backpropagation emphasizes the minimum-cost retained motion segment through the child-level cost $J_{\mathrm{win}}$. No general preference is imposed between these alternatives; $\mathsf{mode}_{\mathrm{bp}}$ is treated as a configurable algorithmic choice whose effect is assessed empirically in Section VI-A5 Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0119", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

Importantly, the backpropagation mode $\mathsf{mode}_{\mathrm{bp}}$ is selected independently of the ESS-guided control-mean regime in (36 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). The latter determines how the MPPI nominal mean is adapted for subsequent expansions, whereas (46 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) selects the scalar cost used to update the tree statistics employed by UCB selection.

<!-- chunk {"id": "body-0120", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

Let $\mathcal{P}_{+}$ denote the path from the root node $n_{0}$ to $n_{+}$, comprising the tree path selected during the current iteration and the newly inserted edge from $n_{\mathrm{s}}$ to $n_{+}$. For both backpropagation modes, the update is initiated from the minimum-cost retained child $n_{+}$ and proceeds recursively toward the root along the selected path $\mathcal{P}_{+}$; the modes differ only in the scalar backup cost $J_{\mathrm{bp}}$ propagated along this path. For every node $n_{i}\in\mathcal{P}_{+}$, the cumulative reward and visit count are updated according to where the superscript $+$ denotes the values after the update.

<!-- chunk {"id": "body-0121", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

Together with the edge-cost initialization in (30 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), repeated application of (47 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) yields the edge-cost-seeded statistic in (13 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0122", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

More specifically, the edge initialization in (30 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) and the backup update in (47 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) serve complementary roles: the former evaluates the incoming motion segment when a child is inserted, whereas the latter propagates the outcome of the current expansion along $\mathcal{P}_{+}$. Since SI-MPPI does not execute a separate default-policy simulation after child insertion, $J_{\mathrm{bp}}$ serves as a cost-informed expansion return for backpropagation.

<!-- chunk {"id": "body-0123", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

For $n_{i}=n_{+}$, the incoming-edge cost satisfies $J_{i}^{\mathrm{edge}}=J_{\mathrm{win}}$. Consequently, in winner-cost mode, $J_{\mathrm{bp}}=J_{\mathrm{win}}$, so the same numerical cost contributes once through edge initialization and once through backpropagation, while the two contributions retain distinct algorithmic roles. In expected-cost mode, by contrast, the edge contribution remains $J_{\mathrm{win}}$, whereas the backup cost is $J_{\mathrm{bp}}=\widehat{J}$.

<!-- chunk {"id": "body-0124", "role": "body", "section": "Mode Selection and Tree Update", "weight": 1.0} -->

If $\mathcal{C}_{\mathrm{Acc}}=\emptyset$, no child is inserted and $n_{+}$ is undefined. In this case, a large finite failure cost $J_{\mathrm{fail}}>0$ is used in place of $J_{\mathrm{bp}}$, and (47 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is applied along the selected path from $n_{\mathrm{s}}$ to the root node $n_{0}$.

<!-- chunk {"id": "body-0125", "role": "body", "section": "V-E Goal-Directed Expansion and Termination", "weight": 1.0} -->

The four-stage planning cycle is repeated until an expansion yields a minimum-cost retained child $n_{+}$ whose state lies in the goal region $\mathcal{X}_{\mathrm{goal}}$, or until the iteration budget $I_{\max}$ is exhausted. To promote goal-directed expansion as the tree approaches the mission target, let $r_{\mathrm{goal}}>0$ denote the goal-directed activation radius. When the selected node $n_{\mathrm{s}}$ satisfies the goal workspace position $\mathbf{p}_{\mathrm{goal}}$ is incorporated into the structured bait set $\mathcal{B}$ according to the branching limit $k_{b}$. For $k_{b}>1$, $\mathbf{p}_{\mathrm{goal}}$ replaces one element of $\mathcal{B}$ while the remaining structured baits are retained.

<!-- chunk {"id": "body-0126", "role": "body", "section": "V-E Goal-Directed Expansion and Termination", "weight": 1.0} -->

This policy introduces a direct goal-oriented candidate while preserving alternative local expansion directions; thus, if the goal-directed candidate is rejected during the candidate-admission stage or not retained by top-$k$ selection due to its comparatively higher cost, the remaining baits can still support continued tree expansion, thereby improving robustness near the goal. For $k_{b}=1$, $\mathcal{B}$ is instead reduced to the singleton $\{\mathbf{p}_{\mathrm{goal}}\}$, ensuring that the local optimization is directed exclusively toward $\mathbf{p}_{\mathrm{goal}}$ while preventing a lower-cost exploratory candidate from occupying the single retained branch.

<!-- chunk {"id": "body-0127", "role": "body", "section": "V-E Goal-Directed Expansion and Termination", "weight": 1.0} -->

Since the goal-directed target $\mathbf{p}_{\mathrm{goal}}$ corresponds to the collision-free goal state $\mathbf{x}_{\mathrm{goal}}\in\mathcal{X}_{\mathrm{free}}$, it is retained directly without applying the radial-retraction rule in (17 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), while its effective expansion radius is computed according to (19 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). The resulting retained bait set is then processed through the same GPU-batched MPPI procedure.

<!-- chunk {"id": "body-0128", "role": "body", "section": "V-E Goal-Directed Expansion and Termination", "weight": 1.0} -->

Any resulting motion segment becomes eligible for tree integration only if its candidate belongs to the accepted set $\mathcal{C}_{\mathrm{Acc}}$ in (27 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) and is subsequently retained in $\mathcal{C}_{k}$ according to (29 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). Thus, the local expansion is biased toward $\mathbf{p}_{\mathrm{goal}}$ without requiring a separate terminal steering or optimization procedure.

<!-- chunk {"id": "body-0129", "role": "body", "section": "V-E Goal-Directed Expansion and Termination", "weight": 1.0} -->

Following tree integration, let $\mathbf{x}_{+}$ and $\mathbf{p}_{+}$ denote, respectively, the state and associated workspace position represented by $n_{+}$. A goal-reaching solution is identified when For the 2D navigation problem considered here, the goal-reaching condition in (49 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is evaluated according to where $\delta_{\mathrm{goal}}>0$ denotes the terminal-position tolerance. When (49 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is satisfied, the complete plan $\pi=(\Gamma,\mathbf{U}_{\Gamma})$ is recovered by concatenating the state and control trajectories stored along $\mathcal{P}_{+}$, the path from the root node $n_{0}\in\mathcal{V}$ to $n_{+}$. The resulting plan satisfies the mission-trajectory and boundary conditions in --.

<!-- chunk {"id": "body-0130", "role": "body", "section": "V-E Goal-Directed Expansion and Termination", "weight": 1.0} -->

Otherwise, the planning cycle continues, and the planner returns failure if no goal-reaching node is obtained before the iteration budget $I_{\max}$ is exhausted.

<!-- chunk {"id": "body-0131", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

1: Initial state xstart, goal state xgoal, iteration budget Imax; dynamics and MPPI parameters f, N, M, Nopt, λ, Σu; SI-MPPI parameters B, rb, η, kb, rgoal, δgoal, Jfail; proposal-adaptation and backpropagation parameters βw, ηess, ηw, αμ, ημ, modebp 2: Plan π = (Γ, UΓ) terminating in 𝒳goal, or failure 3: Initialize 𝒯 = (𝒱, ℰ) with root node n0 representing xstart 4: Initialize Uws using the default nominal sequence 11: Stage 2: Bait-Guided MPPI Expansion 13: if ∥ps − pgoal∥2 ≤ rgoal then 16: (ℬret, {rb, eff(j)}) ← AdaptiveBaitHandling (ℬ, ps) 22: 𝒞 ← GPUBatchedMPPI (xs, ℬret, Uws, Σu) 23: Stage 3: Candidate Admission and Tree Integration 24: 𝒞Acc ← {c(j) ∈ 𝒞 | Safe (τ(j)) ∧ Prog (c(j))} 30: keff ← min {kb,

<!-- chunk {"id": "body-0132", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

|𝒞Acc|} 31: 𝒞k ← SelectTopK (𝒞Acc, keff) 33: Stage 4: Proposal Adaptation and Backpropagation 34: {w(j)}c(j) ∈ 𝒞Acc ← ComputeCandidateWeights (𝒞Acc) 35: μ0: N − 1+ ← AdaptControlMean (Uws, 𝒞Acc, 𝒞k, {w(j) }) 37: Jbp ← ConstructBackupCost (𝒞k, {w(j)}, modebp) 39: if ∥p+ − pgoal∥2 ≤ δgoal then Algorithm 1 SI-MPPI Planning Cycle Algorithm 1 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") summarizes the complete SI-MPPI planning procedure.

<!-- chunk {"id": "body-0133", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

The algorithm initializes the search tree $\mathcal{T}=(\mathcal{V},\mathcal{E})$ at $\mathbf{x}_{\mathrm{start}}$ and the MPPI warm-start sequence $\mathbf{U}_{\mathrm{ws}}$ using the default nominal sequence (lines 1--2). It then executes the four-stage planning cycle for at most $I_{\max}$ iterations (line 3). During the selection stage, the tree $\mathcal{T}$ is recursively traversed using the UCB policy, with the edge-cost-seeded reward statistic defined in (13 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), yielding the selected node $n_{\mathrm{s}}$ and a Boolean flag $\chi_{\mathrm{s}}$ indicating whether it is eligible for expansion (line 4).

<!-- chunk {"id": "body-0134", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

If $\chi_{\mathrm{s}}=\mathrm{false}$, no valid expandable frontier has been identified and the current iteration is skipped (lines 5--7). For a valid selected frontier, the planner then proceeds to the bait-guided expansion stage. The structured bait set $\mathcal{B}$ is first generated according to (14 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(15 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) (line 8). When the goal-directed activation condition in (48 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is satisfied, one structured bait is replaced by $\mathbf{p}_{\mathrm{goal}}$ (lines 9--11).

<!-- chunk {"id": "body-0135", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

Subsequently, adaptive bait handling produces the retained set $\mathcal{B}_{\mathrm{ret}}$ and its effective expansion radii according to (16 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(19 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) (line 12). If no bait is retained, $n_{\mathrm{s}}$ is marked as a dead end and the failure cost $J_{\mathrm{fail}}$ is backpropagated along the selected tree path (lines 13--17).

<!-- chunk {"id": "body-0136", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

Otherwise, the local optimization problems associated with the retained baits are solved concurrently by GPU-batched MPPI, yielding the transient candidate set $\mathcal{C}$ defined in (23 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) (line 18). With the transient candidate set available, the candidate-admission stage applies the collision-safety and progress conditions to obtain $\mathcal{C}_{\mathrm{Acc}}$ according to (27 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) (line 19). If the accepted set is empty, the same dead-end and failure-cost update is applied (lines 20--24).

<!-- chunk {"id": "body-0137", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

Otherwise, the effective branching factor is computed using (28 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), the lowest-cost accepted candidates are retained according to (29 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), and their motion segments are integrated into $\mathcal{T}$ (lines 25--27). During this integration, each newly inserted child is edge-cost seeded according to (30 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). The minimum-cost retained child resulting from this integration is denoted by $n_{+}$.

<!-- chunk {"id": "body-0138", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

Following tree integration, the final stage first normalizes and weights the accepted candidate costs according to (32 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(33 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) (line 28).

<!-- chunk {"id": "body-0139", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

The resulting weight distribution then determines the ESS-guided control-mean regime in (36 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")); the nominal mean is updated using either (38 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) or (40 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), and the next warm-start sequence is constructed according to (42 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via

<!-- chunk {"id": "body-0140", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

Monte Carlo Tree Expansion")) (lines 29--30).

<!-- chunk {"id": "body-0141", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

Next, the selected backpropagation mode determines the expansion-level backup cost $J_{\mathrm{bp}}$ according to (46 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), which is propagated from $n_{+}$ toward the root node $n_{0}$ using (47 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) (lines 31--32). After completing these updates, $n_{+}$ is evaluated using the goal-reaching condition in (50 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0142", "role": "body", "section": "V-F Algorithmic Summary", "weight": 1.0} -->

If the condition is satisfied, the complete plan $\pi=(\Gamma,\mathbf{U}_{\Gamma})$ is recovered from the $n_{0}$-to-$n_{+}$ path and returned (lines 33--36). Otherwise, the four-stage planning cycle proceeds to the next iteration; if the iteration budget is exhausted without obtaining a goal-reaching node, the algorithm returns failure (lines 37--38).

<!-- chunk {"id": "body-0143", "role": "body", "section": "Results and Analysis", "weight": 1.0} -->

This section evaluates our proposed framework for kinodynamic motion planning in large-scale, cluttered environments through simulation-based comparisons against three baseline planners and an ablation study of its key components.

<!-- chunk {"id": "body-0144", "role": "body", "section": "Results and Analysis", "weight": 1.0} -->

(a) Random Obstacle Field (Rand) (b) Cave Map (Cave) (c) Four-Moons Maze (4Moons) (d) Moon-Gate Maze (MGate) Fig. 3: Benchmark $$100\text{\,}\mathrm{m}$\times$100\text{\,}\mathrm{m}$$ occupancy-grid maps used in the offline planning evaluation, where white and black cells depict free and occupied space, respectively, while green and purple markers indicate the robot’s start and goal poses shared by all planners.

<!-- chunk {"id": "body-0145", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

In this study, we consider kinodynamic planning for a differential-drive robot navigating in static, cluttered 2D environments represented by binary occupancy grids. The forward-Euler discretization of the differential-drive kinematic model used for trajectory propagation is given by where $\mathbf{x}_{k}=[\mathbf{p}_{k}^{\top},\theta_{k}]^{\top}$ and $\mathbf{u}_{k}=[v_{k},\omega_{k}]^{\top}$ denote the robot state and nominal control input, respectively, $\mathbf{p}_{k}=[x_{k},y_{k}]^{\top}$ is the Cartesian position, $\theta_{k}$ is the heading angle, and $v_{k}$ and $\omega_{k}$ are the commanded linear and angular velocities.

<!-- chunk {"id": "body-0146", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

Here, $T_{s}=1/f_{c}$ denotes the discrete-time sampling interval associated with the control frequency $f_{c}$, while $\mathbf{w}_{k}$ is the perturbed control input defined. For deterministic kinodynamic propagation, the injected control perturbation is set to $\delta\mathbf{u}_{k}=\mathbf{0}$, and hence $\mathbf{w}_{k}=\mathbf{u}_{k}$.

<!-- chunk {"id": "body-0147", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

Throughout the reported SI-MPPI simulations, the robot and algorithm parameters are fixed to the values specified below unless a parameter is explicitly varied in an ablation study.

<!-- chunk {"id": "body-0148", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The bait-screening and candidate-collision conditions in (16 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) and (24 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), respectively, are evaluated using the same rectangular robot-footprint model, with length $0.5\text{\,}\mathrm{m}$, width $0.4\text{\,}\mathrm{m}$, and a $0.05\text{\,}\mathrm{m}$ safety buffer; for candidate-trajectory validation, the index set $\mathcal{K}_{\mathrm{chk}}$ in (25 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning

<!-- chunk {"id": "body-0149", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

via Monte Carlo Tree Expansion")) is constructed using $s_{\mathrm{chk}}=5$.

<!-- chunk {"id": "body-0150", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The goal-reaching condition in (50 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is evaluated using $\delta_{\mathrm{goal}}=$1.0\text{\,}\mathrm{m}$$. Each tree expansion generates $B=8$ structured baits according to (14 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(15 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), with nominal bait radius $r_{b}=$5.0\text{\,}\mathrm{m}$$.

<!-- chunk {"id": "body-0151", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

Geometrically invalid baits are retracted using $\eta=0.8$ in (17 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). Consistent with the default evaluation setting, $\operatorname{Prog}(c^{(j)})$ is instantiated solely by the normalized-displacement criterion in (26 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) with $\eta_{\mathrm{dist}}=0.8$; the optional clearance-gain and heading-alignment tests are disabled. Goal-directed expansion is activated within $r_{\mathrm{goal}}=$5.0\text{\,}\mathrm{m}$$ according to (48 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0152", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The fixed-retention form of the top-$k$ rule in (28 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(29 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) retains at most $k_{b}=3$ accepted candidates from each expansion. The search budget is $I_{\max}=800$ iterations, and an unsuccessful expansion is assigned the large finite failure cost $J_{\mathrm{fail}}=10^{9}$.

<!-- chunk {"id": "body-0153", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

For each retained bait, the GPU-batched MPPI optimization evaluates $M=1120$ sampled trajectories per refinement iteration and performs $N_{\mathrm{opt}}=4$ refinement iterations. The prediction horizon contains $N=120$ control intervals at $f_{c}=$10\text{\,}\mathrm{Hz}$$; consequently, $T_{s}=1/f_{c}=$0.1\text{\,}\mathrm{s}$$ and the horizon duration is $NT_{s}=$12.0\text{\,}\mathrm{s}$$. The covariance of the Gaussian control perturbations in is held fixed throughout the search at $\boldsymbol{\Sigma}_{\mathbf{u}}=0.25\mathbf{I}_{2}$. The MPPI temperature $\lambda$ in and the exploration parameter $\nu$ in are set to $10.0$ and $100$, respectively.

<!-- chunk {"id": "body-0154", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The nominal control sequence $\mathbf{U}$ in is initialized for the first expansion by repeating $\boldsymbol{\mu}_{0}=[0.3,0.05]^{\top}$ across the $N$-step prediction horizon and is subsequently warm-started using the horizon-averaged mode in (42 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). Following MPPI optimization, the resulting control sequences are smoothed using a Savitzky--Golay filter with window length $51$ and polynomial order $3$.

<!-- chunk {"id": "body-0155", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

Additionally, to enhance planning efficiency, the warm-start sequence $\mathbf{U}_{\mathrm{ws}}$ in (42 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is replicated for each retained bait $\mathbf{b}^{(j)}$ at the selected node $n_{\mathrm{s}}$, with its first $K$ angular-velocity inputs initialized as where $\omega_{\mathrm{ws},k}$ is the warm-start angular velocity, $\omega_{\mathrm{bait}}^{(j)}=(\varphi^{(j)}-\theta_{s})/(KT_{s})$ is the desired yaw rate toward $\mathbf{b}^{(j)}$, and $\varphi^{(j)}$ denotes the bearing angle from the selected-node position

<!-- chunk {"id": "body-0156", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

For candidate-level statistical adaptation, the normalization constant in (32 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) and the candidate-weighting temperature in (33 Cost Normalization and Statistical Weighting ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) are set to $\varepsilon=10^{-6}$ and $\beta_{\mathrm{w}}=0.3$, respectively.

<!-- chunk {"id": "body-0157", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The regime-selection rule in (36 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) uses $\eta_{\mathrm{ess}}=0.3$ and $\eta_{w}=0.55$, while the moment-matching and winner-step gains in (38 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) and (40 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) are set to $\alpha_{\mu}=0.3$ and $\eta_{\mu}=0.8$, respectively.

<!-- chunk {"id": "body-0158", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

For tree selection and backpropagation, the UCB coefficient in is set to $c_{\mathrm{ucb}}=0.2$, and the expected-cost mode is selected by setting $\mathsf{mode}_{\mathrm{bp}}=\mathrm{expected}$ in (46 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0159", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

For the 2D navigation task, the task-dependent state cost $q(\cdot)$ used in the instantaneous running cost $\widetilde{q}$, and hence in the candidate evaluation in (21 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), is decomposed into bait-tracking and obstacle-avoidance costs as The bait-tracking cost $q_{\mathrm{bait}}(\mathbf{x};\mathbf{x}_{\mathrm{b}})=(\mathbf{x}-\mathbf{x}_{\mathrm{b}})^{\top}\mathbf{Q}(\mathbf{x}-\mathbf{x}_{\mathrm{b}})$ penalizes deviation from the desired bait state and thereby guides the local optimization toward it, where $\mathbf{Q}$ is the state-error weighting matrix.

<!-- chunk {"id": "body-0160", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The obstacle-avoidance cost is defined as $q_{\mathrm{obs}}(\mathbf{x})=w_{\mathrm{obs}}\mathbb{I}_{\mathrm{obs}}(\mathbf{x})$, where $\mathbb{I}_{\mathrm{obs}}(\mathbf{x})$ is a Boolean indicator that equals one when the state is in collision with an obstacle or lies outside the workspace, and zero otherwise, while $w_{\mathrm{obs}}$ is the corresponding penalty weight. In addition to the state cost $q(\cdot)$ and the quadratic control cost $q_{\mathbf{u}}$, the instantaneous running cost $\widetilde{q}$ includes the optional cruise-speed cost which encourages the robot to operate near its maximum admissible linear velocity.

<!-- chunk {"id": "body-0161", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

Here, $v_{\mathrm{a}}=v+\delta v$ during sampled MPPI rollout evaluation, whereas $v_{\mathrm{a}}=v$ during deterministic candidate reevaluation. Within the scope of this work, the state-error and control-effort weighting matrices are set to $\mathbf{Q}=\operatorname{diag}$ and $\mathbf{R}=\operatorname{diag}$, respectively, while the obstacle-avoidance weight is set to $w_{\mathrm{obs}}=10^{4}$. The cruise-speed cost is disabled by setting $w_{c}=0$, and the terminal-progress coefficient in (22 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is set to $\alpha=1.2$.

<!-- chunk {"id": "body-0162", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

The bait-generation rule in (15 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) is specialized to the planar case ($d=2$) using the heading $\theta_{s}$ associated with the selected state $\mathbf{x}_{s}$. Specifically, the bait directions are where $j\in\{1,\ldots,B\}$ and $\Delta\alpha=\pi/B$. Thus, the angular offsets are uniformly distributed over $-\pi/2,\pi/2)$, placing the baits along a forward semicircular arc centered at the selected-node position $\mathbf{p}_{s}$.

<!-- chunk {"id": "body-0163", "role": "body", "section": "Planning Setup", "weight": 1.0} -->

For each retained bait $\mathbf{b}^{(j)}$, the corresponding target heading $\theta_{\mathrm{b}}^{(j)}$ is set by default to the bearing from $\mathbf{b}^{(j)}$ toward the goal position $\mathbf{p}_{\mathrm{goal}}$.

<!-- chunk {"id": "body-0164", "role": "body", "section": "Baselines and Benchmark Environments", "weight": 1.0} -->

To assess the performance of SI-MPPI, we compare it against kinodynamic MCTS \[, LQR-RRT^∗^, and Informed Kinodynamic RRT^∗^ (IK-RRT^∗^). The kinodynamic MCTS baseline shares the UCB-based tree-selection principle with SI-MPPI but expands the tree using a finite set of discrete steering macro-actions and subsequent simulation rollouts rather than continuous-control MPPI optimization. It therefore helps isolate the contribution of the proposed bait-guided, optimization-based expansion mechanism. LQR-RRT^∗^ provides a sampling-based kinodynamic baseline that combines LQR-based local steering with RRT^∗^ parent selection and rewiring. IK-RRT^∗^ is adapted from Informed RRT^∗^ by replacing geometric edge extension with forward-simulated differential-drive steering while retaining informed sampling and RRT^∗^ optimization.

<!-- chunk {"id": "body-0165", "role": "body", "section": "Baselines and Benchmark Environments", "weight": 1.0} -->

All methods are implemented in Python and evaluated on the same computing platform equipped with an NVIDIA GeForce GTX 1660 Ti laptop GPU. SI-MPPI executes its sampled trajectory rollouts on the GPU using PyCUDA, whereas tree management and the three kinodynamic baselines execute on the CPU. To ensure a fair and computationally tractable comparison on the large-scale benchmark maps, we adapted existing baseline implementations to shared evaluation settings---a common occupancy-grid representation, rectangular footprint model, and unified logging pipeline---and introduced targeted implementation refinements while preserving each planner's defining algorithmic mechanisms and method-specific termination criteria. Among these refinements, the LQR-RRT^∗^ implementation employs a Joseph-stabilized Riccati update to improve finite-precision numerical stability and accelerate convergence of the LQR steering process toward its target state. Source code, parameter files, maps, and benchmarking scripts are provided in the accompanying open-source repository.

<!-- chunk {"id": "body-0166", "role": "body", "section": "Baselines and Benchmark Environments", "weight": 1.0} -->

In order to assess the effectiveness of the proposed framework in cluttered environments, we consider four static binary occupancy-grid maps, each spanning $$100\text{\,}\mathrm{m}$\times$100\text{\,}\mathrm{m}$$ and posing a distinct type of planning difficulty, as shown in Fig. 3. More precisely, the *Random Obstacle Field* (hereafter referred to as Rand) contains spatially distributed clutter, while the *Cave Map* (Cave) combines irregular, extended obstacles with multiple open regions; the *Four-Moons Maze* (4Moons) contains repeated concave obstacles that create local traps and alternative passages, whereas the *Moon-Gate Maze* (MGate) contains narrow gated passages and symmetric detours. For each benchmark configuration, the start and goal poses are fixed across all methods, with positions given in meters and headings in degrees.

<!-- chunk {"id": "body-0167", "role": "body", "section": "Baselines and Benchmark Environments", "weight": 1.0} -->

Across all environments and methods, the maximum linear velocity is set to $v_{\max}=$2.0\text{\,}\mathrm{m}\text{\,}{\mathrm{s}}^{-1}$$, while the continuous-control planners use a maximum angular velocity of $\omega_{\max}=$3.0\text{\,}\mathrm{rad}\text{\,}{\mathrm{s}}^{-1}$$. Kinodynamic MCTS instead uses discrete steering macro-actions with a maximum steering angle of $0.12\text{\,}\mathrm{rad}$, selected empirically since larger steering angles consistently degraded its planning performance.

<!-- chunk {"id": "body-0168", "role": "body", "section": "Performance Metrics", "weight": 1.0} -->

To assess kinodynamic planning performance, we employ metrics of mission success, search complexity, and trajectory quality, with each successful run yielding a feasible plan $\pi\in\Pi_{\mathrm{feas}}$ that serves as a practical approximation to the optimal plan $\pi^{\star}$. Mission success is quantified by the success rate $P_{\mathrm{succ}}$, defined as the fraction of trials in which the planner returns a collision-free plan satisfying the terminal-position condition in (50 Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) within the allocated computational budget. Search complexity is characterized by the planning time $T_{\mathrm{plan}}$, the convergence time $T_{\mathrm{conv}}$, and the number of tree nodes $N_{\mathrm{tree}}$, which together capture computational effort and search-tree growth.

<!-- chunk {"id": "body-0169", "role": "body", "section": "Performance Metrics", "weight": 1.0} -->

Specifically, $T_{\mathrm{plan}}$ is the wall-clock time from planning initiation until the planner terminates and returns its reported plan, whereas $T_{\mathrm{conv}}$ is the wall-clock time from planning initiation until the last improvement of the best solution cost (cf. ). For the RRT^∗^-based baselines, which continue to refine their solutions until their iteration budgets are exhausted, $T_{\mathrm{conv}}$ is generally smaller than $T_{\mathrm{plan}}$, and the difference $T_{\mathrm{plan}}-T_{\mathrm{conv}}$ corresponds to computation that yields no further improvement. Since SI-MPPI and MCTS terminate upon returning the first feasible goal-reaching plan, their final cost is attained at termination, i.e., $T_{\mathrm{conv}}=T_{\mathrm{plan}}$; accordingly, only $T_{\mathrm{plan}}$ is reported for these planners.

<!-- chunk {"id": "body-0170", "role": "body", "section": "Performance Metrics", "weight": 1.0} -->

Finally, $N_{\mathrm{tree}}$ denotes the number of nodes in the search tree at termination.

<!-- chunk {"id": "body-0171", "role": "body", "section": "Performance Metrics", "weight": 1.0} -->

In addition to search complexity, robot trajectory quality is characterized by the path length $\ell_{\Gamma}$, angular jitter $\sigma_{\omega}$, and root-mean-square angular acceleration $a_{\omega,\mathrm{rms}}$, which collectively capture path efficiency and steering smoothness. For each successful plan, these metrics are evaluated from the position sequence $\{\mathbf{p}_{k}\}_{k=0}^{L}$ and angular-rate sequence $\{\omega_{k}\}_{k=0}^{L-1}$.

<!-- chunk {"id": "body-0172", "role": "body", "section": "Performance Metrics", "weight": 1.0} -->

Here, $L$ denotes the mission horizon of the returned plan, i.e., the number of control intervals in $\mathbf{U}_{\Gamma}$; $\mathbf{p}_{k}$ is the planar-position component of the $k$th state in $\Gamma$; and $\omega_{k}$ is the angular-velocity component of the $k$th control $\mathbf{u}_{k}$ in $\mathbf{U}_{\Gamma}$. The path length is computed as while the angular jitter $\sigma_{\omega}$ is defined as the standard deviation of $\{\omega_{k}\}_{k=0}^{L-1}$. The root-mean-square (RMS) angular acceleration is given by where $T_{s}$ is the control sampling interval introduced in (51 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0173", "role": "body", "section": "Performance Metrics", "weight": 1.0} -->

A smaller $\ell_{\Gamma}$ indicates a shorter path, whereas lower values of $\sigma_{\omega}$ and $a_{\omega,\mathrm{rms}}$ indicate reduced angular-rate variation and smoother steering changes, respectively. Notably, the success rate $P_{\mathrm{succ}}$ is computed over all trials, whereas the search-complexity and trajectory-quality metrics are evaluated only over successful runs.

<!-- chunk {"id": "body-0174", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Table I Performance Metrics ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") reports the offline planning performance of SI-MPPI and the three kinodynamic baselines over five trials per planner on each of the four benchmark maps, with Figs.

<!-- chunk {"id": "body-0175", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

4 Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")--7 Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") visualizing the trajectories and explored trees from the trial yielding the shortest path in each case.^11^ 1 The IK-RRT^∗^ informed-sampling ellipse, shown in yellow in Fig. 4(c) Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), is omitted from the subsequent IK-RRT^∗^ panels for visual clarity. In these trials, all planners successfully generate collision-free, goal-reaching trajectories through the cluttered environments (i.e., $P_{\mathrm{succ}}=100\%$) under the specified benchmark settings; accordingly, the comparison focuses on search complexity and trajectory quality.

<!-- chunk {"id": "body-0176", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Across all maps, SI-MPPI achieves the lowest angular jitter $\sigma_{\omega}$ and RMS angular acceleration $a_{\omega,\mathrm{rms}}$, while maintaining the smallest search trees in terms of $N_{\mathrm{tree}}$. In particular, its $a_{\omega,\mathrm{rms}}$ is lower by a factor of approximately $4.8$--$7.9$ relative to MCTS and $22$--$37$ relative to the RRT^∗^-based baselines, owing to the combined effects of cost-weighted MPPI control updates, the control-effort penalty, and Savitzky--Golay filtering applied to the optimized control sequences. Moreover, SI-MPPI generates smaller search trees than all three baselines on every map, frequently by more than an order of magnitude. This compactness reflects both the top-$k$ admission rule, which retains at most $k_{b}=3$ candidates per expansion, and the representation of each full-horizon, MPPI-optimized motion segment by a single child node.

<!-- chunk {"id": "body-0177", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

In contrast, no planner consistently achieves the lowest planning time $T_{\mathrm{plan}}$ and path length $\ell_{\Gamma}$ across all maps. The remainder of this analysis therefore examines these map-dependent trade-offs.

<!-- chunk {"id": "body-0178", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

In terms of planning time $T_{\mathrm{plan}}$, SI-MPPI achieves the lowest average planning time on Cave ($T_{\mathrm{plan}}=$5.48\text{\,}\mathrm{s}$$) and ranks second on Rand and 4Moons, whereas MCTS leads on the remaining three maps, benefiting from its relatively inexpensive discrete macro-action expansions. Notably, on 4Moons, SI-MPPI and MCTS achieve comparable planning times ($3.95\text{\,}\mathrm{s}$ and $3.37\text{\,}\mathrm{s}$, respectively), yet SI-MPPI yields the shortest mean path length among all planners ($\ell_{\Gamma}=$111.69\text{\,}\mathrm{m}$$), approximately $47\%$ shorter than that of MCTS ($\ell_{\Gamma}=$209.79\text{\,}\mathrm{m}$$).

<!-- chunk {"id": "body-0179", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

On MGate, however, SI-MPPI requires its longest average planning time ($T_{\mathrm{plan}}=$19.98\text{\,}\mathrm{s}$$), as the initially unfavorable heading and narrow gated passages lead to extensive exploration around the left C-shaped obstacle, as illustrated in Fig. 7(d) Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") and reflected in a larger search tree ($N_{\mathrm{tree}}=1290.40$ nodes on average), approximately four to six times that on the other maps. Apart from IK-RRT^∗^ on MGate, both RRT^∗^-based baselines require considerably longer planning times than our proposed kinodynamic framework, as they continue sampling, generating kinodynamically feasible connections, and rewiring their search trees until their iteration budgets are exhausted rather than terminating upon finding a feasible goal-reaching plan, while exploring substantial regions beyond the final solution paths (see Figs.

<!-- chunk {"id": "body-0180", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

4 Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")--7 Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")). The convergence time $T_{\mathrm{conv}}$ provides complementary insight into the RRT^∗^-based baselines. On Rand and 4Moons, SI-MPPI's average $T_{\mathrm{plan}}$ is lower than the average $T_{\mathrm{conv}}$ of both RRT^∗^-based baselines. By contrast, LQR-RRT^∗^ reaches its final best cost on Cave after only $1.33\text{\,}\mathrm{s}$ on average, but yields an average path length $\ell_{\Gamma}$ approximately $23\%$ longer than that of SI-MPPI.

<!-- chunk {"id": "body-0181", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

On MGate, IK-RRT^∗^ reaches its final best cost after $5.69\text{\,}\mathrm{s}$ on average, yielding the shortest mean path length among all planners. Moreover, for LQR-RRT^∗^, the ratio of average $T_{\mathrm{conv}}$ to average $T_{\mathrm{plan}}$ remains below $9\%$ on Rand, Cave, and 4Moons, indicating that most of its total planning time elapses after the last observed improvement in solution cost. Nevertheless, since the RRT^∗^-based planners cannot know during execution whether their best solution will improve further, $T_{\mathrm{conv}}$ can only be determined after the search terminates; thus, $T_{\mathrm{plan}}$ remains the appropriate measure of their actual planning time.

<!-- chunk {"id": "body-0182", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Turning to path length $\ell_{\Gamma}$, all four planners achieve relatively comparable results on Rand, whereas the more structured obstacle configurations in the remaining maps reveal greater differences in route selection and path efficiency. In particular, SI-MPPI achieves the shortest average path length $\ell_{\Gamma}$ and the lowest standard deviation on both Cave and 4Moons, outperforming the next-best planner, IK-RRT^∗^, marginally on the former and by approximately $19\%$ on the latter. On the other hand, IK-RRT^∗^ returns the shortest average $\ell_{\Gamma}$ on MGate, benefiting from its direct minimization of path length through informed sampling and rewiring, while SI-MPPI yields the longest average $\ell_{\Gamma}$, approximately $18\%$ longer than that of IK-RRT^∗^.

<!-- chunk {"id": "body-0183", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

As described in Section V-B Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), the forward-oriented baits guide local exploration in SI-MPPI, while the terminal distance-to-goal penalty in (22 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) favors candidate motion segments that terminate closer to the goal. This behavior is evident on 4Moons, where SI-MPPI consistently selects the shorter interior passage across all five trials, as illustrated in Fig. 6(d) Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), whereas the three baselines more frequently follow longer detours around the C-shaped obstacles, consistent with their larger standard deviations.

<!-- chunk {"id": "body-0184", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Fig. 8(a) Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") further illustrates how SI-MPPI explores alternative branches around the upper C-shaped obstacle while selecting the shorter interior route. However, this goal-directed expansion mechanism does not explicitly minimize the length of the complete path, as the resulting route also depends on stochastic MPPI sampling and subsequent tree-search decisions. On MGate, for example, the SI-MPPI solution shown in Fig. 7(d) Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") follows a gradual detour around the left C-shaped obstacle, highlighting the path-length cost of this route selection.

<!-- chunk {"id": "body-0185", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Nevertheless, an additional run with winner-cost backpropagation as defined in (46 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) and random seed $1$ yields a substantially shorter path ($\ell_{\Gamma}=$224.75\text{\,}\mathrm{m}$$), as shown in Fig. 8(b) Comparative Performance Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), demonstrating that SI-MPPI can also discover more direct routes under alternative search configurations.

<!-- chunk {"id": "body-0186", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

(a) MCTS, $\ell_{\Gamma}=$60.13\text{\,}\mathrm{m}$$ (b) LQR-RRT∗, $\ell_{\Gamma}=$63.13\text{\,}\mathrm{m}$$ (c) IK-RRT∗, $\ell_{\Gamma}=$57.75\text{\,}\mathrm{m}$$ (d) SI-MPPI (Ours), $\ell_{\Gamma}=$59.30\text{\,}\mathrm{m}$$ Fig. 4: Shortest planned trajectory (red) among five trials and its corresponding explored search tree (blue) for each planner on Rand.

<!-- chunk {"id": "body-0187", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

(a) MCTS, $\ell_{\Gamma}=$160.14\text{\,}\mathrm{m}$$ (b) LQR-RRT∗, $\ell_{\Gamma}=$136.69\text{\,}\mathrm{m}$$ (c) IK-RRT∗, $\ell_{\Gamma}=$115.30\text{\,}\mathrm{m}$$ (d) SI-MPPI (Ours), $\ell_{\Gamma}=$116.06\text{\,}\mathrm{m}$$ Fig. 5: Shortest planned trajectory (red) among five trials and its corresponding explored search tree (blue) for each planner on Cave.

<!-- chunk {"id": "body-0188", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

(a) MCTS, $\ell_{\Gamma}=$181.68\text{\,}\mathrm{m}$$ (b) LQR-RRT∗, $\ell_{\Gamma}=$136.50\text{\,}\mathrm{m}$$ (c) IK-RRT∗, $\ell_{\Gamma}=$105.40\text{\,}\mathrm{m}$$ (d) SI-MPPI (Ours), $\ell_{\Gamma}=$103.83\text{\,}\mathrm{m}$$ Fig. 6: Shortest planned trajectory (red) among five trials and its corresponding explored search tree (blue) for each planner on 4Moons.

<!-- chunk {"id": "body-0189", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

(a) MCTS, $\ell_{\Gamma}=$243.44\text{\,}\mathrm{m}$$ (b) LQR-RRT∗, $\ell_{\Gamma}=$232.13\text{\,}\mathrm{m}$$ (c) IK-RRT∗, $\ell_{\Gamma}=$209.43\text{\,}\mathrm{m}$$ (d) SI-MPPI (Ours), $\ell_{\Gamma}=$255.37\text{\,}\mathrm{m}$$ Fig. 7: Shortest planned trajectory (red) among five trials and its corresponding explored search tree (blue) for each planner on MGate.

<!-- chunk {"id": "body-0190", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Despite the $100\%$ success rates in the reported benchmark trials, additional tests reveal sensitivity of some baselines to changes in planning conditions.^22^ 2 It is worth noting that classical MPPI was additionally evaluated but succeeded only on Rand under the evaluated settings, highlighting the benefit of embedding MPPI within a persistent global search tree. Specifically, MCTS occasionally fails to return feasible plans or becomes trapped in local minima on Cave, with similar failures observed on 4Moons when the initial heading is changed from $45\text{\,}\mathrm{\SIUnitSymbolDegree}$ to $-45\text{\,}\mathrm{\SIUnitSymbolDegree}$ or $-90\text{\,}\mathrm{\SIUnitSymbolDegree}$, potentially due to the limited turning angles of its discrete steering macro-actions. Likewise, the iteration budget for LQR-RRT^∗^ was increased from $I_{\max}=5000$ to $I_{\max}=8000$ to reliably obtain feasible plans on MGate.

<!-- chunk {"id": "body-0191", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

In contrast, SI-MPPI employs a common parameter configuration across all four maps. To complement these observations on planning robustness, we further aggregate the five-trial means in Table I Performance Metrics ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") across the four benchmark maps, assigning equal weight to each environment.

<!-- chunk {"id": "body-0192", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

On this basis, SI-MPPI reduces the average tree size $N_{\mathrm{tree}}$ from $8032.90$ to $521.35$ nodes ($15.4\times$) and the average path length $\ell_{\Gamma}$ from $177.57\text{\,}\mathrm{m}$ to $138.90\text{\,}\mathrm{m}$ ($21.8\%$) relative to kinodynamic MCTS, owing to the combined effects of top-$k$ candidate admission, which limits tree growth, and bait-guided MPPI optimization, which promotes goal-directed, low-cost motion generation; these gains come with an additional $2.41\text{\,}\mathrm{s}$ in average planning time $T_{\mathrm{plan}}$ ($8.38\text{\,}\mathrm{s}$ vs. $5.97\text{\,}\mathrm{s}$).

<!-- chunk {"id": "body-0193", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

Compared with LQR-RRT^∗^ and IK-RRT^∗^, the corresponding reductions in average $T_{\mathrm{plan}}$ are $26.8\times$ and $9.7\times$, respectively, while average $\ell_{\Gamma}$ is $14.7\%$ shorter than that of LQR-RRT^∗^ and only $2.7\%$ longer than that of IK-RRT^∗^. Taken together, these results demonstrate that our proposed framework achieves compact global search and competitive path quality without the substantial planning-time overhead of the evaluated RRT^∗^-based baselines.

<!-- chunk {"id": "body-0194", "role": "body", "section": "Comparative Performance Analysis", "weight": 1.0} -->

(a) 4Moons, $\ell_{\Gamma}=$107.78\text{\,}\mathrm{m}$$ (b) MGate, $\ell_{\Gamma}=$224.75\text{\,}\mathrm{m}$$ Fig. 8: Selected SI-MPPI trials illustrating (a) exploration of alternative branches and selection of a shorter interior route on 4Moons, and (b) a more direct route on MGate than that shown in Fig. 7(d).

<!-- chunk {"id": "body-0195", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

To further investigate how the planning performance of SI-MPPI is affected by its algorithmic components and parameter settings, we conduct five ablation tests across the four benchmark maps by systematically varying the default configuration specified in Section VI-A1 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"). Specifically, in Test #1, we examine the two settings of the backpropagation mode $\mathsf{mode}_{\mathrm{bp}}$ in (46 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), namely $\mathrm{winner}$ (W) and $\mathrm{expected}$ (E), with the optional heading-alignment setting enabled (H) or disabled (NH).

<!-- chunk {"id": "body-0196", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Unlike the default configuration, in which $\operatorname{Prog}(c^{(j)})$ in (27 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) relies solely on the normalized-displacement criterion in (26 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), enabling this setting allows $\operatorname{Prog}(c^{(j)})$ to be satisfied by either the displacement criterion or a reduction of at least $10\text{\,}\mathrm{\SIUnitSymbolDegree}$ in the absolute heading error relative to $\theta_{\mathrm{b}}^{(j)}$, measured from the selected node $n_{\mathrm{s}}$ to the candidate endpoint

<!-- chunk {"id": "body-0197", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Consequently, a candidate $c^{(j)}$ with $\rho^{(j)}<\eta_{\mathrm{dist}}$ may still be admitted to $\mathcal{C}_{\mathrm{Acc}}$ if it satisfies the heading-alignment criterion and $\operatorname{Safe}(\tau^{(j)})$ holds.

<!-- chunk {"id": "body-0198", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

The resulting four configurations (namely, W+H, W+NH, E+H, and E+NH) are each evaluated over ten trials per map, compared with five trials per map for Tests #2-- #5. In Test #2, we disable the ESS-guided switching mechanism in (36 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) by fixing $\mathsf{mode}=\mathrm{moment}$; thus, the nominal control mean is updated exclusively through the moment-matching regime in (38 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), without invoking the winner-step regime in (40 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI)

<!-- chunk {"id": "body-0199", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0200", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

In Test #3, we replace the default GPU-batched MPPI optimization described in Section V-B2 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") with sequential per-bait optimization, while disabling the adaptive bait-handling procedure in (16 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(17 Structured Bait Generation ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")); as a result, geometric bait screening and retraction are omitted, whereas candidate trajectories remain subject to the collision-safety condition in (24 Feasibility Gating ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework

<!-- chunk {"id": "body-0201", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0202", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

In Test #4, we investigate the optional cruise-speed cost in (54 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) by setting $w_{c}=1$, instead of the default $w_{c}=0$, thereby activating this term in both MPPI rollout optimization and deterministic candidate reevaluation in (21 GPU-Batched MPPI Optimization ‣ V-B Bait-Guided MPPI Expansion ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0203", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Finally, Test #5 examines the effect of restricting the branching limit by reducing $k_{b}$ from its default value of $3$ to $1$ in (28 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"))--(29 Top-k Selection ‣ V-C Candidate Admission and Tree Integration ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")); accordingly, at most one candidate, corresponding to the lowest cost among the accepted candidates, is retained from each tree expansion.

<!-- chunk {"id": "body-0204", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Test #1: Backpropagation modes and heading-alignment settings Tests #2–#5: moment, Sequential Optimization, wc = 1, and kb = 1 TABLE II: Influence of algorithmic components and parameter settings on SI-MPPI planning performance relative to the default results in Table I, with mean ± std computed from the four per-map means.

<!-- chunk {"id": "body-0205", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Fig. 9: Effect of backpropagation modes and heading alignment on planning time Tplan (top) and path length ℓΓ (bottom) across the four benchmark maps, based on ten trials per configuration per map.

<!-- chunk {"id": "body-0206", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Table II Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") summarizes the overall results of the five ablation tests, while Figs. 9 Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") and 10 Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") highlight the principal performance differences across the four benchmark maps. As observed in Test #1, the expected-cost (E) backpropagation mode generally outperforms the winner-cost (W) mode in terms of $T_{\mathrm{plan}}$ and $\ell_{\Gamma}$, while maintaining $P_{\mathrm{succ}}=100\%$ under both heading-alignment settings.

<!-- chunk {"id": "body-0207", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

In particular, E+NH achieves the lowest average $T_{\mathrm{plan}}$ ($8.50\,$\mathrm{s}$$) and shortest average $\ell_{\Gamma}$ ($143.18\,$\mathrm{m}$$) among the four configurations, supporting its choice as the default SI-MPPI configuration in Table I Performance Metrics ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0208", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

This advantage is particularly evident on 4Moons, a map characterized by narrow passages, where E+NH reduces $T_{\mathrm{plan}}$ from $11.27$ to $4.32\,$\mathrm{s}$$ and $\ell_{\Gamma}$ from $166.84$ to $116.77\,$\mathrm{m}$$ compared with W+H, as shown in Fig. 9 Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"). On MGate, W+NH is the only configuration with an unsuccessful trial ($P_{\mathrm{succ}}=90\%$ on this map), whereas the remaining configurations achieve full success with relatively small differences in $\ell_{\Gamma}$.

<!-- chunk {"id": "body-0209", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Taken together, these findings suggest that backpropagating the expected cost $\widehat{J}$ in (46 Cost-Based Backpropagation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), rather than the minimum retained-candidate cost $J_{\mathrm{win}}$, provides more effective guidance for UCB-based tree selection by accounting for the relative costs of all retained candidates. Turning to Test #2, restricting adaptation of the MPPI nominal control mean to the moment-matching regime maintains $P_{\mathrm{succ}}=100\%$ and yields a planning time $T_{\mathrm{plan}}$ comparable to the default configuration ($8.00$ versus $8.38\,$\mathrm{s}$$); however, the average path length $\ell_{\Gamma}$ increases from $138.90$ to $159.40\,$\mathrm{m}$$.

<!-- chunk {"id": "body-0210", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

The largest increase occurs on 4Moons, where $\ell_{\Gamma}$ increases from $111.69$ to $170.48\,$\mathrm{m}$$, as depicted in Fig. 10(a) Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), while the remaining maps exhibit smaller differences. These results indicate that the ESS-guided switching mechanism in (36 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) improves path quality without substantially increasing $T_{\mathrm{plan}}$ by activating the winner-step regime when a low-cost candidate dominates the weight distribution, thereby preserving its control pattern and helping the planner commit to shorter routes through narrow passages.

<!-- chunk {"id": "body-0211", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

(a) Path length ℓΓ for Tests #2 and #4 (b) Planning time Tplan for Tests #3 and #5 (c) RMS angular acceleration aω, rms for Test #3 Fig. 10: Performance comparison of the default SI-MPPI configuration, as reported in Table I, and the ablation variants in Tests #2–#5 across the four benchmark maps.

<!-- chunk {"id": "body-0212", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

In Test #3, GPU-batched MPPI expansion and adaptive bait handling are disabled, so baits are optimized sequentially. As anticipated, the primary effect is a substantial reduction in planning efficiency, as $T_{\mathrm{plan}}$ increases from $8.38$ to $18.53\,$\mathrm{s}$$, more than doubling overall, with the largest absolute increases on 4Moons and MGate, as depicted in Fig. 10(b) Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion").

<!-- chunk {"id": "body-0213", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Despite this computational overhead, $\ell_{\Gamma}$ remains comparable to the default configuration ($142.65$ versus $138.90\,$\mathrm{m}$$), while the average RMS angular acceleration $a_{\omega,\mathrm{rms}}$ decreases from $0.27$ to $0.21\,$\mathrm{rad}\text{\,}{\mathrm{s}}^{-2}$$, with reductions observed on all four maps (see Fig. 10(c) Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")).

<!-- chunk {"id": "body-0214", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

This improvement in control smoothness is further illustrated in Fig. 11 Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), where two nearly equal-length paths ($117.59$ versus $117.17\,$\mathrm{m}$$) on Cave exhibit noticeably different angular-velocity profiles, with the sequential configuration producing smoother control variations ($a_{\omega,\mathrm{rms}}=0.18$ versus $0.30\,$\mathrm{rad}\text{\,}{\mathrm{s}}^{-2}$$ for the default configuration). By contrast, the default GPU-batched configuration applies the bait-directed yaw-rate initialization in (52 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), introducing an additional steering bias that can increase angular-velocity variations.

<!-- chunk {"id": "body-0215", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

For Test #4, the dominant effect of enabling the cruise-speed cost $q_{\mathrm{cruise}}$ in (54 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")) with $w_{c}=1$ is a deterioration in path quality, as $\ell_{\Gamma}$ increases from $138.90$ to $164.69\,$\mathrm{m}$$, largely driven by the increase on 4Moons (Fig. 10(a) Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), while $T_{\mathrm{plan}}$ remains comparable to the default configuration ($8.99$ versus $8.38\,$\mathrm{s}$$).

<!-- chunk {"id": "body-0216", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Notably, the empirical results show that the average linear speed $v$ along the successful trajectories across the four benchmark maps increases slightly from $0.429$ to $0.457\,$\mathrm{m}\text{\,}{\mathrm{s}}^{-1}$$ (approximately $6.5\%$), remaining well below the maximum allowable speed $v_{\max}=$2\text{\,}\mathrm{m}\text{\,}{\mathrm{s}}^{-1}$$, which supports the choice of $w_{c}=0$ in the default SI-MPPI configuration.

<!-- chunk {"id": "body-0217", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

(a) Default: $\ell_{\Gamma}=$117.59\text{\,}\mathrm{m}$$ (b) Sequential: $\ell_{\Gamma}=$117.17\text{\,}\mathrm{m}$$ (c) Default: $a_{\omega,\mathrm{rms}}=$0.30\text{\,}\mathrm{rad}$$ (d) Sequential: $a_{\omega,\mathrm{rms}}=$0.18\text{\,}\mathrm{rad}$$ Fig. 11: Comparison of the default GPU-batched and sequential MPPI configurations on Cave, using trials with nearly equal path lengths: (a)–(b) search trees and returned plans; (c)–(d) corresponding angular-velocity ω profiles along the returned trajectories.

<!-- chunk {"id": "body-0218", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

Finally, Test #5 reveals the strongest trade-off between computational efficiency and planning robustness. In particular, reducing the branching limit to $k_{b}=1$ substantially reduces search effort, as the average $T_{\mathrm{plan}}$ decreases from $8.38$ to $1.57\,$\mathrm{s}$$ (see Fig. 10(b) Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") for the per-map reductions) and tree size $N_{\mathrm{tree}}$ from $521.35$ to $28.32$ nodes. These computational savings, however, come at the expense of planning robustness, as the overall success rate $P_{\mathrm{succ}}$ decreases from $100\%$ to $80\%$, marking the lowest success rate among all ablation tests.

<!-- chunk {"id": "body-0219", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

At the individual-map level, all trials succeed on Rand and Cave, whereas $P_{\mathrm{succ}}$ falls to $40\%$ on 4Moons and $80\%$ on MGate. This difference in success rates reflects the distinction between local motion exploration and persistent tree branching. With $k_{b}=1$, each expansion admits at most one child, reducing $\mathcal{T}$ to a single chain and effectively turning SI-MPPI into a greedy search without backtracking. Nevertheless, each expansion still optimizes control sequences toward the $B_{\mathrm{ret}}$ retained baits spanning different forward directions and selects the lowest-cost candidate satisfying the collision-safety and progress criteria. Guided by collision-avoidance and goal-progress costs, this local exploration can produce successful plans even without retaining alternative branches, as observed on Rand and Cave. However, when the chain reaches a dead end, no sibling branches remain for further exploration, limiting robustness in environments with concave obstacles and narrow passages, as reflected in the lower success rates on 4Moons and MGate.

<!-- chunk {"id": "body-0220", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

To illustrate the resulting search structure, Fig. 12 Ablation Analysis ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion") presents the shortest successful path obtained with $k_{b}=1$ among five trials on each map, together with the corresponding single-chain search trees, which coincide with their returned paths and contain only $13$, $23$, $22$, and $52$ nodes, respectively.

<!-- chunk {"id": "body-0221", "role": "body", "section": "Ablation Analysis", "weight": 1.0} -->

(a) Rand, $\ell_{\Gamma}=$61.38\text{\,}\mathrm{m}$$ (b) Cave, $\ell_{\Gamma}=$116.21\text{\,}\mathrm{m}$$ (c) 4Moons, $\ell_{\Gamma}=$103.52\text{\,}\mathrm{m}$$ (d) MGate, $\ell_{\Gamma}=$259.60\text{\,}\mathrm{m}$$ Fig. 12: Shortest successful trajectories obtained with kb = 1 (Test #5) over five trials on each benchmark map; under single-branch retention, each search tree forms a single chain that coincides with the returned path.

<!-- chunk {"id": "body-0222", "role": "body", "section": "VI-B Discussion", "weight": 1.0} -->

The comparative results demonstrate the effectiveness of SI-MPPI for kinodynamic motion planning in large-scale, cluttered environments, achieving the smoothest angular control profiles (as measured by $\sigma_{\omega}$ and $a_{\omega,\mathrm{rms}}$) and the most compact search trees ($N_{\mathrm{tree}}$) among the evaluated planners, while maintaining competitive planning times and path lengths; these outcomes reflect the complementary roles of UCB-guided tree selection and bait-guided MPPI expansions. The ablation results further show that GPU-batched MPPI optimization combined with the adaptive bait-handling rule substantially reduces planning time $T_{\mathrm{plan}}$, whereas retaining multiple candidates per expansion (i.e., $k_{b}>1$) is important for planning robustness in geometrically constrained environments. Beyond GPU acceleration, another central contributor to this computational efficiency is the role assigned to MPPI during tree expansion.

<!-- chunk {"id": "body-0223", "role": "body", "section": "VI-B Discussion", "weight": 1.0} -->

As discussed in Section V-D2 ESS-Guided Control-Mean Adaptation ‣ V-D Proposal Adaptation and Backpropagation ‣ V Search-Informed MPPI (SI-MPPI) Framework ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion"), we employ MPPI as an open-loop local trajectory optimizer rather than a receding-horizon controller: a finite-horizon control sequence is optimized toward each retained bait and subsequently applied in forward simulation of the robot dynamics to generate a candidate motion segment without repeated feedback-based steering. This differs from LQR-RRT^∗^, in which each local connection is obtained by simulating LQR feedback control, with additional steering computations during parent selection and rewiring. Together with selective tree growth and termination upon finding a feasible plan, this open-loop expansion formulation provides insight into why SI-MPPI achieves competitive planning times, even when local MPPI optimizations are performed sequentially.

<!-- chunk {"id": "body-0224", "role": "body", "section": "VI-B Discussion", "weight": 1.0} -->

On the other hand, such an open-loop expansion strategy yields planned trajectories with relatively low linear velocities compared with the robot's maximum allowable linear velocity $v_{\max}$, even when the cruise-speed cost is enabled, as observed in Test #4. This motivates a two-stage use of MPPI: SI-MPPI first identifies a feasible global route through open-loop tree expansion, after which a receding-horizon MPPI tracker follows the extracted waypoints using the same underlying state-cost formulation in (53 Planning Setup ‣ VI-A Offline Planning Evaluation ‣ VI Results and Analysis ‣ Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion")), achieving average linear velocities closer to $v_{\max}$, as demonstrated in the supplementary video. This approach confines the additional closed-loop optimization to the selected route rather than the entire search tree, allowing efficient global planning and higher-speed execution to be addressed separately.

<!-- chunk {"id": "body-0225", "role": "body", "section": "Conclusion and Future Work", "weight": 1.5} -->

In this paper, we proposed SI-MPPI, a kinodynamic planning framework that integrates MCTS-based tree search with GPU-batched MPPI trajectory optimization, enabling efficient long-horizon exploration through dynamically feasible local motion generation. By fusing the expansion and default-policy simulation stages of MCTS into a single bait-guided MPPI expansion stage, SI-MPPI constructs a sparse and asymmetric search tree whose edges represent dynamically feasible motion segments without requiring exact BVP steering, local linearization, or fixed motion primitives. Adaptive bait handling, feasibility gating, and top-$k$ selection further confine tree growth to feasible, low-cost branches, while ESS-guided control-mean adaptation and cost-based backpropagation exploit candidate-cost information to warm-start subsequent MPPI optimizations and guide UCB-based node selection, respectively. Comparative planning simulations across the benchmark maps demonstrated that SI-MPPI achieved an effective balance among search complexity, trajectory quality, and planning efficiency.

<!-- chunk {"id": "body-0226", "role": "body", "section": "Conclusion and Future Work", "weight": 1.5} -->

Compared with kinodynamic MCTS, SI-MPPI reduced average tree size by approximately $15\times$ and average path length by $22\%$, highlighting the benefits of the proposed bait-guided MPPI expansion mechanism. Relative to LQR-RRT^∗^ and IK-RRT^∗^, SI-MPPI reduced average planning time by approximately $26.8\times$ and $9.7\times$, respectively, while achieving an average path length $14.7\%$ shorter than that of LQR-RRT^∗^ and only $2.7\%$ longer than that of IK-RRT^∗^. Our future plan involves extending SI-MPPI to higher-dimensional robotic systems and developing speed-aware multi-objective planning strategies to improve traversal speeds within the existing framework.
