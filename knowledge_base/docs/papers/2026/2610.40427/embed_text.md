<!-- arxiv-full-text:v1 {"arxiv_id": "2610.40427", "source": "arxiv-html"} -->

## Introduction

Motion planning is a fundamental problem in robotics, as it requires finding an optimal path from the initial to the final state that minimizes length or control effort, is feasible, and avoids obstacles. Autonomous systems such as unmanned aerial vehicles and spacecrafts, face uncertainties, e.g., wrench perturbations, estimation noise, during tasks like safe exploration. Therefore, rather than a single path, the problem becomes one of finding a distribution over paths such that the probability of failure is bounded.

Stochastic motion planning is an example of stochastic optimal control, and covariance steering solves such problems by designing feedback to control the state distribution, specifically the mean and covariance, from an initial to a final distribution in a finite time horizon. Covariance steering has many applications in robotics and aerospace. However, to the best of the authors' knowledge, analytically optimal results are only known for unconstrained cases. For the constrained cases, numerical optimization methods exist that use feedback parameterization, yielding a nonconvex optimization problem with $O(Nn_{x}(n_{u}+n_{x}))$ variables. Computationally efficient formulations approximate the constraints, thereby shrinking the feasible set and yielding suboptimal solutions. Recent developments in lifted representations yield problems that can exactly represent linear chance and terminal covariance constraints, with convex approximations for quadratic chance constraints, but are computationally prohibitive as the number of variables grows as $O(N^{2}n_{w}(n_{u}+n_{x}))$.

Parallelization introduces a new dimension to algorithm design, enabling new problems to be solved in real time. Batching refers to solving multiple instances of the same problem; it increases the number of solves in a given time, but it neither speeds up a single solve nor directly enables solving longer horizons. In contrast, temporal parallelization speeds up a single solve by representing the backward Riccati recursion and the forward rollout as associative scans, reducing their span from $O(N)$ to $O(\log N)$, an approach used in GPU-accelerated iterative linear-quadratic regulator (iLQR) for legged robots.

TABLE I: Comparison with related work. CS: covariance steering. Problem class: Gaussian noise (Gau.), exact linear chance constraints (CC), covariance LMI (LMI), convex (Cvx). Solver structure: exploits OCP structure (OCP), time-parallel O(log N) span (log N), parallel within one problem (Par.), batches across problems (Bat.), GPU. ✓: yes,: partial or only some works in the group, ×: no, –: not applicable.

The alternating direction method of multipliers (ADMM) is a distributed optimization algorithm that has become the backbone of several GPU-based convex solvers, but they are generic and do not exploit the full optimal control structure. Being relatively immature, they support fewer constraint types. For example, cuOSQP handles only quadratic programs, and cuClarabel restricts the dimension of semidefinite blocks. The splitting conic solver (SCS) with GPU linear solver (cuDSS in backend) supports both second-order cone constraints and semidefinite constraints, but solves the generic Karush-Kuhn-Tucker (KKT) system and does not parallelize independent constraint projections.

ADMM has also been specialized for control under uncertainty on GPUs, for robust nonlinear model predictive control and robust trajectory optimization. As robust approaches assume bounded disturbances and account for worst-case uncertainty, they lead to overconservatism and infeasibility when the uncertainty is unbounded. This literature gap is further explained in Table I.

Addressing these limitations, we present socx: GPU-accelerated algorithm implemented in JAX that solves chance-constrained stochastic optimal control by exploiting the lifted convex formulation's structure and achieves minimal conservatism. The key contributions are: (i) a variable split that breaks the problem into independent LQT problems and closed-form parallel projection operations, (ii) an operator split of linear-quadratic tracking (LQT), p-ric and p-lqt that enables sharing gains across stochastic channels, uses associative scans for efficient parallelization and is 2.5--4.0$\times$ faster per iteration than a sequential LQT, 2.2--7.5$\times$ faster than a condensed KKT (Table IV), (iii) a small projection operation for the terminal linear matrix inequality (LMI) constraint via an $n_{x}\times n_{x}$ Gram eigendecomposition instead of an SVD of the $n_{x}\times n_{e}(N)$ factor or a PSD projection of size $n_{x}+n_{e}(N)$, which is 22--216$\times$ faster per call than the Schur-complement PSD projection, and (iv) validation on 3D linearized quadrotor dynamics demonstrating speed-ups of 7--98$\times$ over MOSEK at $10^{-5}$ ($N=40$--$240$), 47--2224$\times$ faster than SCS+cuDSS. socx solves long-horizon up to $N=1120$, whereas MOSEK runs out of memory at $N=320$ and SCS+cuDSS times out at $N=640$.

We first review the background on the lifted convex formulation of stochastic optimal control in Sec. II and formulate parallel operators in Sec. III. Then, socx is presented in Sec. IV, with simulations and ablations in Sec. V followed by the conclusion.

Notation: Boldface letters denote random variables (e.g., $\mathbf{x}_{k},\mathbf{u}_{k},\mathbf{e},\mathbf{w}_{k}$). $\mathbb{S}^{++}_{n}$ ($\mathbb{S}^{+}_{n}$) is the cone of $n\times n$ positive definite (semidefinite) matrices, $I_{n}$ is the identity, and $\|x\|_{A}^{2}=x^{\top}Ax$ for $A\in\mathbb{S}^{++}_{n}$. $\operatorname{Tr}\!\left(\cdot\right)$, $\mathbb{E}\!\left[\cdot\right]$, and $\operatorname{var}\!\left(\cdot\right)$ denote the trace, expectation, and variance. $\mathcal{N}\!\left(\mu,\Sigma\right)$ is a Gaussian with mean $\mu$ and covariance $\Sigma$, and $\Phi_{\mathcal{N}}(\cdot)$ and $\Phi_{\chi^{2}_{n}}(\cdot)$ are the CDFs of the standard Gaussian and the chi-squared distribution with $n$ degrees of freedom.

## Background: Stochastic Control

We consider the discrete-time stochastic linear time-varying system where $\mathbf{x}_{k}\in\mathbb{R}^{n_{x}}$, $\mathbf{u}_{k}\in\mathbb{R}^{n_{u}}$, and $\mathbf{w}_{k}\in\mathbb{R}^{n_{w}}$ over a horizon $N$.

### Assumption 1

The initial state and process noises are mutually independent Gaussian random variables, $\mathbb{E}\!\left[\mathbf{w}_{i}\mathbf{w}_{j}^{\top}\right]=\delta_{ij}I_{n_{w}}$ and $\mathbb{E}\!\left[\mathbf{w}_{i}\mathbf{x}_{0}^{\top}\right]=0$. The control $\mathbf{u}_{k}$ is causal and affine in $\mathbf{x}_{0},\mathbf{w}_{0},\ldots,\mathbf{w}_{k-1}$; this policy class is denoted $\Pi_{\mathrm{affine}}$.

Linear chance constraints on the state and control are with $a_{i,k}\in\mathbb{R}^{n_{x}}$, $\alpha_{i,k}\in\mathbb{R}^{n_{u}}$, $b_{i,k},\beta_{i,k}\in\mathbb{R}$, and $\epsilon_{x,i,k},\epsilon_{u,i,k}\in[0,0.5)$. We additionally consider the terminal quadratic chance constraint and the terminal covariance bound where $Q_{\text{CC}},\Sigma_{f}\in\mathbb{S}^{++}_{n_{x}}$ and $\epsilon_{N}\in$.

The finite-horizon stochastic optimal control problem is

### Problem 1 (Linear Stochastic Optimal Control)

subject to and for all $k\in\{0,1,\ldots,N-1\}$. Here $Q_{k},Q_{N},Q_{\star}\succeq 0$, $R_{k}\succ 0$, $x^{\star}\in\mathbb{R}^{n_{x}}$ is the terminal target, and $\mu_{l}^{\star}\in\mathbb{R}^{n_{x}}$ are waypoint targets for $l\in T_{wp}\subseteq\{0,1,\ldots,N\}$.

### II-A Lifted Representation

Under Assumption 1, the state and control remain jointly Gaussian. Introduce the independent Gaussian basis where $\mathbf{x}_{0}=\mu_{0}^{\star}+\Psi_{0}^{\star}\mathbf{e}^{}$. Then $\mathbf{e}^{(k)}\sim\mathcal{N}\!\left(0,I_{n_{e}(k)}\right)$ with $n_{e}(k):=n_{x}+kn_{w}$, and with $\mu_{k}\in\mathbb{R}^{n_{x}}$, $\nu_{k}\in\mathbb{R}^{n_{u}}$, $\Psi_{k}\in\mathbb{R}^{n_{x}\times n_{e}(k)}$, and $V_{k}\in\mathbb{R}^{n_{u}\times n_{e}(k)}$. Thus with analogous expressions for $\mathbf{u}_{k}$.

The lifted dynamics are \[10, Lemma 2\] with $\mu_{0}=\mu_{0}^{\star}$ and $\Psi_{0}=\Psi_{0}^{\star}$.

For Gaussian variables, the linear chance constraints admit the exact second-order cone representation where $\zeta_{x,i,k}=\Phi_{\mathcal{N}}^{-1}(1-\epsilon_{x,i,k})$ and $\zeta_{u,i,k}=\Phi_{\mathcal{N}}^{-1}(1-\epsilon_{u,i,k})$.

The terminal covariance bound is equivalent to The quadratic chance constraint admits the conservative LMI approximation or the trace approximation Their relative conservatism is discussed.

### II-B Convex Reformulation

Substituting the lifted representation gives the deterministic convex problem

### Problem 2 (Lifted Convex Reformulation)

| | $\begin{split}\min_{\mu,\nu,\Psi,V}J={}&\sum_{k=0}^{N-1}\left(\|\mu_{k}\|_{Q_{k}}^{2}+\operatorname{Tr}\!\left(Q_{k}\Psi_{k}\Psi_{k}^{\top}\right)\right)\\ | | (14a) | | | &+\sum_{k=0}^{N-1}\left(\|\nu_{k}\|_{R_{k}}^{2}+\operatorname{Tr}\!\left(R_{k}V_{k}V_{k}^{\top}\right)\right)\\ | | | | | &+\|(\mu_{N}-x^{\star})\|_{Q_{N}}^{2}+\operatorname{Tr}\!\left(Q_{N}\Psi_{N}\Psi_{N}^{\top}\right)\\ | | | | | &+\sum_{i\in T_{wp}}\|(\mu_{i}-\mu_{i}^{\star})\|_{Q_{\star}}^{2}.\end{split}$ | | |

### Theorem 1 (Exact Convex Reformulation)

\[10, Theorem 1\] Under Assumption 1, Problem 2. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX"), restricted to and, is an exact deterministic convex reformulation of Problem 1. ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX"): the two problems have equivalent costs and feasible affine policies.

### Proposition 1 (Conservative Approximation of QCCs)

\[10, Proposition 1\] Both and are sufficient approximations of; neither uniformly dominates the other.

## Background: Parallel Primitives

In this section, we review parallel primitives that are packaged as an operator, p-lqt, for solving the Linear-Quadratic Tracking (LQT) problem using an associative-scan that evaluates in $O(\log N)$ span that is invoked for mean and stochastic channels in Section IV.

### III-A Parallel Associative Scan

The associative property states that the grouping of operations does not matter, i.e., for an operator $\mathbin{{\bullet}}$, $a\mathbin{{\bullet}}(b\mathbin{{\bullet}}c)=(a\mathbin{{\bullet}}b)\mathbin{{\bullet}}c$ holds. Defining associative operations allows to compute $(a_{1},\ a_{1}\mathbin{{\bullet}}a_{2},\ \dots,\ a_{1}\mathbin{{\bullet}}\cdots\mathbin{{\bullet}}a_{n})$ from $(a_{1},\dots,a_{N})$ in $O(\log N)$ span as opposed to a sequential recursion in $O(N)$ span.

To compute the rollouts of a dynamical system with specified feedback matrices, the following recursion is defined: $y_{k+1}=M_{k}y_{k}+v_{k}$, called an affine recurrence. This can be expressed as an associative operator, with the $k$-th element being $(M_{k},v_{k})$, and the operation being For prediction horizon $N$, this enables the computation of rollouts in $O(\log N)$ span, instead of $O(N)$. The price is paid because it requires additional operations and memory to store the intermediate matrix.

### III-B The Parallel LQT Operator

A finite-horizon LQT problem is defined as | | $\displaystyle\min_{\omega}$ | $\displaystyle\sum_{k=k_{0}}^{N}\big(\|\chi_{k}\|_{\tilde{Q}_{k}}^{2}-2\tilde{q}_{k}^{\top}\chi_{k}\big)+\sum_{k=k_{0}}^{N-1}\big(\|\omega_{k}\|_{\tilde{R}_{k}}^{2}-2\tilde{r}_{k}^{\top}\omega_{k}\big)$ | | \(16\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle\chi_{k+1}=A_{k}\chi_{k}+B_{k}\omega_{k},\qquad\chi_{k_{0}}\text{ given},$ | | | with $N,k_{0},\chi,\omega,A,B$ being the horizon, start step, state, control input, and transition matrices. And $\tilde{Q}\succeq 0,\tilde{R}\succ 0$ denote the quadratic costs for state and control with linear terms $\tilde{q},\tilde{r}$. Therefore, a problem is fully specified by quadratic $\mathcal{Q}$ and linear parameters $\mathcal{L}$, | | $\displaystyle\mathcal{Q}$ | $\displaystyle:=\big(A_{0:N-1},\,B_{0:N-1},\,\tilde{Q}_{0:N},\,\tilde{R}_{0:N-1}\big),$ | | \(17\) | | | $\displaystyle\mathcal{L}$ | $\displaystyle:=\big(k_{0},\,\chi_{k_{0}},\,\tilde{q}_{k_{0}:N},\,\tilde{r}_{k_{0}:N-1}\big),$ | | | here, the subscript $i:j$ denotes the set of matrices with the index varying from $i$ to $j$. The optimal law can be represented as an affine-feedback law, $\omega_{k}=K_{k}\chi_{k}+k^{\mathrm{ff}}_{k}$. Demonstrated, $\omega_{k}$ can be computed from $(\mathcal{Q},\mathcal{L})$ in $O(\log N)$ using an parallel associative scan. We will summarize only the properties and steps that we will use later.

We denote the value function at time step $k$, the minimum cost of starting at state $\chi$ at time $k$, as Firstly, $P_{k}$ can be obtained from $\mathcal{Q}$ using associative scan and then the feedback matrix, $K_{k}$ can be constructed using the relation: We package this as an operator, p-ric, which has $O(\log N)$ span, $O\big(N(n_{x}^{3}+n_{u}^{3})\big)$ work and $O(Nn_{x}^{2})$ memory, Additionally, following Bellman optimality, $(P_{k},K_{k})$ depend only on $(A,B,\tilde{Q},\tilde{R})_{k:N}$, so an instance that starts at $k_{0}>0$ can use the same solve.

Using the feedback matrix, the linear term of the value function, $p_{k}$, can be computed using $\mathcal{L}$ as the recursion which is an affine recurrence relation in $p_{k}$, with $p_{N}=\tilde{q}_{N}$. This can be obtained in $O(\log N)$ as defined in Section III-A. The feedforward input $k^{\mathrm{ff}}$ can be computed as Now, as the control input is $\omega_{k}=K_{k}\chi_{k}+k^{\mathrm{ff}}_{k}$ and the optimal states can be defined using the affine recurrence relation, as the initial state is given: Combining the two affine recurrences and, we package it as an operator: For fixed $(\mathcal{Q},P,K)$, the map $\mathcal{L}\mapsto(\chi,\omega)$ given by is *linear* in $(\chi_{k_{0}},\tilde{q},\tilde{r})$. If it is invoked $W$ times, in parallel, with shared $(\mathcal{Q},P,K)$ then it has $O(\log N)$ span, $O\big(Nn_{x}^{3}+WNn_{x}^{2}\big)$ work and $O(WNn_{x})$ memory.

Fig. 1: Steps of ADMM in socx. In one iteration, the θ-update solves mean and stochastic columns’ LQT problems in parallel, followed by the z-update, which projects every chance-constraint cone and the terminal covariance ball in parallel.

## Method

In this section, we present socx by describing (i) the structure of Problem 2. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX"); (ii) ADMM with the variable split; (iii) the $\theta$-update using p-ric/p-lqt operations; and (iv) the $z$-update as closed-form projections for second-order cone and covariance constraint, as summarized in Figure 1. The resulting solver, socx, does not require Jacobians, KKT matrices, or dense constraint operators.

### IV-A Structure of the Lifted Problem

The number of variables in Problem 2. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX") grows as $O(N^{2})$ because of the new elements in the stochastic basis. However, the problem is highly structured.

*Shared dynamics.* Let $\varsigma^{(c)}_{k}:=\Psi_{k}[:,c]$ and $\upsilon^{(c)}_{k}:=V_{k}[:,c]$ denote the columns of $\Psi$ and $V$. The following equations govern the stochastic columns $(\varsigma^{(c)},\upsilon^{(c)})$, obtained from (9b): | | | $\displaystyle\varsigma^{(c)}_{k+1}=A_{k}\varsigma^{(c)}_{k}+B_{k}\upsilon^{(c)}_{k},$ | $\displaystyle k\geq k_{c},$ | | \(25\) | | | | $\displaystyle\varsigma^{(c)}_{k}=0,\quad\upsilon^{(c)}_{k}=0,$ | $\displaystyle k<k_{c}.$ | | | The initial conditions are defined as: with $r_{c}:=(c-n_{x})\bmod n_{w}$. Similarly, the mean dynamics are independent of stochastic columns (9a).

*Cost separation.* In the lifted cost function (14a. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")), the stochastic columns appear through the same matrices, $Q_{k}$ and $R_{k}$, and there are no coupling terms across columns. $\operatorname{Tr}\!\left(Q_{k}\Psi_{k}\Psi_{k}^{\top}\right)=\sum_{c}\|\varsigma^{(c)}_{k}\|_{Q_{k}}^{2}$, and likewise for $R_{k}$ and $V_{k}$. The mean variables aren't coupled with the stochastic columns in the lifted cost function.

*Coupling constraints.* Second-order cone constraints couple the mean and stochastic channels (14c. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")). The quadratic and the linear matrix inequality constraint couples the stochastic columns (14d. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")).

Dynamics and cost are separable and coupled only through the constraints; therefore, this motivates an optimization algorithm that allows solving subproblems and pooling using the constraints. This structure is what ADMM is designed to exploit when an appropriate variable split is used.

### IV-B ADMM & Variable Splitting

We review ADMM, a popular algorithm for distributed convex optimization, and then define a variable split. ADMM is well-suited to large-scale problems and combines decomposability with superior convergence properties. It solves problems of the form by formulating the augmented Lagrangian $L_{\rho}(\theta,z,y)=f(\theta)+g(z)+y^{\top}(\mathcal{M}\theta+{\mathcal{E}}z-c)+\frac{\rho}{2}\|\mathcal{M}\theta+{\mathcal{E}}z-c\|_{2}^{2}$, and iterating over the update steps Introducing the scaled dual variable $u:=y/\rho$ and completing the squares, the last two terms of the augmented Lagrangian, for the case ${\mathcal{E}}=-I$, become This squared penalty term turns the $\theta$-update into an LQT.

*Variable splitting.* Collect the primal variables as For each cone constraint, we introduce a split variable whose size matches the cone. Let $z_{x,i,k},z_{u,i,k}\in\mathbb{R}^{1+n_{e}(k)}$ correspond to the state and control cone constraint, defined as Additionally, depending on the terminal constraint, either or, the constraint takes the form $\Psi_{N}\Psi_{N}^{\top}\preceq\bar{\Sigma}$, with $\bar{\Sigma}=\Sigma_{f}$ or $\bar{\Sigma}=\zeta_{Q}^{-1}Q_{\text{CC}}$ respectively.

### Remark 1

The discussion is limited to the linear matrix inequality as the trace relaxation appears as a quadratic constraint that can be expressed as second-order cone constraint.

Hence, the corresponding split variable $z_{N}\in\mathbb{R}^{n_{x}\times n_{e}(N)}$ is defined as $z_{N}=\mathcal{M}_{N}\theta:=\bar{\Sigma}^{-1/2}\Psi_{N}$. Collecting the split variables, $z:=\{z_{x,i,k},z_{u,i,k},z_{N}\}$, an affine operator can be defined as $\mathcal{M}\theta=z$.

Splitting methods handle a convex constraint set $\mathcal{C}$ by moving it out of the smooth objective and into the indicator function which is convex and closed whenever $\mathcal{C}$ is. Hence, resulting in the following ADMM split of Problem 2. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX"): | | $\displaystyle f(\theta)$ | $\displaystyle=J(\theta)+\mathbb{I}_{\text{eq:lifted_dynamics}}(\theta),$ | | \(32\) | | | $\displaystyle g(z)$ | $\displaystyle=\sum_{i,k}\mathbb{I}_{\mathcal{K}_{n_{e}(k)}}(z_{x,i,k})+\sum_{i,k}\mathbb{I}_{\mathcal{K}_{n_{e}(k)}}(z_{u,i,k})+\mathbb{I}_{\mathcal{B}}(z_{N}),$ | | | | | $\displaystyle\text{s.t. }$ | $\displaystyle\mathcal{M}\theta-z=0$ | | | where $\mathcal{K}_{n}={\{(t,s)\in\mathbb{R}\times\mathbb{R}^{n}:\|s\|_{2}\leq t\}}$ for the second-order cone constraints and $\mathcal{B}:=\{Z\in\mathbb{R}^{n_{x}\times n_{e}(N)}:\|Z\|_{2}\leq 1\}$ for the terminal covariance constraint. Under this split, the $\theta$-update becomes independent LQT solves and the $z$-update becomes closed-form set projections as described in the next subsections.

*Convergence monitoring.* The primal $(r_{p}^{j})$ and dual residuals $(r_{d}^{j})$ are defined as With an initialization of $z^{0}=0$ and $u^{0}=0$, socx monitors the following two conditions and stops when both hold | | $\displaystyle\|\mathcal{M}\theta^{j}-z^{j}\|_{\infty}$ | $\displaystyle\leq\epsilon_{\mathrm{abs}}+\epsilon_{\mathrm{rel}}\max\big(\|\mathcal{M}\theta^{j}\|_{\infty},\|z^{j}\|_{\infty}\big),$ | | \(34\) | | | $\displaystyle\rho\|z^{j}-z^{j-1}\|_{\infty}$ | $\displaystyle\leq\epsilon_{\mathrm{abs}}+\epsilon_{\mathrm{rel}}\,\rho\|u^{j}\|_{\infty},$ | | | where $\epsilon_{\mathrm{rel}}$ and $\epsilon_{\mathrm{abs}}$ are the relative and absolute tolerance parameters.

The value of $\rho$ determines the convergence rate, and adaptive algorithms help reduce the number of iterations by scaling $\rho$ based on the residuals thereby eliminating the need to hand-tune $\rho$ and driving the residuals to a comparable magnitude, with the safeguards $\underline{\kappa}=1/2$, $\overline{\kappa}=2$.

### Remark 2 (Over-relaxation)

A standard empirical accelerator is over-relaxation, which substitutes $\mathcal{M}\theta^{j+1}$ with ${\alpha_{\mathrm{or}}}\mathcal{M}\theta^{j+1}+(1-{\alpha_{\mathrm{or}}})(c-{\mathcal{E}}z^{j})$ in the $z$- and $u$-updates. Convergence is retained for ${\alpha_{\mathrm{or}}}\in$, and ${\alpha_{\mathrm{or}}}\in[1.5,1.8]$ improves the linear rate at no per-iteration cost.

### IV-C $\theta$-update as Independent LQT Invocations

Under the split, the $\theta$-update step (28a) keeps the lifted dynamics as equality constraint, here, $\tau:=z^{j}-u^{j}$. For all the columns, the added penalty term is a sum of squares of components of $\mathcal{M}\theta$ that acts on $(\mu,\nu,\Psi,V)$ column-wise, without any cross-column coupling. Hence, $\theta$-update splits into $1+n_{e}(N)$ independent instances of LQT solves, consisting of one mean channel $(\chi,\omega)\mapsto(\mu,\nu)$ and $n_{e}(N)$ stochastic channels $(\chi,\omega)\mapsto(\varsigma^{(c)},\upsilon^{(c)})$.

Hence, the defined operators can be used to solve this step with the arguments $(\mathcal{Q},\mathcal{L})$ described in this subsection and summarized in Table II.

*Quadratic data.* Collecting the base cost and the $\rho$-penalty gives the augmented stage weights Here, $\boldsymbol{1}$ is an indicator function which is $1$ if $k\in T_{wp}$, otherwise $0$. And $\tilde{Q}^{\mu},\tilde{Q}^{\varsigma}(\tilde{R}^{\mu},\tilde{R}^{\varsigma})$ are the quadratic costs for the state (control) in the mean and stochastic channels. They differ in the quadratic costs because of the different way the chance constraints show up and due to the waypoint costs on the mean. Additionally, the terminal covariance constraint only shows up for the stochastic channels.

*Linear data.* The ADMM target $\tau$ enters only through linear terms, and differs across each of the stochastic channel. Let the scalar and vector parts of the cone $(i,k)$ be denoted by $(\tau^{t}_{i,k},\tau^{s}_{i,k})$, and let $T$ be the target of the terminal ball. To obtain the linear terms, $\tilde{q},\tilde{r}$, the penalty in together with the two reference-tracking terms of (14a. ‣ II-B Convex Reformulation ‣ II Background: Stochastic Control ‣ socx: GPU-Accelerated Chance-Constrained Stochastic Optimal Control using JAX")) is expanded: *Dynamics data.* The dynamics equations are shared as described for the stochastic channels in with different initial conditions, and for the mean channels as defined in (9a).

*Invocation.* The first step in $\theta$-update is evaluated as parallel Ricatti scans: followed by affine recurrances scans that use the same feedback gains for the stochastic channels: where is evaluated only when $\rho$ changes, and | | $\displaystyle\mathcal{Q}^{\mu}$ | $\displaystyle:=\big(A,\,B,\,\tilde{Q}^{\mu},\,\tilde{R}^{\mu}\big),\quad\mathcal{Q}^{\varsigma}:=\big(A,\,B,\,\tilde{Q}^{\varsigma},\,\tilde{R}^{\varsigma}\big),$ | | \(41\) | | | $\displaystyle\mathcal{L}^{\mu}$ | $\displaystyle:=\big(0,\ \mu_{0}^{\star},\ \tilde{q}^{\mu}_{0:N},\ \tilde{r}^{\mu}_{0:N-1}\big),$ | | | | | $\displaystyle\mathcal{L}^{(c)}$ | $\displaystyle:=\big(k_{c},\ \varsigma^{(c)}_{k_{c}},\ \tilde{q}^{\varsigma,(c)}_{k_{c}:N},\ \tilde{r}^{\varsigma,(c)}_{k_{c}:N-1}\big).$ | | | Hence, socx solves LQT many times with shared gains, rather than formulating a single large conic program. p-ric calls / ρ update p-lqt calls / iteration TABLE II: p-ric and p-lqt arguments with shared (Ak, Bk).

### IV-D $z$-update as Parallel Projections

In the minimization problem of $z$-update, when the cost $g$ is a sum of indicators, the update reduces to the proximal operator of the individual indicator, i.e. the Euclidean projection, The projections are executed in parallel because the sets are independent; i.e., no variable is projected in both sets simultaneously.

*Second-order cone constraints.* For the projection to the set $\mathcal{K}_{n}$, we obtain Therefore, each of $z_{x,i,k}$, similarly for $z_{u,i,k}$, is updated as: here, $\mathcal{M}_{x,i,k}$ is as defined in and $u_{x,i,k}$ is the corresponding component of $u$.

*Terminal covariance constraint.* For projection of $X\in\mathbb{R}^{n_{x}\times n_{e}(N)}$ to the set $\mathcal{B}$, the standard approach is computing the singular value decomposition of ${X=U_{X}\Lambda V_{X}^{\top}}$ and then ${\Pi_{\mathcal{B}}(X)=U_{X}\min(\Lambda,I_{n_{x}})V_{X}^{\top}}$ with $\min$ denoting an element-wise minimum of the two diagonal matrices. However, as $X$ is a fat matrix and we don't require the matrix $V_{X}$, we can instead compute the eigendecomposition of ${XX^{\top}=U_{X}\Lambda^{2}U_{X}^{\top}}$, giving us ${U_{X}}$ and ${\Lambda^{2}}$, from which we construct ${M_{X}:=U_{X}\min(I_{n_{x}},\Lambda^{-1})U_{X}^{\top}}$. Therefore, the projection operator becomes: | | $\displaystyle\Pi_{\mathcal{B}}(X)$ | $\displaystyle=U_{X}\min(\Lambda,I_{n_{x}})V_{X}^{\top}$ | | \(45\) | | | $\displaystyle=$ | $\displaystyle U_{X}\min(I_{n_{x}},\Lambda^{-1})(U_{X}^{\top}U_{X})\Lambda V_{X}^{\top}=M_{X}X.$ | | | Hence, the $z_{N}$ update is Hence, the $z$-update reduces to closed-form Euclidean projections onto the cone and covariance constraint considered, which can be evaluated in a parallel, batched process.

(a) Helix through a tapering corridor (b) Zig-zag climb through a room (c) Out and back through a room Fig. 2: 3D quadrotor trajectories computed with socx, with random wrench perturbations, chance constraints on position & actuator limits and terminal covariance constraint (nx = 12, nw = 6, nu = 4, N = 80, Δt = 0.1).

## Numerical Simulations

In this section, we present numerical simulations with ablations, run on a system with an Intel Core Ultra 9 285K (64GB RAM) and an RTX 5080 (16GB VRAM). To demonstrate the efficacy of socx, we consider a hover-linearized quadrotor with state $(p,v,\phi,\theta,\psi,\omega)\in\mathbb{R}^{12}$, inputs $(\Delta T,\tau_{x},\tau_{y},\tau_{z})\in\mathbb{R}^{4}$, and noise $\mathbf{w}_{k}\sim\mathcal{N}\!\left(0,I_{6}\right)$ entering as forces and torques, with Euler discretization and $\Delta t=0.1$s. We consider three different setups: a helix in a tapering corridor (13 waypoints), a zig-zag climb, and an out-and-back (4 waypoints each), shown in Figure 2. At $N=40$, we reduce the waypoints to 3, 2, and 2, respectively, as the 4-s horizon is too short to fly through all of them.

The walls are represented as six half-plane linear chance constraints in position $\epsilon_{x}=0.05$, and actuator limits are imposed as both an upper and lower limit with $\epsilon_{u}=0.05$ at each time step. The terminal state has a position-covariance constraint with $\Sigma_{f}=(0.12\,\mathrm{m})^{2}I_{3}$. A selector matrix of appropriate size can be introduced to impose such a terminal covariance constraint. A quadratic penalty on state and control input is imposed. The waypoint and goal terms act only on the mean state.

### V-A socx vs. MOSEK vs. SCS+cuDSS: Tolerance vs. Solve Time

For baseline comparisons, we report the internal solve times of MOSEK and SCS (cuDSS), both called through CVXPY. socx's measured time excludes JAX's just-in-time (JIT) compilation. Figure 3 and Table III compare the solve times. Compared to MOSEK, the speed-up grows from 7.2--7.9$\times$ at $N=40$ to 57--98$\times$ at $N=240$ because MOSEK's time grows faster than socx. MOSEK runs out of memory at $N=320$, while socx solves $N=1120$ in 145 s on average. As MOSEK is an interior-point method, its solve time does not vary much with tolerance, unlike socx which is a first-order method. We observe that socx remains faster at tight tolerances, but by a smaller margin. At $N=160$ the speed-up is 37--53$\times$ at $10^{-5}$ and still 12--14$\times$ at $10^{-7}$. SCS (cuDSS), a GPU-based first-order method, is 47--2224$\times$ slower than socx and slower than MOSEK for $N\geq 80$. We additionally observe that SCS times out at a 10,000s time cap for $N\geq 640$. In Table III, $\frac{P_{\mathrm{viol}}}{\epsilon}$ denotes the probability of violation divided by the allowed violation. A value close to 1 indicates that the constraints are active, and a value greater than 1 quantifies the violation.

Fig. 3: Solve time vs. (a) tolerance at fixed N = 160 and (b) horizon at fixed ϵ = 10−5 socx (Ours), GPU SCS+cuDSS, GPU out of memory (50GB cap) out of memory (50GB cap) time out (10,000s cap) TABLE III: 3D quadrotor at tolerance 10−5: mean ± max. deviation over the three setups of Figure 2.

### V-B $\theta$-update: LQT ablations

Table IV compares the per-iteration cost of the parallel LQT update with three alternatives. Sequential Riccati updates have $O(N)$ span and use 2.5--4.9$\times$ less memory, but are 2.5--4.0$\times$ slower. The condensed KKT update uses 3.9--9.5$\times$ less memory but is 2.2--7.5$\times$ slower, and its time grows $3.9\times$ and $6.4\times$ per doubling of $N$. The key comparison is with a per-column loop that does not exploit the fact that the stochastic columns share $\mathcal{Q}$ and therefore $(P,K)$, so the gains cannot be reused (39b). It is 6.9--14.8$\times$ slower and uses 4.8--9.7$\times$ more memory than the shared-gain update, and both gaps widen as $N$ grows. θ-update: per iteration Parallel LQT (Ours) Terminal-LMI projection: per call Gram eigh (Ours) TABLE IV: Ablations on the helix setup at tolerance 10−5.

### V-C $z$-update: Covariance ablations

We consider three different ways to project onto the terminal covariance constraint. A generic conic solver must lift it to an LMI constraint of size $(n_{x}+W)\times(n_{x}+W)$ as follows with $W:=n_{e}(N)$ and project onto $\mathbb{S}^{+}_{n_{x}+W}$ with an eigendecomposition of cost $O((n_{x}+W)^{3})$. However, socx works with spectral-norm ball projections using the $n_{x}\times n_{x}$ matrix. We also compare against it by computing the SVD of the full matrix $X$, which has the same asymptotic complexity but a larger constant. In Table IV, the Gram eigendecomposition takes 0.39--0.42 ms per call, nearly independent of $N$ over this range; the SVD is 2.4--2.5$\times$ slower, and the Schur-complement PSD projection is 22--216$\times$ slower, with the gap growing with $N$.

### Remark 3

Batching can be used to increase solve throughput at the expense of added latency by solving multiple instances in parallel, which often increases the individual solve time.

## Conclusion

We presented socx, a GPU-accelerated JAX implementation for solving linear stochastic optimal control with exact representations for linear chance constraints and terminal covariance constraints, with approximate representations for quadratic chance constraints. The proposed solver exploits the structure of the lifted convex representation by using ADMM to split the problem into subproblems that can be solved in closed form. The $\theta$-update becomes a set of independent linear quadratic tracking problems, and the $z$-update becomes parallel projections. We introduced a spectral ball projection for the terminal covariance constraint to reduce computation time.

The proposed algorithm is validated on a 3D hover linearized quadrotor with different waypoint configurations. Compared to convex solvers for the same problem, we observe speed-ups of up to $98\times$ compared to MOSEK and $2224\times$ compared to SCS at $10^{-5}$ tolerance. The proposed approach can also solve for longer horizons of up to $N=1120$, compared with $N=320$ for the baselines. Additionally, we presented ablations of the $\theta$-update and the $z$-update to further isolate components of the observed speed-ups.
