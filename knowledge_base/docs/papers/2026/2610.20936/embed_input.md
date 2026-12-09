<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Generating dynamically feasible motions for legged and manipulating robots requires solving a large, nonlinear, non-convex optimal control problem (OCP) in which contact wrenches must satisfy friction-cone constraints throughout the motion, not only at isolated instants. Existing solvers are sensitive to the initial guess and scale poorly with the number of joints. This paper introduces LEAP, which transcribes the OCP with pseudospectral collocation and, instead of a Newton or SQP solve, integrates a primal - dual gradient flow of a Powell-Hestenes-Rockafellar augmented Lagrangian to compute a solution. Because the flow is stiff, this paper designs a linearly implicit integrator with a Gauss-Newton metric, momentum, and a merit-based step controller that keeps the augmented Lagrangian monotone. Across locomotion benchmarks on five robot platforms, from planar hoppers to 32-joint humanoids, LEAP is the only method to solve every tested problem, achieves substantial speedups over Crocoddyl and Aligator on several benchmarks, and reaches trackable references at smaller compute budgets.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

The resulting trajectories are validated by tracking them in a high-fidelity simulator and on hardware. We will make the code public upon final acceptance of this paper.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Robots interact with the world through contact: a humanoid walks by planting and lifting its feet, a manipulator pushes, grasps and releases objects, and a quadruped climbs by loading and unloading its limbs. Planning such motions means choosing joint torques and contact forces that respect the robot's dynamics, its actuation limits, and the physics of contact, which requires the contact wrench to stay inside a friction cone at every instant. Trajectory optimization formalizes this as an Optimal Control Problem (OCP) over hybrid dynamics: minimize a cost, subject to the equations of motion in each contact mode, and the constraints above.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Solving this OCP is difficult for three reasons. The dynamics are nonlinear and change discontinuously across contact modes. The constraints, in particular the friction cones and the dynamics themselves, are nonlinear and non-convex, and any solver must decide how to enforce them and where in time. And the resulting problem is non-convex in the decision variables, so the outcome depends on the initial guess, and a good one is often unavailable for a new behavior or a new robot. We refer to these as the dynamics, constraint, and initialization challenges.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

State-of-the-art solvers exploit the temporal structure of the dynamics to make each iteration cheap. Differential Dynamic Programming (DDP) methods such as Crocoddyl and Aligator combine quadratic approximations of the value function with multiple shooting, and direct methods such as acados transcribe the OCP into a nonlinear program (NLP) with banded structure. In both families each iteration is a Newton-type step, and this is what makes the constraint and initialization challenges persist. A Newton step is only meaningful near a solution, so these solvers rely on a good warm start and on line-search or trust-region globalization whose parameters must be tuned per problem. Constraints are handled by penalties, by projection onto a box, or by an augmented Lagrangian inside the Riccati recursion, and they are enforced only at discrete knots, so the friction cone can be violated between them. In Section V illustrates that, on the contact-constrained problems, these solvers scale poorly with the number of joints and their performance depends strongly on hyper-parameters.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Gradient flows (GF) offer a different way to handle the initialization challenge. Instead of taking Newton steps, the trajectory is deformed continuously in a pseudo-time until it becomes stationary for an action functional. Every step of the flow is a descent step that is well defined anywhere, not only near a solution, so the method tolerates poor initial guesses and admits continuation naturally. and introduced the Affine Geometric Heat Flow (AGHF), whose steady state solves the OCP, and, and extended it to free boundary conditions and to low-dimensional legged systems. and improved the numerics to reach higher-dimensional systems, and extends the idea to extended Lagrangians. What these methods gain on initialization they give back on the other two challenges. Constraints enter as quadratic penalties, so they are never satisfied exactly, and raising the penalty to reduce the violation makes the flow stiffer. The stiff flow is then integrated with general-purpose solvers whose error control is unaware of the optimization structure, so the dynamics challenge reappears as a numerical one.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

This paper introduces LEAP, a gradient-flow trajectory optimizer for robots in contact under a prescribed contact sequence, together with a numerical scheme designed for that flow. It keeps the robustness to initialization of gradient flows while resolving the aforementioned constraint and stiffness problems. Our contributions are four-fold: First, we utilize a Powell--Hestenes--Rockafellar (PHR) augmented Lagrangian formulation and derive a two-time-scale primal--dual flow to enable exact constraint handling (Section III). Second, we describe how to extend this approach to hybrid dynamical systems and illustrate how to ensure that wrench feasibility is satisfied for all timein Lemma 2. ‣ II-C Polynomial representations ‣ II Preliminaries ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots"). Third, we develop a linearly implicit solver to ensure that the augmented Lagrangian monotonically decreases along the numerical solution to the primal-dual flow (Section IV).

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Finally, we compare LEAP against Crocoddyl and Aligator on solve time and terminal tracking accuracy under a time budget across two tasks and five robots with two to thirty-two joints with solution quality judged by a whole-body tracking controller in a high-fidelity simulator (Section V). A hopscotch trajectory is executed on a Unitree Go2 quadruped (Section VI).

<!-- chunk {"id": "body-0010", "role": "body", "section": "II-A Robot dynamics with a prescribed contact sequence", "weight": 1.0} -->

Consider a robot with configuration $q(t)\in\mathbb{R}^{n_{q}}$, generalized velocity $v(t)\in\mathbb{R}^{n_{v}}$ related by $\dot{q}(t)=N(q(t))v(t)$, and state $x(t)=(q(t),v(t))\in\mathbb{R}^{n_{x}}$ on the horizon $I:=[0,T]$. Let $E$ be the set of possible contacts. A contact $\ell\in E$ is described by a smooth holonomic residual $\phi_{\ell}:\mathbb{R}^{n_{q}}\to\mathbb{R}^{d_{\ell}}$, and is active while $\phi_{\ell}(q(t))=0$. A mode is a set of simultaneously active contacts, which we identify with the subset $j\subseteq E$.

<!-- chunk {"id": "body-0011", "role": "body", "section": "II-A Robot dynamics with a prescribed contact sequence", "weight": 1.0} -->

Its stacked residual $\Phi_{j}:=(\phi_{\ell})_{\ell\in j}$ and contact Jacobian $J_{c,j}(q)$ are related by $\dot{\Phi}_{j}=J_{c,j}(q)\,v$. Within mode $j$ the state obeys the differential algebraic equation where $M$ is the mass matrix, $C$ collects Coriolis and gravity terms, $B$ is the actuation matrix, $u(t)\in U$ is the control input and $\lambda_{j}(t)$ is the stacked contact wrench of the contacts in $j$.

<!-- chunk {"id": "body-0012", "role": "body", "section": "II-A Robot dynamics with a prescribed contact sequence", "weight": 1.0} -->

We consider motions with a prescribed mode sequence $(j_{0},\ldots,j_{M-1})$ and prescribed switching times $t_{0}=0<t_{1}<\cdots<t_{M-1}<t_{M}=T$, so that mode $j_{i}$ is active on $I_{i}:=[t_{i},t_{i+1}]$. At a switching time $t_{i}$ the configuration is continuous, and the velocity is mapped by a reset $v(t_{i}^{+})=R_{j_{i-1},j_{i}}(q(t_{i}),v(t_{i}^{-}))$, which we model as a Newton impact when a contact becomes active and as the identity when a contact is released. This is a hybrid system in the sense of Burden et al. whose discrete transitions are fixed in advance, so no guard conditions are needed.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Problem 1", "weight": 1.0} -->

Given the mode sequence and switching times above, the Contact Sequence Robot OCP is for $i\in\{0,\ldots,M-1\}$, where $\lambda_{i}$ abbreviates $\lambda_{j_{i}}$.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Problem 1", "weight": 1.0} -->

The equality constraints $\mathcal{E}_{i}$ contain the dynamics, the reset map at $t_{i}$, and the boundary conditions; the inequality constraints $\mathcal{I}_{i}$ contain the friction cone on $\lambda_{i}$ and bounds on $x$ and $u$. All constraints must hold for every $t$, not only at a finite set of times.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-C Polynomial representations", "weight": 1.0} -->

To transcribe Problem 1 we represent each trajectory on an interval, rescaled to $$, by a polynomial of degree $p$ in one of two forms. The first is a Lagrange interpolant through the Chebyshev--Gauss--Lobatto (CGL) nodes parameterized by its nodal values $f(\tau_{n})$. The second is a Bézier curve parameterized by its control points $\bar{f}_{b}$, where $B_{b}^{p}$ are the Bernstein basis polynomials on $$. Either way a trajectory becomes a finite vector of coefficients. The Bézier form has a property that the nodal form lacks, and which we use to enforce wrench constraints for all time.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Transcribing the OCP into a Gradient Flow", "weight": 1.0} -->

This section transcribes Problem 1 into a nonlinear program and derives the pseudo-time Gradient Flow (GF) that LEAP integrates to solve it.

<!-- chunk {"id": "body-0017", "role": "body", "section": "III-A Transcription", "weight": 1.0} -->

On the mode interval $I_{i}=[t_{i},t_{i+1}]$, we introduce the reference time and represent each decision function on $I_{i}$ by a polynomial in $\tau$ using the forms of Section II-C. The state and control are Lagrange interpolants on the CGL nodes, so their coefficients are the nodal values $q(\tau_{n}),v(\tau_{n}),u(\tau_{n})$, and time derivatives are obtained by the CGL differentiation matrix. The contact wrench is a Bézier curve with control points $\bar{\lambda}_{i,0},\ldots,\bar{\lambda}_{i,p}$. Each field can use a different degree. We call one such polynomial segment an *element* and the collection of elements the *mesh*; initially there is one element per mode interval, and the $h$-refinement of Section IV-E may later split an element in two.

<!-- chunk {"id": "body-0018", "role": "body", "section": "III-A Transcription", "weight": 1.0} -->

The cost (2a) is approximated by Clenshaw--Curtis quadrature on the CGL nodes. The constraints are transcribed in two ways. The dynamics, the bounds on $x$ and $u$, and any other constraint involving the state or control are collocated at the CGL nodes. The friction cone, which is convex in $\lambda_{i}$, is imposed on the Bézier control points $\bar{\lambda}_{i,b}$ rather than at the nodes, so by Lemma 2. ‣ II-C Polynomial representations ‣ II Preliminaries ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots") it holds for every $\tau\in$ and not only at the collocation nodes. The reset map at $t_{i}$ becomes an algebraic constraint linking the last node of element $i-1$ to the first node of element $i$, $q$ being continuous and $v$ mapped by $R_{j_{i-1},j_{i}}$, and the boundary conditions are imposed on the first and last nodes of the mesh.

<!-- chunk {"id": "body-0019", "role": "body", "section": "III-A Transcription", "weight": 1.0} -->

Constraints collocated at the nodes may be violated between them; Section IV describes how to control this error through $h$-refinement and penalties.

<!-- chunk {"id": "body-0020", "role": "body", "section": "III-A Transcription", "weight": 1.0} -->

Collecting the rows, we obtain the nonlinear program

<!-- chunk {"id": "body-0021", "role": "body", "section": "Problem 3 (Transcribed OCP)", "weight": 1.0} -->

where $\mathcal{E}_{d}$ collects the collocated dynamics, the reset maps and the boundary conditions, $\mathcal{I}_{d}$ collects the friction-cone rows on the control points and the collocated bounds, and $m_{d}:=|\mathcal{E}_{d}|+|\mathcal{I}_{d}|$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "III-B Gradient Flow", "weight": 1.0} -->

We now define a flow in a pseudo-time $s$ whose equilibria are the KKT points of Problem 3. ‣ III-A Transcription ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots"), built on the Augmented Lagrangian of Powell, Hestenes and Rockafellar (PHR).

<!-- chunk {"id": "body-0023", "role": "body", "section": "Numerical scheme", "weight": 1.0} -->

Section III reduced trajectory optimization to integrating the flow (14. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")). Doing so with an off-the-shelf integrator fails for three reasons. First, the flow is stiff when the penalties are large. Second, its Jacobian jumps whenever an inequality constraint enters or leaves the active set $\mathcal{A}(z,\gamma):=\mathcal{E}_{d}\cup\{i\in\mathcal{I}_{d}:w_{i}(z,\gamma)>0\}$, which violates the Lipschitz assumption behind the error control of implicit integrators. Third, the point of the flow is the monotonicity of Proposition 6. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")(ii), and a discretization that does not preserve it forfeits the robustness that motivated the approach.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Numerical scheme", "weight": 1.0} -->

Section IV-A builds a step that handles stiffness and the jumps, Section IV-B controls that step so that monotonicity survives discretization, Section IV-C discretizes the outer time scale of the multipliers, Section IV-D decides when the discrete solution is good enough, and Section IV-E handles initialization and mesh adaptation. Algorithm 1 shows how these components fit together.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Numerical scheme", "weight": 1.0} -->

1: initial guess z0, tolerance tol, penalty seed μ0 2: $z\leftarrow\textsc{FeasibilityFlow}(z_{0})$ ⊳ Sec. IV-E 3: for level = 0, …, nlev do ⊳ one mesh 5: repeat⊳ one window: γ, μ frozen 6: repeat⊳ one step 7: $v\leftarrow\textsc{LookAhead}(z)$ ⊳ Sec. IV-B 8: solve at v for Δz ⊳ Def. 8 9: $(z,h)\leftarrow\textsc{AcceptAndControl}(v,\Delta z,h)$ ⊳ Lemma 10, 10: until window budget or stationarity signal 11: $(\gamma,\mu)\leftarrow\textsc{UpdateMultipliers}(z,\gamma,\mu)$ ⊳, 12: until $\textsc{LevelStop}(z)$ ⊳ Def.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Numerical scheme", "weight": 1.0} -->

11 13: if G(z) ≤ tol and F(z) ≤ tol then return z 15: $z\leftarrow\textsc{Refine}(z)$ ⊳ Sec. IV-E Algorithm 1 LEAP (schematic)

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-A Linearly implicit step", "weight": 1.0} -->

Stiffness calls for an implicit method, but a fully implicit step of (14. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")) requires solving a nonlinear system at every step, and the exact Jacobian $\nabla^{2}_{zz}L_{A}$ contains second derivatives of the dynamics, which are expensive, and the rank-one terms $\mu_{i}\nabla g_{i}\nabla g_{i}^{T}$ that appear and disappear with the active set. We therefore take a *linearly implicit* step: one linear solve per step, against a Jacobian model that is cheap, positive semidefinite, and already contains the terms the exact Jacobian is about to gain. A *step* in the rest of the section means one such update.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B Acceptance and step control", "weight": 1.0} -->

A stiff integrator chooses $h$ from a local truncation-error estimate, which presumes a smooth vector field and misjudges the step whenever the active set changes. We instead choose $h$ the way an optimizer would: a step is accepted only if $L_{A}$ decreases, which makes monotonicity a property of the discrete iterates by construction, and $h$ is grown or shrunk according to how well the model of Lemma 9. ‣ IV-A Linearly implicit step ‣ IV Numerical scheme ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots") predicted that decrease. Both tests use only values of $L_{A}$, so neither sees the Jacobian jumps.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B Acceptance and step control", "weight": 1.0} -->

The linearization point $v_{k}$ is either the last accepted iterate $z_{k}$ or an extrapolation of $z_{k}$ and $z_{k-1}$, which is discarded whenever $L_{A}(v_{k},\gamma)>L_{A}(z_{k},\gamma)$, so that $L_{A}(v_{k},\gamma)\leq L_{A}(z_{k},\gamma)$ in either case. The trial $z^{+}(\alpha)=v_{k}+\alpha\Delta z$ is accepted, and becomes $z_{k+1}$, if and only if $L_{A}(z^{+}(\alpha),\gamma)<L_{A}(v_{k},\gamma)$, starting at $\alpha=1$ and backtracking on rejection; an accepted step advances pseudo-time by $\alpha h$.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-B Acceptance and step control", "weight": 1.0} -->

Chaining the two inequalities gives the discrete counterpart of Proposition 6.

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-C Windows, multipliers and penalties", "weight": 1.0} -->

The flow of Definition 5. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots") holds $\gamma$ fixed while $z$ descends and updates $\gamma$ only once the inner problem is near stationarity. We call the run of accepted steps between two multiplier updates a *window*. A window ends when its accumulated pseudo-time reaches $\Delta s$, or earlier when $\|\nabla_{z}L_{A}\|$ falls below $\epsilon_{g}$ or the decrease of $L_{A}$ stalls. At the window boundary the feasibility criterion of Section IV-D is tested; if it fails, the multipliers are updated by (15. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")) with $\tau_{\gamma}=\tfrac{1}{2}$, and any penalty whose constraints are not converging is increased.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-C Windows, multipliers and penalties", "weight": 1.0} -->

The penalty update acts on groups of constraints rather than on all of them at once. Let $\nu_{i}:=|g_{i}|$ for $i\in\mathcal{E}_{d}$ and $\nu_{i}:=[g_{i}]_{+}$ for $i\in\mathcal{I}_{d}$ denote the violation of constraint $i$. The rows of one named constraint of Problem 1 form a *term* $t$ with index set $\mathcal{R}_{t}$, violation $\mathrm{cv}_{t}:=\max_{i\in\mathcal{R}_{t}}\nu_{i}$ and a shared penalty $\mu_{t}$, and a term whose violation has not contracted by $\kappa_{\mu}\in$ since the previous boundary has its penalty increased: where $\varrho_{\mu}>1$. The reason for per-term penalties is a degeneracy of the uniform choice.

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-C Windows, multipliers and penalties", "weight": 1.0} -->

Suppose the window has converged, $\nabla_{z}L_{A}=0$, and apply (15. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")) at that $z$. By the gradient becomes $\tau_{\gamma}\sum_{i}\mu_{i}\,c_{i}^{\mathrm{eff}}\nabla g_{i}$. If $\mu_{i}\equiv\mu$ this is $\tau_{\gamma}\mu$ times the gradient of the infeasibility $\tfrac{1}{2}\sum_{i}(c_{i}^{\mathrm{eff}})^{2}$, so at an infeasible stationary point of the infeasibility the update does nothing and raising $\mu$ does not help.

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-C Windows, multipliers and penalties", "weight": 1.0} -->

Distinct $\mu_{t}$ weight the sum differently and generically move the iterate off such a point.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-D Feasibility criterion", "weight": 1.0} -->

The transcription of Section III-A enforces the path constraints of Problem 1 at the CGL nodes. Deciding when the discrete solution is good enough therefore involves two errors of different origin: the violation at the nodes, which the flow drives down, and the violation between nodes, which only refining the mesh can reduce. The criterion measures both, so that the scheme can tell whether to keep flowing or to refine.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-E Outer loop", "weight": 1.0} -->

Two things remain outside the inner iteration. It converges to a stationary point of $\min_{z}L_{A}$ in whose basin it starts, so a poor initial guess must first be brought into a useful basin; and it can only reduce the nodal violation $G$, so when a level ends with $F>\mathrm{tol}$ the mesh must change.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Feasibility flow", "weight": 1.0} -->

Before the objective and the multipliers enter, the flow (14. ‣ III-B Gradient Flow ‣ III Transcribing the OCP into a Gradient Flow ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")) is run on the special case of $L_{A}$ with $\gamma=0$, a common penalty $\omega$ and $J_{d}$ dropped, so that $L_{A}$ reduces to $\Phi(z):=\tfrac{\omega}{2}\sum_{i}\nu_{i}(z)^{2}$. The step (18. ‣ IV-A Linearly implicit step ‣ IV Numerical scheme ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots")) is then the Levenberg--Marquardt iteration for $\min_{z}\Phi(z)$ \[18, Ch. 10\], and this stage removes the bulk of the infeasibility of the initial guess, which in our experiments is a linear interpolation between boundary poses.

<!-- chunk {"id": "body-0038", "role": "body", "section": "$h$-refinement", "weight": 1.0} -->

When a level ends with $F>\mathrm{tol}$, each element receives the indicator $\eta_{e}:=\max(\text{nodal violation on }e,\ F_{e})$, and Dörfler marking bisects the elements with the largest indicators at the time of their worst violation. The children keep the parent's degrees, and the iterate is transferred to the new mesh by re-interpolating the nodal fields at the children's CGL nodes and splitting each Bézier wrench by de Casteljau subdivision. Interpolation at $p+1$ nodes reproduces a degree-$p$ polynomial exactly, and de Casteljau subdivision returns the same curve on each half with control points that are convex combinations of the parent's, so Lemma 2. ‣ II-C Polynomial representations ‣ II Preliminaries ‣ LEAP: Gradient Flow Augmented Lagrangian Trajectory Optimization for Contact Constrained Robots") applies to the children. Because the constraint set changes, the multipliers are reset and the penalties reseeded; the refined iterate is nearly feasible, so the flow restarts with a large step.

<!-- chunk {"id": "body-0039", "role": "body", "section": "$h$-refinement", "weight": 1.0} -->

The solve ends when the criterion holds, when $n_{\mathrm{lev}}$ refinements are exhausted, or when refinement stops reducing $G$, which indicates a wrong basin rather than a discretization error.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Simulation experiments", "weight": 1.0} -->

This section compares LEAP against the state of the art methods Crocoddyl and Aligator. All methods solve instances of Problem 1 for different robot morphologies and under different constraints. Subsection V-A describes the experimental setup that will allow us to fairly compare the different methods. Subsection V-B compares optimization times and the success of the resulting trajectories under simulated tracking. Subsection V-C illustrates how each method fares when given a time budget to solve the OCP.

<!-- chunk {"id": "body-0041", "role": "body", "section": "V-A Experimental setup", "weight": 1.0} -->

To fairly compare the different methods, we define a set of benchmark problems and criteria to evaluate the solution. All experiments are run in a machine with a 2x AMD EPYC 7742 64-Core Processor and for each experiment each method is allocated 12 physical cores.

<!-- chunk {"id": "body-0042", "role": "body", "section": "V-A1 Benchmark Problems", "weight": 1.0} -->

The results presented here comprise ten benchmark problems across two tasks: walking over uneven terrain and jumping over a fence (Figure 1). Each task is evaluated on five robot platforms: a planar hopper($n_{j}=2$), Unitree's Go2 quadruped ($n_{j}=12$), H1 biped ($n_{j}=19$), G1 humanoid ($n_{j}=29$), and PAL Robotics' Talos humanoid ($n_{j}=32$). All methods solve the same optimization problem to the extend their formulations allow: same cost function, constraint and initial guess.

<!-- chunk {"id": "body-0043", "role": "body", "section": "V-A2 Solution quality criteria", "weight": 1.0} -->

Each optimization method produces optimal trajectories for the states and torques at the collocation nodes. Small constraint residuals at the collocation nodes do not ensure that a tracking controller can execute the resulting motion and reach the prescribed terminal state. We therefore evaluate the references through closed-loop simulation and assess terminal goal accuracy separately from optimization feasibility. A whole-body inverse-dynamics controller tracks each reference in MuJoCo, using the same controller configuration for all optimization methods on a given task and robot. We refer to the state obtained by numerically integrating the robot dynamics under the controller's torques and the simulator's contact forces as the simulated rollout.

<!-- chunk {"id": "body-0044", "role": "body", "section": "V-A2 Solution quality criteria", "weight": 1.0} -->

For the solve-time comparisons, success is determined by the rollout's error relative to the problem's prescribed terminal rest pose and foot placements. The position errors and residual speeds must be strictly below the six thresholds in Table I, with identical numerical thresholds for every robot and method.

<!-- chunk {"id": "body-0045", "role": "body", "section": "V-A2 Solution quality criteria", "weight": 1.0} -->

Euclidean position error Max. absolute wrapped RPY error Max. absolute actuated-joint error Max. Euclidean foot error Base linear speed Linear velocity norm Max. absolute actuated-joint velocity TABLE I: Terminal goal thresholds shared by all robots and methods. Each metric must be strictly below its threshold at the final time of the rollout.

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-B Scalability to convergence", "weight": 1.0} -->

We compare LEAP, Crocoddyl and Aligator on the Fence and Uneven terrain benchmark. Figure 1 shows the rollout solution produced by LEAP for all the scenarios and all the robots. The goal of this subsection is to compare the solve time of the different methods for solutions whose rollout satisfy the success criteria.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-B Scalability to convergence", "weight": 1.0} -->

Table II reports the optimization time of the reference trajectories whose simulated rollouts satisfy the terminal tracking criteria in Table I, with the five robot platforms across the columns and the two tasks down the rows. Crosses indicate that the corresponding rollout does not satisfy these criteria. Each entry is the solver time at which a method produced its final iterate within a 14400 s budget. That iterate is the reference tracked in simulation. All three methods stop early once the iterate satisfies the shared feasibility test (maximum node and fine-grid constraint violation below $10^{-3}$) or their own convergence test. Across the ten displayed cases, LEAP satisfies the tracking criteria in all ten, compared with seven for Crocoddyl and eight for Aligator.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-B Scalability to convergence", "weight": 1.0} -->

Table III summarizes each rollout by its largest normalized terminal error in the terminal state. LEAP attains the smallest normalized error on nine of the ten problems. The H1 fence-jumping experiment is the only instance where a comparison method obtains better terminal accuracy.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-B Scalability to convergence", "weight": 1.0} -->

Fig. 1: Simulated tracking of LEAP trajectories for both tasks, in side view: walking over uneven terrain (left) and fence jumping (right). Obstacles are red, and robot configurations are colored by elapsed time within that robot’s plan, from the initial pose in solid gray to the final pose in solid green. The stepping stones are placed at distinct heights and positions making the gait non-periodic, and self-collision and collision with the fence are included in the optimization formulation.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-B Scalability to convergence", "weight": 1.0} -->

Fig. 2: This figure shows terminal goal error maxiei/ēi (Table I) of the rollout versus compute budget. The dashed line at one is the success criterion. At each budget value we simulate the solution with the smallest node violation recorded up to that point. A dot marks where the run passed the solver’s convergence test or stalled, and the dotted tail carries its final iterate, the reference of Tables II and III, to larger budgets. LEAP (blue), Aligator (orange), Crocoddyl (pink). Counting the budget from which the retained reference stays trackable, LEAP is earliest on seven of ten problems.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-C Scalability under a time budget", "weight": 1.0} -->

We next examine how the quality of the simulated rollout improves with the available computation time for the different trajectory optimizers. For each compute budget we retain, the recorded candidate with the smallest node constraint violation available, track it in simulation with the controller of Section V-A, and report the normalized terminal error $\max_{i}e_{i}/\bar{e}_{i}$ of Table III. Figure 2 plots this error against the budget, with uneven terrain in the left column and fence jumping in the right column. A curve below the dashed line at one means that the reference available at that budget is tracked to the terminal goal. Counting the budget from which the retained reference stays trackable to the end of the run, LEAP reaches that point first on seven of the ten problems.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Hardware Experiments", "weight": 1.0} -->

In this section we evaluate whether a hopscotch trajectory generated by LEAP can be executed on a physical quadruped using a tracking controller. The task combines forward jumps, alternating diagonal support, and a widened four-foot stance, as illustrated in Figure.

<!-- chunk {"id": "body-0053", "role": "body", "section": "VI-A Hardware Setup", "weight": 1.0} -->

Experiments use a Unitree Go2 EDU quadruped with 12 actuated joints and a low-level torque-control interface. Robot measurements and control commands are exchanged through the Unitree SDK 2. Joint positions and the base orientation are obtained from onboard measurements. A Vicon motion-capture system records the position of the floating base in the torso.

<!-- chunk {"id": "body-0054", "role": "body", "section": "VI-B Controller and System Identification", "weight": 1.0} -->

Execution in hardware follows the reference-generation and feedback-tracking approach used in Section V. To reduce the model mismatch we employ system identification and the tracking controller is trained with domain randomization to accommodate remaining discrepancies between simulation and hardware. The controller is inspired by Deep Tracking Control and observes joint angles, floating-base position and orientation, and base angular velocity. LEAP supplies the reference motion, while the controller provides feedback corrections during execution.

<!-- chunk {"id": "body-0055", "role": "body", "section": "VI-C Results", "weight": 1.0} -->

Table IV summarizes the errors for the execution shown in Figure. This execution demonstrates that a LEAP reference can guide the robot through the hopscotch sequence with centimeter-scale RMS position errors.

<!-- chunk {"id": "body-0056", "role": "body", "section": "VI-C Results", "weight": 1.0} -->

Peak absolute error Final absolute error Joint position [rad] Base roll [rad] Base pitch [rad] Base yaw [rad] TABLE IV: Tracking errors for hardware execution of the hopscotch trajectory.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Conclusion", "weight": 1.5} -->

This paper presented LEAP, a gradient-flow method for trajectory optimization of robots with prescribed contact sequences. The method combines pseudospectral collocation with a two-time-scale PHR augmented-Lagrangian flow whose equilibria satisfy the KKT conditions of the transcribed problem. Bézier wrench parameterizations certify convex contact-wrench constraints throughout each interval when their control points are feasible. A linearly implicit Gauss--Newton integrator preserves descent at fixed multipliers and penalties, while feasibility initialization and adaptive mesh refinement address initial infeasibility and violations between collocation nodes.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Across ten benchmarks on five robot platforms, LEAP meets the terminal tracking criteria in all ten simulated rollouts, compared with seven for Crocoddyl and eight for Aligator. It achieves substantial solve-time reductions on several benchmarks and lower normalized terminal error over a range of compute budgets. A hopscotch execution on the Unitree Go2 further demonstrates hardware tracking of an optimized reference, with a joint-position RMS error of $0.0682$ rad and centimeter-scale RMS position errors. We will release all code upon final acceptance of this paper
