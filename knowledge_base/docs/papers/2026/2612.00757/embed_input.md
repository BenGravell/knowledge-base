<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Trajectory optimization can synthesize highly dynamic robot behaviors, but computing these trajectories under collision, contact, and input constraints can take seconds to minutes. Reducing solve times to milliseconds could enable robots to replan as their environment changes and would allow trajectory optimization to run inside control loops or learning pipelines. To address this gap, this paper introduces FLINT, a trajectory optimizer based on the Affine Geometric Heat Flow, a partial differential equation whose evolution drives trajectories toward low-cost solutions. FLINT uses an adaptive step numerical simulation scheme to construct a solution to the affine geometric heat flow and an augmented-Lagrangian method to handle constraints. Motivated by the theory of finite-time gradient flows, this paper bounds the steps FLINT needs to reach a chosen stationarity tolerance for each augmented Lagrangian subproblem. In addition, this paper shows how to compute control inputs from the planned trajectory and bound how closely those inputs reproduce the planned motion in the robot model.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Experiments on a 7-joint arm, a mobile manipulator in point-cloud scenes, and a 22-joint humanoid demonstrate FLINT computes constrained trajectories in tens of milliseconds, between one and four orders of magnitude faster than other trajectory optimizers while maintaining comparable or better success rates. The project page can be found at

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Robots that reach into cluttered shelves, carry objects through apartments, or walk up stairs can plan their motions using trajectory optimization. This approach treats trajectory design as an optimal control problem, minimizing a cost subject to the equations of motion, path constraints, and endpoint constraints. These problems are difficult to solve because robot dynamics are nonlinear and high dimensional for systems with many degrees of freedom. Collision avoidance, contact, and input limits can introduce further nonlinear, nonconvex constraints. As a result, challenging problems can take seconds to minutes to solve. Reducing solve times to milliseconds would let robots replan as their environment changes and could enable the use of trajectory optimization inside a control loop or a learning pipeline.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: FLINT deforms an initial curve in state space into a dynamically feasible, constraint-satisfying trajectory. Each panel shows the plan at its start, middle, and end; later poses are more opaque, and the blue curve is the path of the end effector or of the swing foot. Top: a 7-joint arm plans through 20 box obstacles (red) and through the sensed point cloud of the same scene. Over the 100 scenes with 20 obstacles, the median solve times are 11 and 17 ms. Bottom left: a mobile manipulator in a simulated ReplicaCAD apartment drives around the end of a table while its arm swings from pointing away to a goal just above the table top. The plan uses a point-cloud representation of the room. Over the 58 rooms of this benchmark, the median solve time is 20 ms. Bottom right: the Talos humanoid, planned over 18 coordinates, climbs stairs subject to input, contact, and collision-avoidance constraints. FLINT solves this periodic stair gait from a standing initial guess in 263 ms.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

One approach to address these computational challenges is the Affine Geometric Heat Flow (AGHF), which evolves arbitrary curves according to a partial differential equation that decreases a user-specified objective. As a result, optimization can begin from a curve that does not satisfy the equations of motion. Existing AGHF solvers discretize this PDE in physical time and integrate the resulting system of ordinary differential equations over a virtual time. These methods choose step sizes to control integration error, but large constraint or dynamics violations can make the flow stiff and expensive to integrate.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

To address this limitation, this paper introduces FLINT, a trajectory optimizer based on the AGHF with an adaptive implicit integration method. Its step size depends on stationarity and constraint residuals, and an augmented-Lagrangian method handles constraints. The contributions of this paper are as follows: An implicit method for the discretized heat flow, with a bound on the number of steps needed to reach a prescribed stationarity tolerance for each fixed augmented-Lagrangian subproblem. In addition, the paper gives explicit conditions under which the adaptive step size yields superlinear convergence (Sec. V).

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

An augmented-Lagrangian constraint formulation with exact block-banded Hessians and free or coupled endpoints, covering point-to-point, workspace-goal, and periodic-gait problems (Secs. V and VI).

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

A bound on how closely the controls extracted from a planned trajectory reproduce that motion in the robot model (Sec. IV).

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

FLINT is extensively evaluated on a Kinova Gen3 arm, a TidyBot mobile manipulator, the Digit and Talos humanoids, and a nonholonomic unicycle. Experiments cover a wide array of geometric and point-cloud obstacle representations and compare FLINT with a broad range of state-of-the-art trajectory optimizers and even motion planners. Across these comparisons, FLINT computes constrained trajectories in tens of milliseconds and is between one and four orders of magnitude faster than other trajectory optimizers with comparable or better success rates (Sec. VII).

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

The remainder of the paper is organized as follows. Section II provides an overview of related methods and their tradeoffs. Section III states the problem formulation and its assumptions. Section IV describes the affine geometric heat flow and its discretization. Section V introduces the solver and its convergence analysis. Section VI provides implementation details for our solver and describes several extensions. Section VII reports our experiments and compares our results to current state-of-the-art methods. Figure 2 summarizes how Sections III--V fit together.

<!-- chunk {"id": "body-0012", "role": "body", "section": "II-A Dynamics Formulation", "weight": 1.0} -->

Trajectory optimizers represent dynamics through explicit constraints, forward simulation, inverse dynamics, or penalties on dynamics violations. Direct collocation methods encode dynamics as equality constraints in a nonlinear program. Acados uses multiple shooting over intervals and imposes equality constraints between them. Standard DDP obtains state trajectories by forward simulation. Crocoddyl and Aligator implement DDP-type methods that exploit this temporal structure, with feasibility-driven and proximal variants allowing dynamics violations during optimization. RAPTOR parameterizes joint trajectories and computes control inputs through inverse dynamics.

<!-- chunk {"id": "body-0013", "role": "body", "section": "II-A Dynamics Formulation", "weight": 1.0} -->

The Affine Geometric Heat Flow enforces dynamic feasibility by penalizing velocities that the control inputs cannot produce. This approach has been extended to handle partially specified endpoints, state constraints, and robotic systems. Building on these results, this paper bounds how closely the control computed from any candidate curve reproduces that curve in the robot model (Sec. IV).

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-B Constraint Modeling and Enforcement", "weight": 1.0} -->

Constraint handling involves three choices: which constraints to model, how to represent obstacles, and how to enforce constraints numerically. Many optimization-based motion planners, including CHOMP, TrajOpt, MPOT, cuRobo, ARMTD, SPARROWS, and SPLANNING, focus only on collision avoidance and joint motion limits. In contrast, planning with full robot dynamics allows constraints on inputs, contact wrenches, and impacts to be considered during optimization. These capabilities are critical for generating dynamic motions. Nevertheless, if one is only interested in collision avoidance in cluttered scenes, optimization-based motion planners are considered the state of the art.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-B Constraint Modeling and Enforcement", "weight": 1.0} -->

Collision constraint evaluation is dictated by scene representation. Common choices include signed distance fields, convex geometries, cuboids and meshes, and Gaussian splats. These choices affect the quality of constraint satisfaction and the cost of constraint evaluation in the real world. Supporting multiple representations enables a planner to adapt to diverse environments and sensing pipelines.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-B Constraint Modeling and Enforcement", "weight": 1.0} -->

Trajectory optimizers enforce constraints using either penalty or multiplier methods. Penalty methods include constraint violations in the objective. Unfortunately, fixed penalty weights can leave residual violations. CHOMP, MPOT, cuRobo, and many AGHF methods are penalty methods. TrajOpt uses hinge penalties and increases their weights when constraint violations remain. Multiplier-based methods update a multiplier for each constraint as the trajectory is refined. Aligator, acados, and RAPTOR implement multipliers inside their Newton-type solvers, ARMTD and SPARROWS through Ipopt, and EL-AGHF adds multipliers to the AGHF.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-B Constraint Modeling and Enforcement", "weight": 1.0} -->

FLINT incorporates collision avoidance and robot dynamics constraints and enforces them through the augmented Lagrangian of Hestenes, Powell, and Rockafellar. The collision constraint computes the distance to a closed set which allows for a variety of representations including spheres, boxes, and even sensed point clouds (Secs. V and VI).

<!-- chunk {"id": "body-0018", "role": "body", "section": "II-B Constraint Modeling and Enforcement", "weight": 1.0} -->

Fig. 2: Overview of FLINT on a Kinova reaching task. The problem (Sec. III) asks for a trajectory from a start state to a goal that satisfies the dynamics and the constraints. The initial guess can be any curve between the endpoints, including one that passes through an obstacle. The affine geometric heat flow (Sec. IV) deforms the whole curve along its evolution and decreases its action. FLINT numerically solves the heat flow using integration with implicit proximal steps whose size grows as the residual decreases (Sec. V). The output is a trajectory together with the control that executes it (Secs. IV and VII).

<!-- chunk {"id": "body-0019", "role": "body", "section": "II-C Numerical Methods and Convergence", "weight": 1.0} -->

Traditional optimization based methods construct and solve local approximations of the optimization problem. Acados uses sequential quadratic programming with local convergence rates dependent on the Hessian model used. TrajOpt uses sequential convex optimization and applies trust regions to control updates when convex approximations are inaccurate. Crocoddyl and Aligator use Riccati recursions to solve local approximations of the control problem. In Crocoddyl's Box-FDDP method, the forward pass monotonically reduces dynamics violations from an infeasible initial trajectory. These approaches converge quickly when their local models are accurate. Their computational cost depends on both constructing these models and exploiting their structure when solving them.

<!-- chunk {"id": "body-0020", "role": "body", "section": "II-C Numerical Methods and Convergence", "weight": 1.0} -->

Several planners avoid forming Hessians explicitly. CHOMP uses covariant gradient updates, cuRobo uses L-BFGS to approximate curvature, and MPOT uses derivative-free optimal-transport updates. CuRobo and MPOT exploit parallel computation across candidate trajectories. MPOT establishes a tolerance-dependent iteration bound for its analyzed Sinkhorn update under smoothness and sampling assumptions.

<!-- chunk {"id": "body-0021", "role": "body", "section": "II-C Numerical Methods and Convergence", "weight": 1.0} -->

AGHF methods discretize the trajectory in physical time thereby converting the AGHF partial differential equation into a system of ordinary differential equations. Numerical ODE solvers choose their step sizes to control local integration error. Large penalties or multipliers can make the flow stiff, making numerical solving the ordinary differential equation time-consuming. In particular, these results do not themselves bound the number of numerical integration steps needed to reach a stationarity tolerance.

<!-- chunk {"id": "body-0022", "role": "body", "section": "II-C Numerical Methods and Convergence", "weight": 1.0} -->

On the other hand, finite-time and fixed-time stability theory provides conditions under which continuous flows reach equilibria in finite time. These ideas have been extended to convex optimization problems. These results motivate the step-size rule in FLINT. In particular, the solver selects step sizes from stationarity and constraint residuals, and computes each implicit step by solving a proximal subproblem with Newton's method. Section V analyzes the resulting discrete iteration and bounds the number of accepted proximal steps needed to reach a prescribed stationarity tolerance for each fixed augmented-Lagrangian subproblem.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

This section states the problem that the paper solves. Figure 2 shows this problem and provides an overview of how the rest of the paper is organized. Consider a control-affine system with state $X(t)\in\mathbb{R}^{n_{x}}$ and control input $u(t)\in\mathbb{R}^{n_{a}}$: where $F_{\mathrm{d}}:\mathbb{R}^{n_{x}}\to\mathbb{R}^{n_{x}}$ is the drift vector field, the columns of $F:\mathbb{R}^{n_{x}}\to\mathbb{R}^{n_{x}\times n_{a}}$ are the control vector fields, and $n_{a}\leq n_{x}$. A *trajectory* is a function $X:[0,T]\to\mathbb{R}^{n_{x}}$.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

We initially assume both boundary states are prescribed (Dirichlet): $X=X_{0}$ and $X(T)=X_{\mathrm{f}}$ for given $X_{0},X_{\mathrm{f}}\in\mathbb{R}^{n_{x}}$. In Sec. VI, we relax this assumption and address two further boundary constraints: a free endpoint constrained to a manifold, e.g., reaching a workspace goal with the terminal configuration free, and endpoints coupled by a map, e.g., the leg-swap periodicity of a walking gait.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

Assume there exists $\ell_{\min}\in\mathbb{R}$ such that $L_{0}(y,\xi)\geq\ell_{\min}$ for every state $y$ and control input $\xi$. In all, the optimization problem addressed in this paper is where the dynamics and input-dependent constraints hold almost everywhere on $[0,T]$ and state-only constraints hold at every time.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

The candidate trajectories of are the continuously differentiable curves that satisfy the declared boundary conditions, and the minimization in is posed over $X\in\mathcal{X}$ with $u$ measurable, following. A trajectory $X\in\mathcal{X}$ is *dynamically admissible* if there exists a measurable control $u$ such that holds for almost every $t\in[0,T]$.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Assumption 1 (Regularity of the dynamics)", "weight": 1.0} -->

The maps $F_{\mathrm{d}}$ and $F$ are at least twice continuously differentiable and Lipschitz with constants $L_{1}$ and $L_{2}$, respectively, and $F(y)$ has rank $n_{a}$ for every $y\in\mathbb{R}^{n_{x}}$.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Assumption 2 (Existence of a dynamically admissible trajectory)", "weight": 1.0} -->

There exists a trajectory satisfying the dynamics and the prescribed endpoint conditions (2e).

<!-- chunk {"id": "body-0029", "role": "body", "section": "Assumption 3 (Regularity of the cost and constraints)", "weight": 1.0} -->

The running cost $L_{0}$ is twice continuously differentiable in its state and control arguments. Each path constraint $c_{a}$ is piecewise twice continuously differentiable in those arguments.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Assumption 3 (Regularity of the cost and constraints)", "weight": 1.0} -->

For collision constraints, different pieces can correspond to different nearest obstacle points. At a transition between pieces, the gradient or Hessian may fail to exist.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Assumption 4 (Coercive cost)", "weight": 1.0} -->

Assumptions 1. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization")--3. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") are the standing assumptions for the problem. Assumption 4. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") is used only for the uniform realization bound in Sec. IV and its consequences. It lets us bound the energy of the extracted control from an upper bound on the action.

<!-- chunk {"id": "body-0032", "role": "body", "section": "The Affine Geometric Heat Flow", "weight": 1.0} -->

This section describes the Affine Geometric Heat Flow (AGHF), which is a partial differential equation that decreases an action functional during its evolution. The AGHF PDE satisfies two important properties. First, the action functional always decreases along its flow. Second, one can bound the difference between a candidate curve extracted from a solution to the AGHF and the motion generated by its extracted controls. This section then describes how to discretize the action using the Hermite--Simpson scheme and define a gradient flow over the resulting node states. This flow forms the basis of the solver presented in Sec. V.

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-A The Affine Geometric Heat Flow", "weight": 1.0} -->

Choose a twice continuously differentiable map $F_{\mathrm{c}}:\mathbb{R}^{n_{x}}\to\mathbb{R}^{n_{x}\times(n_{x}-n_{a})}$ whose columns form an orthonormal basis of $\ker(F(y)^{\top})$. Under Assumption 1. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization"), such a choice exists globally on $\mathbb{R}^{n_{x}}$ \[32, Thm. 2.2.1\]. The matrix is therefore invertible for every $y\in\mathbb{R}^{n_{x}}$. The orthonormality of the columns of $F_{\mathrm{c}}(y)$ also ensures a uniform bound $\left\lVert F_{\mathrm{c}}(y)\right\rVert\leq b_{F}$.

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-A The Affine Geometric Heat Flow", "weight": 1.0} -->

$\eta_{\mathrm{u}}$ is the part of the mismatch some control can produce, and $\eta_{\mathrm{c}}$ is the part no control can produce.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-A The Affine Geometric Heat Flow", "weight": 1.0} -->

The *extracted control* of a trajectory $X$ is The *AGHF Lagrangian* couples the running cost of (2a) to a $k$-weighted penalty on the unproducible mismatch: it is the function $L:\mathbb{R}^{n_{x}}\times\mathbb{R}^{n_{x}}\to\mathbb{R}$, If $X\in\mathcal{X}_{\mathrm{adm}}$ with control $u$, then $\eta_{\mathrm{c}}(X(t),\dot{X}(t))=0$ and $\eta_{\mathrm{u}}(X(t),\dot{X}(t))=u(t)$ for almost every $t$, so along dynamically admissible trajectories the Lagrangian reduces to the running cost of (OCP). Away from the admissible set, the AGHF Lagrangian adds $k$ times the squared unproducible mismatch.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-A The Affine Geometric Heat Flow", "weight": 1.0} -->

The *AGHF Action* of a trajectory is Consider a family of trajectories $X_{s}\in\mathcal{X}$ indexed by a *homotopy time* $s\geq 0$. The *Affine Geometric Heat Flow* is the gradient flow of $S$ on $\mathcal{X}$: where $X_{\mathrm{init}}\in\mathcal{X}$ is an initial guess and the gradient is taken with respect to the inner product of $L^{2}([0,T])$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-B Hermite--Simpson Discretization", "weight": 1.0} -->

Introduce $N+1$ equally spaced nodes $t_{i}=i\,h$ for $i=0,\ldots,N$ with spacing $h=T/N$, and let $X_{i}$ denote the state at node $i$ The node array is arranged in increasing forward-time: $X_{0}=X_{0}$ is the physical start and $X_{N}=X_{\mathrm{f}}$ is the goal. The decision vector stacks the interior node states, Node derivatives are closed in terms of the node states by central differences in the interior: and by the one-sided differences $\dot{X}_{0}=(X_{1}-X_{0})/h$ and $\dot{X}_{N}=(X_{N}-X_{N-1})/h$ at the endpoints.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-B Hermite--Simpson Discretization", "weight": 1.0} -->

On each segment the cubic Hermite interpolant through $(X_{i},\dot{X}_{i},X_{i+1},\dot{X}_{i+1})$ determines the midpoint state and derivative: Writing $L_{i}\coloneqq L(X_{i},\dot{X}_{i})$ and $L_{i+1/2}\coloneqq L(X_{i+1/2},\dot{X}_{i+1/2})$, the Hermite--Simpson discretization of the AGHF Action applies Simpson quadrature to each segment: Through the closures --, the Simpson summand of segment $i$ depends only on the four node states $X_{i-1},\ldots,X_{i+2}$, and on each segment the Hermite interpolant is an explicit linear function of those four states. Sec. V builds on both facts.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-C Discretized AGHF as a Gradient Flow", "weight": 1.0} -->

The discretized action defines a gradient flow on $\mathbb{R}^{n_{z}}$: Along this flow, the action decreases at rate $\|\nabla S(z(s))\|^{2}$. A lower bound on the action therefore gives a bound on the virtual time needed to reach a prescribed gradient tolerance. The number of numerical steps also depends on how the solver chooses its step sizes. Existing AGHF solvers integrate their discretized heat-flow equations with step sizes chosen to control local integration error. Section V instead chooses the proximal step size from the gradient norm and constraint violations. When their joint residual is small, the schedule permits larger steps. Under the conditions of Theorem 12. ‣ V-B5 Convergence Guarantees ‣ V-B Finite-Time Primal Step ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization"), these steps reduce the gradient norm superlinearly until the requested tolerance is reached.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Methodology", "weight": 1.0} -->

Section IV defines a gradient flow for the unconstrained discretized action. This formulation leaves two questions open. First, how many numerical steps are needed to reach a prescribed stationary tolerance? Second, how should all constraints except for the dynamics one in be handled? This section addresses these questions. In particular, it formulates an augmented-Lagrangian constraint formulation and shows that for each fixed augmented-Lagrangian subproblem, we bound the number of proximal steps needed to reach the prescribed stationarity tolerance.

<!-- chunk {"id": "body-0041", "role": "body", "section": "V-A1 Discretized Problem", "weight": 1.0} -->

We begin by constructing a discretized representation of. To do this, we can first discretize the AGHF Action using the Hermite--Simpson scheme of Sec. IV-B and then evaluate the constraints in at the nodes at selected intermediate times. To describe this process, let $X(t;\,z)$ denote the Hermite interpolant evaluated at time $t$. Each intermediate state depends on at most four neighboring node states, so these additional samples require no new decision variables.

<!-- chunk {"id": "body-0042", "role": "body", "section": "V-A1 Discretized Problem", "weight": 1.0} -->

Each sampled constraint has an index $r$ that identifies an original constraint $a(r)\in\mathcal{A}$ and a sample time $\tau_{r}$. Write $X_{z}(t)=X(t;\,z)$ for the Hermite interpolant. Its extracted control at time $t$ is $u_{z}(t)=\eta_{\mathrm{u}}(X_{z}(t),\dot{X}_{z}(t))$. The sampled constraint is The sampled state and its time derivative are affine functions of $z$. The control extraction map $\eta_{\mathrm{u}}$ is $C^{2}$ by Assumption 1. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") and the construction of. Thus each sampled constraint $\bar{c}_{r}$ is $C^{2}$ wherever its original constraint is $C^{2}$ at the sampled state and control.

<!-- chunk {"id": "body-0043", "role": "body", "section": "V-A1 Discretized Problem", "weight": 1.0} -->

Let $D\subseteq\mathbb{R}^{n_{z}}$ denote an open set on which all sampled constraints and any additional objective terms are continuously differentiable with locally Lipschitz gradients.

<!-- chunk {"id": "body-0044", "role": "body", "section": "V-A1 Discretized Problem", "weight": 1.0} -->

Let $\mathcal{E}$ and $\mathcal{I}$ collect the indices of the sampled equality and inequality constraints, respectively. The resulting finite-dimensional problem is Here, $S$ is the discretized action. The boundary conditions (2e) are built into the decision vector.

<!-- chunk {"id": "body-0045", "role": "body", "section": "V-A1 Discretized Problem", "weight": 1.0} -->

We group the sampled constraints into *constraint families* $f\in\mathcal{F}$, so that penalty weights and assess feasibility tolerances can be adjusted separately for different constraint types. Each family has a penalty weight $\rho_{f}>0$ and a feasibility tolerance $\varepsilon_{f}$. Families containing inequalities also have a smoothing parameter $\sigma_{f}>0$, used in the augmented Lagrangian below. The families used in this paper are described in Sec. VI-B. Let $\mathcal{E}_{f}$ and $\mathcal{I}_{f}$ contain the equality and inequality constraint indices in family $f$. For a scalar $v$, define its positive part as $\left[v\right]_{+}\coloneqq\max\{v,0\}$. We measure each family's total squared violation and maximum constraint residual by where an empty maximum is $-\infty$.

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-A1 Discretized Problem", "weight": 1.0} -->

Family $f$ is *feasible to tolerance* at $z$ if $\chi_{f}(z)\leq\varepsilon_{f}$, where $\varepsilon_{f}$ is its feasibility tolerance.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-A2 Augmented Lagrangian", "weight": 1.0} -->

The sampled constraints of are enforced through an augmented Lagrangian that treats equality, $\mathcal{E}$, and inequality, $\mathcal{I}$, constraints differently. For readability, we write the formulation and multiplier update using a common penalty weight $\rho$ and smoothing parameter $\sigma$. With multipliers $\mu\in\mathbb{R}^{m}$, the augmented Lagrangian is where the softplus The softplus converges to the positive part $\left[x\right]_{+}$ as $\sigma\to\infty$. Using $\left[x\right]_{+}$ in place of the softplus in gives the classical Powell--Hestenes--Rockafellar augmented Lagrangian. We use the softplus because $\left[x\right]_{+}^{2}$ has no second derivative at zero. Smoothing this term lets us compute the Hessian wherever the sampled constraints are twice differentiable. The inequality multiplier update still uses the exact projection. Theorem 14.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-A2 Augmented Lagrangian", "weight": 1.0} -->

‣ V-C Complete Algorithm and Guarantees ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") analyzes this combination and gives conditions for stationarity of the smoothed subproblems and satisfaction of the sampled constraints.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-A2 Augmented Lagrangian", "weight": 1.0} -->

Note, each family of sampled constraints $f$ in is allowed to have its own $\rho_{f}$ and $\sigma_{f}$ in place of $\rho$ and $\sigma$. For simplicity, we keep writing $\mathcal{L}_{\rho}$ for the resulting function. After each approximate primal minimization, the multipliers are updated: The solver alternates between approximately minimizing the augmented Lagrangian over $z$ and updating the multipliers and penalty weights. The next subsection develops the primal minimization with the multipliers, penalties, and smoothing parameters held fixed.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-B Finite-Time Primal Step", "weight": 1.0} -->

The rule to select the proximal step size in Algorithm 1 is motivated by the theory of finite time stability. This subsection illustrates how to utilize this theory to bound the number of steps needed to reach a prescribed stationarity tolerance. Throughout this subsection, the multipliers, penalty weights, and smoothing parameters are fixed, and $\varphi(z)\coloneqq\mathcal{L}_{\rho}(z,\mu)$ denotes the augmented Lagrangian as a function of the decision vector alone.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-B1 Finite-Time Stability and the Rescaled Flow", "weight": 1.0} -->

Finite-time stability provides conditions under which a continuous flow reaches an equilibrium in finite time. We use the theory of finite-time stability to motivate the step-size rule.

<!-- chunk {"id": "body-0052", "role": "body", "section": "V-B2 From the Gradient Flow to the Proximal Step", "weight": 1.0} -->

The constrained counterpart of the discrete flow is the gradient flow of the augmented Lagrangian, Integrating forward in $s$ is how a method-of-lines solver would work. However, this only converges asymptotically.

<!-- chunk {"id": "body-0053", "role": "body", "section": "V-B2 From the Gradient Flow to the Proximal Step", "weight": 1.0} -->

To address this challenge, we numerically simulate the gradient flow by applying an implicit Euler step and then describe how to solve this implicit equation using an optimization problem. From the current iterate $y$, an exact implicit Euler step of size $\lambda>0$ satisfies To compute the implicit step, we minimize the objective together with a quadratic penalty on movement from the current iterate, which gives the *proximal subproblem*: With $y$ and $\lambda$ fixed, its gradient is Setting this gradient to zero and solving for $z$ and rearranging recovers the implicit Euler equation. Thus, minimizing the proximal objective provides a way to compute the implicit step.

<!-- chunk {"id": "body-0054", "role": "body", "section": "V-B2 From the Gradient Flow to the Proximal Step", "weight": 1.0} -->

Since $\widetilde{\mathcal{L}}_{j}(y)=\varphi(y)$, any returned point satisfying $\widetilde{\mathcal{L}}_{j}(y^{+})\leq\widetilde{\mathcal{L}}_{j}(y)$ obeys the *proximal descent inequality* This holds for every $\lambda>0$. We use this inequality in the discrete convergence analysis below.

<!-- chunk {"id": "body-0055", "role": "body", "section": "V-B2 From the Gradient Flow to the Proximal Step", "weight": 1.0} -->

To connect this update to the rescaled flow (30. ‣ V-B1 Finite-Time Stability and the Rescaled Flow ‣ V-B Finite-Time Primal Step ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization")), evaluate its rescaling factor at the current iterate and choose where $\eta_{\lambda}>0$ and $\nabla\varphi(y)\neq 0$. Together, this holds the scalar rescaling factor fixed at $y$ while evaluating the gradient implicitly at $y^{+}$. The step size therefore grows as the current gradient shrinks. The next subsubsection generalizes this rule to the residual-based schedule used by FLINT.

<!-- chunk {"id": "body-0056", "role": "body", "section": "V-B3 Proximal Schedule", "weight": 1.0} -->

The step-size rule used by FLINT extends to account for both stationarity and constraint violation. With the augmented-Lagrangian parameters fixed, define the *joint residual* where $\omega_{f}$ is the squared constraint violation of family $f$, defined. By construction, $r(z,\mu)=0$ if and only if all sampled constraints are satisfied and $\nabla_{z}\mathcal{L}_{\rho}(z,\mu)=0$. Thus, a zero joint residual certifies that $z$ is stationary for the smoothed primal subproblem and satisfies all sampled constraints. Proposition 13. ‣ V-C Complete Algorithm and Guarantees ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") shows that complementary slackness also holds if the multiplier update leaves $\mu$ unchanged. When every family has zero violation, the residual reduces to $\left\lVert\nabla\varphi(z)\right\rVert$. The joint residual determines the step size.

<!-- chunk {"id": "body-0057", "role": "body", "section": "V-B3 Proximal Schedule", "weight": 1.0} -->

The stopping test for the fixed subproblem uses $\left\lVert\nabla\varphi\right\rVert$ alone, because a stationary point of that subproblem may still violate the original constraints.

<!-- chunk {"id": "body-0058", "role": "body", "section": "V-B3 Proximal Schedule", "weight": 1.0} -->

Let $j$ index the proximal iterates and set $r_{j}=r(y_{j},\mu)$. The step size is where $\eta_{\lambda},c_{1},c_{2}>0$, $\delta\geq 0$, and Thus $\zeta_{1}\in$ and $\zeta_{2}<0$. The first term increases as the residual decreases. When constraint violation vanishes and $\delta=0$, it has the form of with $\beta=2\zeta_{1}$. Choosing $\nu_{1}\geq 3$ gives $\beta\in1,2)$, as in Lemma [11. ‣ V-B1 Finite-Time Stability and the Rescaled Flow ‣ V-B Finite-Time Primal Step ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization"). The second term has a positive power, $-\zeta_{2}$, so it increases as the residual grows.

<!-- chunk {"id": "body-0059", "role": "body", "section": "V-B3 Proximal Schedule", "weight": 1.0} -->

Combining terms for small and large residuals is motivated by fixed-time stability constructions. A positive $\delta$ keeps the first term finite at zero residual. If $\delta=0$, a zero residual already satisfies the primal stopping test, so the schedule is not evaluated there.

<!-- chunk {"id": "body-0060", "role": "body", "section": "V-B4 Solving the Step by Newton's Method", "weight": 1.0} -->

At proximal iterate $y_{j}$, FLINT approximately minimizes with center $y_{j}$ and step size $\lambda_{j}$. Starting from the Newton iterate $w=y_{j}$, the direction $\Delta z$ solves On each smooth piece, the Newton system uses the exact Hessians of the action and sampled constraints. At a switch where a constraint has no classical Hessian, the Hessian of the selected piece supplies the local quadratic model. The proximal term adds a diagonal shift, preserving the block-banded structure and any border terms for coupled endpoints (Sec. VI-C).

<!-- chunk {"id": "body-0061", "role": "body", "section": "V-B4 Solving the Step by Newton's Method", "weight": 1.0} -->

The computed direction is checked for descent, with $-\nabla\widetilde{\mathcal{L}}_{j}(w)$ used as a fallback. Backtracking selects a step length $\vartheta\in\{1,\tfrac{1}{2},\tfrac{1}{4},\ldots\}$ satisfying the Armijo condition where $c_{\mathrm{A}}\in$. Each accepted Newton step decreases the proximal objective. Since the Newton solve starts at $y_{j}$, its last iterate satisfies the descent inequality.

<!-- chunk {"id": "body-0062", "role": "body", "section": "V-B5 Convergence Guarantees", "weight": 1.0} -->

The following theorem bounds the number of proximal updates needed to reach a prescribed stationarity tolerance and identifies conditions for accelerated convergence.

<!-- chunk {"id": "body-0063", "role": "body", "section": "V-C Complete Algorithm and Guarantees", "weight": 1.0} -->

We now combine the primal updates of Sec. V-B with multiplier and penalty updates. The augmented Lagrangian retains the softplus terms of, with fixed positive smoothing parameters. Choose inner tolerances $\varepsilon_{\ell}>0$ with $\varepsilon_{\ell}\to 0$, fixed family feasibility tolerances $\varepsilon_{f}\geq 0$, and penalty-update parameters $\gamma>1$ and $\eta_{\rho}\in$. Algorithm 1 defines the sequence analyzed below; computational and penalty caps are deferred to Sec. VI.

<!-- chunk {"id": "body-0064", "role": "body", "section": "V-C Complete Algorithm and Guarantees", "weight": 1.0} -->

2: Fix the current smoothed objective φℓ(z) = ℒρ(z, μℓ) 6: Compute yj + 1 satisfying and 10: for each family f ∈ ℱ do Algorithm 1 FLINT: convergence-analysis scheme At each outer iteration, the middle loop refines the trajectory while holding the multipliers, penalties, and smoothing parameters fixed. Each proximal subproblem is solved to the accuracy required by (45. ‣ V-B5 Convergence Guarantees ‣ V-B Finite-Time Primal Step ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization")). Once the augmented-Lagrangian gradient meets $\varepsilon_{\ell}$, the solver updates the multipliers. A family's penalty increases only when its violation exceeds its feasibility tolerance and has not decreased by the required factor. Theorem 12. ‣ V-B5 Convergence Guarantees ‣ V-B Finite-Time Primal Step ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") bounds the proximal updates needed by each middle loop.

<!-- chunk {"id": "body-0065", "role": "body", "section": "V-C Complete Algorithm and Guarantees", "weight": 1.0} -->

The joint residual is used to choose the proximal step size, but it also provides a check on the current candidate. A zero value means that the augmented-Lagrangian gradient is zero and all sampled constraints are satisfied.

<!-- chunk {"id": "body-0066", "role": "body", "section": "Implementation and Extensions", "weight": 1.0} -->

FLINT applies to control-affine systems, including underactuated robots. This section describes how we specialize the formulation of Secs. IV and V to the robot models used in our experiments. This section first describes the models and their running costs, then explains how to impose path and endpoint constraints. The section concludes with the structure of the Newton system and the update and stopping rules used in practice. The solver is implemented in C++ using Pinocchio, with a Python interface for the experiments.

<!-- chunk {"id": "body-0067", "role": "body", "section": "VI-A Robot Models and Running Costs", "weight": 1.0} -->

The construction in Sec. IV applies to fully actuated and underactuated control-affine systems under Assumption 1. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization"). Let $X(t)=(q(t),v(t))$, where $q(t)$ and $v(t)$ are the generalized coordinates and velocities. For the fully actuated robots considered here, we use the generalized torques as control inputs, so $G(q)=I$. Along an admissible motion, $\dot{q}(t)=v(t)$ and $u(t)=\tau(q(t),v(t),\dot{v}(t))$, where where the matrix $M(q(t))$ is the mass matrix, $C(q(t),v(t))v(t)$ is the vector of Coriolis and centrifugal forces, and $g(q(t))$ is the vector of gravitational forces.

<!-- chunk {"id": "body-0068", "role": "body", "section": "VI-A Robot Models and Running Costs", "weight": 1.0} -->

Because the input spans all acceleration directions, a candidate state velocity $w=(w_{q},w_{v})$ at $y=(q(t),v(t))$ gives Thus the dynamics mismatch along a candidate curve is $\dot{q}(t)-v(t)$, and its extracted control is $\tau(q(t),v(t),\dot{v}(t))$.

<!-- chunk {"id": "body-0069", "role": "body", "section": "VI-A Robot Models and Running Costs", "weight": 1.0} -->

The full variant penalizes torque and may also penalize deviations from a reference posture: Here $W$ is diagonal and positive definite, with $W=I$ unless stated otherwise and $w_{a}>0$. This cost satisfies Assumption 4. ‣ III Problem Formulation ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") with $\alpha_{0}=\lambda_{\min}(W)$ and $\beta_{0}=0$. The kinetic variant sets $L_{0}\equiv 0$, leaving only the kinematic mismatch in the AGHF Lagrangian: We use this variant for feasibility problems. Prescribed torque limits remain sampled path constraints. Although the zero running cost is not coercive, Lemma 6. ‣ IV-A The Affine Geometric Heat Flow ‣ IV The Affine Geometric Heat Flow ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") still bounds the realization error using the mismatch and control energies of the returned curve.

<!-- chunk {"id": "body-0070", "role": "body", "section": "VI-B Path and Endpoint Constraints", "weight": 1.0} -->

Table I lists the constraints used in Sec. VII. An interior constraint is evaluated along the trajectory using. A boundary constraint acts on one endpoint, and a coupled constraint acts on both. Interior constraints are evaluated at the nodes and, where specified, at $n_{\mathrm{sub}}$ additional times per segment. These samples use the Hermite interpolant and introduce no new decision variables. At each sample, torque limits are evaluated using the control extracted from the interpolant.

<!-- chunk {"id": "body-0071", "role": "body", "section": "VI-B Path and Endpoint Constraints", "weight": 1.0} -->

Friction, CoP, torsion Swing foot, torso, pelvis TABLE I: Constraint families used in the experiments. CoP denotes the center of pressure.

<!-- chunk {"id": "body-0072", "role": "body", "section": "VI-B1 Collision Constraints", "weight": 1.0} -->

At a sample time $t$, write $q=q(t)$ for the robot configuration. We represent each link by a capsule or by a set of spheres. For a capsule with axis endpoints $p_{0}(q)$ and $p_{1}(q)$, let $p_{e}(q,\alpha)=(1-\alpha)p_{0}(q)+\alpha p_{1}(q)$ for $\alpha\in I_{e}=$. For a sphere, take $I_{e}=\{0\}$ and let $p_{e}(q,0)$ be its center. Write $r_{e}$ for the primitive radius.

<!-- chunk {"id": "body-0073", "role": "body", "section": "VI-B1 Collision Constraints", "weight": 1.0} -->

For a solid obstacle $O_{j}$, let $d(p,O_{j})=\min_{o\in O_{j}}\left\lVert p-o\right\rVert$and write $h(q,\alpha)=d(p_{e}(q,\alpha),O_{j})$. When the sphere center or capsule axis lies outside the obstacle, the clearance constraint is For a box obstacle, the squared distance is piecewise quadratic along the capsule axis, so the closest point can be found in closed form. Inside a solid obstacle, the solver uses a penetration residual.

<!-- chunk {"id": "body-0074", "role": "body", "section": "VI-B2 Free and Coupled Endpoints", "weight": 1.0} -->

The experiments use two extensions of the prescribed endpoint conditions (2e). A terminal constraint releases components of the final state and imposes A coupled constraint releases components of both endpoint states and imposes The released components enter the decision vector, and the components of $\Phi$ or $\Psi$ enter as equality constraints.

<!-- chunk {"id": "body-0075", "role": "body", "section": "VI-B2 Free and Coupled Endpoints", "weight": 1.0} -->

For reaching tasks, the terminal configuration is free and the end effector must reach a workspace goal. We use the terminal position error either as an equality constraint or as a squared residual in the objective. For walking, the terminal configuration places the swing foot on the ground with a prescribed orientation. An inelastic impact map gives the post-impact velocity from the pre-impact velocity. For a periodic gait, the initial state equals the post-impact terminal state with the legs exchanged.

<!-- chunk {"id": "body-0076", "role": "body", "section": "VI-B2 Free and Coupled Endpoints", "weight": 1.0} -->

The discrete results of Sec. V apply to the enlarged decision vector under their stated hypotheses. The accelerated rate in Theorem 12. ‣ V-B5 Convergence Guarantees ‣ V-B Finite-Time Primal Step ‣ V Methodology ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") requires the endpoint maps and any added terminal costs to be real-analytic. The realization bound of Lemma 6. ‣ IV-A The Affine Geometric Heat Flow ‣ IV The Affine Geometric Heat Flow ‣ FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization") applies with the rollout initialized at $X$. For the continuous heat flow, the endpoint conditions must also make the boundary term in vanish for the action descent proof to carry over.

<!-- chunk {"id": "body-0077", "role": "body", "section": "VI-C Solver Implementation", "weight": 1.0} -->

Each Hermite--Simpson segment couples at most four neighboring node states. This limits the bandwidth of the Newton system and makes the cost of its factorization linear in the number of segments.

<!-- chunk {"id": "body-0078", "role": "body", "section": "Experiments", "weight": 1.0} -->

We evaluate the solve time and success rate of FLINT on reaching, mobile manipulation, and periodic walking tasks. We first compare FLINT with trajectory optimizers on the Kinova arm and Digit humanoid. We then study obstacle avoidance with box and point-cloud representations, reaching in furnished apartments with TidyBot, and walking on flat ground and stairs with Talos. Finally, we examine how the discretization and adaptive step size affect solver performance.

<!-- chunk {"id": "body-0079", "role": "body", "section": "VII-A Experimental Protocol", "weight": 1.0} -->

For solvers we run ourselves, we use the same initial guess and success criterion within each benchmark. We evaluate each returned trajectory by forward simulation under a tracking controller and compare control effort when the solvers optimize the same objective. Baseline settings follow the published procedure or are selected from a preregistered grid. Solve-time statistics include every run that returns a trajectory. A run that stops before its convergence test holds is scored on its returned trajectory like any other. Runs stopped by a wall-clock limit return no trajectory and are marked in the tables.

<!-- chunk {"id": "body-0080", "role": "body", "section": "VII-A Experimental Protocol", "weight": 1.0} -->

We time our runs on an AMD Ryzen 9 5950X with one NVIDIA RTX A6000 GPU, with FLINT limited to four CPU threads. Every baseline also ran on this machine. For the SPARROWS comparison, we ran the six planners again with their authors' code. Reported solve times exclude the one-time model construction. The Kinova experiments use the code-generated backend, and the other robots use the runtime backend. The benchmark identifiers in parentheses link each experiment to its setup in Appendix C. Appendix D describes the comparison protocol and how each compared method was tuned to identify their best possible performance. Within each benchmark, boldface marks the best value for each metric and underlining marks the second-best distinct value. Tied values receive the same formatting.

<!-- chunk {"id": "body-0081", "role": "body", "section": "VII-B1 Kinova Gen3 Arm", "weight": 1.0} -->

We use constrained reaching on the Kinova Gen3 to compare FLINT with BLAZE and MAGMA, two earlier heat-flow methods evaluated on this arm, and with two direct solvers, acados and Aligator. The arm must reach a prescribed terminal state in ten sphere scenes from and eight box scenes. The kinetic variant (benchmark K1) tests how quickly FLINT can reach the goal while avoiding obstacles and respecting joint and torque limits. The full variant (benchmark K2) also minimizes control effort.

<!-- chunk {"id": "body-0082", "role": "body", "section": "VII-B1 Kinova Gen3 Arm", "weight": 1.0} -->

Both variants pass all 18 scenes (Table II). With the same control-effort objective as BLAZE, the full variant is over 100 times faster on both scene sets, with mean tracked effort within 8% of BLAZE's. The largest speedup occurs on the box scenes, where the kinetic variant solves all eight problems about 800 times faster than MAGMA.

<!-- chunk {"id": "body-0083", "role": "body", "section": "VII-B1 Kinova Gen3 Arm", "weight": 1.0} -->

†Median over the five box scenes Aligator completed. The other three reached the 1800 s time limit. Digit timings for acados exclude one-time code generation. TABLE II: Reaching results by robot and scene set. Solved gives the number of successful trials out of the number attempted. Time is the median solve time in seconds, with the 25th–75th percentiles in parentheses; for Digit, the parentheses give the range over the three tasks. Effort is mean tracked control effort ∫0T∥u(t)∥2 dt. Kinova effort is averaged over passing scenes. Digit effort includes unsuccessful rollouts and is reported in thousands. Arrows indicate the preferred direction. Within each scene set, boldface marks the best value and underlining the second-best distinct value. Ties receive the same formatting.

<!-- chunk {"id": "body-0084", "role": "body", "section": "VII-B2 Digit Humanoid", "weight": 1.0} -->

We follow the Digit setup of, in which the left foot is fixed to the world, and evaluate three reaching tasks on the 22-joint humanoid. We use the published configurations for PHLAME, Crocoddyl, and Aligator and extend the comparison to acados and RAPTOR. We report the full variant of FLINT (benchmark D1) because it penalizes squared torque, allowing us to compare the effort required to execute each motion as well as the time required to plan it. A successful rollout must reach the terminal state with a maximum absolute error below $0.05$.

<!-- chunk {"id": "body-0085", "role": "body", "section": "VII-B2 Digit Humanoid", "weight": 1.0} -->

FLINT reaches all three goals with a median solve time of 15 ms (Table II). Among the other solvers that reach all three, PHLAME is the fastest and takes about 27 times as long. The comparison with acados shows the tradeoff between planning time and control effort: acados uses about one-eighth of the tracked effort of FLINT, but takes a median of 17 minutes per solve. Figure 4 shows the tracked rollouts on the stretch task.

<!-- chunk {"id": "body-0086", "role": "body", "section": "VII-B2 Digit Humanoid", "weight": 1.0} -->

Fig. 4: Digit stretch task (benchmark D1) for five solvers. Each panel shows the tracked rollout: the start pose is light, the end pose is solid, the goal is the blue outline, and the blue line traces the right foot. Digit’s left foot is fixed to the world (dark plate), and the benchmark includes no ground constraint. Each label gives the solve time and the result of the success test, with the final-state error of a failed run in parentheses. Table II reports all three tasks.

<!-- chunk {"id": "body-0087", "role": "body", "section": "VII-C1 Kinova arm on the SPARROWS benchmark", "weight": 1.0} -->

The SPARROWS benchmark contains 100 scenes at each of three obstacle counts: 10, 20, and 40 boxes. We use these scenes to test how clutter, obstacle representation, and the choice of terminal goal affect the success of FLINT.

<!-- chunk {"id": "body-0088", "role": "body", "section": "VII-C1 Kinova arm on the SPARROWS benchmark", "weight": 1.0} -->

With the box geometry and a prescribed terminal joint configuration (benchmark S1), we compare against the six planners that evaluated on the same scenes. We ran all six again on the machine that times FLINT, with the authors' public code and the settings reported, and one test scored every planner: the success test of the simulator of. Appendix D-A3 lists the code, the settings, and what each time measures. Like FLINT, CHOMP, TrajOpt, MPOT, and cuRobo plan a complete trajectory. SPARROWS and ARMTD replan during execution, and their time is that of one planning step.

<!-- chunk {"id": "body-0089", "role": "body", "section": "VII-C1 Kinova arm on the SPARROWS benchmark", "weight": 1.0} -->

The six baselines are kinematic planners. In particular, they plan the joint motion and leave the torques to a tracking controller, and the test scores the motion that they plan. FLINT solves a harder problem. It plans the motion together with the joint torques through the arm's dynamics, and the test scores the PD-tracked rollout of those torques. Even so, its median complete solve takes less time than one planning step of SPARROWS or ARMTD, and it is 7 to 39 times faster than the fastest complete-trajectory baseline at each obstacle count (Table III). At 40 obstacles, FLINT reaches the most goals, 49 against 43 for SPARROWS. At 10 obstacles, cuRobo reaches 4 more goals than FLINT, and at 20 obstacles SPARROWS reaches 2 more, but FLINT is always at least second best despite solving a trajectory optimization that considers the robot dynamics.

<!-- chunk {"id": "body-0090", "role": "body", "section": "VII-C1 Kinova arm on the SPARROWS benchmark", "weight": 1.0} -->

We next give FLINT either the box geometry or a sensed point cloud of the same scene (benchmarks S1--S6). For both inputs, we check the tracked trajectory against the ground-truth obstacle meshes. With a prescribed terminal joint configuration, switching from boxes to point clouds reduces success on the densest scenes from 49 to 28 out of 100. Giving the arm only an end-effector target leaves it free to choose its final joint configuration. With that target imposed as an equality, it reaches 77 goals with boxes and 68 with the point cloud. A soft goal gives shorter median solve times at every obstacle count (Table IV). Figure 5 shows a scene in which the point cloud fails with a joint goal but passes with an end-effector target.

<!-- chunk {"id": "body-0091", "role": "body", "section": "VII-C1 Kinova arm on the SPARROWS benchmark", "weight": 1.0} -->

Fig. 5: FLINT on one 40-obstacle SPARROWS scene with three inputs (benchmarks S1, S4, and S6): the first scene, in index order, in which the three cases pass, fail, and pass. (a) The scene: all 40 true boxes (faint), the start pose (solid arm), the goal configuration of (b) and (c) (blue outline), and the region enlarged in (b)–(d). (b)–(d) Tracked rollouts at their closest approach to the outlined box; the blue line traces the end effector, the other boxes are hidden, and orange marks links inside the box. In (b) and (c), the arm must end in the prescribed joint configuration. With a sensed point cloud (c), the arm passes between the sampled points and enters a true box by 62 mm. In (d), only the end effector must reach the target position, so the arm chooses its own final configuration and the motion avoids the box.

<!-- chunk {"id": "body-0092", "role": "body", "section": "VII-C1 Kinova arm on the SPARROWS benchmark", "weight": 1.0} -->

Prescribed terminal joint configuration End-effector position target TABLE IV: FLINT on the same SPARROWS scenes with box or point-cloud input. Each tier contains 100 scenes. For the end-effector task, both goal formulations use the same 10 mm success tolerance. Bold and underline mark the best and second-best distinct values within each terminal task and obstacle count. Times are medians per complete solve, with the 25th–75th percentiles below.

<!-- chunk {"id": "body-0093", "role": "body", "section": "VII-C2 TidyBot in furnished apartments", "weight": 1.0} -->

TidyBot must coordinate its mobile base and arm to reach an end-effector target in a furnished ReplicaCAD room. Of the 63 rooms, 58 admit a collision-free starting placement and form the benchmark. Each room is represented by a point cloud of 120,000 to 130,000 points.

<!-- chunk {"id": "body-0094", "role": "body", "section": "VII-C2 TidyBot in furnished apartments", "weight": 1.0} -->

The kinetic variant (benchmark T1) reaches the target without collision in 49 rooms, with a median planning time of 20 ms (Table V). Adding a torque cost (benchmark T2) raises the median to 294 ms. The full variant avoids collision in 49 rooms, but two of those trajectories finish outside the goal tolerance.

<!-- chunk {"id": "body-0095", "role": "body", "section": "VII-D Periodic Walking Gaits on Talos", "weight": 1.0} -->

We evaluate six level-ground gaits, ranging from marching in place to a 0.30 m stride (benchmark G1), and a step-over-step stair gait (benchmark G2). The solver chooses both endpoints of each step. After foot impact and exchange of the stance and swing legs, the terminal state must match the initial state. We compare only with RAPTOR because it is the only baseline that is natively capable of optimizing both endpoints under this periodicity constraint. We evaluate both solvers on all seven gaits.

<!-- chunk {"id": "body-0096", "role": "body", "section": "VII-D Periodic Walking Gaits on Talos", "weight": 1.0} -->

Starting from a static standing pose as its initial guess, FLINT produces all seven gaits shown in Fig. 6. On level ground, RAPTOR reaches its default iteration limit on all six tasks. With extended limits, it finds five periodic gaits. The difference appears during rollout: on each of those five gaits, the center of pressure crosses the edge of the stance foot, with a maximum excursion of 3.9 mm. The six FLINT gaits keep the center of pressure at least 25 mm inside the foot and pass every rollout check (Table VI).

<!-- chunk {"id": "body-0097", "role": "body", "section": "VII-D Periodic Walking Gaits on Talos", "weight": 1.0} -->

On stairs, FLINT computes a passing gait in 263 ms. The swing foot clears the stair geometry by at least 8 mm at the interior trajectory nodes. RAPTOR did not produce a passing stair gait.

<!-- chunk {"id": "body-0098", "role": "body", "section": "VII-D Periodic Walking Gaits on Talos", "weight": 1.0} -->

Solve time per gait (s) ↓ TABLE VI: Talos walking gaits. A gait passes if it closes through impact and satisfies the contact, torque, and tracking criteria in rollout. Times are per returned gait, including gaits that fail rollout. FLINT times are the median of 10 solves; the spread is below 1 ms for every gait. The level-ground results for RAPTOR use extended limits of 2,000 iterations and 600 s. NC denotes failure to converge, and NR denotes an unreported time. Bold and underline mark the best and second-best values where both solvers report a numerical result.

<!-- chunk {"id": "body-0099", "role": "body", "section": "VII-D Periodic Walking Gaits on Talos", "weight": 1.0} -->

Fig. 6: Talos gaits on level ground (benchmark G1) and on stairs with 28 cm treads and 15 cm risers (benchmark G2). Each panel shows the start, mid-swing, and end of one optimized step. The blue curve traces the swing foot.

<!-- chunk {"id": "body-0100", "role": "body", "section": "VII-E1 Consistency weight and grid resolution", "weight": 1.0} -->

On the three Digit reaching tasks (benchmark D1), we vary the dynamics-consistency weight $k$ and the number of Hermite--Simpson segments $N$ one at a time (Table VII). Every setting solves all three tasks. At $N=20$, the lowest tracked control effort occurs at $k=10^{6}$. Increasing the weight to the benchmark value of $10^{7}$ cuts the median solve time from 48 to 15 ms at a 20% increase in effort. Refining the grid from 20 to 60 segments roughly halves the effort. Beyond 60 segments, the gains are smaller: increasing to 200 segments reduces effort by a further 8% while taking about 50 times as long.

<!-- chunk {"id": "body-0101", "role": "body", "section": "VII-E2 Discretization and proximal step size", "weight": 1.0} -->

On one obstacle-free Kinova reaching task, we compare a fixed proximal step $\lambda=10$ with the adaptive schedule. We use the same outer loop for the Hermite--Simpson and Chebyshev discretizations and allow up to 200 proximal updates. For each discretization, we test both its Newton solver and a reference trust-region solver (Table VIII).

<!-- chunk {"id": "body-0102", "role": "body", "section": "VII-E2 Discretization and proximal step size", "weight": 1.0} -->

With Hermite--Simpson, every adaptive setting cuts the number of proximal updates from four to two, regardless of the inner solver. The schedule has a larger effect on the Chebyshev discretization: both inner solvers reach the 200-update limit with the fixed step, whereas every adaptive setting reaches the stopping criterion. The choice of inner solver also matters on this grid. The trust-region solver takes fewer updates than dense Newton at every schedule setting tested.

<!-- chunk {"id": "body-0103", "role": "body", "section": "VII-E2 Discretization and proximal step size", "weight": 1.0} -->

Hermite–Simpson, 20 segments TABLE VIII: Proximal updates to the stopping criterion on the obstacle-free Kinova task. Adaptive columns give the counts obtained over ν2 ∈ {1.1, 1.3, 1.5, 1.8}. NC denotes reaching the 200-update limit. Bold and underline mark the lowest and second-lowest counts in each column, with ties ranked equally.

<!-- chunk {"id": "body-0104", "role": "body", "section": "Conclusion", "weight": 1.5} -->

This paper introduced FLINT, a trajectory optimizer based on the affine geometric heat flow. A rescaled gradient flow motivates its adaptive proximal step. For each fixed augmented-Lagrangian subproblem, we bound the number of proximal updates needed to reach a prescribed stationarity tolerance when the inner solves meet a computable accuracy condition. Under additional local conditions, the adaptive step reduces the gradient norm superlinearly until that tolerance is reached. We also bound the maximum deviation between a computed trajectory and the motion generated by applying its controls to the model from the same initial state.

<!-- chunk {"id": "body-0105", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Both solver variants solved all 18 constrained Kinova arm scenes, with median solve times of 14--41 ms across the two scene sets. The same framework coordinated base and arm motion in furnished apartments and produced seven periodic Talos gaits that passed the simulated rollout checks, including stair climbing. Future work will evaluate FLINT on hardware and extend the trajectory realization bound to contact implicit optimization.
