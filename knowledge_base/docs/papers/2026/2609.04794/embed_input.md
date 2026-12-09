<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Policy Iteration for Domain Randomized Linear Quadratic Systems

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

In this work, we study policy optimization under domain randomization for linear quadratic control, focusing on learning a single state-feedback controller that minimizes the average cost across systems with uncertain dynamics. We propose a policy iteration algorithm with a step-size rule that preserves stability across all sampled systems at each iteration. We show that the method yields monotonic improvement of the sample-average objective and that a stabilizing step size always exists. Under standard smoothness assumptions, the iterates converge subsequentially to stationary points, and under a gradient-dominance condition, we obtain a global linear convergence rate.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

One of the main challenges in Reinforcement Learning (RL) and control is to learn policies that generalize across environments with uncertain dynamics. This issue is particularly prominent in robotics and sim-to-real transfer, where discrepancies between simulated and real-world dynamics can lead to significant performance degradation. A widely used approach to mitigate this problem is *Domain Randomization* (DR), in which policies are trained across a distribution of environments obtained by varying system parameters. This is typically done in simulation, where it is possible to efficiently sample from a wide range of dynamics and generate large amounts of data, but this approach generally lacks theoretical guarantees.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

On the other hand, in control theory, robust control methods have been developed to design controllers that maintain stability and performance under model uncertainty. Robust control typically focuses on worst-case performance guarantees, which can be conservative in practice. In contrast, domain randomization aims to optimize average performance across a distribution of systems; however, it lacks the rigorous stability and convergence guarantees that are central to control.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Linear quadratic regulation (LQR) offers a natural and analytically tractable setting for investigating generalization and robustness in control. Beyond its classical role in optimal control, LQR has also emerged as a canonical benchmark for studying generalization and robustness in control, owing to its rich structure and amenability to theoretical analysis. Recently, DR problems have been studied in the LQR setting, where the aim is to learn a single linear state-feedback controller that minimizes the average quadratic cost across a distribution of linear systems with uncertain dynamics. In, Policy Gradient (PG) methods were used in this setting, providing initial insights into robustness and generalization across system variations. In, semidefinite programming (SDP) approaches have been proposed to solve the DR-LQR problem with the main benefit of handling additional constraints, such as stability-guarantee constraints, at each iteration. However, the computational cost of solving SDP problems grows substantially with the system dimension, which can make SDP-based approaches computationally prohibitive for high-dimensional systems.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Policy gradient approaches in the LQR setting require either the model of dynamics or long trajectories of system rollouts to estimate the policy gradient. In contrast, Policy Iteration (PI) methods exploit the Bellman operator to learn the optimal policy without relying on long rollouts and naturally extend to data-driven setups. In practice, PI methods are known to converge faster than PG methods, and they can be interpreted as a second-order optimization method. In addition, PI methods build the backbone of more modern actor-critic algorithms, which have been successfully applied to a wide range of control problems.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Policy iteration in the LQR setting has been widely studied in the literature, including robustness analysis, mean-field control problems, stochastic optimal control, model-free and data-driven implementations, and indirect/direct learning architectures. These developments, however, largely concern the *single-system* setting and do not address the domain-randomized setting considered here.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this paper, we study the domain-randomized LQR problem through the lens of policy iteration. We derive policy evaluation and policy improvement steps for the sample-average objective and extend the classical policy iteration framework to the multi-system setting. In particular, we use the Lagrange multiplier method to formulate the constrained optimization problem arising from the DR‑LQR formulation, and we show that this leads to a PI representation of the DR‑LQR problem. Under moderate heterogeneity, we show that a stabilizing step size always exists and that the resulting updates yield a monotonic decrease of the sample-average objective. Furthermore, under standard smoothness assumptions, we establish subsequential convergence to stationary points, and under a gradient-dominance condition, we obtain a linear convergence rate. Overall, the main contribution of this paper is the development of a policy iteration algorithm for domain-randomized LQR together with theoretical analysis on stability preservation, descent, and convergence.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

The remainder of the paper is organized as follows. In Section II, we present the necessary preliminaries. Section III derives the policy iteration scheme from an optimization perspective. In Section IV, we present the proposed policy iteration algorithm for domain-randomized LQR and discuss its implementation. Theoretical analysis, including stability preservation, descent, and convergence results, are established in Section V. Numerical experiments illustrating the performance of the proposed method are provided in Section VI. Finally, Section VII concludes the paper.

<!-- chunk {"id": "body-0010", "role": "body", "section": "II-A Linear Quadratic Regulator (LQR)", "weight": 1.0} -->

We consider the discrete-time linear system where $x_{t}\in\mathbb{R}^{n}$ is the state, $u_{t}\in\mathbb{R}^{m}$ is the control input (action), and $w_{t}\in\mathbb{R}^{n}$ is the process noise. The stage cost is quadratic where $Q\succeq 0$ and $R\succ 0$. Under standard stabilizability and detectability assumptions, the optimal policy is linear $u_{t}=K_{\star}x_{t}$ and can be obtained from the discrete-time algebraic Riccati equation.

<!-- chunk {"id": "body-0011", "role": "body", "section": "II-B Dynamic Programming for LQR", "weight": 1.0} -->

A fundamental dynamic programming method for solving the infinite-horizon discrete-time LQR problem is policy iteration, which alternates between policy evaluation and policy improvement.

<!-- chunk {"id": "body-0012", "role": "body", "section": "II-B Dynamic Programming for LQR", "weight": 1.0} -->

Given a stabilizing controller $K_{i}$ at iteration $i$, the value matrix $P_{i}$ is obtained as the unique positive semidefinite solution of the Lyapunov equation which is called the *policy evaluation* step. The *policy improvement* step updates the controller according to Under standard stabilizability and detectability assumptions, this iteration is well-defined and converges to the optimal controller $K_{\star}$.

<!-- chunk {"id": "body-0013", "role": "body", "section": "II-C Optimization-Based LQR", "weight": 1.0} -->

Beyond dynamic programming, the LQR problem can be viewed as a nonconvex optimization problem over the linear feedback gain $K$. For a stabilizing controller $K$, the infinite-horizon cost can be written as | | $\displaystyle\min_{K\in\mathcal{K},\,\Sigma}$ | $\displaystyle J(K)=\mathrm{Tr}\!\left((Q+K^{\top}RK)\Sigma\right),$ | | \(3\) | | | $\displaystyle s.t.$ | $\displaystyle\Sigma=I+(A+BK)\Sigma(A+BK)^{\top}$ | | | where $\mathcal{K}$ denotes the stabilizing gain set defined as The gradient of $J(K)$ admits a closed-form expression: This formulation connects LQR to smooth nonconvex optimization and enables the use of gradient-based algorithms. Therefore, the Gradient Descent (GD) update is where $\eta_{i}>0$ is a stepsize.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-C Optimization-Based LQR", "weight": 1.0} -->

Define the sublevel set for some finite positive value $\gamma$. It has been proved that policy gradient steps starting from $K_{0}\in\mathcal{K}_{\gamma}$ remain inside $\mathcal{K}_{\gamma}$ and converge to the global optimum of LQR in $\mathcal{K}_{\gamma}$ at a linear rate.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-D Domain Randomization", "weight": 1.0} -->

In many reinforcement learning and control applications, the system dynamics are uncertain. We model this uncertainty by a distribution $\mathcal{D}$ over system matrices $(A,B)$. For a controller $K$, the LQR cost corresponding to a realization $(A,B)$ is denoted by $J(K;A,B)$. Domain randomization seeks a single controller that minimizes the expected cost over this distribution The goal is therefore where $\mathcal{K}_{js}$ denotes the set of jointly stabilizing gains We refer to the problem as Domain-Randomized LQR (DR-LQR). Throughout the paper, we consider the following assumption.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Assumption 1 (Simultaneous stabilizability)", "weight": 1.0} -->

The joint stabilizing gain set $\mathcal{K}_{js}$ is nonempty.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Assumption 1 (Simultaneous stabilizability)", "weight": 1.0} -->

This assumption ensures that the feasible set of is nonempty. It can, in particular, be satisfied when the heterogeneity among the system dynamics is sufficiently small.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Optimization-Derived Dynamic Programming for LQR", "weight": 1.0} -->

In this section, we connect the dynamic-programming view of LQR with its optimization formulation.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Optimization-Derived Dynamic Programming for LQR", "weight": 1.0} -->

The LQR objective $J(K)$ is gradient dominated over $\mathcal{K}_{\gamma}$, so that any stationary point is globally optimal. In particular, the optimal controller satisfies the first-order condition $\nabla_{K}J(K_{\star})=0$ where $K_{\star}\in\mathcal{K}_{\gamma}$.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Optimization-Derived Dynamic Programming for LQR", "weight": 1.0} -->

Now consider a stabilizing iterate $K_{i}$, and let $P_{i}$ and $\Sigma_{i}$ denote the corresponding solutions of the Lyapunov equations. Fixing $P_{i}$ and $\Sigma_{i}$, the first-order condition coincides with the classical policy-improvement equation. Since the resulting subproblem is convex in $K$, the next iterate can be written as This yields the following optimization-based formulation, initialized from a stabilizing controller $K_{0}$: That is, classical policy iteration can be interpreted as an alternating optimization scheme over the value and policy variables, closely related to block coordinate descent or alternating minimization methods. This perspective will be useful for extending PI to the domain-randomized LQR setting in the next section.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Dynamic Programming for Domain Randomized LQR", "weight": 1.0} -->

We now extend the policy iteration viewpoint developed in the previous section to the domain-randomized setting.

<!-- chunk {"id": "body-0022", "role": "body", "section": "IV-A Policy Iteration for DR-LQR", "weight": 1.0} -->

Domain randomization seeks a single controller that performs well across a distribution of systems $(A,B)\sim\mathcal{D}$. In practice, the distribution is approximated using a finite set of sampled systems.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Policy Improvement for DR-LQR", "weight": 1.0} -->

Following the optimization-based interpretation of policy iteration presented in Section III, at iteration $i$, given $K_{i}$ and the matrices $\{P_{j,i},\Sigma_{j,i}\}_{j=1}^{M}$ obtained from the corresponding Lyapunov equations, we perform the policy improvement step by solving the first-order optimality condition Substituting yields the matrix equation This equation generalizes the classical LQR policy-improvement rule to the multi-system setting. While the single-system case yields a closed-form Riccati update, the domain-randomized case couples the controllers across all sampled systems.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Closed-form solution", "weight": 1.0} -->

The above equation can be written as a Sylvester-type linear matrix equation in $\widehat{K}_{i+1}$. Using vectorization, it admits the closed-form solution where $R_{j,i}=R+B_{j}^{\top}P_{j,i}B_{j}$ and $\Gamma_{j,i}=B_{j}^{\top}P_{j,i}A_{j}\Sigma_{j,i}$. Since $R_{j,i}\succ 0$ and $\Sigma_{j,i}\succ 0$, the existence and uniqueness of the solution are guaranteed. Equation reveals that the policy update can be interpreted as a weighted aggregation of the individual policy-improvement directions across systems, where the weights depend on the state covariance matrices.

<!-- chunk {"id": "body-0025", "role": "body", "section": "DR-LQR Policy Iteration Algorithm", "weight": 1.0} -->

Combining the policy evaluation and policy improvement steps yields the policy iteration algorithm for domain-randomized LQR, shown in Algorithm 1. Starting from a stabilizing controller $K_{0}$, each iteration first evaluates the value and covariance matrices for all sampled systems. The construction of a jointly stabilizing initial controller is discussed. The policy is then updated using together with an appropriate step size. Further details are provided in the next subsection.

<!-- chunk {"id": "body-0026", "role": "body", "section": "DR-LQR Policy Iteration Algorithm", "weight": 1.0} -->

Input: Sample systems {(Aj, Bj)}j = 1M, stabilizing K0, Q ≽ 0, R ≻ 0, step size α 1 for i = 0, 1, … (until convergence) do 2 For all j ∈ [M] solve: Σj, i = I + (Aj + BjKi)Σj, i(Aj + BjKi)⊤, and Pj, i = Q + Ki⊤RKi + (Aj + BjKi)⊤Pj, i(Aj + BjKi); 3 Compute K̂i + 1 using and set Δi = K̂i + 1 − Ki; Algorithm 1 Policy Iteration for DR-LQR

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-B KKT Derivation of the Policy-Iteration", "weight": 1.0} -->

In this subsection, we show that the policy-improvement step used in our domain-randomized LQR algorithm can be derived from the first-order optimality conditions of a constrained sample-average problem.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B3 KKT conditions", "weight": 1.0} -->

We now compute the first-order optimality conditions.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Stationarity with respect to $\\Sigma_{j}$", "weight": 1.0} -->

Differentiating with respect to $\Sigma_{j}$ gives

<!-- chunk {"id": "body-0030", "role": "body", "section": "Primal feasibility", "weight": 1.0} -->

The primal constraints are exactly

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-B4 From KKT conditions to PI", "weight": 1.0} -->

At iteration $i$, let $K_{i}$ be a stabilizing controller. For each sample $j$, define $P_{j,i}$ and $\Sigma_{j,i}$ as the unique solutions of and, respectively. These matrices correspond to the policy-evaluation step for the current controller $K_{i}$. If one substitutes $(P_{j,i},\Sigma_{j,i})$ into the stationarity condition and solves for $K$, one obtains $\widehat{K}_{i+1}$ defined in that is the policy-improvement step used in the algorithm.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-B5 Interpretation as a Newton-like policy update", "weight": 1.0} -->

The exact KKT system couples $K$, $\{P_{j}\}$, and $\{\Sigma_{j}\}$ through the nonlinear Lyapunov equations. Solving it directly would require tackling the full nonconvex sample-average problem. Our policy-iteration method instead proceeds by alternating between: Policy evaluation: compute $(P_{j,i},\Sigma_{j,i})$ from and for the current $K_{i}$; Policy improvement: compute $\widehat{K}_{i+1}$ from the linearized KKT condition.

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-B5 Interpretation as a Newton-like policy update", "weight": 1.0} -->

Thus, the update $\widehat{K}_{i+1}$ may be viewed as the controller that satisfies the stationarity condition of the Lagrangian while keeping the evaluation quantities $(P_{j,i},\Sigma_{j,i})$ fixed at the current iterate.

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-B5 Interpretation as a Newton-like policy update", "weight": 1.0} -->

Finally, to preserve joint stability across all sampled systems, we do not replace $K_{i}$ by $\widehat{K}_{i+1}$ directly. Instead, we take a damped step where $\alpha$ is selected so that every closed-loop matrix $A_{j}+B_{j}K_{i+1}$ remains Schur stable and the sample-average cost decreases sufficiently (see Section V).

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-B5 Interpretation as a Newton-like policy update", "weight": 1.0} -->

The derivation above shows that the policy-improvement equation used in our algorithm is not ad hoc. It arises directly from the KKT stationarity condition of the constrained sample-average DR-LQR problem, after freezing the policy-evaluation quantities associated with the current stabilizing controller.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Theoretical Analysis", "weight": 1.0} -->

We analyze the proposed policy iteration algorithm along three dimensions: (i) preservation of closed-loop stability during the iterations, (ii) descent of the sample-average objective, and (iii) subsequential convergence. Under an additional gradient-dominance condition, we further obtain a linear convergence rate.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Theoretical Analysis", "weight": 1.0} -->

Throughout the analysis we consider the sample-average objective and the level set Let $K_{i}\in\mathcal{K}_{js,\gamma}$ and the policy-improvement direction be $\Delta_{i}:=\widehat{K}_{i+1}-K_{i}$, where $\widehat{K}_{i+1}$ solves the policy-improvement equation derived. The next iterate is obtained by $K_{i+1}=K_{i}+\alpha\Delta_{i}$, where $\alpha>0$ is the step size.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Theoretical Analysis", "weight": 1.0} -->

Recent work suggests that under moderate system heterogeneity, the sample-average LQR objective exhibits favorable geometric properties, including smoothness and gradient dominance. Motivated by this, we impose the following assumptions.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Assumption 2 (Smoothness)", "weight": 1.0} -->

$\mathcal{K}_{js,\gamma}$ is compact and the sample-average objective $J_{SA}$ is continuously differentiable and $L$-smooth on $\mathcal{K}_{js,\gamma}$.

<!-- chunk {"id": "body-0040", "role": "body", "section": "V-A Closed-Loop Stability Preservation", "weight": 1.0} -->

We begin by establishing that the algorithm operates entirely within the stabilizing region. This property is fundamental; without it, the objective $J_{SA}(K)$ may become unbounded or undefined, and subsequent descent and convergence would no longer hold.

<!-- chunk {"id": "body-0041", "role": "body", "section": "V-B Descent Property", "weight": 1.0} -->

Having guaranteed that the iterates remain stabilizing, we next analyze the optimization aspect of the algorithm. In particular, we show that the policy-improvement step defines a descent direction for the objective, which, together with an appropriate step size, leads to monotonic decrease of the sample-average cost.

<!-- chunk {"id": "body-0042", "role": "body", "section": "V-C Subsequential Convergence", "weight": 1.0} -->

We now combine the stability preservation and descent properties to establish convergence of the iterates. Intuitively, stability ensures that the iterates remain in a well-defined region, while monotonic decrease prevents oscillations and forces the sequence toward stationary points.

<!-- chunk {"id": "body-0043", "role": "body", "section": "V-D Linear Convergence", "weight": 1.0} -->

The previous result ensures convergence to stationary points. We now strengthen this result by showing that, under an additional gradient-dominance condition, the convergence is in fact global and occurs at a linear rate.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

In this section, we numerically study the convergence behavior of the proposed policy iteration method for domain-randomized LQR and compare it with Policy Gradient descent and a semidefinite programming (SDP)-based approach (SDPD).

<!-- chunk {"id": "body-0045", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

To illustrate the behavior of PI, we consider a two-dimensional inverted pendulum linearized and discretized around the upright equilibrium. The system dynamics are given by where $\Delta t=0.01$ and $g=10$. The mass $m$ and pole length $l$ are uncertain parameters with nominal value $1$, each subject to independent uniform perturbations of $\pm 25\%$.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

We approximate the sample-average objective $J_{SA}$ using $M=50$ sampled systems, and the step size are $\alpha=0.1$ and $0.001$ for PI and PG, respectively. The optimal controller $K_{\star}$ is computed via a dense grid search over the two-dimensional gain space.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

Fig. 1 shows the evolution of the feedback gain starting from $K_{0}=[-120,\,-10]$. The contour lines correspond to level sets of $J_{SA}(K)$. PG follows directions orthogonal to the level sets, as expected. The SDP-based method exhibits similar behavior when using small perturbation sizes.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

In contrast, the PI updates move toward the minimizer of a local quadratic approximation of $J_{SA}$, which can result in more direct progress toward $K_{\star}$. In this example, the update direction is well aligned with the optimal solution, leading to a nearly straight trajectory toward $K_{\star}$.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

Fig. 1: Trajectory of controller updates for PI, PG, and SDPD starting from K0 = [−120, − 10].

<!-- chunk {"id": "body-0050", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

This behavior is not universal and depends on the initial controller. Fig. 2 shows the trajectories for initialization $K_{0}=[-16,\,-40]$. In early iterations, the PI updates follow descent directions that move the controller toward the interior of the stabilizing set rather than directly toward the optimum. As the iterates move away from the boundary, the update direction becomes better aligned with $K_{\star}$, resulting in accelerated convergence.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Numerical Analysis", "weight": 1.0} -->

Fig. 2: Trajectory of controller updates for PI, PG, and SDPD starting from K0 = [−16, − 40].

<!-- chunk {"id": "body-0052", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We studied policy optimization under domain randomization for linear quadratic control to learn a single state-feedback controller that minimizes the average cost across uncertain systems. We demonstrated that our policy iteration algorithm preserves closed-loop stability and monotonically decreases the sample-average objective at each iteration. Furthermore, we established subsequential convergence to stationary points and, under a gradient-dominance condition, proved a global linear convergence rate.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Conclusion", "weight": 1.5} -->

This work provides a theoretical foundation for domain-randomized control, bridging classical LQR and learning-based methods. Future directions include extensions to stochastic or time-varying domains, data-driven settings with finite-sample guarantees, and nonlinear systems.
