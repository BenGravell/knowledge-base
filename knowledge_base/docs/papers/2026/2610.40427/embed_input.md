<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control Using JAX

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

In this article, we present socx, a GPU-accelerated solver for lifted convex reformulations of linear stochastic optimal control under chance constraints, implemented in JAX. We demonstrate that by exploiting the sparse and independent structure of the problem, distributed optimization can reduce it to simpler problems: independent linear-quadratic tracking (LQT) problems and Euclidean projections onto sets. These simpler problems can be solved in parallel and then coupled using the constraints. To validate our solver, we run it on a hover-linearized 3D quadrotor and show a speed-up of up to 98x over MOSEK and up to 2224x over SCS. socx also solves horizons up to N = 1120, whereas MOSEK runs out of memory at N = 320. We present ablations to isolate the key components that enable the speed-up.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Motion planning is a fundamental problem in robotics, as it requires finding an optimal path from the initial to the final state that minimizes length or control effort, is feasible, and avoids obstacles. Autonomous systems such as unmanned aerial vehicles and spacecrafts, face uncertainties, e.g., wrench perturbations, estimation noise, during tasks like safe exploration. Therefore, rather than a single path, the problem becomes one of finding a distribution over paths such that the probability of failure is bounded.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Stochastic motion planning is an example of stochastic optimal control, and covariance steering solves such problems by designing feedback to control the state distribution, specifically the mean and covariance, from an initial to a final distribution in a finite time horizon. Covariance steering has many applications in robotics and aerospace. However, to the best of the authors' knowledge, analytically optimal results are only known for unconstrained cases. For the constrained cases, numerical optimization methods exist that use feedback parameterization, yielding a nonconvex optimization problem with $O(Nn_{x}(n_{u}+n_{x}))$ variables. Computationally efficient formulations approximate the constraints, thereby shrinking the feasible set and yielding suboptimal solutions. Recent developments in lifted representations yield problems that can exactly represent linear chance and terminal covariance constraints, with convex approximations for quadratic chance constraints, but are computationally prohibitive as the number of variables grows as $O(N^{2}n_{w}(n_{u}+n_{x}))$.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Parallelization introduces a new dimension to algorithm design, enabling new problems to be solved in real time. Batching refers to solving multiple instances of the same problem; it increases the number of solves in a given time, but it neither speeds up a single solve nor directly enables solving longer horizons. In contrast, temporal parallelization speeds up a single solve by representing the backward Riccati recursion and the forward rollout as associative scans, reducing their span from $O(N)$ to $O(\log N)$, an approach used in GPU-accelerated iterative linear-quadratic regulator (iLQR) for legged robots.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

The alternating direction method of multipliers (ADMM) is a distributed optimization algorithm that has become the backbone of several GPU-based convex solvers, but they are generic and do not exploit the full optimal control structure. Being relatively immature, they support fewer constraint types. For example, cuOSQP handles only quadratic programs, and cuClarabel restricts the dimension of semidefinite blocks. The splitting conic solver (SCS) with GPU linear solver (cuDSS in backend) supports both second-order cone constraints and semidefinite constraints, but solves the generic Karush-Kuhn-Tucker (KKT) system and does not parallelize independent constraint projections.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

ADMM has also been specialized for control under uncertainty on GPUs, for robust nonlinear model predictive control and robust trajectory optimization. As robust approaches assume bounded disturbances and account for worst-case uncertainty, they lead to overconservatism and infeasibility when the uncertainty is unbounded. This literature gap is further explained in Table I.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Addressing these limitations, we present socx: GPU-accelerated algorithm implemented in JAX that solves chance-constrained stochastic optimal control by exploiting the lifted convex formulation's structure and achieves minimal conservatism.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

The key contributions are: (i) a variable split that breaks the problem into independent LQT problems and closed-form parallel projection operations, (ii) an operator split of linear-quadratic tracking (LQT), p-ric and p-lqt that enables sharing gains across stochastic channels, uses associative scans for efficient parallelization and is 2.5--4.0$\times$ faster per iteration than a sequential LQT, 2.2--7.5$\times$ faster than a condensed KKT (Table IV), (iii) a small projection operation for the terminal linear matrix inequality (LMI) constraint via an $n_{x}\times n_{x}$ Gram eigendecomposition instead of an SVD of the $n_{x}\times n_{e}(N)$ factor or a PSD projection of size $n_{x}+n_{e}(N)$, which is 22--216$\times$ faster per call than the Schur-complement PSD projection, and (iv) validation on 3D linearized quadrotor dynamics demonstrating speed-ups of

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

7--98$\times$ over MOSEK at $10^{-5}$ ($N=40$--$240$), 47--2224$\times$ faster than SCS+cuDSS. socx solves long-horizon up to $N=1120$, whereas MOSEK runs out of memory at $N=320$ and SCS+cuDSS times out at $N=640$.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

We first review the background on the lifted convex formulation of stochastic optimal control in Sec. II and formulate parallel operators in Sec. III. Then, socx is presented in Sec. IV, with simulations and ablations in Sec. V followed by the conclusion.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

The finite-horizon stochastic optimal control problem is

<!-- chunk {"id": "body-0013", "role": "body", "section": "II-A Lifted Representation", "weight": 1.0} -->

For Gaussian variables, the linear chance constraints admit the exact second-order cone representation where $\zeta_{x,i,k}=\Phi_{\mathcal{N}}^{-1}(1-\epsilon_{x,i,k})$ and $\zeta_{u,i,k}=\Phi_{\mathcal{N}}^{-1}(1-\epsilon_{u,i,k})$.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-A Lifted Representation", "weight": 1.0} -->

The terminal covariance bound is equivalent to The quadratic chance constraint admits the conservative LMI approximation or the trace approximation Their relative conservatism is discussed.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-B Convex Reformulation", "weight": 1.0} -->

Substituting the lifted representation gives the deterministic convex problem

<!-- chunk {"id": "body-0016", "role": "body", "section": "III-A Parallel Associative Scan", "weight": 1.0} -->

The associative property states that the grouping of operations does not matter, i.e., for an operator $\mathbin{{\bullet}}$, $a\mathbin{{\bullet}}(b\mathbin{{\bullet}}c)=(a\mathbin{{\bullet}}b)\mathbin{{\bullet}}c$ holds. Defining associative operations allows to compute $(a_{1},\ a_{1}\mathbin{{\bullet}}a_{2},\ \dots,\ a_{1}\mathbin{{\bullet}}\cdots\mathbin{{\bullet}}a_{n})$ from $(a_{1},\dots,a_{N})$ in $O(\log N)$ span as opposed to a sequential recursion in $O(N)$ span.

<!-- chunk {"id": "body-0017", "role": "body", "section": "III-A Parallel Associative Scan", "weight": 1.0} -->

To compute the rollouts of a dynamical system with specified feedback matrices, the following recursion is defined: $y_{k+1}=M_{k}y_{k}+v_{k}$, called an affine recurrence. This can be expressed as an associative operator, with the $k$-th element being $(M_{k},v_{k})$, and the operation being For prediction horizon $N$, this enables the computation of rollouts in $O(\log N)$ span, instead of $O(N)$. The price is paid because it requires additional operations and memory to store the intermediate matrix.

<!-- chunk {"id": "body-0018", "role": "body", "section": "III-B The Parallel LQT Operator", "weight": 1.0} -->

We denote the value function at time step $k$, the minimum cost of starting at state $\chi$ at time $k$, as Firstly, $P_{k}$ can be obtained from $\mathcal{Q}$ using associative scan and then the feedback matrix, $K_{k}$ can be constructed using the relation: We package this as an operator, p-ric, which has $O(\log N)$ span, $O\big(N(n_{x}^{3}+n_{u}^{3})\big)$ work and $O(Nn_{x}^{2})$ memory, Additionally, following Bellman optimality, $(P_{k},K_{k})$ depend only on $(A,B,\tilde{Q},\tilde{R})_{k:N}$, so an instance that starts at $k_{0}>0$ can use the same solve.

<!-- chunk {"id": "body-0019", "role": "body", "section": "III-B The Parallel LQT Operator", "weight": 1.0} -->

Using the feedback matrix, the linear term of the value function, $p_{k}$, can be computed using $\mathcal{L}$ as the recursion which is an affine recurrence relation in $p_{k}$, with $p_{N}=\tilde{q}_{N}$.

<!-- chunk {"id": "body-0020", "role": "body", "section": "III-B The Parallel LQT Operator", "weight": 1.0} -->

This can be obtained in $O(\log N)$ as defined in Section III-A. The feedforward input $k^{\mathrm{ff}}$ can be computed as Now, as the control input is $\omega_{k}=K_{k}\chi_{k}+k^{\mathrm{ff}}_{k}$ and the optimal states can be defined using the affine recurrence relation, as the initial state is given: Combining the two affine recurrences and, we package it as an operator: For fixed $(\mathcal{Q},P,K)$, the map $\mathcal{L}\mapsto(\chi,\omega)$ given by is *linear* in $(\chi_{k_{0}},\tilde{q},\tilde{r})$.

<!-- chunk {"id": "body-0021", "role": "body", "section": "III-B The Parallel LQT Operator", "weight": 1.0} -->

If it is invoked $W$ times, in parallel, with shared $(\mathcal{Q},P,K)$ then it has $O(\log N)$ span, $O\big(Nn_{x}^{3}+WNn_{x}^{2}\big)$ work and $O(WNn_{x})$ memory.

<!-- chunk {"id": "body-0022", "role": "body", "section": "III-B The Parallel LQT Operator", "weight": 1.0} -->

Fig. 1: Steps of ADMM in socx. In one iteration, the θ-update solves mean and stochastic columns’ LQT problems in parallel, followed by the z-update, which projects every chance-constraint cone and the terminal covariance ball in parallel.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Method", "weight": 1.0} -->

In this section, we present socx by describing (i) the structure of Problem 2. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX"); (ii) ADMM with the variable split; (iii) the $\theta$-update using p-ric/p-lqt operations; and (iv) the $z$-update as closed-form projections for second-order cone and covariance constraint, as summarized in Figure 1. The resulting solver, socx, does not require Jacobians, KKT matrices, or dense constraint operators.

<!-- chunk {"id": "body-0024", "role": "body", "section": "IV-A Structure of the Lifted Problem", "weight": 1.0} -->

The number of variables in Problem 2. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX") grows as $O(N^{2})$ because of the new elements in the stochastic basis. However, the problem is highly structured.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-A Structure of the Lifted Problem", "weight": 1.0} -->

*Cost separation.* In the lifted cost function (14a. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")), the stochastic columns appear through the same matrices, $Q_{k}$ and $R_{k}$, and there are no coupling terms across columns. $\operatorname{Tr}\!\left(Q_{k}\Psi_{k}\Psi_{k}^{\top}\right)=\sum_{c}\|\varsigma^{(c)}_{k}\|_{Q_{k}}^{2}$, and likewise for $R_{k}$ and $V_{k}$. The mean variables aren't coupled with the stochastic columns in the lifted cost function.

<!-- chunk {"id": "body-0026", "role": "body", "section": "IV-A Structure of the Lifted Problem", "weight": 1.0} -->

*Coupling constraints.* Second-order cone constraints couple the mean and stochastic channels (14c. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")). The quadratic and the linear matrix inequality constraint couples the stochastic columns (14d. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")).

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-A Structure of the Lifted Problem", "weight": 1.0} -->

Dynamics and cost are separable and coupled only through the constraints; therefore, this motivates an optimization algorithm that allows solving subproblems and pooling using the constraints. This structure is what ADMM is designed to exploit when an appropriate variable split is used.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B ADMM & Variable Splitting", "weight": 1.0} -->

We review ADMM, a popular algorithm for distributed convex optimization, and then define a variable split. ADMM is well-suited to large-scale problems and combines decomposability with superior convergence properties. It solves problems of the form by formulating the augmented Lagrangian $L_{\rho}(\theta,z,y)=f(\theta)+g(z)+y^{\top}(\mathcal{M}\theta+{\mathcal{E}}z-c)+\frac{\rho}{2}\|\mathcal{M}\theta+{\mathcal{E}}z-c\|_{2}^{2}$, and iterating over the update steps Introducing the scaled dual variable $u:=y/\rho$ and completing the squares, the last two terms of the augmented Lagrangian, for the case ${\mathcal{E}}=-I$, become This squared penalty term turns the $\theta$-update into an LQT.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B ADMM & Variable Splitting", "weight": 1.0} -->

*Variable splitting.* Collect the primal variables as For each cone constraint, we introduce a split variable whose size matches the cone. Let $z_{x,i,k},z_{u,i,k}\in\mathbb{R}^{1+n_{e}(k)}$ correspond to the state and control cone constraint, defined as Additionally, depending on the terminal constraint, either or, the constraint takes the form $\Psi_{N}\Psi_{N}^{\top}\preceq\bar{\Sigma}$, with $\bar{\Sigma}=\Sigma_{f}$ or $\bar{\Sigma}=\zeta_{Q}^{-1}Q_{\text{CC}}$ respectively.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Remark 1", "weight": 1.0} -->

The discussion is limited to the linear matrix inequality as the trace relaxation appears as a quadratic constraint that can be expressed as second-order cone constraint.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Remark 1", "weight": 1.0} -->

Splitting methods handle a convex constraint set $\mathcal{C}$ by moving it out of the smooth objective and into the indicator function which is convex and closed whenever $\mathcal{C}$ is. Hence, resulting in the following ADMM split of Problem 2.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Remark 1", "weight": 1.0} -->

}$ | $\displaystyle\mathcal{M}\theta-z=0$ | | | where $\mathcal{K}_{n}={\{(t,s)\in\mathbb{R}\times\mathbb{R}^{n}:\|s\|_{2}\leq t\}}$ for the second-order cone constraints and $\mathcal{B}:=\{Z\in\mathbb{R}^{n_{x}\times n_{e}(N)}:\|Z\|_{2}\leq 1\}$ for the terminal covariance constraint. Under this split, the $\theta$-update becomes independent LQT solves and the $z$-update becomes closed-form set projections as described in the next subsections.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Remark 1", "weight": 1.0} -->

The value of $\rho$ determines the convergence rate, and adaptive algorithms help reduce the number of iterations by scaling $\rho$ based on the residuals thereby eliminating the need to hand-tune $\rho$ and driving the residuals to a comparable magnitude, with the safeguards $\underline{\kappa}=1/2$, $\overline{\kappa}=2$.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Remark 2 (Over-relaxation)", "weight": 1.0} -->

A standard empirical accelerator is over-relaxation, which substitutes $\mathcal{M}\theta^{j+1}$ with ${\alpha_{\mathrm{or}}}\mathcal{M}\theta^{j+1}+(1-{\alpha_{\mathrm{or}}})(c-{\mathcal{E}}z^{j})$ in the $z$- and $u$-updates. Convergence is retained for ${\alpha_{\mathrm{or}}}\in$, and ${\alpha_{\mathrm{or}}}\in[1.5,1.8]$ improves the linear rate at no per-iteration cost.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-C $\\theta$-update as Independent LQT Invocations", "weight": 1.0} -->

Under the split, the $\theta$-update step (28a) keeps the lifted dynamics as equality constraint, here, $\tau:=z^{j}-u^{j}$. For all the columns, the added penalty term is a sum of squares of components of $\mathcal{M}\theta$ that acts on $(\mu,\nu,\Psi,V)$ column-wise, without any cross-column coupling. Hence, $\theta$-update splits into $1+n_{e}(N)$ independent instances of LQT solves, consisting of one mean channel $(\chi,\omega)\mapsto(\mu,\nu)$ and $n_{e}(N)$ stochastic channels $(\chi,\omega)\mapsto(\varsigma^{(c)},\upsilon^{(c)})$.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-C $\\theta$-update as Independent LQT Invocations", "weight": 1.0} -->

Hence, the defined operators can be used to solve this step with the arguments $(\mathcal{Q},\mathcal{L})$ described in this subsection and summarized in Table II.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-C $\\theta$-update as Independent LQT Invocations", "weight": 1.0} -->

*Quadratic data.* Collecting the base cost and the $\rho$-penalty gives the augmented stage weights Here, $\boldsymbol{1}$ is an indicator function which is $1$ if $k\in T_{wp}$, otherwise $0$. And $\tilde{Q}^{\mu},\tilde{Q}^{\varsigma}(\tilde{R}^{\mu},\tilde{R}^{\varsigma})$ are the quadratic costs for the state (control) in the mean and stochastic channels. They differ in the quadratic costs because of the different way the chance constraints show up and due to the waypoint costs on the mean. Additionally, the terminal covariance constraint only shows up for the stochastic channels.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-C $\\theta$-update as Independent LQT Invocations", "weight": 1.0} -->

*Linear data.* The ADMM target $\tau$ enters only through linear terms, and differs across each of the stochastic channel. Let the scalar and vector parts of the cone $(i,k)$ be denoted by $(\tau^{t}_{i,k},\tau^{s}_{i,k})$, and let $T$ be the target of the terminal ball. To obtain the linear terms, $\tilde{q},\tilde{r}$, the penalty in together with the two reference-tracking terms of (14a. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")) is expanded: *Dynamics data.* The dynamics equations are shared as described for the stochastic channels in with different initial conditions, and for the mean channels as defined in (9a).

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-C $\\theta$-update as Independent LQT Invocations", "weight": 1.0} -->

*Invocation.* The first step in $\theta$-update is evaluated as parallel Ricatti scans: followed by affine recurrances scans that use the same feedback gains for the stochastic channels: where is evaluated only when $\rho$ changes, and | | $\displaystyle\mathcal{Q}^{\mu}$ | $\displaystyle:=\big(A,\,B,\,\tilde{Q}^{\mu},\,\tilde{R}^{\mu}\big),\quad\mathcal{Q}^{\varsigma}:=\big(A,\,B,\,\tilde{Q}^{\varsigma},\,\tilde{R}^{\varsigma}\big),$ | | \(41\) | | | $\displaystyle\mathcal{L}^{\mu}$ | $\displaystyle:=\big(0,\ \mu_{0}^{\star},\

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-C $\\theta$-update as Independent LQT Invocations", "weight": 1.0} -->

\tilde{q}^{\mu}_{0:N},\ \tilde{r}^{\mu}_{0:N-1}\big),$ | | | | | $\displaystyle\mathcal{L}^{(c)}$ | $\displaystyle:=\big(k_{c},\ \varsigma^{(c)}_{k_{c}},\ \tilde{q}^{\varsigma,(c)}_{k_{c}:N},\ \tilde{r}^{\varsigma,(c)}_{k_{c}:N-1}\big).$ | | | Hence, socx solves LQT many times with shared gains, rather than formulating a single large conic program. p-ric calls / ρ update p-lqt calls / iteration TABLE II: p-ric and p-lqt arguments with shared (Ak, Bk).

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-D $z$-update as Parallel Projections", "weight": 1.0} -->

In the minimization problem of $z$-update, when the cost $g$ is a sum of indicators, the update reduces to the proximal operator of the individual indicator, i.e. the Euclidean projection, The projections are executed in parallel because the sets are independent; i.e., no variable is projected in both sets simultaneously.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-D $z$-update as Parallel Projections", "weight": 1.0} -->

*Second-order cone constraints.* For the projection to the set $\mathcal{K}_{n}$, we obtain Therefore, each of $z_{x,i,k}$, similarly for $z_{u,i,k}$, is updated as: here, $\mathcal{M}_{x,i,k}$ is as defined in and $u_{x,i,k}$ is the corresponding component of $u$.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-D $z$-update as Parallel Projections", "weight": 1.0} -->

(a) Helix through a tapering corridor (b) Zig-zag climb through a room (c) Out and back through a room Fig. 2: 3D quadrotor trajectories computed with socx, with random wrench perturbations, chance constraints on position & actuator limits and terminal covariance constraint (nx = 12, nw = 6, nu = 4, N = 80, Δt = 0.1).

<!-- chunk {"id": "body-0044", "role": "body", "section": "Numerical Simulations", "weight": 1.0} -->

In this section, we present numerical simulations with ablations, run on a system with an Intel Core Ultra 9 285K (64GB RAM) and an RTX 5080 (16GB VRAM). To demonstrate the efficacy of socx, we consider a hover-linearized quadrotor with state $(p,v,\phi,\theta,\psi,\omega)\in\mathbb{R}^{12}$, inputs $(\Delta T,\tau_{x},\tau_{y},\tau_{z})\in\mathbb{R}^{4}$, and noise $\mathbf{w}_{k}\sim\mathcal{N}\!\left(0,I_{6}\right)$ entering as forces and torques, with Euler discretization and $\Delta t=0.1$s.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Numerical Simulations", "weight": 1.0} -->

We consider three different setups: a helix in a tapering corridor (13 waypoints), a zig-zag climb, and an out-and-back (4 waypoints each), shown in Figure 2. At $N=40$, we reduce the waypoints to 3, 2, and 2, respectively, as the 4-s horizon is too short to fly through all of them.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Numerical Simulations", "weight": 1.0} -->

The walls are represented as six half-plane linear chance constraints in position $\epsilon_{x}=0.05$, and actuator limits are imposed as both an upper and lower limit with $\epsilon_{u}=0.05$ at each time step. The terminal state has a position-covariance constraint with $\Sigma_{f}=(0.12\,\mathrm{m})^{2}I_{3}$. A selector matrix of appropriate size can be introduced to impose such a terminal covariance constraint. A quadratic penalty on state and control input is imposed. The waypoint and goal terms act only on the mean state.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-A socx vs. MOSEK vs. SCS+cuDSS: Tolerance vs. Solve Time", "weight": 1.0} -->

For baseline comparisons, we report the internal solve times of MOSEK and SCS (cuDSS), both called through CVXPY. socx's measured time excludes JAX's just-in-time (JIT) compilation. Figure 3 and Table III compare the solve times. Compared to MOSEK, the speed-up grows from 7.2--7.9$\times$ at $N=40$ to 57--98$\times$ at $N=240$ because MOSEK's time grows faster than socx. MOSEK runs out of memory at $N=320$, while socx solves $N=1120$ in 145 s on average. As MOSEK is an interior-point method, its solve time does not vary much with tolerance, unlike socx which is a first-order method. We observe that socx remains faster at tight tolerances, but by a smaller margin. At $N=160$ the speed-up is 37--53$\times$ at $10^{-5}$ and still 12--14$\times$ at $10^{-7}$.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-A socx vs. MOSEK vs. SCS+cuDSS: Tolerance vs. Solve Time", "weight": 1.0} -->

SCS (cuDSS), a GPU-based first-order method, is 47--2224$\times$ slower than socx and slower than MOSEK for $N\geq 80$. We additionally observe that SCS times out at a 10,000s time cap for $N\geq 640$. In Table III, $\frac{P_{\mathrm{viol}}}{\epsilon}$ denotes the probability of violation divided by the allowed violation. A value close to 1 indicates that the constraints are active, and a value greater than 1 quantifies the violation.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-A socx vs. MOSEK vs. SCS+cuDSS: Tolerance vs. Solve Time", "weight": 1.0} -->

Fig. 3: Solve time vs. (a) tolerance at fixed N = 160 and (b) horizon at fixed ϵ = 10−5 socx (Ours), GPU SCS+cuDSS, GPU out of memory (50GB cap) out of memory (50GB cap) time out (10,000s cap) TABLE III: 3D quadrotor at tolerance 10−5: mean ± max. deviation over the three setups of Figure 2.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-B $\\theta$-update: LQT ablations", "weight": 1.0} -->

Table IV compares the per-iteration cost of the parallel LQT update with three alternatives. Sequential Riccati updates have $O(N)$ span and use 2.5--4.9$\times$ less memory, but are 2.5--4.0$\times$ slower. The condensed KKT update uses 3.9--9.5$\times$ less memory but is 2.2--7.5$\times$ slower, and its time grows $3.9\times$ and $6.4\times$ per doubling of $N$. The key comparison is with a per-column loop that does not exploit the fact that the stochastic columns share $\mathcal{Q}$ and therefore $(P,K)$, so the gains cannot be reused (39b). It is 6.9--14.8$\times$ slower and uses 4.8--9.7$\times$ more memory than the shared-gain update, and both gaps widen as $N$ grows.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-B $\\theta$-update: LQT ablations", "weight": 1.0} -->

θ-update: per iteration Parallel LQT (Ours) Terminal-LMI projection: per call Gram eigh (Ours) TABLE IV: Ablations on the helix setup at tolerance 10−5.

<!-- chunk {"id": "body-0052", "role": "body", "section": "V-C $z$-update: Covariance ablations", "weight": 1.0} -->

We consider three different ways to project onto the terminal covariance constraint. A generic conic solver must lift it to an LMI constraint of size $(n_{x}+W)\times(n_{x}+W)$ as follows with $W:=n_{e}(N)$ and project onto $\mathbb{S}^{+}_{n_{x}+W}$ with an eigendecomposition of cost $O((n_{x}+W)^{3})$. However, socx works with spectral-norm ball projections using the $n_{x}\times n_{x}$ matrix. We also compare against it by computing the SVD of the full matrix $X$, which has the same asymptotic complexity but a larger constant.

<!-- chunk {"id": "body-0053", "role": "body", "section": "V-C $z$-update: Covariance ablations", "weight": 1.0} -->

In Table IV, the Gram eigendecomposition takes 0.39--0.42 ms per call, nearly independent of $N$ over this range; the SVD is 2.4--2.5$\times$ slower, and the Schur-complement PSD projection is 22--216$\times$ slower, with the gap growing with $N$.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Remark 3", "weight": 1.0} -->

Batching can be used to increase solve throughput at the expense of added latency by solving multiple instances in parallel, which often increases the individual solve time.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We presented socx, a GPU-accelerated JAX implementation for solving linear stochastic optimal control with exact representations for linear chance constraints and terminal covariance constraints, with approximate representations for quadratic chance constraints. The proposed solver exploits the structure of the lifted convex representation by using ADMM to split the problem into subproblems that can be solved in closed form. The $\theta$-update becomes a set of independent linear quadratic tracking problems, and the $z$-update becomes parallel projections. We introduced a spectral ball projection for the terminal covariance constraint to reduce computation time.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Conclusion", "weight": 1.5} -->

The proposed algorithm is validated on a 3D hover linearized quadrotor with different waypoint configurations. Compared to convex solvers for the same problem, we observe speed-ups of up to $98\times$ compared to MOSEK and $2224\times$ compared to SCS at $10^{-5}$ tolerance. The proposed approach can also solve for longer horizons of up to $N=1120$, compared with $N=320$ for the baselines. Additionally, we presented ablations of the $\theta$-update and the $z$-update to further isolate components of the observed speed-ups.
