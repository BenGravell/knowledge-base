<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Sampling-based Model Predictive Control as Sequential Monte Carlo Inference

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Sampling-based model predictive control (MPC) is treated as a family of distinct algorithms: predictive sampling, MPPI, the cross-entropy method, and their biased, colored-noise, and annealed variants all sample control sequences and reweight them by cost. We show a single Sequential Monte Carlo (SMC) inference algorithm implements them all, specified by three independent axes: the proposal, the update rule that reduces cost-weighted particles to a nominal plan, and the effective-sample-size threshold for resampling. We evaluate SMC-based planning on MuJoCo non-linear control, open-loop navigation through obstacle fields, 7-DoF motion planning, and non-prehensile push-T, in simulation and on a Franka FR3. Resampling combats particle degeneracy at long horizons. At a 28-knot horizon in our navigation domain it cut the collision rate by 30% over non-resampling baselines. Programmable proposals improve push-T success over perturbative baselines, improving from 1% to 100% in simulation and 10% to 90% on hardware.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Model Predictive Control (MPC) optimizes a sequence of actions over a finite horizon subject to a dynamics model and has seen great success in autonomous racing, humanoid navigation, and dynamic manipulation. Among MPC methods, sampling-based approaches make the trade-off between compute and trajectory quality explicit through the number of rollouts. They are also gradient-free, requiring only forward rollouts, and suit non-linear dynamics and non-convex costs, which confound gradient-based optimization. However, sampling-based methods face two related challenges as planning horizons grow: they are often based on Gaussian perturbations which cause multi-modal cost landscapes to collapse into a single mode, and their importance weights degenerate.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Both challenges trace to the sampling distribution over controls. Reinforcement learning can learn the distribution as a task-specific proposal, but requires training for every new task. Learning-free MPC instead perturbs a nominal control sequence with Gaussian noise, as in predictive sampling, MPPI, and CEM. Sampling-based MPC also updates every knot at once, which exploits temporal parallelism but ignores the sequential structure of the trajectory, and thus performance degrades as the horizon grows. We address both challenges by casting MPC as approximate posterior inference in a generative model whose likelihood is an exponentiated negative cost. This framing separates the dynamics, proposal, and cost, each of which can be learned or programmed and then combined at inference time.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Sequential Monte Carlo (SMC) suits trajectory optimization: it interleaves proposal sampling, likelihood weighting, and resampling to refine a particle approximation of the target distribution. It has been applied to reinforcement learning and planning, autonomous driving, and character animation. Its expressivity is also a challenge: how proposals, schedules, and resampling strategies interact in MPC is not well understood. Thus, we contribute: A particle decomposition of sampling-based MPC that recovers Predictive Sampling, MPPI, CEM, and their variants by ablating the proposal, update, and resampling threshold. Earlier unifications propagate a distribution parameter; we propagate a weighted particle set which adds resampling inside the horizon and admits proposals with no weighted maximum-likelihood projection.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

A study of the three axes across four domains including MuJoCo simulation, collision-free motion planning, and a push-T task both in simulation and on a real robot.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

An open-source^11^ 1 vectorized JAX implementation that lifts the particle-count limits of prior SMC planners to run in real time on a GPU and allows users to write programmable proposals.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Model Predictive Control", "weight": 1.0} -->

Let $\mathcal{X}$ be a state space and $\mathcal{U}$ a control space, neither of which need be a vector space. Model Predictive Control (MPC) is constrained by a deterministic state transition map: Let $\Theta$ be a named record type (like a typed tuple). Let $\theta\in\Theta$ be a domain parameter and let $D:=D_{\theta}$ be the domain-parameterized transition. The choice of domain parameter induces an instantaneous cost on states and controls: where $C_{t}\geq 0$ for all times $t\in[0\cdots H]$. The cost of a full sequence $[u_{0}\cdots u_{H}]=\mathbf{u}\in\mathcal{U}^{H+1}$ unfolds the parameterized transition $H$ times from an initial state $x_{0}\in\mathcal{X}$: is the sum of a terminal cost and running costs over a finite horizon.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Model Predictive Control", "weight": 1.0} -->

The optimal objective of MPC is the lowest-cost command sequence $[u^{\star}_{0}\ldots u^{\star}_{H}]=\mathbf{u}^{\star}\in\mathcal{U}^{H+1}$, *i.e.*, MPC runs in a closed-loop with a receding horizon. After computing the optimal sequence, the first action is executed and the horizon is advanced.

<!-- chunk {"id": "body-0010", "role": "body", "section": "III-A Model Predictive Control as Approximate Inference", "weight": 1.0} -->

MPC can be cast as approximate probabilistic inference with a cost function. Following, we introduce an auxiliary random variable that recasts the cost as a conditional probability. Let $\mathcal{O}\in\{0,1\}$ be the optimality indicator. The optimality likelihood is the exponentiated negative cost: The initial controls are distributed according to a prior $q(\mathbf{u}\mid x_{0};\,\theta)$, called the uncontrolled distribution. Using Bayes' rule, the target controlled distribution is proportional to the probability of a sequence under the uncontrolled prior distribution, multiplied by the exponentiated negative cost: This distribution spreads mass over many trajectories, weighting softly-optimal solutions by cost.

<!-- chunk {"id": "body-0011", "role": "body", "section": "III-A Model Predictive Control as Approximate Inference", "weight": 1.0} -->

Under a uniform path prior $q(\mathbf{u}\mid x_{0};\,\theta)=\mathbb{U}[\mathcal{U}]$, the hard MPC objective above is the maximum a-posteriori (MAP) objective of the controlled distribution: While classical MPC is recovered as the MAP of the controlled distribution, sampling-based methods such as MPPI operate on the controlled distribution directly, using posterior expectations to compute a policy. The expected controlled trajectory is where $S=S(x_{0},\mathbf{u};\theta)$. Under an uncontrolled prior, the denominator here is an intractable path integral over $\mathcal{U}^{H+1}$. This motivates a sequential factorization of the posterior.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Sequential Monte Carlo for MPC", "weight": 1.0} -->

The target controlled distribution decomposes into distributions $[\pi_{t^{\prime}}]_{t^{\prime}=0}^{H}$ approximated by particles. Let the uncontrolled prior distribution be a Markov chain consisting of two state-conditioned samplers $(q_{0},q_{t})$, called the initial control proposal and the running control proposal. For every $t^{\prime}\in[0,\dots,H]$, the exponentiated negative path cost factorizes into a product: so that the target partial controlled distributions are with the final controlled distribution at $t^{\prime}=H$ additionally weighted by the terminal cost $\exp(-C_{\mathrm{term}}(x_{H};\theta))$.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Sequential Monte Carlo for MPC", "weight": 1.0} -->

Sequential Importance Sampling with Resampling (SIS/R) is the standard practical instantiation of SMC which is a scheme for propagating a weighted particle set through a sequence of intermediate target distributions. SIS/R specifically uses an importance weighting scheme to extend and re-weight each particle, and a resampling step to compensate for the weight degeneracy SIS encounters as sequences grow longer. Our planner maintains a population of particles and extends them over the finite horizon, accumulating cost over the lifetime of each particle, and resamples when diversity, measured by the effective sample size, drops below a critical threshold $\rho\in$. SIS corresponds to $\rho=0$, while SIS/R is $\rho\in(0,1]$.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Sequential Monte Carlo for MPC", "weight": 1.0} -->

18: w̃final(i) ← w̃H(i) − Cterm(xH(i); θ) for i ∈ [K] ⊳ Terminal 19: Trace ancestors {at} to recover u(i) 20: μ ← U(u(i), w̃final(i)) ⊳ Update (Table I) 21: Execute μ0; shift horizon Algorithm 1 Sequential Importance Sampling-Resampling Alg. 1 summarizes the complete SIS/R procedure. Fig. 2 shows the extension and adaptive pruning it performs, one knot at a time, on a regular obstacle grid. In practice, the running cost $C$ in the Propose step is accumulated by numerically integrating over sub-steps within each interval: the proposal $q$ emits a new knot, and the dynamics $D_{\theta}$ are evaluated over the resulting interpolated trajectory segment.

<!-- chunk {"id": "body-0015", "role": "body", "section": "IV-A A Unifying Decomposition", "weight": 1.0} -->

Our control task is abstractly captured by two variables: the domain $\theta\in\Theta$, a record type aggregating all data held constant during a single planning window, and the dynamics $D_{\theta}:\mathcal{X}\times\mathcal{U}\to\mathcal{X}$, the deterministic, parametric model of how actions affect states. Given a task, SMC forms a sampling-based MPC algorithm from three independent, typed axes.

<!-- chunk {"id": "body-0016", "role": "body", "section": "IV-A A Unifying Decomposition", "weight": 1.0} -->

Proposal $q:\mathcal{X}\times\Theta\to\Delta(\mathcal{U}^{H+1})$: the Markov chain from which candidate action sequences are generated. $\Delta(\mathcal{U}^{H+1})$ denotes distributions over $\mathcal{U}^{H+1}$.

<!-- chunk {"id": "body-0017", "role": "body", "section": "IV-A A Unifying Decomposition", "weight": 1.0} -->

Resampling threshold $\rho\in$: the effective-sample-size fraction below which we resample the self-normalized ensemble weights (SIS *vs.* SIS/R).

<!-- chunk {"id": "body-0018", "role": "body", "section": "IV-A A Unifying Decomposition", "weight": 1.0} -->

Update rule $U:(\mathcal{U}^{H+1}\times\mathbb{R})^{K}\to\mathcal{U}^{H+1}$: reduces the $K$ cost-weighted samples to the nominal plan $\mu$.

<!-- chunk {"id": "body-0019", "role": "body", "section": "IV-A A Unifying Decomposition", "weight": 1.0} -->

Several well-known MPC algorithms fundamentally compute the exact same weights as the Sequential Importance Sampling (SIS) algorithm. We summarize this connection in Table I.

<!-- chunk {"id": "body-0020", "role": "body", "section": "IV-A A Unifying Decomposition", "weight": 1.0} -->

Given the reconstructed candidate action sequences $\mathbf{u}^{(i)}$ and their normalized cost weights $\tilde{w}^{(i)}$, the update rule returns a nominal plan: We allow $\mu$ to be a sub-component of $\theta$, as it is held constant over the finite horizon. After planning, the first control $\mu_{0}$ of the nominal plan is executed on the plant and the horizon is shifted forward by $\delta t$, determined as part of the dynamics.

<!-- chunk {"id": "body-0021", "role": "body", "section": "IV-A1 Recovering MPC Baselines", "weight": 1.0} -->

A common proposal in this setting is to sample Gaussian perturbations around the current nominal plan, assuming that the control at each step in time is an independent vector in $\mathbb{R}^{n_{u}}$: Under the perturbation proposal and when $\rho=0$, the outer closed-loop update rules correspond exactly to the update equations of several common MPC algorithms. Setting $\mu$ to the trajectory with highest weight gives $U_{\mathrm{MAP}}$, which recovers Predictive Sampling (PS): To distinguish it from its Gaussian counterpart, when PS comes with a programmable proposal, we refer to it as Biased-PS. The weights may be tempered, $\tilde{w}^{(i)}\propto\exp(-S^{(i)}/\lambda)$. Temperature $\lambda$ rescales the cost-likelihood and is absorbed into $C(\cdot;\theta)$; our SMC target fixes $\lambda=1$, while MPPI's $\lambda$ is a free hyperparameter tuned per task.

<!-- chunk {"id": "body-0022", "role": "body", "section": "IV-A1 Recovering MPC Baselines", "weight": 1.0} -->

CEM has no temperature: it ranks its elite set, so it is invariant to monotone rescaling of cost. The expected trajectory under the cost-weighted distribution gives $U_{\mathrm{mean}}$, which recovers MPPI: Retaining the $U_{\mathrm{mean}}$ update but replacing the perturbation proposal with a custom proposal $q_{\mathrm{custom}}$ that biases samples toward an ancillary controller yields Biased-MPPI, illustrating that the proposal and update axes vary independently.

<!-- chunk {"id": "body-0023", "role": "body", "section": "IV-A1 Recovering MPC Baselines", "weight": 1.0} -->

If $\mu$ is set to the unweighted mean, and $\sigma$ to the unweighted standard deviation of an elite subset $\mathcal{E}=\{i\mid\mathrm{rank}(\tilde{w}^{(i)})\leq K_{e}\}$ for elite count $K_{e}\leq K$, the resulting $U_{\mathrm{elite}}$ recovers the Cross-Entropy Method (CEM): Likewise, retaining the elite update while replacing the perturbation proposal yields iCEM under temporally-correlated colored noise $q_{\mathrm{colored}}$, and Biased-CEM under $q_{\mathrm{custom}}$ (no published counterpart; we evaluate it so that both updates are measured under both proposals).

<!-- chunk {"id": "body-0024", "role": "body", "section": "IV-A1 Recovering MPC Baselines", "weight": 1.0} -->

DIAL-MPC is distinct from the previous methods. Its update is MPPI's with an adaptive temperature, $(\lambda=\tau\cdot\mathrm{std}_{i}(S^{(i)}))$, and an annealing schedule that shrinks the proposal noise across levels. Each call of the annealer sequentially unrolls the sampler $N$ times per replan, each level drawing a fresh batch of $K$ rollouts across a horizon of $H$ knots. By default, SMC does not use an annealing schedule ($N=1$) for a total of $H\times K$ steps. We include it for comparison in our MuJoCo tests and Push-T experiments.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-A1 Recovering MPC Baselines", "weight": 1.0} -->

In summary, the $U_{\mathrm{mean}}$ and $U_{\mathrm{elite}}$ updates average across many particles, whereas $U_{\mathrm{MAP}}$ selects the single highest-weight trajectory and $U_{\mathrm{sample}}$ takes a random sample. With DIAL-MPC as the exception, Alg. 1 recovers each baseline using a single SIS/R procedure and modulating three axes. In our experiments, we identify a method either by its string name, or equivalently its update rule and whether it resamples or not.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Experiments", "weight": 1.0} -->

Three experiment families explore the effect of varying two axes of Table I, *i.e.*, the resampling threshold (SIS *vs.* SIS/R) and the proposal (non-Gaussian mixtures *vs.* Gaussian baselines): kinematic bicycle navigation among obstacles, 7-DoF motion planning in the MotionBenchMaker (MBM) suite, and non-prehensile push-T among obstacles, simulated and on a real FR3. We compare MPPI, Biased-MPPI, CEM, PS, and DIAL-MPC baselines with our own implementations. As a regression test against Hydrax and DIAL-MPC implementations, we validate against four non-linear control tasks in MuJoCo MJX, shown in Table II. Our implementation converges to good solutions over short horizons.

<!-- chunk {"id": "body-0027", "role": "body", "section": "V-A 2D Kinematic Bicycle", "weight": 1.0} -->

Our first experiment was a 2D driving task, in which a kinematic bicycle agent must navigate through an AABB obstacle field. We generated 128 maps at each of five horizons ($H\in\{5,8,12,18,28\}$ knots) and scaled the arena with the horizon so that the problem difficulty effectively grows with the plan length. In the method we only vary the resampling threshold $\rho$ (SIS *vs.* SIS/R), and study its effect on planning in a 2D driving task. Each method receives a finite budget of $K=1024$ particles and exactly 20 refinement iterations over $H$ knots. The plan for these experiments was constructed without changing the planning window; the goal is to study the planning algorithm without the effect of closed-loop replanning.

<!-- chunk {"id": "body-0028", "role": "body", "section": "V-A 2D Kinematic Bicycle", "weight": 1.0} -->

At the shortest horizon the different algorithms we tested are close. As the horizon grows, SIS/R gains a clear advantage over SIS. At 5 knots resampling takes the MAP update from a $0.12$ collision rate to $0.03$. At 28 knots the same collision rate went from $0.95$ to $0.66$, and drops the median distance-to-goal from $8.6$ to $2.2$. Resampling prunes particles that would collide early, reallocating mass onto viable sequences. Fig. 3 (right) shows how without resampling the population scatters across the arena; despite the cost-weighting, non-resampling updates yielded collision-prone paths. The elite update is instructive. Non-resampling CEM drove most directly to the long-horizon (28 knot) goal, achieving the lowest goal distance of $1.3$, but without resampling (SIS), it collides in 98% of maps.

<!-- chunk {"id": "body-0029", "role": "body", "section": "V-B 7-DoF Motion Planning", "weight": 1.0} -->

Our second experiment is a 7-DoF motion planning task in which the Franka Research 3 (FR3) must plan a collision-free motion from a start configuration to the goal. We evaluate on the MotionBenchMaker (MBM) benchmark suite, across seven distinct scene types with 100 start--goal problems each; a problem is solved if the executed plan is collision-free and $\lVert q_{H}-q_{\mathrm{goal}}\rVert_{2}<0.5$ radians. Plans are five knots in length, and each method was given $K=1000$ particles and 1 refinement iteration. The programmable proposal here is a uniform three-way mixture over the goal configuration itself, a local Gaussian step with stdev $\sigma$, and a uniform draw from the joint limits. Averaged over seven datasets the programmable proposal increases success to 78--86% (over Gaussian proposal baselines at 13--36%). Resampling further increases success rate by 4 to 7 percentage points over the programmable proposal alone.

<!-- chunk {"id": "body-0030", "role": "body", "section": "V-C Closed-Loop Manipulation: Push-T in Simulation", "weight": 1.0} -->

1: waypoint u ∈ ℝ2; T position pT, orbit center cT 3: if b < α1 then ⊳ drive at the block 5: else if b < α1 + α2 then ⊳ reposition around the block 7: else⊳ local exploration 10: $s\leftarrow\textsc{Project}(s,\ \mathcal{R})$ ⊳ nearest IK-reachable cell Algorithm 2 Non-prehensile Pushing Proposal Program. Mixture weights (α1, α2, α3) = (0.4, 0.2, 0.4); steps toward the block are clipped to δ = 5cm; orbit radius r is fit to the object dimensions (0.8× the width of the cap of the T). pT is the block’s tracked position and cT the orbit center. clipδ(v) = v min (‖v‖, δ)/‖v‖. Line 10 applies on hardware only.

<!-- chunk {"id": "body-0031", "role": "body", "section": "V-C Closed-Loop Manipulation: Push-T in Simulation", "weight": 1.0} -->

Push-T is a standard non-prehensile manipulation benchmark popularized by implicit behavioral cloning and diffusion policy, in which an impedance-controlled circular robot must push a T to a goal configuration. In order to highlight the effect of having a programmable proposal, we consider a more difficult variant, where the T must be navigated around randomly sampled AABB obstacles. For our trials, we consider it a success if the block comes within $5$ cm Euclidean distance and $0.2$ rad of the goal pose.

<!-- chunk {"id": "body-0032", "role": "body", "section": "V-C Closed-Loop Manipulation: Push-T in Simulation", "weight": 1.0} -->

The SMC proposal is the three-branch mixture of Alg. 2: a step toward the T block, an orbital branch that repositions the end-effector around it, and a local random walk. Each method was tuned using Optuna on a disjoint set of problems. We tuned the sampling-noise width $\sigma$ for every method; the rest of the tuning space is determined by the hyperparameters used by each update rule $U$; we tune temperature $\lambda$ for the MPPI variants, elite count and covariance floor for the CEM variants, and the annealing parameters for DIAL-MPC. The mixture probabilities $\alpha_{1}$, $\alpha_{2}$, $\alpha_{3}\in$ in our programmable proposal are held fixed. We run two experimental sweeps.

<!-- chunk {"id": "body-0033", "role": "body", "section": "V-C Closed-Loop Manipulation: Push-T in Simulation", "weight": 1.0} -->

Varying Problem Difficulty. We hold particle count fixed at $K=256$ and generate arenas with varying number of obstacles ({0, 1, 2, 4, 7}), which lets us explore the effect of the proposal as problem difficulty increases. Every method solves a majority of arenas when there are no obstacles, but the Gaussian group (PS 72%, MPPI 79%, CEM 88%, DIAL-MPC 55%) already trails programmable proposals which achieve 100%. The Gaussian-proposal group totally collapses as obstacles are added: at seven obstacles, PS, CEM, and DIAL-MPC are all near zero. Plans remain consistently better under the programmable proposal: Biased-PS at 100%, Biased-MPPI at 97%, and Biased-CEM at 92%. At this difficulty, the proposal is the dominant factor influencing success, raising the resulting success rate by 90% across the board, while the update rule is negligible.

<!-- chunk {"id": "body-0034", "role": "body", "section": "V-C Closed-Loop Manipulation: Push-T in Simulation", "weight": 1.0} -->

Varying Particle Budget. We hold the arena size fixed with one obstacle, and vary the particle budget $K$ in {1, 16, 128, 512, 2048}. The group with the programmable proposal reaches 96% (Biased-PS) and 91% (Biased-CEM), with 16 particles. The best baseline method achieves a lower success rate of 81% (PS), with 2048 particles. The programmable proposal in this experiment not only improves success rate, it does so with two orders of magnitude fewer particles.

<!-- chunk {"id": "body-0035", "role": "body", "section": "V-D Closed-Loop Manipulation: Push-T on Hardware", "weight": 1.0} -->

This final experiment evaluates the performance of Alg. 2 on a real-world robot. We reused the proposal from the simulated push-T task on the FR3, with only a single addition: the planar end-effector waypoints must be reachable by inverse kinematics (IK). At startup we memoize IK solutions using the GeoFIK solver over a $128\times 128$ grid of the workspace, for $(x,y)$ translations at a fixed height of $6$ cm with the end-effector pointing down. Cells admitting a solution within the workspace bounds ($r\geq 0.29$ m, $|y|\leq 0.78$ m) form the reachable set $\mathcal{R}\subset\mathbb{R}^{2}$, which is a partial annulus centered in front of the robot.

<!-- chunk {"id": "body-0036", "role": "body", "section": "V-D Closed-Loop Manipulation: Push-T on Hardware", "weight": 1.0} -->

Both the programmable and the Gaussian proposals sample waypoints $s\in\mathbb{R}^{2}$ and then apply $\textsc{Project}(s,\mathcal{R})$, which snaps $s$ to the nearest cell of $\mathcal{R}$. The dynamics function indexes into the memoized IK joint configuration, and takes a step toward the desired configuration using MuJoCo's PD solver. The running cost function for the real task contains one additional term: the arm's reachable set is an annulus, so we add a radial penalty $w_{a}(\lVert\mathbf{p}_{T}\rVert-r_{a})^{2}$ on the block's distance from the annulus midpoint $r_{a}=0.549$ m, incentivizing the object to be closer to the center of the reachable region.

<!-- chunk {"id": "body-0037", "role": "body", "section": "V-D Closed-Loop Manipulation: Push-T on Hardware", "weight": 1.0} -->

State estimation uses an OptiTrack motion capture system and the T-block geometry is loaded from CAD; Fig. 1 shows the setup. The goal is reached if the T-block's pose comes within 5cm Euclidean distance and $20^{\circ}$ of the goal pose in under 90 seconds. We evaluate each method across 20 identical (start, goal) trial pairs, generated deterministically from a fixed seed. For reproducibility, we matched the specified start pose for each method to within 3.5mm on average.

<!-- chunk {"id": "body-0038", "role": "body", "section": "V-D Closed-Loop Manipulation: Push-T on Hardware", "weight": 1.0} -->

Biased-PS with the proposal program Alg. 2 achieves 90% success rate, while the Gaussian baselines make little progress: PS, MPPI, and DIAL-MPC each reach 10% and CEM 15%. Biased-MPPI, which shares a proposal but applies the MPPI update, reaches 75%.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Discussion", "weight": 1.5} -->

The current work has a few limitations. The set of proposals that we explore is relatively small; future work on scheduling, learning proposals, or amortized neural inference may offer better coverage of the posterior. Our state estimation relies on an accurate motion capture system and fast replanning. Furthermore, we assume access to a relatively accurate dynamics model with known features such as the tabletop dimensions and T shape modeled directly from known 3D geometries. MuJoCo's contact model occasionally shows large instabilities and overall has a poor representation of real-world sliding and torsional friction effects. Nevertheless, replanning is what makes MPC robust to residual simulator error. We consider planning with state uncertainty rather than around it to be an important extension.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Discussion", "weight": 1.5} -->

One significant empirical finding: in Push-T with one obstacle, resampling *hurts* for 16 particles. SIS/R reaches 64% against SIS's 96%, showing that resampling is not universally advantageous for planning. Careful tempering schedules may maintain better particle diversity in the more challenging cost landscapes presented by contact-rich tasks.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Discussion", "weight": 1.5} -->

Further study of SMC for plan inference in C-space environments, including formalization of its properties under different cost models, could be a valuable refinement of this work. Our SMC decomposition takes one step toward explaining and improving sampling-based MPC stacks with concepts from algorithmic inference. Through our ablation experiments, we find that it's not the update rule, but rather the programmable proposal and resampling that make the biggest difference for MPC.
