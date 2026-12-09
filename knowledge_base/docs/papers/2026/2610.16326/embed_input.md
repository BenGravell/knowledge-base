<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Imitation Learning of Avoidance Modes for Efficient Multimodal Model Predictive Control

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Multimodal model predictive control (MM-MPC) avoids local minima among moving obstacles by solving one optimal control problem (OCP) per combination of avoidance sides, so its computational cost grows exponentially with the number of decision-critical obstacles. We propose SideNet-MPC, which replaces this enumeration with a mode decision learned by imitating MM-MPC as an expert. A graph neural network is trained to predict the expert's minimum-cost mode, one avoidance side per obstacle. Its edges encode, for each obstacle pair, the gap predicted for the moment the vehicle first reaches either obstacle, so a neighbor that blocks a preferred passage can reverse the proposed side. The expert's selection rule compares its minimum-cost mode with the previously executed mode; SideNet-MPC keeps this rule and substitutes the network proposal for the minimum-cost mode. Hence at most two OCPs are solved per control period, and every applied input still comes from an OCP with control barrier function constraints rather than from the network.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

In 100 seed-matched closed-loop Monte Carlo runs of mixed traffic, SideNet-MPC reaches 93% of the expert's success rate and needs \SI{18.6}{ms} per control period on a single thread, 48\% less than the expert's \SI{35.5}{ms} on sixteen parallel threads. In a controlled gap sweep, its proposed side reverses in the same gap interval as the expert's, whereas proposers without pairwise edges, trained on the same data, never reverse and all deadlock at the blocked gates of a deterministic scene.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

A standard navigation architecture decomposes the problem into a global planner that provides a reference path and a local planner that reacts to unmapped or dynamic obstacles with methods such as the dynamic window approach, artificial potential fields, or model predictive control (MPC) with distance-based safety constraints. When the reference path is not collision-free, for instance a straight centerline through moving traffic, the local planner itself must decide the avoidance topology, that is, whether to pass each obstacle on the left or on the right. Trajectories in different homotopy classes cannot be deformed into one another without crossing an obstacle. Gradient-based optimization therefore typically remains in the class of its initialization, so standard MPC is prone to local minima and deadlock when several obstacles constrain the same passage.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

(a) Block diagrams of the expert and SideNet-MPC.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

(b) Candidate (gray) and executed trajectories of the expert (red) and SideNet-MPC (blue) at one planning step of the same scene.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

To escape these local minima, one line of work maintains admissible candidate trajectories of distinct topologies and optimizes them in parallel; another reintroduces a high-level planner that generates homotopy guide paths for the optimizer. A third line of work instead fixes the topology through the constraints. The turning circle-based control barrier function (TC-CBF) encodes the avoidance side directly in the barrier: keeping the left or right turning circle clear of an obstacle commits the vehicle to passing on that side while respecting its nonholonomic turning limits. Building on this, multimodal MPC (MM-MPC) enumerates all $K=2^{N_{b}}$ combinations of avoidance sides, called modes, for the $N_{b}$ decision-critical obstacles, called branch obstacles. It solves one TC-CBF constrained optimal control problem (OCP) per mode and selects the executed mode from the optimal costs. The topology is thus chosen by an explicit cost comparison, which reduces reliance on the optimizer's initialization and requires no homotopy guide path.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

The difficulty is computational. Each control period requires $K$ OCP solves, and $K=2^{N_{b}}$ grows exponentially with the number of branch obstacles. The same scaling appears in parallel homotopic planners and in contingency and scenario-tree MPC, whose trajectory trees grow with the number of futures they hedge against. The OCPs are independent and can be solved in parallel, but parallelization reduces only the wall-clock time, not the total computation. In our setting, $N_{b}=4$ yields $K=16$ OCPs, and solving them fully in parallel needs sixteen CPU threads, which a workstation provides but typical embedded computers do not. This paper therefore asks whether the enumeration can be replaced by a mode decision learned by imitating MM-MPC as an expert, without giving up the expert's structural property: the executed input always comes from an OCP carrying TC-CBF constraints.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Learning has been widely used to reduce the online cost of optimization-based control. Approximate MPC directly regresses the control law, which removes online optimization together with its explicit constraint handling. Learned policies are therefore often paired with a predictive safety filter that minimally modifies their inputs to keep the constraints satisfied. Learned warm-starting instead retains online optimization, predicting active sets or approximating optimal trajectories to initialize a nonlinear predictive controller. When the problem has several homotopy classes, however, a warm start also decides the class implicitly, without the cost comparison that the expert performs. This motivates learning the class decision explicitly rather than leaving it to the initialization.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

Closest to this work are methods that learn the discrete decisions of an optimization or planning problem. Bertsimas and Stellato predict the discrete strategy of a mixed-integer program so that only a convex problem remains to be solved online. CoCo learns such strategies for combinatorial motion planning, but its obstacle-avoidance demonstration uses static axis-aligned obstacles and does not examine mode selection among moving obstacles. Gasse et al. use a graph convolutional network to imitate strong branching, an expensive expert rule for variable selection in branch-and-bound. Reiter et al. address dynamic traffic with an ensemble of recurrent permutation-equivariant deep sets: each network proposes a candidate that is evaluated through a soft-constrained quadratic program, and the lowest-cost trajectory is then projected onto the feasible set.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

We propose SideNet, a learned mode proposer, and SideNet-MPC, the controller built on it; Fig. 1 contrasts SideNet-MPC with the enumerating expert. SideNet is trained to predict the expert's minimum-cost mode, one left/right decision per branch obstacle. The expert's selection rule compares the minimum-cost mode with the previously executed mode; SideNet-MPC keeps this rule and substitutes the network proposal for the minimum-cost mode, the only term that requires enumeration. A learned decision thus reaches the vehicle only through the expert's nonlinear TC-CBF OCP and selection rule. This matters because a wrong avoidance side is executed by the vehicle, whereas a poor imitated decision in the branch-and-bound setting of Gasse et al. costs only solver time. In place of the ensemble of Reiter et al., SideNet-MPC uses one network and the previously executed mode, and applies the solution selected by the expert's rule without a separate projection step.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

(a) Two branch obstacles on the centerline, K = 22 modes.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

(b) Cluttered scene with four branch obstacles, K = 24 modes.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Introduction", "weight": 1.5} -->

The side decision also depends on the obstacles around each branch obstacle: a neighbor can close the passage that the isolated choice would use. SideNet is therefore a permutation-equivariant graph neural network (GNN) whose edge features include the surface gap of each obstacle pair, predicted for the moment the vehicle first reaches either obstacle of the pair. Reiter et al. pool obstacle features in equivariant deep-set layers; SideNet instead uses edge-conditioned message passing, so the gap of each pair enters the message explicitly rather than being inferred from pooled obstacle features.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Introduction", "weight": 1.5} -->

The main contributions of SideNet-MPC are summarized as follows: A learned mode decision that replaces only the enumeration of the MM-MPC expert: a network proposal substitutes for the minimum-cost mode in the expert's selection rule, so at most two TC-CBF OCPs are solved per control period for any number of branch obstacles, and every applied input still comes from the expert's OCP.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Introduction", "weight": 1.5} -->

A permutation-equivariant GNN whose edge features encode the surface gap of each obstacle pair predicted for the moment the vehicle first reaches either obstacle. In a controlled gap sweep, its proposed side reverses in the same gap interval as the expert's, whereas proposers without pairwise edges trained on the same data, including one with a matched parameter count, keep one side regardless of the gap.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Introduction", "weight": 1.5} -->

A closed-loop Monte Carlo evaluation on seed-matched mixed traffic, in which SideNet-MPC retains $93\%$ of the expert's success rate and reduces the computation time per control period from $35.5\text{\,}\mathrm{m}\mathrm{s}$ on sixteen parallel threads to $18.6\text{\,}\mathrm{m}\mathrm{s}$ on a single thread.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Introduction", "weight": 1.5} -->

The remainder of this paper is organized as follows. Section 2 reviews the TC-CBF and the MM-MPC expert and states the problem. Section 3 introduces SideNet and its training. Section 4 presents SideNet-MPC, which places the SideNet proposal and the previously executed mode as two candidates in the expert's selection rule. Section 5 reports the simulation studies, and Section 6 concludes the paper.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Vehicle Model", "weight": 1.0} -->

We consider a five-state unicycle model with state $\mathbf{x}=[x,y,\psi,u,r]^{\top}$ and input $\mathbf{u}=[a,\dot{r}]^{\top}$, where $(x,y)$ is the position, $\psi$ the heading, $u$ the speed, $r$ the yaw rate, $a$ the acceleration, and $\dot{r}$ the yaw acceleration.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Turning Circle-based CBF", "weight": 1.0} -->

A control barrier function (CBF) $h$ certifies forward invariance of the safe set $\{\mathbf{x}:h(\mathbf{x})\geq 0\}$. In discrete time the condition $h(\mathbf{x}_{k+1})\geq(1-\gamma)h(\mathbf{x}_{k})$ with $\gamma\in(0,1]$ can be imposed as an MPC constraint. Distance-based barriers, which keep the vehicle--obstacle distance above a required separation, are the common choice but encode no avoidance direction.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Turning Circle-based CBF", "weight": 1.0} -->

The TC-CBF instead measures the clearance of the vehicle's turning circles. Write $\mathbf{p}=[x,y]^{\top}$ for the vehicle position. For avoidance side $\sigma\in\{-1,+1\}$, the turning circle center is displaced laterally from the vehicle by the protected turning radius $R=c_{R}\,u/r_{\max}$, where $c_{R}$ inflates the turning radius for margin, so that the offset $\psi-\tfrac{\pi}{2}\sigma$ places the center on the right for $\sigma=+1$ and on the left for $\sigma=-1$. The barrier for obstacle $j$ with radius $\rho_{j}$ and position $\mathbf{o}_{j}$ is with vehicle radius $R_{s}$ and bumper margin $\delta$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Turning Circle-based CBF", "weight": 1.0} -->

Throughout, $\sigma=+1$ denotes passing the obstacle on the right: the right turning circle is kept clear, so the obstacle stays on the vehicle's left side (Fig. 2(a)).

<!-- chunk {"id": "body-0023", "role": "body", "section": "Multimodal MPC Expert", "weight": 1.0} -->

The MM-MPC framework of Lee serves as the expert. Let $T_{s}$ be the control period, $N$ the horizon length and $T_{h}=NT_{s}$, and let obstacle $j$ move with velocity $\mathbf{v}_{j}$. At each control period, the expert selects a branch set $\mathcal{B}$ of up to $N_{b}$ obstacles, whose avoidance sides are enumerated, and a guard set $\mathcal{G}$ of up to $N_{g}$ obstacles, whose sides are fixed by the relative bearing so that they constrain every mode without multiplying the number of modes.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Multimodal MPC Expert", "weight": 1.0} -->

The two sets are selected by a two-zone rule. For obstacle $j$, write $\mathbf{p}_{\mathrm{rel},j}=\mathbf{o}_{j}-\mathbf{p}$ for the relative position, $d_{j}=\lVert\mathbf{p}_{\mathrm{rel},j}\rVert-\rho_{j}$ for the surface distance, and $\beta_{j}=\mathrm{wrap}\bigl(\mathrm{atan2}(o_{j,y}-y,\,o_{j,x}-x)-\psi\bigr)$ for the relative bearing. Obstacles within the sensing range $\lVert\mathbf{p}_{\mathrm{rel},j}\rVert\leq d_{\mathrm{sens}}$ form the decision zone if they lie in the decision cone $|\beta_{j}|\leq\theta_{d}/2$ and the peripheral zone otherwise.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Multimodal MPC Expert", "weight": 1.0} -->

Every decision-zone obstacle receives the urgency score which is large when the obstacle is both close and ahead. The decision-zone obstacles with the $N_{b}$ largest $S_{j}$ fill the branch slots of $\mathcal{B}$. The $N_{g}$ guard slots of $\mathcal{G}$ are filled first from the remaining decision-zone obstacles and then from the peripheral zone, each in ascending surface distance. A guard obstacle keeps the side of its bearing: $\sigma_{j}=+1$ if $\beta_{j}>0$ and $\sigma_{j}=-1$ otherwise. Each slot carries an active flag $a_{j}\in\{0,1\}$, equal to one when the slot is filled; for an unfilled slot ($a_{j}=0$) the barrier constraint is made vacuous in the OCP and the features are zeroed at the network input.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Multimodal MPC Expert", "weight": 1.0} -->

The state set $\mathcal{X}$ bounds the lateral position by the corridor walls, the speed by $u\in[0,u_{\max}]$ and the yaw rate by $|r|\leq r_{\max}$; the input set $\mathcal{U}$ bounds $|a|\leq a_{\max}$ and $|\dot{r}|\leq\dot{r}_{\max}$. In (5d), $\sigma_{j}$ is given by the mode $m$ for branch obstacles and by the bearing rule above for guard obstacles. The slack lets modes that would otherwise violate the CBF constraints remain solvable, and its penalty $\phi(\mathbf{s})=\lambda_{q}\lVert\mathbf{s}\rVert_{2}^{2}+\lambda_{l}\lVert\mathbf{s}\rVert_{1}$ gives such modes a large cost. The $K$ OCPs are independent and are solved in parallel with acados and CasADi.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Multimodal MPC Expert", "weight": 1.0} -->

A solve is accepted if the sequential quadratic programming (SQP) solver reports success or if both the equality and inequality constraint residuals are below an absolute tolerance of $5\times 10^{-2}$; stationarity is not checked, so an accepted iterate may be feasible but suboptimal. A rejected mode is assigned infinite cost.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Multimodal MPC Expert", "weight": 1.0} -->

The expert's selection rule chooses the executed mode from two candidates: the minimum-cost mode $m^{\mathrm{best}}=\argmin_{m}J^{*}(m)$ and the previously executed mode $m^{\mathrm{prev}}$, re-associated with the current branch obstacles (Section 4). To avoid frequent mode switching, the previous mode is retained when its cost is sufficiently close to that of the minimum-cost mode: Here $\eta=0.2$ is a relative tolerance on the mean of the two costs, floored at one cost unit so that the tolerance does not vanish when both costs are small.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The expert of Section 2.3 solves $K=2^{N_{b}}$ OCPs per control period. The goal of this paper is a controller that (i) solves a bounded number of OCPs per control period, independent of $N_{b}$; (ii) preserves the structural property that executed inputs are produced by OCPs carrying the TC-CBF constraints of the selected obstacles, rather than by a learned function; and (iii) retains as much of the expert's closed-loop success as possible in encounters where the avoidance side matters.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Imitation Learning of Avoidance Modes", "weight": 1.0} -->

This section describes how the expert's enumeration is turned into supervision, how the resulting proposer is structured, and how it is trained.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Expert Protocol and Labels", "weight": 1.0} -->

The data are collected by running the expert of Section 2.3 in closed loop with its selection rule. The label, however, is the minimum-cost mode $m^{\mathrm{best}}$ rather than the executed mode, because the network replaces only $m^{\mathrm{best}}$ in the selection rule, which still applies the hysteresis at deployment. The label assigns one side $\sigma^{\star}_{i}$ to every branch slot and comes at no extra cost, because the expert's enumeration already yields $J^{*}(m)$ for all $K$ modes at every step. Steps at which no mode is accepted (Section 2.3) carry no label and are discarded.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Expert Protocol and Labels", "weight": 1.0} -->

Training data consist of $210$ expert rollouts in the collection environment of Section 5.1, with seeds disjoint from all evaluation seeds, yielding $77{,}925$ labeled decision steps. The split is made by rollout: $42$ of the $210$ rollouts ($20\%$) are reserved for validation ($14{,}892$ steps). The training portion is doubled to $126{,}066$ steps by a $y$-reflection augmentation that mirrors each scene about the corridor centerline and negates every side $\sigma^{\star}_{i}$, exploiting the left--right symmetry of the corridor and of the OCP.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Graph Neural Network for Pairwise Clearance", "weight": 1.0} -->

Each side decision concerns one obstacle, so the proposer is built around a per-slot backbone whose weights are shared across the $N_{b}$ branch slots.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Graph Neural Network for Pairwise Clearance", "weight": 1.0} -->

$\displaystyle=\big[d_{\mathrm{g}},\;y,\;\sin\psi,\;\cos\psi,\;u,\;r\big],$ | | | where the superscript $B$ denotes a quantity rotated by $-\psi$ into the ego body frame.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Graph Neural Network for Pairwise Clearance", "weight": 1.0} -->

The vector $\mathbf{z}^{\mathrm{obs}}_{i}$ holds the body-frame relative position and velocity, the radius and the active flag $a_{i}$ of Section 2.3, and $\mathbf{z}^{\mathrm{ego}}$, shared across slots, holds the remaining longitudinal distance to the goal $d_{\mathrm{g}}=x_{\mathrm{goal}}-x$, the lateral position, the heading as a $\sin/\cos$ pair, the speed and the yaw rate. The network receives these quantities scaled by fixed constants to order one.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Graph Neural Network for Pairwise Clearance", "weight": 1.0} -->

The backbone embeds each slot input $\mathbf{z}_{i}$ into $\mathbf{h}_{i}\in\mathbb{R}^{d}$ with a multilayer perceptron (MLP) $\mathrm{Lin}(12{\to}d)$--ReLU--$\mathrm{Lin}(d{\to}d)$ and reads one logit per slot through an MLP head $\mathrm{Lin}(d{\to}d)$--ReLU--$\mathrm{Lin}(d{\to}1)$. Sharing the weights and reading each decision at its own slot makes the architecture permutation-equivariant by construction, so the obstacle-selection rule may re-order slots between steps without changing the meaning of the output. Without the message-passing layers below, this backbone is already a complete per-slot proposer; at $d=64$ ($9{,}217$ parameters) it is the Slot-MLP baseline of Section 5, whereas SideNet uses $d=128$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Graph Neural Network for Pairwise Clearance", "weight": 1.0} -->

The preferred side of obstacle $i$, however, does not depend on that obstacle alone: a neighbor can block the gap that the isolated choice would use, reversing the side while $\mathbf{z}_{i}$ is unchanged.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Remark 1 (Structural blindness)", "weight": 1.0} -->

In a slot-independent architecture, the logit of branch slot $i$ is a function of $\mathbf{z}_{i}$ alone. Hence, for any weights, relocating another obstacle $j$ leaves the logit of obstacle $i$ exactly unchanged. An edge from $j$ to $i$ carries the missing neighbor dependence directly.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Remark 1 (Structural blindness)", "weight": 1.0} -->

We therefore make the proposer a GNN: the $N_{b}$ branch slots become the nodes of a complete graph with $\binom{N_{b}}{2}$ unordered pairs, each used in both message directions, and edge-conditioned message-passing layers are inserted between the embedding and the head. Fig. 3 shows the resulting proposer. The graph spans the branch slots only: guard obstacles carry no side decision and are not input to the network, but they remain in both candidate OCPs, so they still shape the optimized trajectories and the cost-based arbitration.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Remark 1 (Structural blindness)", "weight": 1.0} -->

For moving obstacles, the gap that matters for the side decision is the one the vehicle meets when it first reaches either obstacle, not the current gap of the pair or the gap at the pair's own closest approach. Edge $(i,j)$ carries the four features where $a_{ij}=a_{i}a_{j}$ indicates that both slots of the pair are active. Let $\mathbf{p}_{ij}=\mathbf{o}_{i}-\mathbf{o}_{j}$ and $\mathbf{v}_{ij}=\mathbf{v}_{i}-\mathbf{v}_{j}$.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Remark 1 (Structural blindness)", "weight": 1.0} -->

$\displaystyle=\frac{\mathbf{p}_{ij}^{\top}\mathbf{v}_{ij}}{\lVert\mathbf{p}_{ij}\rVert+\epsilon},$ | | | where $t_{\mathrm{CPA},i}\in[0,T_{h}]$ is the time of closest approach between the vehicle and obstacle $i$ under constant velocities, clipped to the horizon, and $\epsilon>0$ is a small regularizer.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Remark 1 (Structural blindness)", "weight": 1.0} -->

Negative $\dot{d}_{ij}$ denotes closing. The continuous edge features are scaled in the same way as the node inputs. All edge features are invariant under the $y$-reflection augmentation. These are geometric clearance cues, not a certificate of dynamically feasible passage.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Remark 1 (Structural blindness)", "weight": 1.0} -->

A gap matters only while it is narrow, so each message is weighted by a learned exponential range kernel where $g^{*}_{ij}$ is in meters and the length scale $\kappa$ is a trainable parameter, initialized at the bumper-inclusive passage width $w_{s}=2(R_{s}+\delta)=$3.4\text{\,}\mathrm{m}$$ and kept positive by a softplus reparameterization. Each message-passing layer then applies the residual update where $g_{m}$ is a two-layer MLP producing $d_{m}$-dimensional messages and $g_{u}$ is a learned affine map. SideNet stacks two such layers at $d=128$ and $d_{m}=32$, giving $94{,}851$ parameters. Because the message and update functions are shared and incoming messages are summed, the GNN preserves the permutation equivariance of the per-slot backbone.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Training", "weight": 1.0} -->

SideNet is trained with a binary cross-entropy loss between the logits $\ell_{i}$ and the targets $(1+\sigma^{\star}_{i})/2$ of Section 3.1, taken over active branch slots. The loss is minimized with AdamW (learning rate $10^{-3}$, weight decay $10^{-4}$, cosine-annealed) for $80$ epochs at batch size $512$ from a fixed seed, and the retained checkpoint is the epoch with the best validation side accuracy, the fraction of active branch slots whose predicted side matches the label.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Training", "weight": 1.0} -->

Steps in which a pair is only marginally passable, with a gap between the hull width $2R_{s}$ and $w_{s}$, are rare in the collection rollouts. The training set is therefore supplemented with ten short expert episodes, each with a single obstacle pair, at surface gaps from $2.0$ to $4.2\text{\,}\mathrm{m}$. They add $1{,}888$ steps after reflection ($1.5\%$ of the training set); the validation split is unchanged. All proposers of Section 5 receive these episodes; whether one can exploit them depends on its architecture (Section 5.3).

<!-- chunk {"id": "body-0046", "role": "body", "section": "SideNet-MPC: Two-Candidate Deployment", "weight": 1.0} -->

SideNet-MPC is the expert of Section 2.3 with a single substitution: the minimum-cost mode $m^{\mathrm{best}}$, which requires all $K$ solves, is replaced by the mode $m^{\mathrm{nn}}$ proposed by the network (Algorithm 1). The previous mode is a good candidate for the same reason that underlies real-time iteration (RTI) and warm-started mixed-integer MPC: consecutive OCPs in a receding-horizon loop differ only slightly, so the previous solution usually remains good for the current period. Unlike RTI, which reuses the previous numerical solution, SideNet-MPC reuses the previous mode itself as a candidate and re-solves it for the current obstacle positions.

<!-- chunk {"id": "body-0047", "role": "body", "section": "SideNet-MPC: Two-Candidate Deployment", "weight": 1.0} -->

At each control period, the expert's obstacle-selection rule picks the $N_{b}$ branch and $N_{g}$ guard obstacles, and a single network forward pass then produces the branch logits, whose signs define the first candidate $m^{\mathrm{nn}}$.

<!-- chunk {"id": "body-0048", "role": "body", "section": "SideNet-MPC: Two-Candidate Deployment", "weight": 1.0} -->

The obstacle-selection rule re-ranks the branch slots every period, so a slot may now hold a different obstacle; the second candidate $m^{\mathrm{prev}}$ is therefore rebuilt by obstacle identity rather than copied slot by slot. Each current branch obstacle is matched by world-frame position to the nearest previous branch obstacle within $1.5\text{\,}\mathrm{m}$; a matched obstacle keeps its previously executed side, and an obstacle that has just entered the branch set takes the side proposed by the network. If no branch obstacle matches, or if the rebuilt $m^{\mathrm{prev}}$ equals $m^{\mathrm{nn}}$, only $m^{\mathrm{nn}}$ is solved.

<!-- chunk {"id": "body-0049", "role": "body", "section": "SideNet-MPC: Two-Candidate Deployment", "weight": 1.0} -->

Both candidates are solved with the expert's OCP, acados solver and acceptance criterion (Section 2.3). Warm starts are kept per mode: a mode is initialized from its iterate cached the last time it was accepted, or from the reference trajectory if it has no cache.

<!-- chunk {"id": "body-0050", "role": "body", "section": "SideNet-MPC: Two-Candidate Deployment", "weight": 1.0} -->

When both candidates are accepted, they are arbitrated by the expert's rule with the same $\eta$: the previous mode is kept unless the network proposal beats it by more than the relative tolerance. If only one candidate is accepted, it is executed; if none is, the input of the candidate solved last is applied, with no fallback or repair step.

<!-- chunk {"id": "body-0051", "role": "body", "section": "SideNet-MPC: Two-Candidate Deployment", "weight": 1.0} -->

1: (ℬ, 𝒢)← branch and guard obstacles selected by 2: ℓ← network forward pass on ℬ; mnn ← sign(ℓ) on active slots 4: match each current branch obstacle to the nearest stored one in the world frame ($\leq$1.5\text{\,}\mathrm{m}$$); give each matched obstacle its stored side in mprev 6: if some obstacle matched and mprev ≠ mnn then 10: warm-start from m’s cached iterate, or from the reference if no cache exists; solve; cache the iterate if accepted 11: J*(m)← cost of the iterate if accepted (SQP success or residuals < 5 × 10−2), otherwise ∞ 13: m⋆ ← mprev if both are accepted and holds, else $\argmin_{m\in\mathcal{M}}J^{*}(m)$ 14: apply the input of m⋆, or of the candidate solved last if none is accepted 15: store the executed sides and branch-obstacle positions for the next period Algorithm 1 Two-candidate mode selection for one control period

<!-- chunk {"id": "body-0052", "role": "body", "section": "Setup", "weight": 1.0} -->

Expert data collection and every closed-loop evaluation use the same planar corridor, with lateral bounds $y\in$ m and the straight reference path $y=0$. The vehicle starts on the reference path, aligned with the positive $x$-axis at the desired speed of $2.5\text{\,}\mathrm{m}\mathrm{/}\mathrm{s}$, and a rollout succeeds if it comes within $5\text{\,}\mathrm{m}$ of its goal without collision before the time limit. Ego and obstacle states are observed without noise. Table 1 lists the controller parameters, which are shared by the expert and by every learned controller.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Setup", "weight": 1.0} -->

(a) Full course with 18 static (gray) and 42 dynamic (orange) obstacles. Dashed circles mark the obstacle-free neighborhoods of the start and goal.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Setup", "weight": 1.0} -->

(b) Enlargement of the boxed start region. Arrows show the sampled constant-velocity headings of the dynamic obstacles.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Setup", "weight": 1.0} -->

The collection environment (Fig. 4) runs from $$ to $$ and holds $18$ static and $42$ dynamic circular obstacles, with radii $\mathcal{U}(0.5,1.5)$ m, a minimum surface separation of $2\text{\,}\mathrm{m}$ and an obstacle-free neighborhood of $10\text{\,}\mathrm{m}$ around the start and the goal. Dynamic obstacles receive an isotropic heading $\mathcal{U}(-\pi,\pi)$ and a speed $\mathcal{U}(0.5,2.0)$ m/s and then move at constant velocity, reflecting the normal velocity component at the corridor walls and passing through one another. Traffic is thus unaffected by the controller under test, so the same seed gives every controller identical obstacle trajectories. The environment is deliberately more crowded than any evaluation scene, because its purpose is to visit as many distinct branch configurations per rollout as possible.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Evaluation scenes", "weight": 1.0} -->

Closed-loop evaluation uses three deterministic scenes and one randomized Monte Carlo scene: Closing gate: two obstacles at $x=$48\text{\,}\mathrm{m}$$ form a gate that narrows from $8$ to $2\text{\,}\mathrm{m}$, timed to close when a vehicle at the desired speed would arrive, so the passable side changes while the vehicle approaches.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Evaluation scenes", "weight": 1.0} -->

Staggered gates: three static gates at $x=35$, $70$ and $105\text{\,}\mathrm{m}$, offset alternately to either side of the reference path, each formed by two obstacles whose $2.6\text{\,}\mathrm{m}$ gap is narrower than $w_{s}$, so that the vehicle must bypass every gate rather than thread it.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Evaluation scenes", "weight": 1.0} -->

Obstacle and gate: a single obstacle just right of the reference path at $x=$28\text{\,}\mathrm{m}$$, followed at $x=$44\text{\,}\mathrm{m}$$ by a gate whose lead obstacle covers the path and leaves a $2.4\text{\,}\mathrm{m}$ gap, equal to the hull width $2R_{s}$, just to its right; having passed the first obstacle on the left, the vehicle must stay on that side rather than return to the path through the gap.

<!-- chunk {"id": "body-0059", "role": "body", "section": "Evaluation scenes", "weight": 1.0} -->

Mixed traffic: ten obstacles per seed, namely three head-, three crossing, two to be overtaken and two static, positioned so that their encounters concentrate near $x\approx$80\text{\,}\mathrm{m}$$; one hundred seeds are drawn, identical across controllers.

<!-- chunk {"id": "body-0060", "role": "body", "section": "Evaluation scenes", "weight": 1.0} -->

The closing gate tests a gap that changes over time; in the other two deterministic scenes a gate's gap is too narrow to pass, which a proposer can recognize only by relating the gate's two obstacles.

<!-- chunk {"id": "body-0061", "role": "body", "section": "Controllers", "weight": 1.0} -->

Five controllers are compared. The four learned controllers share the training data and recipe of Section 3.3 and the deployment of Section 4, and differ only in the proposer architecture.

<!-- chunk {"id": "body-0062", "role": "body", "section": "Controllers", "weight": 1.0} -->

Expert: the enumeration of Section 2.3, $K=16$ OCP solves per control period with the selection rule.

<!-- chunk {"id": "body-0063", "role": "body", "section": "Controllers", "weight": 1.0} -->

SideNet-MPC: two edge-conditioned message-passing layers with the learned range kernel, $d=128$ and $d_{m}=32$.

<!-- chunk {"id": "body-0064", "role": "body", "section": "Controllers", "weight": 1.0} -->

Slot-MLP: the per-slot backbone of Section 3.2 alone at $d=64$, which passes no information between obstacles.

<!-- chunk {"id": "body-0065", "role": "body", "section": "Controllers", "weight": 1.0} -->

Slot-MLP-wide: the same backbone widened to $d=214$ ($95{,}017$ parameters, matching SideNet), so that a difference from SideNet cannot be explained by parameter count.

<!-- chunk {"id": "body-0066", "role": "body", "section": "Controllers", "weight": 1.0} -->

Deep-set: symmetric pooling over the slot embeddings at $d=64$, which shares information across obstacles but has no pairwise edges.

<!-- chunk {"id": "body-0067", "role": "body", "section": "Deterministic Scenes", "weight": 1.0} -->

Table 2 reports the three deterministic scenes and Fig. 5 shows the corresponding trajectories. Only SideNet-MPC and the expert complete all three. The three proposers without pairwise edges time out at the staggered gates, and Slot-MLP and Slot-MLP-wide also time out in the obstacle-and-gate scene.

<!-- chunk {"id": "body-0068", "role": "body", "section": "Deterministic Scenes", "weight": 1.0} -->

The closing gate shows the limitation of arrival time alone. The three proposers without pairwise edges arrive first, at $16.6\text{\,}\mathrm{s}$, but only by passing through the gate before it shuts, with a minimum clearance of $0.14\text{\,}\mathrm{m}$. SideNet-MPC follows the expert's route south of the gate, with the same arrival time of $19.8\text{\,}\mathrm{s}$ and the same clearance of $0.57\text{\,}\mathrm{m}$.

<!-- chunk {"id": "body-0069", "role": "body", "section": "Deterministic Scenes", "weight": 1.0} -->

The failures in the other two scenes are deadlocks rather than collisions. Fig. 5(b) shows Slot-MLP stopping in front of the first gate, aimed at its blocked gap, and holding position until the $150\text{\,}\mathrm{s}$ timeout; Deep-set stops at the same point and Slot-MLP-wide in front of the second gate.

<!-- chunk {"id": "body-0070", "role": "body", "section": "Deterministic Scenes", "weight": 1.0} -->

In the obstacle-and-gate scene (Fig. 5(c)), every controller passes the first obstacle on the left. While the lead obstacle of the gate is the only branch obstacle ahead, the expert and SideNet-MPC at first plan to pass it on the right, back toward the path; once its partner becomes a branch obstacle as well, both switch to the left and bypass the gate. Slot-MLP and Slot-MLP-wide keep the right side, steer into the gap and stop in front of it at $x\approx$42\text{\,}\mathrm{m}$$. SideNet-MPC, whose edges carry the gap between each lead obstacle and its partner, bypasses every gate on the open side in both scenes.

<!-- chunk {"id": "body-0071", "role": "body", "section": "Deterministic Scenes", "weight": 1.0} -->

These deadlocks show what the two-candidate deployment relies: the previously executed mode is itself an earlier proposal, so a proposer that keeps choosing the blocked side supplies both candidates, and the arbitration has no open-side candidate to choose. The proposal must therefore be right, and this is where the proposer architecture matters.

<!-- chunk {"id": "body-0072", "role": "body", "section": "Pairwise Edges and Structural Blindness", "weight": 1.0} -->

The deterministic scenes show that the proposers without pairwise edges fail, but not why. Fig. 6 isolates one planning step: with the ego vehicle and the lead branch obstacle $b_{1}$ fixed, the partner $b_{2}$ is slid away from $b_{1}$ so that the pair gap $g^{*}$ sweeps from $0.3$ to $7.4\text{\,}\mathrm{m}$ across $w_{s}$. The expert, re-solving all sixteen modes at each sample, switches from the left to the right of $b_{1}$ between $3.22$ and $3.54\text{\,}\mathrm{m}$, an interval that contains $w_{s}=$3.4\text{\,}\mathrm{m}$$: it takes the gap once the gap is wide enough for the vehicle plus its bumper margin.

<!-- chunk {"id": "body-0073", "role": "body", "section": "Pairwise Edges and Structural Blindness", "weight": 1.0} -->

Slot-MLP and Slot-MLP-wide return $\ell_{b_{1}}=+1.403$ and $+1.184$, respectively, at every sample: by Remark 1. ‣ 3.2 Graph Neural Network for Pairwise Clearance ‣ 3 Imitation Learning of Avoidance Modes ‣ Imitation Learning of Avoidance Modes for Efficient Multimodal Model Predictive Control"), the partner does not enter $\ell_{b_{1}}$. Deep-set falls from $+1.533$ to $+0.755$ as the gap widens and never changes side. SideNet moves from $-1.322$ to $+1.862$ and crosses zero between $3.22$ and $3.54\text{\,}\mathrm{m}$, the same interval in which the expert switches.

<!-- chunk {"id": "body-0074", "role": "body", "section": "Pairwise Edges and Structural Blindness", "weight": 1.0} -->

At the last sample before the switch, $g^{*}=$3.22\text{\,}\mathrm{m}$$, SideNet still proposes the expert's mode, whereas Slot-MLP's plan steers into the gap and slows from $2.5$ to $1.2\text{\,}\mathrm{m}\mathrm{/}\mathrm{s}$ within the horizon (third trajectory in Fig. 6, right).

<!-- chunk {"id": "body-0075", "role": "body", "section": "Pairwise Edges and Structural Blindness", "weight": 1.0} -->

The proposers without pairwise edges thus commit to one side of the lead obstacle whatever the gap, which is the failure seen at the staggered gates and, for Slot-MLP and Slot-MLP-wide, in the obstacle-and-gate scene. SideNet, in contrast, has recovered the gap at which the expert switches side and not just its average behavior; since every proposer was trained on the same data, the difference lies in the architecture. Sliding $b_{2}$ also changes its own node features, but Deep-set receives these too and never changes side, so the partner's node features alone, pooled without pairwise edges, do not produce the switch.

<!-- chunk {"id": "body-0076", "role": "body", "section": "Monte Carlo Evaluation", "weight": 1.0} -->

Table 3 reports the randomized benchmark. The expert completes $97$ of $100$ seeds and SideNet-MPC $90$, or $93\%$ of the expert's successes. On the $88$ seeds where both succeed, SideNet-MPC arrives $1.73\text{\,}\mathrm{s}$ earlier than the expert on average.

<!-- chunk {"id": "body-0077", "role": "body", "section": "Monte Carlo Evaluation", "weight": 1.0} -->

SideNet-MPC completes more runs than every proposer without pairwise edges: $90$ versus $82$ for Slot-MLP, $83$ for Slot-MLP-wide and $80$ for Deep-set. These margins amount to a few seeds out of $100$, so the Monte Carlo benchmark alone does not separate the architectures; the deterministic scenes and the gap sweep above isolate the failure mechanism instead. Neither added capacity nor pooling makes up the difference: Slot-MLP-wide, with a parameter count matched to SideNet's, completes only one run more than Slot-MLP, and Deep-set does no better than Slot-MLP.

<!-- chunk {"id": "body-0078", "role": "body", "section": "Monte Carlo Evaluation", "weight": 1.0} -->

Fig. 7 shows two seeds with the expert, SideNet-MPC and Slot-MLP on identical traffic. In each, the vehicle meets the crossing group near $x\approx$80\text{\,}\mathrm{m}$$, and what matters is which side of the lead obstacle to take before its partner closes the gap. Slot-MLP picks opposite sides in the two seeds and is wrong in both. As the gap sweep of Section 5.3 shows, the side Slot-MLP picks depends on the lead obstacle alone, so whether that side is blocked is incidental.

<!-- chunk {"id": "body-0079", "role": "body", "section": "Computation", "weight": 1.0} -->

Table 3 reports the mean computation time per control period, measured for all controllers in one session on an Intel Core Ultra 7 270K Plus (24 cores, no simultaneous multithreading). SideNet-MPC needs $18.6\text{\,}\mathrm{m}\mathrm{s}$ on a single thread, 48% less than the $35.5\text{\,}\mathrm{m}\mathrm{s}$ the expert needs with its sixteen OCPs solved in parallel on sixteen threads. Both fit inside the $200\text{\,}\mathrm{m}\mathrm{s}$ control period, but only SideNet-MPC does so without parallel hardware. The SideNet forward pass and feature construction together take about $0.5\text{\,}\mathrm{m}\mathrm{s}$, so the OCP solves account for $96$ to $98\%$ of the time of every learned controller.

<!-- chunk {"id": "body-0080", "role": "body", "section": "Conclusion", "weight": 1.5} -->

This paper presented SideNet-MPC, which replaces the exponential mode enumeration of the MM-MPC expert with a GNN proposal while keeping the expert's selection rule, so that at most two TC-CBF OCPs are solved per control period. In $100$ seed-matched Monte Carlo runs of mixed traffic, SideNet-MPC completed $90$ runs against the expert's $97$, while needing $18.6\text{\,}\mathrm{m}\mathrm{s}$ per control period on a single thread against the expert's $35.5\text{\,}\mathrm{m}\mathrm{s}$ on sixteen parallel threads. Proposers without pairwise edges deadlocked at blocked gates, and in a gap sweep only SideNet switched side in the same gap interval as the expert. Future work will extend the graph to include the guard obstacles and validate the controller on embedded hardware.
