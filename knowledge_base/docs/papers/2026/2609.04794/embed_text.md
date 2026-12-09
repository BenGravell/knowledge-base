<!-- arxiv-full-text:v1 {"arxiv_id": "2609.04794", "source": "arxiv-html"} -->

## Introduction

One of the main challenges in Reinforcement Learning (RL) and control is to learn policies that generalize across environments with uncertain dynamics. This issue is particularly prominent in robotics and sim-to-real transfer, where discrepancies between simulated and real-world dynamics can lead to significant performance degradation. A widely used approach to mitigate this problem is *Domain Randomization* (DR), in which policies are trained across a distribution of environments obtained by varying system parameters. This is typically done in simulation, where it is possible to efficiently sample from a wide range of dynamics and generate large amounts of data, but this approach generally lacks theoretical guarantees.

On the other hand, in control theory, robust control methods have been developed to design controllers that maintain stability and performance under model uncertainty. Robust control typically focuses on worst-case performance guarantees, which can be conservative in practice. In contrast, domain randomization aims to optimize average performance across a distribution of systems; however, it lacks the rigorous stability and convergence guarantees that are central to control.

Linear quadratic regulation (LQR) offers a natural and analytically tractable setting for investigating generalization and robustness in control. Beyond its classical role in optimal control, LQR has also emerged as a canonical benchmark for studying generalization and robustness in control, owing to its rich structure and amenability to theoretical analysis. Recently, DR problems have been studied in the LQR setting, where the aim is to learn a single linear state-feedback controller that minimizes the average quadratic cost across a distribution of linear systems with uncertain dynamics. In, Policy Gradient (PG) methods were used in this setting, providing initial insights into robustness and generalization across system variations. In, semidefinite programming (SDP) approaches have been proposed to solve the DR-LQR problem with the main benefit of handling additional constraints, such as stability-guarantee constraints, at each iteration. However, the computational cost of solving SDP problems grows substantially with the system dimension, which can make SDP-based approaches computationally prohibitive for high-dimensional systems.

Policy gradient approaches in the LQR setting require either the model of dynamics or long trajectories of system rollouts to estimate the policy gradient. In contrast, Policy Iteration (PI) methods exploit the Bellman operator to learn the optimal policy without relying on long rollouts and naturally extend to data-driven setups. In practice, PI methods are known to converge faster than PG methods, and they can be interpreted as a second-order optimization method. In addition, PI methods build the backbone of more modern actor-critic algorithms, which have been successfully applied to a wide range of control problems.

Policy iteration in the LQR setting has been widely studied in the literature, including robustness analysis, mean-field control problems, stochastic optimal control, model-free and data-driven implementations, and indirect/direct learning architectures. These developments, however, largely concern the *single-system* setting and do not address the domain-randomized setting considered here.

In this paper, we study the domain-randomized LQR problem through the lens of policy iteration. We derive policy evaluation and policy improvement steps for the sample-average objective and extend the classical policy iteration framework to the multi-system setting. In particular, we use the Lagrange multiplier method to formulate the constrained optimization problem arising from the DR‑LQR formulation, and we show that this leads to a PI representation of the DR‑LQR problem. Under moderate heterogeneity, we show that a stabilizing step size always exists and that the resulting updates yield a monotonic decrease of the sample-average objective. Furthermore, under standard smoothness assumptions, we establish subsequential convergence to stationary points, and under a gradient-dominance condition, we obtain a linear convergence rate. Overall, the main contribution of this paper is the development of a policy iteration algorithm for domain-randomized LQR together with theoretical analysis on stability preservation, descent, and convergence.

The remainder of the paper is organized as follows. In Section II, we present the necessary preliminaries. Section III derives the policy iteration scheme from an optimization perspective. In Section IV, we present the proposed policy iteration algorithm for domain-randomized LQR and discuss its implementation. Theoretical analysis, including stability preservation, descent, and convergence results, are established in Section V. Numerical experiments illustrating the performance of the proposed method are provided in Section VI. Finally, Section VII concludes the paper.

## Preliminaries

Notations: Let $\mathbb{R}^{m\times n}$ denote the set of real matrices of size $m\times n$. For a matrix $A$, $\|A\|_{F}$ and $\|A\|$ denote the Frobenius and spectral norms, respectively, and $A^{\top}$ denotes transpose. The Frobenius inner product is denoted by $\langle\cdot,\cdot\rangle$. The spectral radius of $A$ is defined as $\rho(A):=\max\{|\lambda|:\lambda\in\mathrm{spec}(A)\}$. The vectorization $\mathrm{vec}(A)$ stacks the columns of $A\in\mathbb{R}^{m\times n}$ into a vector in $\mathbb{R}^{mn}$. For a symmetric matrix $P\in\mathbb{R}^{n\times n}$, $P\succ 0$ ($P\succeq 0$) denotes that $P$ is positive definite (semidefinite). The Kronecker product is denoted by $\otimes$. For a positive integer $M$, we use $[M]:=\{1,\dots,M\}$. The support of a probability distribution $\mathcal{D}$ is denoted as $\text{supp}(\mathcal{D})$.

### II-A Linear Quadratic Regulator (LQR)

We consider the discrete-time linear system where $x_{t}\in\mathbb{R}^{n}$ is the state, $u_{t}\in\mathbb{R}^{m}$ is the control input (action), and $w_{t}\in\mathbb{R}^{n}$ is the process noise. The stage cost is quadratic where $Q\succeq 0$ and $R\succ 0$. Under standard stabilizability and detectability assumptions, the optimal policy is linear $u_{t}=K_{\star}x_{t}$ and can be obtained from the discrete-time algebraic Riccati equation.

### II-B Dynamic Programming for LQR

A fundamental dynamic programming method for solving the infinite-horizon discrete-time LQR problem is policy iteration, which alternates between policy evaluation and policy improvement.

Given a stabilizing controller $K_{i}$ at iteration $i$, the value matrix $P_{i}$ is obtained as the unique positive semidefinite solution of the Lyapunov equation which is called the *policy evaluation* step. The *policy improvement* step updates the controller according to Under standard stabilizability and detectability assumptions, this iteration is well-defined and converges to the optimal controller $K_{\star}$.

### II-C Optimization-Based LQR

Beyond dynamic programming, the LQR problem can be viewed as a nonconvex optimization problem over the linear feedback gain $K$. For a stabilizing controller $K$, the infinite-horizon cost can be written as | | $\displaystyle\min_{K\in\mathcal{K},\,\Sigma}$ | $\displaystyle J(K)=\mathrm{Tr}\!\left((Q+K^{\top}RK)\Sigma\right),$ | | \(3\) | | | $\displaystyle s.t.$ | $\displaystyle\Sigma=I+(A+BK)\Sigma(A+BK)^{\top}$ | | | where $\mathcal{K}$ denotes the stabilizing gain set defined as The gradient of $J(K)$ admits a closed-form expression: This formulation connects LQR to smooth nonconvex optimization and enables the use of gradient-based algorithms. Therefore, the Gradient Descent (GD) update is where $\eta_{i}>0$ is a stepsize. Define the sublevel set for some finite positive value $\gamma$. It has been proved that policy gradient steps starting from $K_{0}\in\mathcal{K}_{\gamma}$ remain inside $\mathcal{K}_{\gamma}$ and converge to the global optimum of LQR in $\mathcal{K}_{\gamma}$ at a linear rate.

### II-D Domain Randomization

In many reinforcement learning and control applications, the system dynamics are uncertain. We model this uncertainty by a distribution $\mathcal{D}$ over system matrices $(A,B)$. For a controller $K$, the LQR cost corresponding to a realization $(A,B)$ is denoted by $J(K;A,B)$. Domain randomization seeks a single controller that minimizes the expected cost over this distribution The goal is therefore where $\mathcal{K}_{js}$ denotes the set of jointly stabilizing gains We refer to the problem as Domain-Randomized LQR (DR-LQR). Throughout the paper, we consider the following assumption.

### Assumption 1 (Simultaneous stabilizability)

The joint stabilizing gain set $\mathcal{K}_{js}$ is nonempty.

This assumption ensures that the feasible set of is nonempty. It can, in particular, be satisfied when the heterogeneity among the system dynamics is sufficiently small.

## Optimization-Derived Dynamic Programming for LQR

In this section, we connect the dynamic-programming view of LQR with its optimization formulation.

The LQR objective $J(K)$ is gradient dominated over $\mathcal{K}_{\gamma}$, so that any stationary point is globally optimal. In particular, the optimal controller satisfies the first-order condition $\nabla_{K}J(K_{\star})=0$ where $K_{\star}\in\mathcal{K}_{\gamma}$.

Now consider a stabilizing iterate $K_{i}$, and let $P_{i}$ and $\Sigma_{i}$ denote the corresponding solutions of the Lyapunov equations. Fixing $P_{i}$ and $\Sigma_{i}$, the first-order condition coincides with the classical policy-improvement equation. Since the resulting subproblem is convex in $K$, the next iterate can be written as This yields the following optimization-based formulation, initialized from a stabilizing controller $K_{0}$: That is, classical policy iteration can be interpreted as an alternating optimization scheme over the value and policy variables, closely related to block coordinate descent or alternating minimization methods. This perspective will be useful for extending PI to the domain-randomized LQR setting in the next section.

## Dynamic Programming for Domain Randomized LQR

We now extend the policy iteration viewpoint developed in the previous section to the domain-randomized setting.

### IV-A Policy Iteration for DR-LQR

Domain randomization seeks a single controller that performs well across a distribution of systems $(A,B)\sim\mathcal{D}$. In practice, the distribution is approximated using a finite set of sampled systems.

### Sample-Average Approximation

Assume that $M$ systems $\{(A_{j},B_{j})\}_{j=1}^{M}$ are sampled identically and independently from $\mathcal{D}$. The domain-randomized objective can then be approximated by the sample-average objective For a stabilizing controller $K$, the gradient of $J_{SA}(K)$ is obtained by averaging the gradients of the individual LQR objectives: | | $\displaystyle\nabla_{K}J_{SA}(K)$ | $\displaystyle=\frac{1}{M}\sum_{j=1}^{M}2\Big[(R+B_{j}^{\top}P_{j}B_{j})K+B_{j}^{\top}P_{j}A_{j}\Big]\Sigma_{j},$ | | \(7\) | | | $\displaystyle P_{j}$ | $\displaystyle=Q+K^{\top}RK+(A_{j}+B_{j}K)^{\top}P_{j}(A_{j}+B_{j}K),$ | | | | | $\displaystyle\Sigma_{j}$ | $\displaystyle=I+(A_{j}+B_{j}K)\Sigma_{j}(A_{j}+B_{j}K)^{\top},$ | | | for all $j\in[M]$, where $P_{j}$ and $\Sigma_{j}$ are the Lyapunov solutions associated with the $j$-th system.

### Policy Improvement for DR-LQR

Following the optimization-based interpretation of policy iteration presented in Section III, at iteration $i$, given $K_{i}$ and the matrices $\{P_{j,i},\Sigma_{j,i}\}_{j=1}^{M}$ obtained from the corresponding Lyapunov equations, we perform the policy improvement step by solving the first-order optimality condition Substituting yields the matrix equation This equation generalizes the classical LQR policy-improvement rule to the multi-system setting. While the single-system case yields a closed-form Riccati update, the domain-randomized case couples the controllers across all sampled systems.

### Closed-form solution

The above equation can be written as a Sylvester-type linear matrix equation in $\widehat{K}_{i+1}$. Using vectorization, it admits the closed-form solution where $R_{j,i}=R+B_{j}^{\top}P_{j,i}B_{j}$ and $\Gamma_{j,i}=B_{j}^{\top}P_{j,i}A_{j}\Sigma_{j,i}$. Since $R_{j,i}\succ 0$ and $\Sigma_{j,i}\succ 0$, the existence and uniqueness of the solution are guaranteed. Equation reveals that the policy update can be interpreted as a weighted aggregation of the individual policy-improvement directions across systems, where the weights depend on the state covariance matrices.

### DR-LQR Policy Iteration Algorithm

Combining the policy evaluation and policy improvement steps yields the policy iteration algorithm for domain-randomized LQR, shown in Algorithm 1. Starting from a stabilizing controller $K_{0}$, each iteration first evaluates the value and covariance matrices for all sampled systems. The construction of a jointly stabilizing initial controller is discussed . The policy is then updated using together with an appropriate step size. Further details are provided in the next subsection.

Input: Sample systems {(Aj, Bj)}j = 1M, stabilizing K0, Q ≽ 0, R ≻ 0, step size α 1 for i = 0, 1, … (until convergence) do 2 For all j ∈ [M] solve: Σj, i = I + (Aj + BjKi)Σj, i(Aj + BjKi)⊤, and Pj, i = Q + Ki⊤RKi + (Aj + BjKi)⊤Pj, i(Aj + BjKi); 3 Compute K̂i + 1 using and set Δi = K̂i + 1 − Ki; Algorithm 1 Policy Iteration for DR-LQR

### IV-B KKT Derivation of the Policy-Iteration

In this subsection, we show that the policy-improvement step used in our domain-randomized LQR algorithm can be derived from the first-order optimality conditions of a constrained sample-average problem.

### IV-B1 Sample-average DR-LQR formulation

For a shared linear state-feedback controller $u_{t}=Kx_{t}$, the sample-average DR-LQR problem can be written as | | $\displaystyle\min_{K,\{\Sigma_{j}\}_{j=1}^{M}}$ | $\displaystyle\frac{1}{M}\sum_{j=1}^{M}\Tr\!\big((Q+K^{\top}RK)\Sigma_{j}\big)$ | | \(9\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle\Sigma_{j}=I+(A_{j}+B_{j}K)\Sigma_{j}(A_{j}+B_{j}K)^{\top},$ | | |

### IV-B2 Lagrangian

Introduce symmetric Lagrange multipliers $P_{j}=P_{j}^{\top}$ for the Lyapunov constraints. The Lagrangian $\mathcal{L}(K,\{\Sigma_{j},P_{j}\}_{j=1}^{M})$ is where $\bar{Q}=Q+K^{\top}RK$ and $\bar{A}_{j}=A_{j}+B_{j}K$. Using the cyclic property of the trace, the Lagrangian can be written as

### IV-B3 KKT conditions

We now compute the first-order optimality conditions.

### Stationarity with respect to $\Sigma_{j}$

Differentiating with respect to $\Sigma_{j}$ gives

### Stationarity with respect to $K$

### Primal feasibility

The primal constraints are exactly

### IV-B4 From KKT conditions to PI

At iteration $i$, let $K_{i}$ be a stabilizing controller. For each sample $j$, define $P_{j,i}$ and $\Sigma_{j,i}$ as the unique solutions of and, respectively. These matrices correspond to the policy-evaluation step for the current controller $K_{i}$. If one substitutes $(P_{j,i},\Sigma_{j,i})$ into the stationarity condition and solves for $K$, one obtains $\widehat{K}_{i+1}$ defined in that is the policy-improvement step used in the algorithm.

### IV-B5 Interpretation as a Newton-like policy update

The exact KKT system couples $K$, $\{P_{j}\}$, and $\{\Sigma_{j}\}$ through the nonlinear Lyapunov equations. Solving it directly would require tackling the full nonconvex sample-average problem. Our policy-iteration method instead proceeds by alternating between: Policy evaluation: compute $(P_{j,i},\Sigma_{j,i})$ from and for the current $K_{i}$; Policy improvement: compute $\widehat{K}_{i+1}$ from the linearized KKT condition.

Thus, the update $\widehat{K}_{i+1}$ may be viewed as the controller that satisfies the stationarity condition of the Lagrangian while keeping the evaluation quantities $(P_{j,i},\Sigma_{j,i})$ fixed at the current iterate.

Finally, to preserve joint stability across all sampled systems, we do not replace $K_{i}$ by $\widehat{K}_{i+1}$ directly. Instead, we take a damped step where $\alpha$ is selected so that every closed-loop matrix $A_{j}+B_{j}K_{i+1}$ remains Schur stable and the sample-average cost decreases sufficiently (see Section V).

The derivation above shows that the policy-improvement equation used in our algorithm is not ad hoc. It arises directly from the KKT stationarity condition of the constrained sample-average DR-LQR problem, after freezing the policy-evaluation quantities associated with the current stabilizing controller.

## Theoretical Analysis

We analyze the proposed policy iteration algorithm along three dimensions: (i) preservation of closed-loop stability during the iterations, (ii) descent of the sample-average objective, and (iii) subsequential convergence. Under an additional gradient-dominance condition, we further obtain a linear convergence rate.

Throughout the analysis we consider the sample-average objective and the level set Let $K_{i}\in\mathcal{K}_{js,\gamma}$ and the policy-improvement direction be $\Delta_{i}:=\widehat{K}_{i+1}-K_{i}$, where $\widehat{K}_{i+1}$ solves the policy-improvement equation derived. The next iterate is obtained by $K_{i+1}=K_{i}+\alpha\Delta_{i}$, where $\alpha>0$ is the step size.

Recent work suggests that under moderate system heterogeneity, the sample-average LQR objective exhibits favorable geometric properties, including smoothness and gradient dominance. Motivated by this, we impose the following assumptions.

### Assumption 2 (Smoothness)

$\mathcal{K}_{js,\gamma}$ is compact and the sample-average objective $J_{SA}$ is continuously differentiable and $L$-smooth on $\mathcal{K}_{js,\gamma}$.

### Assumption 3 (Gradient dominance)

There exists $\mu>0$ and a minimizer $K_{\star}\in\mathcal{K}_{js,\gamma}$ such that

### V-A Closed-Loop Stability Preservation

We begin by establishing that the algorithm operates entirely within the stabilizing region. This property is fundamental; without it, the objective $J_{SA}(K)$ may become unbounded or undefined, and subsequent descent and convergence would no longer hold.

### Theorem 1 (Stability Preservation)

Suppose $K_{i}$ jointly stabilizes all sampled systems. Then there exists an $\bar{\alpha}_{i}>0$ such that $K_{i}+\alpha\Delta_{i}$ remains jointly stabilizing for all $\alpha\in[0,\bar{\alpha}_{i}]$.

### Proof

For each $j\in[M]$, define the closed-loop matrix along the update direction By assumption, $K_{i}$ is jointly stabilizing, hence We first note that the set of Schur-stable matrices is open. This follows since the spectral radius $\rho(F)$ is continuous in $F$, and $\mathbb{S}=\rho^{-1}((-\infty,1))$, where $(-\infty,1)$ is open. Since $F_{j,i}(\alpha)$ depends continuously on $\alpha$, for each fixed $j$ there exists $\bar{\alpha}_{j,i}>0$ such that Finally, since the number of systems $M$ is finite, define Then for all $j\in[M]$ and all $\alpha\in[0,\bar{\alpha}_{i}]$, we have $\rho(F_{j,i}(\alpha))<1$, which implies that $K_{i}+\alpha\Delta_{i}$ jointly stabilizes all systems. ∎ While Theorem 1. ‣ V-A Closed-Loop Stability Preservation ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems") establishes the existence of a stabilizing step size at each iteration $i$, a uniform lower bound is required to prevent the step sizes from vanishing asymptotically. Fortunately, this uniform bound arises naturally from the compactness of our sublevel set.

### Lemma 1 (Uniform Stability Margin)

Suppose the iterates $\{K_{i}\}$ lie in a compact subset $\mathcal{K}_{js,\gamma}\subset\mathcal{K}_{js}$, where and the update directions satisfy $L:=\sup_{i\geq 0}\|\Delta_{i}\|_{F}<\infty$. Then there exists $\bar{\alpha}>0$ such that $K_{i}+\alpha\Delta_{i}\in\mathcal{K}_{js}$ for every $i\geq 0$ and $\alpha\in[0,\bar{\alpha}]$.

### Proof

Continuity of the spectral radius and finiteness of $M$ imply that $\mathcal{K}_{js}$ is open. Compactness of $\mathcal{K}_{js,\gamma}\subset\mathcal{K}_{js}$ therefore guarantees $r>0$ such that $K+E\in\mathcal{K}_{js}$ whenever $K\in\mathcal{K}_{js,\gamma}$ and $\|E\|_{F}<r$. Choose $\bar{\alpha}:=r/(1+L)>0$. For every $i\geq 0$ and $\alpha\in[0,\bar{\alpha}]$, Hence $K_{i}+\alpha\Delta_{i}\in\mathcal{K}_{js}$. ∎

### V-B Descent Property

Having guaranteed that the iterates remain stabilizing, we next analyze the optimization aspect of the algorithm. In particular, we show that the policy-improvement step defines a descent direction for the objective, which, together with an appropriate step size, leads to monotonic decrease of the sample-average cost.

### Theorem 2 (Descent Direction)

If $\Delta_{i}\neq 0$, then there exists a constant $c_{d}>0$ such that $\langle\nabla J_{SA}(K_{i}),\Delta_{i}\rangle\leq-c_{d}\|\Delta_{i}\|_{F}^{2}$.

### Proof

From the gradient expression of the sample-average objective, where $R_{j,i}:=R+B_{j}^{\top}P_{j,i}B_{j}$. Moreover, the policy-improvement equation $\nabla_{K}J_{SA}(\widehat{K}_{i+1}\mid\{P_{j,i},\Sigma_{j,i}\}_{j=1}^{M})=0$ implies Substituting this identity into the gradient expression gives where $\Delta_{i}:=\widehat{K}_{i+1}-K_{i}$.

Taking the Frobenius inner product with $\Delta_{i}$, we obtain Since $R\succ 0$ and $P_{j,i}\succeq 0$, we have Also, since $\Sigma_{j,i}\succeq I$, it follows that for every $j$, Thus the claim holds with $c_{d}:=2\underline{r}=2\lambda_{\min}(R)$. ∎ Theorem 2. ‣ V-B Descent Property ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems") shows that the update direction $\Delta_{i}$ yields a uniform descent direction of the sample-average objective at every iteration. In particular, the bound implies that $\Delta_{i}$ is a strict descent direction whenever $\Delta_{i}\neq 0$. This property is fundamental for the convergence analysis, as it ensures that the policy-improvement step consistently reduces the objective. The next theorem shows that this descent direction translates into an actual decrease of the objective under a suitable step size.

### Theorem 3 (Monotone Decrease)

Under Assumptions 1. ‣ II-D Domain Randomization ‣ II Preliminaries ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems")-2. ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems") and Lemma 1. ‣ V-A Closed-Loop Stability Preservation ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), if $\Delta_{i}\neq 0$, and $0<\alpha\leq\min\{\bar{\alpha},c_{d}/L\}$, then $J_{SA}(K_{i}+\alpha\Delta_{i})<J_{SA}(K_{i})$.

### Proof

Since $J_{SA}$ is $L$-smooth on $\mathcal{K}_{js,\gamma}$, for any admissible stable step size $\alpha\in(0,\bar{\alpha}]$ we have By Theorem 2. ‣ V-B Descent Property ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), $\langle\nabla J_{SA}(K_{i}),\Delta_{i}\rangle\leq-c_{d}\|\Delta_{i}\|_{F}^{2}$. Substituting gives The term in parentheses is negative for all $0<\alpha<2c_{d}/L$, hence descent holds. Moreover, this quadratic is minimized at $\alpha=c_{d}/L$, which gives the maximum decrease (provided $\alpha\leq\bar{\alpha}$ to preserve stability). Restricting $\alpha$ to the interval $0<\alpha\leq\min\{\bar{\alpha},c_{d}/L\}$ ensures both stability and strict decrease, completing the proof. ∎ Together with Theorem 1. ‣ V-A Closed-Loop Stability Preservation ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), this result implies that the algorithm generates a sequence of stabilizing controllers with strictly decreasing objective values.

### V-C Subsequential Convergence

We now combine the stability preservation and descent properties to establish convergence of the iterates. Intuitively, stability ensures that the iterates remain in a well-defined region, while monotonic decrease prevents oscillations and forces the sequence toward stationary points.

### Lemma 2 (Sufficient decrease)

Let $\alpha=\min\{\bar{\alpha},c_{d}/L\}$, and $K_{i+1}=K_{i}+\alpha\Delta_{i}$. Under the assumptions of Theorem 3. ‣ V-B Descent Property ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), there exists a constant $c_{1}>0$ such that

### Proof

Thus the claim holds with $c_{1}:=\alpha\left(c_{d}-\frac{L}{2}\alpha\right)>0$. ∎

### Theorem 4 (Subsequential Convergence)

Let the Assumptions 1. ‣ II-D Domain Randomization ‣ II Preliminaries ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems")-2. ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems") and Lemma 1. ‣ V-A Closed-Loop Stability Preservation ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems") hold, $\alpha=\min\{\bar{\alpha},c_{d}/L\}$, $K_{0}\in\mathcal{K}_{js,\gamma}$, and $\{K_{i}\}$ be generated by the proposed algorithm. Then The sequence $\{K_{i}\}$ remains in $\mathcal{K}_{js,\gamma}$ and therefore has accumulation points.

The sequence $\{J_{SA}(K_{i})\}$ is monotone nonincreasing and convergent.

Every accumulation point of $\{K_{i}\}$ is a stationary point of $J_{SA}$.

### Proof

By Lemma 2. ‣ V-C Subsequential Convergence ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), there exists $c_{1}>0$ such that In particular, $J_{SA}(K_{i+1})\leq J_{SA}(K_{i}),\quad\forall i\geq 0$, so the sequence $\{J_{SA}(K_{i})\}$ is monotone nonincreasing.

Since $K_{0}\in\mathcal{K}_{js,\gamma}$, we have $J_{SA}(K_{0})\leq\gamma$. By monotonicity, Hence $K_{i}\in\mathcal{K}_{js,\gamma}$, $\forall i\geq 0$. Therefore all iterates remain in the compact set $\mathcal{K}_{js,\gamma}$, and thus the sequence $\{K_{i}\}$ is bounded and admits accumulation points. This proves the first claim.

Because $J_{SA}$ is continuous on the compact set $\mathcal{K}_{js,\gamma}$, it is bounded below there. Since $\{J_{SA}(K_{i})\}$ is monotone nonincreasing and bounded below, it converges to a finite limit, say This proves the second claim.

Next, summing the sufficient decrease inequality from $i=0$ to $T$ yields Since $J_{SA}$ is bounded below on $\mathcal{K}_{js,\gamma}$, the right-hand side is uniformly bounded in $T$. Hence which implies $\|\Delta_{i}\|_{F}\to 0$ as $i\to\infty$. This proves the third claim.

We next show that the gradients vanish. From, the triangle inequality, and submultiplicativity, where $R_{j,i}:=R+B_{j}^{\top}P_{j,i}B_{j}$. For each fixed $j$, the matrices $P_{j,i}$ and $\Sigma_{j,i}$ are the unique solutions of the Lyapunov equations and hence depend continuously on $K_{i}$ on the jointly stabilizing set. Since $\mathcal{K}_{js,\gamma}$ is compact, the continuous maps $K\mapsto\|P_{j}(K)\|$ and $K\mapsto\|\Sigma_{j}(K)\|$ attain their maxima on $\mathcal{K}_{js,\gamma}$. Because $j\in[M]$ is finite, there exist constants $\bar{p},\bar{\sigma}>0$ such that for some constant $\bar{r}>0$ independent of $i$ and $j$. Consequently, Since $\|\Delta_{i}\|_{F}\to 0$ as $i\to\infty$, it follows that $\|\nabla J_{SA}(K_{i})\|_{F}\to 0$. This proves the fourth claim.

Finally, let $\bar{K}$ be any accumulation point of $\{K_{i}\}$. Then there exists a subsequence $\{K_{i_{\ell}}\}$ such that $K_{i_{\ell}}\to\bar{K}$. From the fourth claim, $\|\nabla J_{SA}(K_{i_{\ell}})\|_{F}\to 0$. Because $J_{SA}$ is continuously differentiable on $\mathcal{K}_{js,\gamma}$, its gradient is continuous. Therefore, Thus every accumulation point of $\{K_{i}\}$ is a stationary point of $J_{SA}$. This proves the fifth claim. ∎

### V-D Linear Convergence

The previous result ensures convergence to stationary points. We now strengthen this result by showing that, under an additional gradient-dominance condition, the convergence is in fact global and occurs at a linear rate.

### Theorem 5 (Linear Convergence)

Under the assumptions of Theorem 4. ‣ V-C Subsequential Convergence ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems") and Assumption 3. ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), there exists $\rho\in$ such that for any $K_{0}\in\mathcal{K}_{js,\gamma}$ and the minimizer $K_{\star}\in\mathcal{K}_{js,\gamma}$,

### Proof

From Lemma 2. ‣ V-C Subsequential Convergence ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), there exists $c_{1}>0$ such that From, we have the lower-bound of $\|\Delta_{i}\|_{F}$ as Substituting into yields From Assumption 3. ‣ V Theoretical Analysis ‣ Policy Iteration for Domain Randomized Linear Quadratic Systems"), Since $J_{SA}(K_{i})-J_{SA}(K_{\star})\geq 0$ and $1-\theta\leq\rho$, the preceding inequality implies This completes the proof. ∎ This result shows that, beyond mere stationarity, the algorithm achieves a global geometric rate of convergence toward the optimal controller under gradient dominance.

## Numerical Analysis

In this section, we numerically study the convergence behavior of the proposed policy iteration method for domain-randomized LQR and compare it with Policy Gradient descent and a semidefinite programming (SDP)-based approach (SDPD).

To illustrate the behavior of PI, we consider a two-dimensional inverted pendulum linearized and discretized around the upright equilibrium. The system dynamics are given by where $\Delta t=0.01$ and $g=10$. The mass $m$ and pole length $l$ are uncertain parameters with nominal value $1$, each subject to independent uniform perturbations of $\pm 25\%$.

We approximate the sample-average objective $J_{SA}$ using $M=50$ sampled systems, and the step size are $\alpha=0.1$ and $0.001$ for PI and PG, respectively. The optimal controller $K_{\star}$ is computed via a dense grid search over the two-dimensional gain space.

Fig. 1 shows the evolution of the feedback gain starting from $K_{0}=[-120,\,-10]$. The contour lines correspond to level sets of $J_{SA}(K)$. PG follows directions orthogonal to the level sets, as expected. The SDP-based method exhibits similar behavior when using small perturbation sizes.

In contrast, the PI updates move toward the minimizer of a local quadratic approximation of $J_{SA}$, which can result in more direct progress toward $K_{\star}$. In this example, the update direction is well aligned with the optimal solution, leading to a nearly straight trajectory toward $K_{\star}$.

Fig. 1: Trajectory of controller updates for PI, PG, and SDPD starting from K0 = [−120, − 10].

This behavior is not universal and depends on the initial controller. Fig. 2 shows the trajectories for initialization $K_{0}=[-16,\,-40]$. In early iterations, the PI updates follow descent directions that move the controller toward the interior of the stabilizing set rather than directly toward the optimum. As the iterates move away from the boundary, the update direction becomes better aligned with $K_{\star}$, resulting in accelerated convergence.

Fig. 2: Trajectory of controller updates for PI, PG, and SDPD starting from K0 = [−16, − 40].

## Conclusion

We studied policy optimization under domain randomization for linear quadratic control to learn a single state-feedback controller that minimizes the average cost across uncertain systems. We demonstrated that our policy iteration algorithm preserves closed-loop stability and monotonically decreases the sample-average objective at each iteration. Furthermore, we established subsequential convergence to stationary points and, under a gradient-dominance condition, proved a global linear convergence rate.

This work provides a theoretical foundation for domain-randomized control, bridging classical LQR and learning-based methods. Future directions include extensions to stochastic or time-varying domains, data-driven settings with finite-sample guarantees, and nonlinear systems.
