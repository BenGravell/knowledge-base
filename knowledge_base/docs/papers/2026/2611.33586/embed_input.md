<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

DFLAT: Model-based Diffusion on Differentially Flat Spaces for Long-Horizon Trajectory Optimization

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Long-horizon diffusion-based planning for kinodynamically constrained systems requires both scalability and feasibility, yet existing diffusion planners typically sacrifice one for the other. We present DFLAT, a diffusion-based planning algorithm that operates directly on a differentially flat trajectory representation. Instead of diffusing over time-discretized controls, DFLAT denoises a compact set of Hermite curve parameters in the flat-output space, consisting of intermediate waypoints together with the endpoint tangents of each segment. Every denoised sample maps to a dynamically consistent trajectory, so feasibility holds by construction rather than being restored afterward. Experiments on challenging tractor-trailer planning benchmarks show that DFLAT matches or exceeds the success rates of existing baselines at consistently lower planning times, particularly on long-horizon problems requiring multiple forward-reverse maneuvers. In cases where kinodynamic RRT requires over 100 seconds, DFLAT plans in subsecond time, enabling practical deployment.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Planning motions that are both collision-free and dynamically feasible is a long-standing challenge in robotics, particularly for nonholonomic systems operating over long horizons. Recent advances in generative modeling, including diffusion models and flow matching, have introduced powerful new approaches to robot policy learning and motion planning. Diffusion-based planners, in particular, have demonstrated strong performance across a broad range of robotic planning tasks.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

These results are harder to sustain once the dynamics are constrained and the horizon is long. Every candidate trajectory must remain dynamically consistent, yet the sample budget must not grow with the horizon, and existing representations trade one against the other. One route to feasibility is to diffuse over the control sequence rather than the state trajectory: samples are drawn from a distribution favoring low-cost controls and rolled forward through the known dynamics, so the resulting trajectories are dynamically feasible by construction. This representation scales poorly with the horizon: low-cost controls occupy a shrinking fraction of the sample space, so the sample budget must grow accordingly. An alternative is to diffuse over the trajectory directly, which avoids this conditioning problem, as obstacle and goal constraints act on the sampled variables themselves rather than through a long composition of dynamics steps. The resulting trajectory is no longer the rollout of any admissible control and is therefore not necessarily dynamically feasible, requiring projection or post-hoc refinement to recover a trackable solution. To the best of our knowledge, no existing diffusion-based planner is both feasible by construction and efficient as the horizon grows for such systems.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

We resolve this tension through the choice of trajectory representation. A particular class of systems, called differentially flat, admits a set of outputs from which the states and inputs can be recovered. In the flat-output space, a sufficiently smooth curve is therefore already a valid state and input trajectory, so feasibility follows from the representation rather than being restored after the fact. Our method diffuses over a compact parametrization of such a curve: a sequence of waypoints together with the in-segment parameters that join them into a smooth path. Because these parameters describe segments rather than time steps, the design space scales with the number of segments and the structure of the maneuver, not with the resolution of the discretization, and stays small as the horizon grows. Our method thus retains the dynamic consistency of control-sequence diffusion without the large sample budget it requires.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: Overview of DFLAT. Given a long-horizon planning task requiring multiple forward and reverse motions (bottom), Coarse Waypoint Planning (CWP) produces a coarse waypoint prior in flat-output space. At each reverse diffusion step i = N, …, 1, candidates are drawn by perturbing the waypoint poses and the segment-local Hermite parameters, lifted through the inverse flatness map into dynamically consistent trajectories, and scored under the planning cost. The score-weighted mean seeds the next step, refining the coarse prior into a low-cost trajectory for the downstream tracking controller.

<!-- chunk {"id": "body-0007", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

Model-based diffusion (MBD) uses the dynamics model to compute a training-free score function for trajectory optimization, and Safe Model Predictive Diffusion (Safe MPD) combines this with shielded rollouts to guarantee safety throughout sampling process. Barrier-rate guided MPPI embeds barrier constraints into the sampling distribution for tractor--trailer maneuvers in narrow spaces. These methods achieve kinodynamic feasibility by construction, but they operate on representations whose dimension grows with the planning horizon, causing sample efficiency to degrade on long-horizon problems. Recent work has also explored more compact parameterizations for diffusion planning. Guided Polynomial Diffusion (GPD) performs diffusion directly over Bernstein polynomial trajectory coefficients, and sparse control points with spline interpolation have been used to obtain smooth control trajectories from few samples in MPPI. Hierarchical diffusion methods instead plan over temporally abstracted sub-goals, and coupled hierarchical diffusion tightens the interaction between the two levels for long-horizon tasks. Although these approaches improve horizon scalability, the sampled coefficients and sub-goals need not correspond to admissible motions. Feasibility is instead recovered afterward, for instance by filtering out samples that violate the constraints, or by projecting the sampled variables onto the constraint set.

<!-- chunk {"id": "body-0008", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

A representative instance related to our work diffuses over control points rather than over the trajectory itself, and recovers dynamic feasibility with a quadratic program, which is convex only when the relevant bounds are affine in the sampled variables and does not extend to nonholonomic models.

<!-- chunk {"id": "body-0009", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

A different way to obtain feasibility is through the choice of coordinates. Differential flatness provides a change of variables under which trajectories in the flat-output space map back to recoverable state-input trajectories. Beyond recoverability, flatness provides a compact trajectory representation that has been widely exploited for motion planning and trajectory generation. Existing planners operating directly in the flat-output space are largely sampling-based. Flat-RRT\* precomputes motion primitives to expand the search tree in the flat-output space, but planning performance depends strongly on the primitive library, with finer discretizations increasing both memory requirements and computation time. The same dependence appears in DE-AGT, which pairs a precomputed primitive library with a learned cost-to-go heuristic for tractor--trailer parking. More recently, connects sampled states with closed-form segments, at the cost of restricting the objective to costs quadratic in the control. All of these operate by search. We instead pose planning in the flat-output space as diffusion based trajectory optimization, which places no restriction on the cost and requires no primitive library.

<!-- chunk {"id": "body-0010", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

In this paper, we propose DFLAT, a diffusion-based trajectory optimization algorithm for long-horizon kinodynamic planning. The main contributions of this work are: We formulate model-based diffusion directly in the differentially flat output space, shifting the optimization problem from time-discretized control sequences to a low-dimensional trajectory parameterization.

<!-- chunk {"id": "body-0011", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

We introduce a segmented Hermite representation that guarantees every denoised sample corresponds to a dynamically consistent trajectory.

<!-- chunk {"id": "body-0012", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

We validate DFLAT on long-horizon tractor--trailer planning, where it solves every benchmark instance orders of magnitude faster than baselines, reaching subsecond latency on short parking scenarios.

<!-- chunk {"id": "body-0013", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

We release a benchmark library of long-horizon tractor--trailer planning problems together with our implementation.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-A Problem Formulation", "weight": 1.0} -->

Let $\mathcal{M}\subset\mathbb{R}^{d}$ denote a known map of the environment. Consider a continuous-time system with state $\bm{x}(t)\in\mathcal{X}\subset\mathbb{R}^{n}$, control $\bm{u}(t)\in\mathcal{U}\subset\mathbb{R}^{m}$, and variable final time $T$. Let $\tau_{\bm{x}}:=\bm{x}(\cdot),\ \tau_{\bm{u}}:=\bm{u}(\cdot)$ denote the state and control trajectories over $[0,T]$, and let $Y:=(\tau_{x},\tau_{u})$ denote the full trajectory.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-A Problem Formulation", "weight": 1.0} -->

We consider the following trajectory optimization problem: given a start state $\bm{x}_{\text{init}}$ and goal state $\bm{x}_{\text{goal}}$, where $J$ is the cost relevant to task, and $g:\mathcal{X}\to\mathbb{R}$ represents the constraint function induced by the map $\mathcal{M}$ together with any additional dynamical constraints.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-B Model-based Diffusion", "weight": 1.0} -->

Model-based diffusion formulates trajectory optimization as sampling from a distribution that assigns higher probability to lower-cost trajectories. Given the trajectory cost $J(Y)$, define where $\lambda$ is a temperature parameter, so that smaller values of $\lambda$ concentrate the distribution around lower-cost trajectories. Diffusion models sample from this distribution by starting from noise and iteratively denoising. Let $\{\beta_{i}\}_{i=1}^{M}\subset$ be an increasing noise schedule, with $\alpha_{i}:=1-\beta_{i}$ and $\overline{\alpha}_{i}:=\prod_{k=1}^{i}\alpha_{k}$, so that $\overline{\alpha}_{i}$ decreases from near one to near zero.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-B Model-based Diffusion", "weight": 1.0} -->

The forward noising process satisfies The reverse process initializes $Y^{(M)}\sim\mathcal{N}(0,I)$ and updates the trajectory by Unlike learned diffusion models, model-based diffusion updates the trajectory by Monte Carlo score ascent on $\nabla_{Y^{(i)}}\log p_{i}(Y^{(i)})$, using sampled trajectories and the known objective. At step $i$, draw $K$ candidate trajectories The schedule therefore sets the sampling radius, which shrinks as $i$ decreases. These samples are combined through the cost-weighted average Then, the score function at step $i$ is approximated as This yields a training-free score estimate that requires only evaluating the cost on sampled candidates.

<!-- chunk {"id": "body-0018", "role": "body", "section": "II-C Differential Flatness", "weight": 1.0} -->

Trajectory generation for a nonholonomic system normally means choosing a control sequence and rolling the dynamics forward to obtain the resulting states. For a particular class of systems, known as differentially flat, this is unnecessary. The state and input can be recovered algebraically from a set of flat-outputs and finitely many of their derivatives, without integrating the dynamics.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Remark 1", "weight": 1.0} -->

For the car with $n$ trailers, the flat-output is the planar position of the last trailer's axle midpoint, a vector with $m=2$ components, and the flat-output derivatives associated with a waypoint pose follow in closed form from the Frenet-frame relations.

<!-- chunk {"id": "body-0020", "role": "body", "section": "II-D Hermite Path Generation", "weight": 1.0} -->

After choosing the flat-output $\bm{z}$, trajectory generation reduces to constructing a sufficiently smooth curve in the flat-output space. We represent this curve as a sequence of Hermite polynomial segments connecting flat-output waypoints, where each segment prescribes derivatives through order $q$ at its two endpoints. Adjacent segments agree through order $r$, the highest order entering the state recovery map $\Phi$, with $q>r$.

<!-- chunk {"id": "body-0021", "role": "body", "section": "II-D Hermite Path Generation", "weight": 1.0} -->

At each waypoint $w$ we store the flat-output together with its derivatives up to order $r$, and share this tuple between the two segments meeting at $w$. Since the state recovery map $\Phi$ depends only on derivatives through order $r$, this keeps the recovered state trajectory consistent across segments.

<!-- chunk {"id": "body-0022", "role": "body", "section": "II-D Hermite Path Generation", "weight": 1.0} -->

Derivatives of order $r+1,\ldots,q$ are set independently by each segment and need not agree at the junction. These higher-order values do not enter $\Phi$ and therefore act as free design variables that shape the segment without affecting the continuity of the recovered state at junctions.

<!-- chunk {"id": "body-0023", "role": "body", "section": "II-D Hermite Path Generation", "weight": 1.0} -->

Each segment is parameterized by a normalized time $\sigma\in$, with $\sigma=0$ at its start waypoint and $\sigma=1$ at its end waypoint, independent of the segment's duration in real time. This lets every segment use the same fixed set of basis polynomials. For a segment connecting two adjacent waypoints $\bm{z}_{w}$ and $\bm{z}_{w+1}$, the Hermite curve is where $h_{p},g_{p}$ are the degree-$(2q+1)$ Hermite basis polynomials associated with the $p$-th derivative at the left and right endpoint, and the derivatives $\bm{z}_{w}^{(p)}$ are taken with respect to $\sigma$. By construction, so adjacent segments share the tuple $\mathcal{Z}_{w}$ at every junction.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Remark 2", "weight": 1.0} -->

With $m$ flat-output components, $W$ waypoints, and $S=W-1$ segments, the design vector holds $m(r+1)$ values per waypoint and $2m(q-r)$ per segment, for a total dimension of $mW(r+1)+2mS(q-r)$. This dimension depends on $W$ and $q$ alone and stays compact as the horizon grows.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Remark 2", "weight": 1.0} -->

Fig. 2: Trajectory refinement during DFLAT denoising on a parking-lot scenario from the Long benchmark, shown at three stages from the coarse initialization (i = N) to the final solution (i = 1). Red segments are forward maneuvers, blue reverse, and purple markers the waypoints. Refining the waypoints and Hermite parameters yields a smoother, lower-cost maneuver while remaining dynamically consistent.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Diffusion on the Differentially Flat Space", "weight": 1.0} -->

To exploit this compact representation, we formulate planning as a single model-based diffusion process in the flat-output space, rather than diffusing directly over $Y=(\tau_{x},\tau_{u})$. We target parking and maneuvering tasks for nonholonomic articulated vehicles in cluttered environments, where reaching the goal through non-convex free space may require several changes of driving direction. A single smooth curve cannot express such a maneuver, so we represent the flat-output by Hermite segments joined at sparsely placed waypoints. The following proposition establishes that the concatenated trajectory remains a solution of the dynamics, provided adjacent flat-output space segments agree through order $r$.

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-A Dynamical Systems", "weight": 1.0} -->

We evaluate DFLAT on a tractor-trailer (TT) system, whose kinematic model has state $\bm{x}=[p^{x},p^{y},\theta^{1},\theta^{2}]^{\top}$, where $(p^{x},p^{y})$ is the tractor position and $\theta^{1},\theta^{2}$ are the tractor and trailer heading angles, and control input $\bm{u}=[v,\delta]^{\top}$ (longitudinal velocity and steering angle): Fig. 3: Acceleration-controlled tractor–trailer model (Accel-TT) used in the experiments, with acceleration a and steering rate ω as control inputs. where $\ell_{1},\ell_{2}$ are the tractor wheelbase and trailer length. We assume an on-axle hitch throughout, following; off-axle configurations are outside the scope of this paper.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-A Dynamical Systems", "weight": 1.0} -->

We additionally evaluate an acceleration-controlled variant (Accel-TT), which augments the state with velocity and steering angle, $\bm{x}_{\text{acc}}=[p^{x},p^{y},\theta^{1},\theta^{2},v,\delta]^{\top}$, and takes $\bm{u}_{\text{acc}}=[a,\omega]^{\top}$ as input, adding $\dot{v}=a,\quad\dot{\delta}=\omega.$ TABLE I: Performance comparison across difficulty levels and dynamics models. For each level, cases were aggregated across the constituent maps. Time is computed over solved runs only.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B Reference Lifting and Tracking", "weight": 1.0} -->

Each sampled design induces a piecewise flat-output curve that recovers, through the flatness maps, a geometric path through the pose space $(p^{x},p^{y},\theta^{1},\theta^{2})$. This path specifies the route geometry but not its timing. Long-horizon maneuvers require the vehicle to stop and reverse. At such a reversal the flat-output curve forms a cusp, where the speed passes through zero and the direction of travel flips. Since the headings are recovered from the direction of travel along the curve, they are determined only where that direction is well defined, which excludes the cusp itself. We therefore split the path at the reversals into same-direction runs. Within a run the direction of travel never changes, so the lift is well posed, and the speed profile is the fastest traversal that respects the velocity, acceleration, and steering-rate limits.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-B Reference Lifting and Tracking", "weight": 1.0} -->

For TT, the resulting speed and steering are directly the control input $\bm{u}$, whereas for Accel-TT they become components of the state $\bm{x}_{\mathrm{acc}}$ and the inputs are their rates $a=\dot{v}$ and $\omega=\dot{\delta}$. In both cases, the velocity and rate bounds are satisfied by construction. A downstream controller tracks this trajectory during execution, as tractor--trailer systems are strongly unstable under reverse motion.

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-C Experimental Setup", "weight": 1.0} -->

We evaluate DFLAT on a benchmark suite of nine parking and navigation maps grouped into three difficulty levels: *Short*, *Moderate*, and *Long* (Fig. 3). *Short* scenarios have relatively open workspaces and brief maneuver sequences. *Moderate* scenarios require tighter maneuvers and, in some cases, globally coordinated ones such as U-turns and gate traversals. *Long* scenarios involve large-scale or densely cluttered environments that demand long-horizon planning with multiple direction changes. All experiments are run on a single NVIDIA RTX 5090 GPU.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-C Experimental Setup", "weight": 1.0} -->

Each difficulty level contains three scenario families, with 20 randomized instances per family. Randomization is over the initial pose and, where the map permits, the goal pose. Average trajectory length increases from roughly 20 m in *Short* scenarios to 150 m in *Long* ones, and the number of reversals per instance ranges from 1 to 7. The three groups therefore correspond to progressively longer planning horizons and increasing maneuver complexity.

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-C Experimental Setup", "weight": 1.0} -->

DFLAT optimizes the objective evaluated on the trajectory recovered from the flat-output trajectory. Here $J_{\mathrm{path}}$ is the traversed path length and $J_{\mathrm{goal}}$ the terminal pose error, with heading differences wrapped to $[-\pi,\pi]$. The hitch angle is the relative orientation between tractor and trailer, $\psi_{t}:=\theta_{1,t}-\theta_{2,t}$ and the trailer jackknifes when $|\psi_{t}|>\theta_{\max}$. The term $J_{\mathrm{kin}}$ penalizes violation of the steering and hitch angle limits, while $J_{\mathrm{reg}}=\sum_{t}\delta_{t}^{2}+\psi_{t}^{2}$ penalizes large steering and hitch angles, favoring gentler maneuvers.

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-C Experimental Setup", "weight": 1.0} -->

Let $\mathcal{R}_{\mathrm{tr}}(\bm{x})$ and $\mathcal{R}_{\mathrm{tl}}(\bm{x})$ denote the tractor and trailer footprints at state $\bm{x}$, and let $\bm{o}_{j}$ and $R_{j}$ denote the center and radius of obstacle $j$. Collisions are penalized by All DFLAT experiments use sixth-order Hermite segments ($q=6$), a 30-step diffusion process, 192 samples per denoising step, and temperature $\lambda=0.1$. The same hyperparameters are used across all maps and both dynamical systems, with no environment-specific tuning. Any missing parameters will be included with the code release.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-C Experimental Setup", "weight": 1.0} -->

A trial is successful if the tractor-trailer is fully contained in the goal region $\mathcal{G}$ at the end of the executed trajectory (see Fig. 3), and the trajectory is free of collision, jackknifing, and steering violation within the planning budget, with thresholds $\delta_{\max}=60^{\circ}$ and $\theta_{\max}=60^{\circ}$. The shooting-based methods, MPPI and Safe MPD, roll out control sequences rather than optimizing over the terminal pose, so we relax their goal condition to the tractor state lying inside $\mathcal{G}$. This favors the baselines, as DFLAT is evaluated under a stricter, full-containment condition.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-C Experimental Setup", "weight": 1.0} -->

Fig. 4: Sample trajectories from DFLAT. Green slots mark the start pose, orange slots mark the goal. Red segments are forward maneuvers, blue segments are reverse maneuvers, and purple markers are the waypoints. Left: nine benchmark environments of increasing planning horizon. Top: short (T, Court, Island). Middle: medium, requiring a reversal or a tight passage (U-Turn, Compound Gate, Pinch Point). Bottom: long (Shopping Mall, Parking Lot, Zig-Zag). DFLAT produces a collision-free trajectory respecting the dynamic limits in every case, at low latency. Right: DFLAT Playground, an interactive web-based demo in which all maps can be tried with different start and goal poses and custom obstacle placement, with DFLAT replanning in the browser.33 3

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-D Main Benchmark Results", "weight": 1.0} -->

We compare DFLAT against three planners for kinodynamic trajectory generation. Kinodynamic RRT serves as a feasibility reference rather than a competing planner, MPPI a standard shooting based method that rolls out perturbed control sequences and combines them by exponential cost weighting, and Safe Model Predictive Diffusion (Safe MPD) is a recent diffusion planner that uses shielded rollouts to keep sampled trajectories collision-free, evaluated on tractor-trailer systems.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-D Main Benchmark Results", "weight": 1.0} -->

Table I summarizes the results across all difficulty levels and both dynamics models. Safe MPD is evaluated with a planning horizon of 100 steps, 20,000 samples per denoising step, and a 120-step denoising process; MPPI uses the same horizon and sample count over 120 iterations. Since these shooting-based planners are sensitive to hyperparameters, we tuned them with Optuna, using a single setting across all maps. Among the baselines, Kinodynamic RRT solves every instance, but at substantially higher computation time. Its planning time is heavy-tailed, with some runs taking far longer than others; we report the standard deviation for consistency with the other methods. DFLAT achieves the highest overall success rate, reaching 100% on all TT and Accel-TT benchmarks, and plans faster than MPPI and Safe MPD on every benchmark. Safe MPD reaches 98% success on *Short* scenarios with TT but drops to 69% under Accel-TT, while MPPI holds 83--87% across both.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-D Main Benchmark Results", "weight": 1.0} -->

Both methods degrade on *Moderate* scenarios, falling as low as 33.3%, and fail almost entirely on *Long* instances, where the best success rate is 8.3%. Their failure modes differ: Safe MPD mostly avoids constraint violations but is often conservative and stops short of the goal, whereas MPPI can reach the goal more frequently and its failures generally come from collision. These results indicate that DFLAT remains effective on the long-horizon and constrained scenarios where control-space methods struggle, without giving up dynamic consistency.

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-E Isolating the Representation from the Optimizer", "weight": 1.0} -->

The results above combine the effects of the trajectory representation, the search-based initialization, and the diffusion optimizer. We next isolate these factors by comparing planners that share the same differentially flat representation. We evaluate these additional experiments only for the *Long* planning problems with the Accel-TT dynamics.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-E Isolating the Representation from the Optimizer", "weight": 1.0} -->

We first examine whether the search-based front end alone suffices, that is, whether running the search to a higher-quality solution removes the need for a refinement stage. Kinodynamic RRT, reported separately in Table I, is the most direct version of this and requires extremely large planning times, and tightening the feasibility tolerance of CWP is likewise slow, as the resulting sample rejection rate dominates the runtime. We therefore compare against Flat-RRT\*, which plans over a library of precomputed motion primitives in flat-output space. CWP is a stripped-down version of the same search without precomputed primitives, producing a feasible but low-quality trajectory that DFLAT uses as its prior; Figure 5 shows the quality difference between the CWP-only trajectory and the DFLAT output.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-E Isolating the Representation from the Optimizer", "weight": 1.0} -->

We then assess whether the diffusion optimizer is necessary once such a prior is available. We first compare with CWP+GS, which refines the same prior by perturbing the design with a fixed Gaussian and keeping the best candidate, using the same number of samples and iterations as DFLAT. We further compare with CWP+L-BFGS, which refines the prior with gradient-based L-BFGS optimization over 30 gradient steps on the same cost function, isolating the contribution of the diffusion stage from that of the initialization.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-E Isolating the Representation from the Optimizer", "weight": 1.0} -->

Fig. 5: CWP-only trajectory (red) and full DFLAT trajectory (blue). CWP cheaply recovers a collision-free but dynamically infeasible reference. DFLAT jointly optimizes waypoints and segment derivatives, yielding a smooth, feasible trajectory.

<!-- chunk {"id": "body-0044", "role": "body", "section": "IV-E Isolating the Representation from the Optimizer", "weight": 1.0} -->

Table II reports the results, where the steering, hitch, and steering-rate rows report the maximum value observed along the trajectory, and values within $1\%$, $1^{\circ}$, $0.2$ s, or $0.2$ rad/s of the best are also bolded. DFLAT attains the highest success rate at lower planning time than either alternative, and produces trajectories with lower peak steering and hitch angles. Flat-RRT\* also reaches a perfect success rate, but takes substantially longer to produce a trajectory of comparable quality, which is why DFLAT initializes from the much cheaper CWP prior instead.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We presented DFLAT, a diffusion-based trajectory optimization framework that operates directly in a differentially flat representation. Diffusing over Hermite-curve parameters in the flat-output space preserves dynamic consistency throughout optimization and avoids the horizon-dependent control-sequence representation used by existing diffusion planners. The representation is compact enough to optimize the waypoint sequence and segment geometry in a single diffusion process, rather than separating subgoal planning from trajectory generation as hierarchical methods do. On long-horizon tractor--trailer problems, DFLAT matches or exceeds the success rates of the baselines at one to two orders of magnitude lower planning time.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Conclusion", "weight": 1.5} -->

The approach is not specific to tractor--trailer systems. The same construction applies in principle to any differentially flat system, including quadrotors or fixed-wing aircraft, enabling fast diffusion-based planning for a broad class of nonholonomic dynamics. Natural extensions are to replace the CWP prior with a learned diffusion model over the initial waypoints, and to let the number of segments be discovered during denoising rather than fixed in advance.
