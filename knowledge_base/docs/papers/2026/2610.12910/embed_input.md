<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Sampling-based Kinodynamic Planning with World Models

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Visual world models predict the consequences of actions from images, but planning with them is typically done by optimizers such as CEM and MPPI. However, these optimizers stall on long-horizon tasks where progress requires motion the objective does not reward, such as moving around a block before pushing it. This paper revisits kinodynamic sampling-based motion planning for world models, using the learned model as the propagator of a tree search in latent space. Our key insight is that the sampling strategies devised for high-dimensional search in configuration space apply directly to the latent space of a world model, where they rapidly expand through intermediate states that myopic optimizers never sample. We present two exploration strategies for the high-dimensional latent space, nearest-neighbor-guided RRT and projection-based KPIECE, with GPU-native batched expansion for efficient device utilization. We evaluate with an off-the-shelf DINO-WM on four simulated domains and a real-world block-pushing task. Our approaches match or exceed the success rate of CEM and MPPI at up to 13.8x lower planning time in simulation, and improve the success rate by 20% on the real robot.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Visual world models learn to predict the consequences of actions from images. Given a history of observations and a candidate action, the model predicts the next observation or latent state, and this prediction can stand in for a simulator when no analytical model of the task is available. For example, a robot pushing a block across a table has no exact closed-form model of the contact, but a world model trained on demonstrations can predict where the block will end up (Sec. V-A5b). The remaining question is how to search through the model's predictions to find actions that reach a goal.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Prior works typically use closed-loop planning, i.e., they repeatedly generate plans with the Cross-Entropy Method (CEM) or Model-Predictive Path Integral control (MPPI), then execute action prefixes with receding-horizon Model Predictive Control (MPC). However, gradient-free methods like CEM and MPPI require repeated rollouts for decision-making. Combined with costly inference on large-scale world models, this requires care to balance planning quality and computational cost. Additionally, CEM and MPPI perturb around a mean, leading them to focus exploration and become trapped in local minima. Variants reshape the sampling distribution but keep the same search structure. With exact dynamics, tree search under a receding horizon has been shown to outperform CEM; others have proposed to use search methods such as Monte Carlo tree search, but rely on an action prior. These gaps raise the question, are optimization-based approaches the right tools for exploring and planning in the latent space of world models?

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

On the other hand, classical search-based and sampling-based motion planning methods (SBMPs) excel in long-horizon planning for robotics, as they maintain a tree or graph that guides exploration. However, they have not been widely adopted as planning methods with world models due to the curse of dimensionality. A large body of literature tackles this problem in robotics with more efficient sampling and exploration strategies designed for high-dimensional spaces; others use parallel hardware to speed up the planning process. These advances motivate bridging the aforementioned research gaps in world model planning with classical planning methods.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Thus, we revisit kinodynamic SBMP for planning with world models. Our key insight is that the sampling strategies devised for high-dimensional search in robot configuration space apply directly to the latent space of a world model. Nearest-neighbor guidance (i.e., RRT) and projection-based coverage estimation (i.e., KPIECE) need only a compact descriptor of each state, while the world model propagates the full latent along each branch. Batching propagation across candidate expansions amortizes the predictor's cost, allowing our planner to match or exceed the success rate of CEM and MPPI at a fraction of their planning time, with a frozen, off-the-shelf world model.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this work, we present: a kinodynamic tree planner that uses a visual world model as its propagator, with batched expansion; two exploration strategies for the world model's latent space, nearest-neighbor-guided RRT and projection-based coverage guidance with KPIECE; and an evaluation against CEM, MPPI, and MCTS with DINO-WM on four simulated domains and a real-world block-pushing task, with ablations of exploration, refinement, and numerical precision.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Across the simulated domains, our planners match or exceed the success rate of CEM and MPPI with up to $13.8\times$ lower median planning time and an order of magnitude fewer world-model evaluations. On the real robot, our planner solves $29/30$ problems where CEM and MPPI solve $23/30$, and the gap is widest on tasks that require a detour before pushing, $9/10$ versus $5/10$.

<!-- chunk {"id": "body-0009", "role": "body", "section": "III-A Kinodynamic Motion Planning", "weight": 1.0} -->

Consider a robot with state space $\mathcal{X}\subseteq\mathbb{R}^{n}$ and control space $\mathcal{U}\subseteq\mathbb{R}^{m}$. The system dynamics are governed by where $x(t)\in\mathcal{X}$ and $u(t)\in\mathcal{U}$ are the state and control at time $t$. A trajectory $\sigma:[0,T]\rightarrow\mathcal{X}$ is feasible if there exists a control trajectory $u:[0,T]\rightarrow\mathcal{U}$ such that $\dot{\sigma}(t)=f(\sigma(t),u(t))$ for all $t\in[0,T]$.

<!-- chunk {"id": "body-0010", "role": "body", "section": "III-A Kinodynamic Motion Planning", "weight": 1.0} -->

Given an initial state $x_{init}\in\mathcal{X}$ and a goal region $\mathcal{X}_{goal}\subseteq\mathcal{X}$, a solution is a feasible trajectory satisfying We plan in discrete time with a fixed step $\Delta\mathbf{t}$: a control $u_{t}$ is applied over $t\Delta\mathbf{t},(t+1)\Delta\mathbf{t})$ and $x_{t+1}$ is the state [Eq. 1 produces from $x_{t}$. A solution is then a control sequence $u_{0:T-1}$.

<!-- chunk {"id": "body-0011", "role": "body", "section": "III-A Kinodynamic Motion Planning", "weight": 1.0} -->

Fig. 1: Planning paradigms and receding-horizon execution in latent space. (a) Shooting methods (CEM) iteratively collapse trajectories toward a mean, risking entrapment in local minima around non-convex obstacles. (b) Tree search (RRT) finds a valid path through the latent space, committing only its first nexec actions. (c) System execution introduces minor drift from the planned path, requiring re-grounding and replanning from the new observation. (d) KPIECE projects states onto a grid and prioritizes under-explored frontier cells (shaded) for subsequent expansions.

<!-- chunk {"id": "body-0012", "role": "body", "section": "III-B Learned Transition Function", "weight": 1.0} -->

We consider settings where the true dynamics $f$ and a simulator are unavailable. Instead, a world model is learned from observation--action sequences where $o_{t}$ denotes an observation of the system (which may include visual frames and proprioceptive state) and $a_{t}$ the corresponding control. The world model provides a learned transition function that predicts the next state representation $z_{t+1}$ from a history of representations and actions, where $z_{t}\in\mathcal{Z}$ is the compact latent state representation.

<!-- chunk {"id": "body-0013", "role": "body", "section": "III-C Planning in Latent Space", "weight": 1.0} -->

In this work, planning in latent space is realized by using the learned transition function $g_{\theta}$ as a forward propagator in place of true system dynamics or a physics engine. A goal observation $o_{goal}$ is represented by $z_{goal}$, and the planner considers the goal reached when The classical formulation adds a validity constraint $\sigma(t)\in\mathcal{X}_{free}$ for a collision-free set $\mathcal{X}_{free}\subseteq\mathcal{X}$. The learned model provides no such check, as obstacles are implicit in the transition model, which predicts no motion into them. An alternative is to learn a separate classifier for where the model can be trusted; we instead rely on the transition model alone and correct its errors through replanning.

<!-- chunk {"id": "body-0014", "role": "body", "section": "III-C Planning in Latent Space", "weight": 1.0} -->

The latent goal criterion guides planning, but final performance is evaluated in the true environment under task-specific success metrics. Consequently, reaching the goal in the learned surrogate does not guarantee success on the ground-truth system.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Methodology", "weight": 1.0} -->

Our approach embeds a kinodynamic RRT directly within the latent space of an off-the-shelf world model. The planner operates in a receding-horizon framework, repeatedly generating a plan from the latest observation and executing a short prefix. We first detail the world-model representation and the receding-horizon loop, followed by our batched latent tree search and trajectory polishing.

<!-- chunk {"id": "body-0016", "role": "body", "section": "IV-A World-Model Planning", "weight": 1.0} -->

We use DINO-WM as our off-the-shelf world model. The model is image-based, using a frozen DINOv2 encoder to map raw visual observations into latent features, which are combined with proprioceptive state into a unified latent state $z_{t}\in\mathcal{Z}$. The learned transition function $g_{\theta}$ predicts the next state given action $a_{t}$ and a context window of $k=3$ latent frames ($z_{t-2:t}$). Because $g_{\theta}$ is trained on video demonstration data, each action step $a_{t}$ represents a fixed temporal duration ($\texttt{frameskip}=5$), discretizing the underlying continuous dynamics so transitions produce distinct latent changes. For sampling-based planning, the choice of action distribution is critical. We use the action prior provided by DINO-WM, which focuses the search on structured, temporally correlated actions likely to produce useful rollouts.

<!-- chunk {"id": "body-0017", "role": "body", "section": "IV-B Receding-Horizon Planning", "weight": 1.0} -->

The planner operates within a receding-horizon framework, sketched in Fig. 1 and summarized in Alg. 1. At each iteration (Lines 1--1), the encoder constructs the current latent $z_{t}$, and a planning method $\mathcal{P}$ produces an action sequence $a_{1:H}$ toward $z_{goal}$ using $g_{\theta}$ as its sole dynamic model. While shooting-based methods like CEM gradually collapse trajectories toward a mean, they are vulnerable to local minima when progress requires first increasing the goal distance, as when the pusher must move around the block before pushing it (Fig. 1a). In contrast, tree-based planners explore around barriers to identify a feasible path to the goal (Fig. 1b). Only the first $n_{\mathrm{exec}}$ world-model action steps of the resulting plan are executed on the real system before re-observing (Line 1). Because execution on the real system naturally deviates from the predicted trajectory (Fig. 1c), each planning iteration begins fresh from the newly observed state.

<!-- chunk {"id": "body-0018", "role": "body", "section": "IV-B Receding-Horizon Planning", "weight": 1.0} -->

We do not retain search trees between iterations or warm-start the trajectory optimizers, which prevents the accumulation of model error over long horizons.

<!-- chunk {"id": "body-0019", "role": "body", "section": "IV-B Receding-Horizon Planning", "weight": 1.0} -->

Input: History ot − k + 1: t, goal ogoal, encoder ϕ, propagator gθ, planner 𝒫, horizon H, prefix nexec Output: Actions executed on the real system 1 while task not complete do 5 Execute a1: nexec on the real system; 6 $o_{t-k+1:t}\leftarrow\textsc{Observe}$; Algorithm 1 Receding-horizon execution

<!-- chunk {"id": "body-0020", "role": "body", "section": "IV-C Tree Search in Latent Space", "weight": 1.0} -->

Both tree planners share a single growth procedure, given in Alg. 2. To conserve memory, we do not store the full latent history at every node; instead, the required context window is reconstructed from a node's ancestors immediately before propagation (Line 2). Search typically terminates upon finding the first valid solution (Line 2) or when the node budget is exhausted. Node selection uses a goal bias.

<!-- chunk {"id": "body-0021", "role": "body", "section": "IV-C Tree Search in Latent Space", "weight": 1.0} -->

Input: Latents zinit, zgoal ∈ 𝒵, propagator gθ, prior π, Select, bias β, budget N, tolerance ε, polish m Output: Action sequence a1: H 1 $\mathcal{T}\leftarrow\{\textsc{Root}(z_{init})\}$; // See Alg. 3 or Alg.

<!-- chunk {"id": "body-0022", "role": "body", "section": "IV-C Tree Search in Latent Space", "weight": 1.0} -->

4 3 $n\leftarrow\textsc{Select}(\mathcal{T},z_{goal},\beta)$; 5 $\hat{z}\leftarrow g_{\theta}(\textsc{History}(\mathcal{T},n),a)$; 9 $n^{\star}\leftarrow\argmin_{n\in\mathcal{T}}d(n)$; 10 $a_{1:H}\leftarrow\textsc{ExtractActions}(\mathcal{T},n^{\star})$; // See Sec. IV-D 12 $a_{1:H}\leftarrow\textsc{PolishCEM}(a_{1:H},z_{init},z_{goal};g_{\theta},m)$; Algorithm 2 Tree search in the latent surrogate Input: Tree 𝒯, goal latent zgoal, goal bias β Output: Node to expand 2 if u < β then zrand ← zgoal; 3 else zrand ∼

<!-- chunk {"id": "body-0023", "role": "body", "section": "IV-C Tree Search in Latent Space", "weight": 1.0} -->

𝒵expl; 4 return $\argmin_{n\in\mathcal{T}}d(z_{n},z_{rand})$; Algorithm 3 RRT selection rule (Select in Alg.

<!-- chunk {"id": "body-0024", "role": "body", "section": "IV-C Tree Search in Latent Space", "weight": 1.0} -->

2) We batch node expansion and propagation, akin to PAKR. However, unlike purely analytic simulators, our maximum batch size is bottlenecked by the memory footprint of the world model's neural network propagator rather than the search algorithm itself. Prior kinodynamic planners with expensive propagators have reduced cost by deferring propagation until an edge is needed; we instead batch propagation so each call is amortized across candidates.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-D Trajectory Polishing", "weight": 1.0} -->

A tree can only return an action sequence it explicitly sampled during expansion, meaning its commit is an $\argmin$ over a discrete set. We therefore apply a short CEM optimization to the extracted sequence before it is returned, shown in Lines 2--2 of Alg. 2. This polishing stage is initialized from the selected trajectory and optimizes it using the same world model and latent goal metric, recovering the continuous refinement the discrete search cannot express.

<!-- chunk {"id": "body-0026", "role": "body", "section": "IV-E Exploration Guidance in Latent Space", "weight": 1.0} -->

We provide two node-selection schemes to guide exploration in latent space. The first uses nearest-neighbor selection to induce Voronoi-biased exploration, as shown in Alg. 3. A target state $z_{\mathrm{rand}}$ is sampled, and the nearest tree node is selected for expansion. Under uniform target sampling, nodes with larger Voronoi regions are more likely to be selected, encouraging expansion toward sparsely explored regions. However, the effectiveness of this guidance depends on the distance function: in high-dimensional world-model representations, Euclidean distance may poorly reflect task-relevant differences between states. We instead average the channel dimension across local spatial regions to produce a low-dimensional spatial feature map. The nearest-neighbor distance $d(z_{a},z_{b})$ is then evaluated as the $L_{2}$ norm over these pooled spatial representations.

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-E Exploration Guidance in Latent Space", "weight": 1.0} -->

The second technique uses projection-guided exploration based on KPIECE, as shown in Alg. 4. It projects the world model's latent states into a low-dimensional exploration space, partitions this space into a grid, and prioritizes expansion from sparsely covered frontier cells (Fig. 1d). This approach guides exploration through explicit coverage estimates in the low-dimensional space. We examine several projection methods, including random linear projections, principal component analysis (PCA), and spatial-coordinate projections such as $XY$ position.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-E Exploration Guidance in Latent Space", "weight": 1.0} -->

Input: Tree 𝒯, goal zgoal, bias β, projection ψ: 𝒵 → ℝdproj, grid 𝒞 Output: Node to expand 1 foreach node n added since the last call do 2 $c\leftarrow\textsc{Cell}(\psi(z_{n}))$; // Update coverage of c and its neighbours 5 if u < β then return $\argmin_{n\in\mathcal{T}}d(z_{n},z_{goal})$; 6 $c^{\star}\leftarrow\textsc{SelectCell}(\mathcal{C})$; 7 return $\textsc{SelectState}(c^{\star})$; Algorithm 4 KPIECE selection rule (Select in Alg. 2) The projection is used only for exploration and does not replace the latent state used by the world model. Thus, KPIECE reduces the dimensionality of the exploration criterion while retaining the full representation for prediction and goal evaluation.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-E Exploration Guidance in Latent Space", "weight": 1.0} -->

Fig. 2: The four simulation environments. The start image of a representative problem from each environment is overlaid with a green goal position.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-E Exploration Guidance in Latent Space", "weight": 1.0} -->

Fig. 3: Qualitative comparison of search exploration on point_maze. The initial plan of the same problem (start in blue, goal outlined in green). The depicted trees are thinned out to be ∼5x sparser. MCTS, RRT, and KPIECE reach the goal in the first plan, while CEM and MPPI execute their full budget.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Experiments", "weight": 1.0} -->

All experiments are conducted on a virtual machine equipped with an NVIDIA RTX 4090 GPU with 24 GB of VRAM, 64 GB of system memory, and 12 CPU cores allocated from a 24-core AMD Ryzen Threadripper PRO 5965WX processor operating at 3.8 GHz. The underlying world model uses the frozen DINOv2 encoder described in Sec. IV-A, which remains untouched across all tests without planner access to ground-truth simulation dynamics during search. Following the evaluation protocol established by DINO-WM, problem instances are defined by sampling fixed-horizon demonstration clips ($H\in\{5,10\}$ steps) and setting their sequence endpoints as start and goal configurations. To maintain direct alignment with this standard benchmark, we evaluate across a screened random subset of these official task sets, filtering out trivial near-goal queries and demonstrator-failed trajectories.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Experiments", "weight": 1.0} -->

Succ.$\penalty\ \uparrow$ Time s$\penalty\ \downarrow$ Cost$\penalty\ \downarrow$ Nodes$\penalty\ \downarrow$ Succ.$\penalty\ \uparrow$ Time s$\penalty\ \downarrow$ Cost$\penalty\ \downarrow$ Nodes$\penalty\ \downarrow$ RRT + polish (ours) KPIECE + polish (ours) Succ.$\penalty\ \uparrow$ Time s$\penalty\ \downarrow$ Cost$\penalty\ \downarrow$ Nodes$\penalty\ \downarrow$ Succ.$\penalty\ \uparrow$ Time s$\penalty\ \downarrow$ Cost$\penalty\ \downarrow$ Nodes$\penalty\ \downarrow$ RRT + polish (ours) KPIECE + polish (ours) TABLE I: Main comparison. Evaluated over N = 50 problems per domain across identical world-model checkpoints and MPC settings. Time shows median wall-clock time with mean in parentheses. Cost indicates median solution cost.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Experiments", "weight": 1.0} -->

Nodes denotes median world-model single-step evaluations for a whole problem, summed over its replans (inserted tree nodes for tree methods; samples × horizon × optimization steps taken for CEM and MPPI); it is therefore a multiple of the per-replan budgets in Table II whenever the median solved problem needs more than one replan. Time, Cost and Nodes are all computed exclusively over solved trials. Every arm evaluates the world model in fp16 (Table III), so the wall-clock column compares planners rather than numerics.

<!-- chunk {"id": "body-0034", "role": "body", "section": "V-A1 Environments", "weight": 1.0} -->

We benchmark across four simulated domains (Fig. 2) designed to test distinct dynamical regimes: point_maze: A point robot navigating a planar maze ($H=10$) with ground-truth state proprioception $(x,y,v_{x},v_{y})$. wall: A point robot navigating through a narrow doorway in continuous space ($H=5$). pusht: The standard T-block pushing benchmark ($H=5$), where proprioception provides only end-effector state, leaving the objective partially blind to object motion. rope: Planar manipulation of a deformable cable toward a target shape ($H=5$).

<!-- chunk {"id": "body-0035", "role": "body", "section": "V-A1 Environments", "weight": 1.0} -->

While DINO-WM introduced a rope domain, it lacked evaluable planning tasks. We reimplemented it in MuJoCo using a composite body driven by a mocap pusher. We then collected $5{,}000$ demonstration episodes with this environment to train our world-model checkpoint, and constructed screened task sets following our standard evaluation protocol.

<!-- chunk {"id": "body-0036", "role": "body", "section": "V-A2 Baselines", "weight": 1.0} -->

We evaluate our tree search algorithms against three sampling baselines sharing the identical world-model checkpoint and execution loop: CEM: The standard Cross-Entropy Method baseline provided by the DINO-WM framework.

<!-- chunk {"id": "body-0037", "role": "body", "section": "V-A2 Baselines", "weight": 1.0} -->

MPPI: An internal implementation of Model Predictive Path Integral control that replaces CEM's elite-selection update with an exponential-tilt weighting over the sampled rollouts, using the identical action prior and evaluation harness.

<!-- chunk {"id": "body-0038", "role": "body", "section": "V-A2 Baselines", "weight": 1.0} -->

MCTS: A re-implementation of the WorldPlanner Monte Carlo Tree Search framework.

<!-- chunk {"id": "body-0039", "role": "body", "section": "V-A2 Baselines", "weight": 1.0} -->

Fig. 3 depicts the spread of CEM, MPPI, MCTS, RRT, and KPIECE on a single point_maze problem. CEM is slightly more concentrated than MPPI, and RRT covers more space with a denser tree than MCTS and KPIECE. Additionally, all CEM and MPPI trials are executed with a horizon of 5 action steps. Sampling-based MPC is sensitive to parameters; we sweep parameters and report the best setting.

<!-- chunk {"id": "body-0040", "role": "body", "section": "V-A3 Simulation Results", "weight": 1.0} -->

As shown in Table I, tree-based planners consistently match or exceed the success rates of shooting-based optimizers while operating at a fraction of the computational footprint. In contact-rich and under-actuated tasks like pusht, RRT + polish and KPIECE + polish achieve higher task completion rates than CEM and MPPI while requiring roughly six times less wall-clock time and an order of magnitude fewer world-model propagations.

<!-- chunk {"id": "body-0041", "role": "body", "section": "V-A3 Simulation Results", "weight": 1.0} -->

Across all domains, attaching the CEM trajectory polish provides a consistent performance boost over unpolished RRT, trading a minor fraction of wall-clock time to refine discrete tree paths into continuously optimized control sequences. KPIECE demonstrates superior state-space exploration efficiency over standard RRT; by partitioning the projected latent space, it maintains competitive task success using a sparser tree structure. We note that due to reporting planning times, path costs, and tree sizes of succcessful trials only, the increased path cost from KPIECE originates from the fact that higher-performing planners successfully solve harder, longer-horizon problem instances that artificially inflate average path lengths and node counts relative to earlier-failing baselines.

<!-- chunk {"id": "body-0042", "role": "body", "section": "V-A4 CEM Budget", "weight": 1.0} -->

Shooting-based methods like CEM and MPPI are inherently tied to a fixed search budget: the total number of world-model evaluations (samples $\times$ horizon $\times$ optimization steps) is predetermined. Because they optimize fixed-horizon trajectories across fixed iterations, these methods must complete all assigned steps regardless of whether a valid goal-reaching plan is discovered early. In contrast, tree-based planners adjust search dynamically and can terminate immediately upon finding the first valid solution. While trees operate under an upper node limit, they typically exit well before reaching it once a path is found. Due to the mismatch between reaching the latent goal and a ground truth success, the tree methods sample a minimum number of nodes to prevent instantly returning a null tree.

<!-- chunk {"id": "body-0043", "role": "body", "section": "V-A4 CEM Budget", "weight": 1.0} -->

CEM (Samples × Iters) ∗ Denotes default budget used in the main results (Table I). All cells evaluate the world model in fp16 (Table III). TABLE II: Ablation: CEM budget. Performance across five settings of sample size × optimization steps. Budget indicates world-model state evaluations per replan.

<!-- chunk {"id": "body-0044", "role": "body", "section": "V-A4 CEM Budget", "weight": 1.0} -->

Table II sweeps the CEM budget across varying parameters to contextualize the configurations used in Table I. At $2{,}500$ evaluations per replan, the row whose budget is closest to the total node count our methods insert over an entire problem, CEM performs significantly worse, with only three rope successes. Recovering competitive accuracy requires $15{,}000$ to $45{,}000$ evaluations, reflecting the settings shown in Table I.

<!-- chunk {"id": "body-0045", "role": "body", "section": "V-A5 Model Quantization", "weight": 1.0} -->

To justify accelerating the world model, we evaluate the impact of reduced precision on planning performance (Table III). Using fp16 precision for the world-model forward passes yields no statistically significant change in task success rates compared to fp32, while providing a runtime reduction (costing $3.4\times$ less wall-clock time for CEM on pusht). All methods in Table I run in fp16.

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-A5 Model Quantization", "weight": 1.0} -->

Fig. 4(a) Yam block push difficulty tiers on the real arm. These are solution images of real trials, overlaid with the initial block and end effector pose (blue outline and ×), end effector trajectory (red), and block goal outline (green). Tier 1 does not involve contact with the block, while tier 2 can be solved by pushing in a simple linear motion and tier 3 requires complex rerouting.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-A5 Model Quantization", "weight": 1.0} -->

Fig. 4(b) Tier-3 problem execution frame-by-frame (Problem 27, RRT + polish). Left to right: The end-effector starts opposite the push vector. It first traverses around the block, keeping the block stationary and leaving the cost flat for ∼ 60% of the trajectory. Only upon reaching the far side does contact occur, pushing the block into the target zone. CEM and MPPI baselines frequently stall on this initial plateau.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-B Real-Robot Experiments", "weight": 1.0} -->

We deploy our planner on a physical YAM robot arm tasked with pushing a $50$ mm cube across a tabletop workspace. The underlying task formulation operates in a 4-DoF planar state space comprising the $(x,y)$ positions of both the end-effector and the target block. While block orientation is not explicitly evaluated in the ground-truth goal check, visual variations in rotation subtly inform the latent dynamics.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-B Real-Robot Experiments", "weight": 1.0} -->

Perception is provided by a single overhead RGB-D camera. Visual RGB frames are fed directly to the visual world model without state estimation, while the depth stream is reserved exclusively for ground-truth block tracking during evaluation. The world model is trained on approximately $150{,}000$ transitions collected autonomously ($\sim 8$ hours of operation). Planning runs on a dedicated NVIDIA RTX 4090 GPU, streaming planned actions to a separate motion controller on the arm. The planning objective minimizes distance in latent space via a spatial soft-argmax head targeting the block position. A trial is marked successful if the final frame's ground-truth block error is within $25$ mm (half block width) and the end-effector does not stray past an acceptable operational boundary.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-B Real-Robot Experiments", "weight": 1.0} -->

Fig. 5: Ablation: case study. Visualization of the first search tree in P27 for CEM, RRT, and KPIECE, shown in the end-effector’s (EE) XY position (top right corner) and the block’s XY position (main plot). Planned fixed-horizon trajectory for EE and prediction of block motions are plotted as lines, while the lighter color indicates a deeper node. The star indicates the goal position.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-B Real-Robot Experiments", "weight": 1.0} -->

RRT + polish (ours) KPIECE + polish (ours) RRT + polish (ours) KPIECE + polish (ours) RRT + polish (ours) KPIECE + polish (ours) RRT + polish (ours) KPIECE + polish (ours) TABLE IV: Real-robot results. YAM arm block pushing (30 total problems across 3 tiers). Succ. indicates trials reaching < 25 mm final block distance. Repl. is the median MPC replans, Plan s is the median total planning time per problem, and Err. is the mean final block error on successful trials.

<!-- chunk {"id": "body-0052", "role": "body", "section": "V-B1 Problem Tiers", "weight": 1.0} -->

We define $30$ evaluation problems across $10$ unique initial configurations, categorized into three distinct difficulty tiers based on task structure (Sec. V-A5a): Tier 1 (Reposition): Reach an end-effector target pose without displacing the block (no contact required).

<!-- chunk {"id": "body-0053", "role": "body", "section": "V-B1 Problem Tiers", "weight": 1.0} -->

Tier 2 (Straight Push): Perform a short, direct push to move the block to a nearby target.

<!-- chunk {"id": "body-0054", "role": "body", "section": "V-B1 Problem Tiers", "weight": 1.0} -->

Tier 3 (Complex Push): Require non-prehensile long-horizon navigation: the end-effector must move around the block to its far side before pushing it back toward the target goal.

<!-- chunk {"id": "body-0055", "role": "body", "section": "V-B2 Live Results", "weight": 1.0} -->

Table IV details performance across tiers. In Tier 1, all methods succeed with minor variations in execution speed. Performance diverges on Tier 2, where both tree planners achieve success on the full set compared to $8/10$ for shooting-based baselines.

<!-- chunk {"id": "body-0056", "role": "body", "section": "V-B2 Live Results", "weight": 1.0} -->

The gap widens on Tier 3 tasks requiring detour planning. RRT + polish completes $9/10$ and KPIECE + polish $8/10$, compared to $5/10$ for CEM and MPPI. On these tasks, shooting-based methods incur higher total planning times and require more replanning steps. Because unsuccessful baseline runs fail to establish contact, they repeatedly exhaust their iteration limits on uninformative plateaus.

<!-- chunk {"id": "body-0057", "role": "body", "section": "V-B3 Case Study: Search Trees on Problem 27", "weight": 1.0} -->

To better understand the exploration strategies of different planners, we run a case study to visualize the expanded tree for a single planning query in the real-world push block experiment. We choose a Tier-3 problem, P27 shown in Sec. V-A5b, and visualize the tree from the first iteration in Fig. 5. Intuitively, the CEM spends most of its computational budget in the same regions, showing a dense tree in an underexplored space. On the other hand, because KPIECE's selection strategy encourages higher coverage in the space, it grows a tree that explores the space evenly with deeper branches. RRT offers a balance between them with a reasonably dense tree and some exploration. KPIECE trades broader coverage for deeper branches, which we believe explains why, in Table IV, KPIECE spends more iterations correcting itself from compounding world-model errors incurred by the longer plan.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We have presented a kinodynamic sampling-based planner that uses a frozen visual world model as its propagator, with RRT-style nearest-neighbor and KPIECE-style projection-based exploration of the model's latent space, batched expansion, and a short CEM refinement of the returned plan. In simulation and on a real block-pushing task, these exploration strategies are fast and effective, and they help most on problems where the robot must first move away from immediate reward. Limitations remain; the goal metric biases search and is the weakest link in the pipeline. Much as in reward shaping, our planners could exploit other goal representations in the latent space. Performance could also improve with a distilled or lower-resolution propagator, which would allow faster and deeper search since the predictor is the dominant cost of every expansion.
