<!-- arxiv-full-text:v1 {"arxiv_id": "2609.33630", "source": "arxiv-html"} -->

## Introduction

Differentiable optimization serves as a bridge between optimization and machine learning, enabling structural priors and constraints to be embedded into learning frameworks. This paradigm has been applied to a wide range of learning and control problems and safety-critical applications, such as learning personalized driving behaviors from demonstrations, integrating model-based planning into end-to-end autonomous driving systems, and combining reinforcement learning with optimal control for robotic systems.

Despite its promise, differentiable optimization faces two practical bottlenecks. First, many existing differentiable solvers gain computational efficiency by tailoring their formulations to specific problem structures, including convexification, least-squares objectives, and temporal structure in optimal control problems (OCPs). Second, both optimization and sensitivity computation typically rely on explicit KKT matrix construction and factorization, resulting in substantial computational and memory overhead. These bottlenecks are particularly restrictive for general nonconvex constrained problems with limited resources. We therefore propose lapanda, a matrix-free differentiable solver for nonconvex optimization layers with general constraints. The contributions are summarized as follows: Efficient Optimization. To enable efficient optimization under general constraints, lapanda combines the augmented Lagrangian method (ALM) with a first-order PANDA solver. ALM handles the constraints, while PANDA takes care of the resulting subproblems. We theoretically proved that the forward solution is locally well-posed and convergent.

Matrix-Free Differentiation. To differentiate through the optimizer without constructing derivative matrices, we analyzed the alignment between the differential KKT systems of the original problem and the last ALM subproblem, then derived an error bound for approximating the exact solution sensitivity by the one of the final ALM subproblem. This leads to a backward pass based only on matrix-vector product operators.

Comprehensive Evaluation. To evaluate lapanda from multiple perspectives, we considered three classes of optimization problems with distinct structures: nonconvex constrained Rosenbrock benchmarks, imitation learning via parametric constrained OCP, and embedded mobile robot obstacle-avoidance tasks. The results show that lapanda reliably completes the tasks while achieving competitive computational and memory efficiency.

Cross-Platform Software. To facilitate practical deployment, we developed a C-based solver core with user-friendly Python and MATLAB interfaces, together with engineering optimizations that reduce cross-language interface overhead.

## Related Work

Since OptNet introduced the idea of embedding a parametric optimization problem as a differentiable layer into a learning architecture, a growing number of differentiable optimization solvers have been crafted. Many of these methods target specific problem classes. Examples include differentiable quadratic programming layers such as qpth and ADMM-based QP layers, disciplined convex and conic optimization layers such as CVXPYLayers and diffcp, and nonlinear least-squares layers such as Theseus. Despite their effectiveness, these specialized formulations make them less suitable for general nonconvex constrained optimization problems.

More general differentiable optimization frameworks are also available. For general nonlinear programs, CasADi combines interior-point optimization with active-set KKT differentiation. For general constrained OCPs, acados combines structure-exploiting SQP with smoothed interior-point sensitivities, while SafePDP computes sensitivities through a differentiable Pontryagin method. More recently, TurboMPC exploits GPU parallelism to accelerate differentiable model predictive control (MPC). However, despite their broad applicability, these frameworks often explicitly construct and factorize matrices arising from KKT systems, imposing considerable computational and memory overhead, especially on resource-limited platforms.

A complementary line of work reduces this second-order burden. FFOLayer approximates hypergradients using only first-order information for convex programs, but requires additional forward optimization. Building on the forward-backward envelope framework, PANDA employs first-order iterations with adaptive stepsizes in the forward pass and matrix-free Krylov methods based on matrix-vector products in the backward pass, but supports only constraints that admit efficient proximal mappings.

Building on these ideas, lapanda extends the PANDA framework to general constraints. While prior work has combined ALM with proximal-type methods for forward optimization, we further establish local well-posedness and convergence for this formulation and exploit the subproblem structure to derive the sensitivity alignment and efficient matrix-free differentiation. Table 1 highlights the unique positioning of lapanda among representative differentiable solvers.

Table 1: Comparison of representative differentiable optimization solvers.

## Problem Formulation

We consider a parametric constrained optimization problem of the form | | $\displaystyle u^{\star}(\theta)\in\underset{u\in\mathbf{U}}{\operatorname{argmin}}$ | $\displaystyle\ell(u,\theta)$ | | \(P\) | | | $\displaystyle\mathrm{s.t.}$ | $\displaystyle c(u,\theta)=0,$ | | | | | | $\displaystyle h(u,\theta)\leq 0,$ | | | where $u\in\mathbb{R}^{n_{u}}$ is the decision variable and $\theta\in\mathbb{R}^{n_{\theta}}$ denotes the learnable parameter. The objective $\ell:\mathbb{R}^{n_{u}}\times\mathbb{R}^{n_{\theta}}\to\mathbb{R}$ and the constraint functions $c:\mathbb{R}^{n_{u}}\times\mathbb{R}^{n_{\theta}}\to\mathbb{R}^{n_{c}}$ and $h:\mathbb{R}^{n_{u}}\times\mathbb{R}^{n_{\theta}}\to\mathbb{R}^{n_{h}}$ are smooth and possibly nonconvex; $c$ and $h$ represent equality and inequality constraints, respectively. The set $\mathbf{U}$ represents a simple constraint set, such as a box, whose proximal mapping can be evaluated efficiently.

In differentiable optimization, the *forward pass* corresponds to solving (P) for a given parameter $\theta$, yielding an optimizer $u^{\star}(\theta)$. In many learning problems, $\theta$ must also be adjusted so that the resulting optimizer minimizes a smooth task-level objective $\Phi(\theta)$. This leads to the outer learning problem where $\mathcal{L}_{\mathrm{out}}$ can be an imitation loss or performance loss. Differentiating the outer objective yields the chain rule as follows The main computational challenge in evaluating Eq. lies in the optimizer sensitivity $\frac{\partial u^{\star}(\theta)}{\partial\theta},$ whose efficient computation constitutes the *backward pass* of (P).

### Optimal control problems

Constrained optimal control problems are common in the control of autonomous systems. A typical discretized finite-horizon OCP has the form | | $\displaystyle\xi^{\star}_{\theta}=\{x^{\star}_{0:N},u^{\star}_{0:N-1}\}\in\underset{\{x_{k},u_{k}\}}{\operatorname{argmin}}$ | $\displaystyle\sum_{k=0}^{N-1}\ell_{k}(x_{k},u_{k};\theta)+\ell_{N}(x_{N};\theta)$ | | (OCP) | | | $\displaystyle\mathrm{s.t.}$ | $\displaystyle x_{0}=x_{\mathrm{init}}(\theta),$ | | | | | | $\displaystyle c_{k}(x_{k},u_{k};\theta)=0,\quad h_{k}(x_{k},u_{k};\theta)\leq 0,$ | | | | | | $\displaystyle c_{N}(x_{N};\theta)=0,\quad h_{N}(x_{N};\theta)\leq 0,$ | | | | | | $\displaystyle u_{k}\in\mathbf{U}_{k},\quad k=0,\dots,N-1.$ | | | Here, $x_{k}\in\mathbb{R}^{n_{x}}$ and $u_{k}\in\mathbb{R}^{n_{u}}$ denote the state and control, respectively, and $f_{k}:\mathbb{R}^{n_{x}}\times\mathbb{R}^{n_{u}}\times\mathbb{R}^{n_{\theta}}\to\mathbb{R}^{n_{x}}$ denotes the dynamics. The functions $\ell_{k}$, $c_{k}$ and $h_{k}$ are the stage-wise counterparts of $\ell$, $c$ and $h$ in problem (P), with $\ell_{N}$, $c_{N}$, and $h_{N}$ denoting their terminal counterparts. While (OCP) naturally has a stage-wise dynamic structure, a single-shooting transcription recursively eliminates the states as decision variables, yielding a control-only constrained optimization problem in the generic form (P). This allows lapanda to be applied directly. We therefore develop the solver using (P) and defer the transcription details to Appendix A.

## lapanda

Figure 1: Overview of the lapanda framework.

This section details the algorithmic principle of lapanda, as shown in Figure 1. The *forward pass* is detailed in Section 4.1, where the nonconvex constrained problem is reformulated into ALM subproblems and reduced to a composite form handled by PANDA. In Section 4.2, we derive the *backward pass* by comparing the sensitivity systems of the original problem and the final ALM subproblem, thereby motivating a matrix-free approximate implementation.

### Forward Pass: Augmented Lagrangian with PANDA

We now describe the forward pass of lapanda for solving the parameterized problem (P). To make the following calculation and analysis well defined, we impose the standing assumptions below.

### Assumption 1

Let $u^{\star}$ be a local solution of problem (P). We assume that: The functions $\ell(u,\theta)$, $c(u,\theta)$, and $h(u,\theta)$ are continuously differentiable and their derivatives are locally Lipschitz continuous. The simple set $\mathbf{U}$ is nonempty and closed.

The functions $\ell(u,\theta)$, $c(u,\theta)$, and $h(u,\theta)$ are $C^{2,1}$ (twice continuously differentiable with locally Lipschitz second derivatives) in a neighborhood of $u^{\star}$. The set $\mathbf{U}$ admits a local $C^{2,1}$ active-constraint representation near $u^{\star}$. With this representation, the full constrained problem satisfies the linear independence constraint qualification (LICQ), the second-order sufficient condition (SOSC), and strict complementarity at $u^{\star}$.

### Slack reformulation and augmented Lagrangian

Firstly, we rewrite the general equality and inequality constraints in a unified set-membership form by defining Then the constraints in (P) can be compactly written as $G(u,\theta)\in\mathcal{D}$. By introducing an auxiliary slack variable $z\in\mathcal{D}$, problem (P) is equivalently written as | | $\displaystyle\min_{u\in\mathbf{U},\ z\in\mathcal{D}}$ | $\displaystyle\ell(u,\theta)$ | | \(3\) | | | $\displaystyle\mathrm{s.t.}$ | $\displaystyle G(u,\theta)-z=0.$ | | | With a penalty parameter $\rho>0$ and multiplier $\lambda\in\mathbb{R}^{n_{c}+n_{h}}$, its augmented Lagrangian is given as At the $r$-th ALM iteration, given $(\lambda_{r},\rho_{r})$, the corresponding augmented Lagrangian subproblem reads Then, the ALM forward pass proceeds as follows: (i) Solve (P-sub); (ii) Update the multiplier using the resulting feasibility residual; and (iii) Increase the penalty parameter only when the residual fails to decrease sufficiently. The complete calculation steps are summarized in Algorithm 1.

1: Input: parameter θ, initial primal variable u0, multiplier λ0, penalty ρ0, constants κdec ∈, τρ > 1, tolerances εALM > 0, and maximum number of ALM iterations Rmax ∈ ℕ+ 4: Solve the ALM subproblem (ur + 1, zr + 1) ≈ arg minu ∈ U, z ∈ 𝒟ℒρr(u, z, λr; θ) 7: Set ρr + 1 = ρr if ∥sr + 1∥ ≤ κdec∥sr∥, and ρr + 1 = τρρr otherwise Algorithm 1 Forward pass of lapanda

### Remark 1 (Inner subproblem solved by PANDA)

The main computational burden in Algorithm 1 arises from solving the ALM subproblem. Following the reduction in Pas et al., we eliminate $z$ before invoking the inner solver, yielding a reduced problem only in $u$ Since $\mathbf{U}$ typically represents simple control-input constraints, often in the form of box constraints, this reduced problem is equivalently written as the smooth-plus-nonsmooth composite problem which can be handled efficiently in a matrix-free manner by PANDA. The $z$-elimination derivation and the inner PANDA procedure are given in Appendix B.1 and Appendix B.2, respectively.

### Remark 2 (Warm start)

Warm-starting plays a key role in the computational efficiency of lapanda. The initial primal variable, multiplier, and penalty parameter affect both the number of ALM outer iterations and the conditioning of the subproblem. An overly small penalty may require repeated penalty increases, whereas an overly large penalty can make the inner problem ill-conditioned. Thus, warm-starting with information from previous solves is an effective strategy.

For the forward pass computation described above, we draw on local augmented Lagrangian theory to establish the following local well-posedness and convergence result.

### Theorem 1 (Local well-posedness and convergence)

Suppose Assumption 1 holds at a local solution $(u^{\star},z^{\star},\lambda^{\star})$ of the slack formulation Eq.. Then there exist positive constants $\bar{\rho}$, $\delta$, $\epsilon$, and $M$ such that, for any $\lambda_{r}$ and $\rho_{r}$ satisfying $\|\lambda_{r}-\lambda^{\star}\|\leq\rho_{r}\delta$ and $\rho_{r}\geq\bar{\rho}$, the following statements hold: The slack ALM subproblem (P-sub) is locally well defined. More precisely, it admits a unique local solution $(u_{r+1},z_{r+1})$ in the $\epsilon$-neighborhood of $(u^{\star},z^{\star})$. Moreover, the subproblem satisfies LICQ and SOSC at $(u_{r+1},z_{r+1})$.

With the multiplier update in Algorithm 1, the local primal-dual estimates satisfy After eliminating $z$, the reduced composite subproblem (7. ‣ Slack reformulation and augmented Lagrangian. ‣ 4.1 Forward Pass: Augmented Lagrangian with PANDA ‣ 4 lapanda ‣ lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers")) satisfies the local PANDA regularity conditions at $u_{r+1}$. In particular, $u_{r+1}$ is a strong local minimizer, and $\delta_{\mathbf{U}}$ is locally prox-regular relative to the identified active manifold. Consequently, the PANDA inner iteration is locally well posed and converges locally to $u_{r+1}$.

### Proof

### Backward Pass: Sensitivity Alignment and Matrix-Free Differentiation

This subsection derives the backward pass of lapanda through sensitivity alignment and matrix-free differentiation. As shown in the outer-gradient expression Eq., the key computational quantity is the solution sensitivity $D_{\theta}u^{\star}$. We first characterize this sensitivity through the optimality conditions of the original constrained problem.

### Exact sensitivity from the original KKT system

Under Assumption 1, strict complementarity implies local active-set identification. Let $\mathcal{A}_{h}$ be the active set of $h(u,\theta)\leq 0$ at $u^{\star}$. We write the locally active smooth constraints as where $\phi(u)=0$ represents the identified active manifold of the simple set $\mathbf{U}$.

Let $A=\nabla_{u}a(u^{\star},\theta)$, $C=\nabla_{u}\phi(u^{\star})$, and let $\eta^{\star},\mu^{\star}$ be the corresponding multipliers. The local active-set KKT system of Problem (P) is Applying the implicit function theorem to Eq. and differentiating with respect to $\theta$ gives where $H:=\nabla_{uu}^{2}(\ell+\eta^{\star\top}a+\mu^{\star\top}\phi),\quad B:=\nabla_{u\theta}^{2}(\ell+\eta^{\star\top}a+\mu^{\star\top}\phi),$ and $D:=\nabla_{\theta}a.$ Eq. characterizes the exact sensitivity required by the backward pass. Instead of explicitly forming and solving this saddle-point system, which would incur substantial memory overhead, we align it with the optimality conditions of the last ALM subproblem. Such alignment exposes the same composite structure exploited by PANDA in the forward solution pass, thereby enabling a matrix-free backward pass with substantially reduced memory requirements.

### Sensitivity alignment through the final ALM subproblem

For the final ALM subproblem (P-sub), let $\eta_{r}$ denotes the components of the incoming ALM multiplier $\lambda_{r}$ associated with the equality and locally active inequality constraints. Define the corresponding shifted multiplier as $\bar{\eta}_{r+1}:=\eta_{r}+\rho_{r}a(u_{r+1},\theta).$ The local optimality conditions of the final reduced lapanda subproblem are where $A_{r+1}:=\nabla_{u}a(u_{r+1},\theta)$ and $C_{r+1}:=\nabla_{u}\phi(u_{r+1})$.

When differentiating the final ALM subproblem, the incoming multiplier $\eta_{r}$ and penalty parameter $\rho_{r}$ are treated as fixed. Differentiating Eq. therefore gives where $H_{r+1}:=\nabla_{uu}^{2}\left(\ell+\bar{\eta}_{r+1}^{\top}a+\mu_{r+1}^{\top}\phi\right),B_{r+1}:=\nabla_{u\theta}^{2}\left(\ell+\bar{\eta}_{r+1}^{\top}a+\mu_{r+1}^{\top}\phi\right)$ and $D_{r+1}:=\nabla_{\theta}a,$ with all derivatives evaluated at $u_{r+1}$. The detailed derivation of Eqs. -- is provided in Appendix B.4. Comparing Eq. with Eq., the two systems differ only through the ALM regularization block $-\rho_{r}^{-1}I$ and the finite-iterate mismatch from the original primal-dual solution. This motivates the following theory.

### Theorem 2 (Sensitivity alignment)

Suppose the assumptions of Theorem 1. ‣ Slack reformulation and augmented Lagrangian. ‣ 4.1 Forward Pass: Augmented Lagrangian with PANDA ‣ 4 lapanda ‣ lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers") hold. Define Then the sensitivity obtained from Eq. satisfies If the ALM outer iterates converge to the local primal-dual solution, then $\epsilon_{r+1}\to 0$, and the remaining discrepancy is $O(\rho_{r}^{-1})$. Moreover, if $\rho_{r}\to\infty$, then $D_{\theta}u_{r+1}\to D_{\theta}u^{\star}$.

### Proof

Theorem 2. ‣ Sensitivity alignment through the final ALM subproblem. ‣ 4.2 Backward Pass: Sensitivity Alignment and Matrix-Free Differentiation ‣ 4 lapanda ‣ lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers") explains that the sensitivity obtained by differentiating the converged ALM subproblem approximates the exact solution sensitivity with an explicit error bound. Under the residual viewpoint, without explicitly constructing the system Eq., we compute $D_{\theta}u_{r+1}$ through the corresponding adjoint system using matrix-free Krylov methods and automatic-differentiation-based operators. Moreover, the penalty term in the subproblem yields locally positive curvature in the reduced space, which makes the efficient conjugate gradient (CG) method directly applicable. Appendix B.6 derives the required operator expressions and details the sensitivity computation procedure.

## Experiments

We evaluate lapanda through three groups of experiments on representative nonconvex problems with general constraints, focusing on computational efficiency and sensitivity accuracy, learning performance, and embeddable implementation. For each experimental setting, we compare with representative solvers from Table 1 that support the corresponding problem structure.

### Nonconvex Constrained Rosenbrock Benchmark

We first consider a nonconvex Rosenbrock-chain benchmark with smooth nonlinear constraints: | | $\displaystyle\min_{x\in\mathbb{R}^{n}}$ | $\displaystyle\sum_{i=0}^{n-2}\left[\theta_{0}(x_{i+1}-x_{i}^{2})^{2}+\theta_{1}(1-x_{i})^{2}\right]+\frac{1}{2}\theta_{2}\|x\|_{2}^{2}$ | | \(15\) | | | $\displaystyle\mathrm{s.t.}$ | $\displaystyle-2\leq x_{i}\leq 2,\qquad i=0,\ldots,n-1,$ | | | | | | $\displaystyle g_{i}(x,\theta)=x_{i}^{2}+x_{i+1}^{2}-r_{i}(\theta)^{2}\leq 0,\qquad i=0,\ldots,n-2,$ | | | where $r_{i}(\theta)=\theta_{3}+0.1\sin\left(\frac{2\pi(i+1)}{n}\right).$ We vary the problem dimension $n$ and compare lapanda with two baselines. CasADi-IPOPT is a widely used baseline for general nonlinear programs, while Explicit KKT explicitly forms the original problem's KKT sensitivity system in Eq. and solves this indefinite saddle-point system using MINRES. With the relative gradient error kept below $2\%$, we compare their computation times and memory consumption.

Table 2: Matched-accuracy comparison on the constrained Rosenbrock benchmark.

Figure 2: Normalized constraint values $\sqrt{x_{i}^{2}+x_{i+1}^{2}}/r_{i}(\theta)$ for n = 200.

The main results are reported in Table 2. lapanda is generally faster than both baselines, particularly for larger problem instances. The forward speedup mainly stems from the efficient PANDA inner solver, while the backward advantage comes from the lightweight operator-based implementation. Its matrix-free formulation also provides a clear memory advantage. In the representative case shown in Fig. 2, most nonlinear constraints are active and are handled well by the augmented Lagrangian method of lapanda. Appendix C.1 details the experimental settings, analyzes the sensitivity-error behavior predicted by Theorem 2. ‣ Sensitivity alignment through the final ALM subproblem. ‣ 4.2 Backward Pass: Sensitivity Alignment and Matrix-Free Differentiation ‣ 4 lapanda ‣ lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers"), and describes both the strategies used to control this error and the accuracy-matching protocol used in this benchmark to ensure a fair comparison.

### Imitation Learning with Constrained OCPs

We next evaluate lapanda on imitation learning tasks built from constrained OCPs. The goal is to learn problem parameters such that the MPC solution matches the target trajectory generated by a teacher controller. Accordingly, the imitation loss measures the discrepancy between the planned state-control trajectory and the demonstrated trajectory: where $N_{\mathrm{demo}}$ is the number of demonstrations, and $X^{\star}(\theta;\xi_{j}),U^{\star}(\theta;\xi_{j})$ denote the solution trajectory under parameter $\theta$ and initial condition $\xi_{j}$. We consider three representative constrained OCPs: CartPole: nonlinear underactuated dynamics with force bounds and a total control-energy constraint.

Quadrotor: nonlinear flight dynamics with thrust and torque bounds, altitude and horizontal-position bounds, and attitude constraints.

Robot Arm: linear joint-space dynamics with joint-velocity bounds and joint-position limits, together with nonlinear, nonconvex end-effector obstacle-avoidance geometry.

### Open-loop learning

We first conduct open-loop imitation learning experiments. In this setting, each sample starts from an independent initial condition, and learning is driven by the discrepancy between the OCP solutions obtained with the current parameters and the teacher solutions generated using the target parameters. This setting evaluates whether the computed sensitivities support stable and efficient parameter learning across different initial conditions.

Figure 3: Open-loop imitation learning results on different constrained OCPs.

As shown in Fig. 3, we summarize the loss trends and average solve times on different constrained OCPs, comparing lapanda with SafePDP, an efficient PMP-based differentiable OCP solver, and TurboMPC, a recent GPU-parallel differentiable MPC solver. TurboMPC fails to converge on the CartPole task because it mainly supports pointwise inequalities, whereas this task includes a trajectory-level control-energy constraint. Across the tested tasks, lapanda achieves stable learning and the fastest solve time for these OCPs with multiple constraints. In comparison, the GPU implementation of TurboMPC is less effective at this problem scale, consistent with its reported constant-factor overhead from sparse direct linear solves.

### Closed-loop learning

We further evaluate closed-loop imitation learning. Given a demonstration trajectory generated by the target parameters, the learner repeatedly rolls out the system using the current parameters in a receding-horizon manner. Learning is driven by minimizing the discrepancy between the resulting closed-loop trajectory and the demonstration, thereby directly evaluating whether the learned parameters recover the desired closed-loop policy.

Figure 4: Closed-loop imitation learning results including training loss and policy evolution.

As shown in Fig. 4, lapanda achieves stable policy learning in the closed-loop setting. The constraint evolution shows that lapanda maintains the imposed constraints within the prescribed tolerance throughout training. In the Robot Arm task, the learned behavior also involves learning the constraint-related parameter, as reflected by the change in the obstacle-avoidance constraint during training. More detailed computational results are reported in Table 3.

Table 3: Detailed performance comparison of different solvers on closed-loop OCP benchmarks.

The solver runtimes exhibit a trend similar to that observed in the open-loop experiments. For memory usage, we report the sum of the solver construction overhead and the peak temporary memory overhead during the solve. TurboMPC incurs a heavier memory footprint due to its GPU and parallel implementation, whereas lapanda remains substantially more lightweight. Detailed problem formulations and additional experimental results are provided in Appendix C.2, and all solvers in the above experiments use the same stopping tolerance of $10^{-3}$.

### Embedded Deployment

Figure 5: Mobile robot trajectory alignment.

Finally, we evaluate lapanda on an embedded mobile robot equipped with a six-core Arm^®^ Cortex^®^-A78AE processor. We consider two obstacle-avoidance tasks: circular obstacle avoidance with smooth nonlinear constraints and rectangular obstacle avoidance formulated as an MPCC. We compare lapanda with acados, a representative embedded nonlinear optimal control solver, and summarize the results in Table 4.

Table 4: Embedded deployment performance comparison.

As summarized in Table 4, both lapanda and acados successfully solve the circular obstacle-avoidance task. The rectangular task is more challenging because its MPCC formulation violates LICQ and thereby induces a singular KKT matrix. Consequently, acados, which relies on local KKT models, fails to converge under the tested configurations. In contrast, the first-order PANDA inner solver of lapanda relies on a proximal-residual optimality measure rather than KKT systems. Combined with ALM constraint penalization, it can progressively approach the feasible set from infeasible iterates, empirically converging outside our theoretical assumptions and supporting successful imitation learning. The learning process is shown in Fig. 6. We further evaluate both solvers using a smooth approximation of the rectangular-obstacle constraint in Appendix C.3, where the detailed problem formulations and solver configurations are provided.

Figure 6: Learning performance for the rectangular obstacle-avoidance imitation task.

## Conclusion

We proposed lapanda, a matrix-free differentiable solver for nonconvex optimization layers with general constraints. We established its optimization and sensitivity principles and validated its effectiveness through extensive experiments, demonstrating fast computation, low memory consumption, reliable constraint satisfaction, and stable learning performance. With efficient implementations and user-friendly interfaces across multiple platforms (Appendix D), lapanda provides a practical foundation for extending differentiable optimization to broader learning and control applications.

Limitations and future work. First, the finite ALM penalties used in lapanda introduce approximation errors in the backward sensitivity. Although stable learning is observed across most experiments, further theoretical characterization and matrix-free differentiation of the original KKT system warrant investigation. Second, lapanda requires careful tuning of multiplier initialization, penalty updates, and PANDA parameters. Adaptive parameter strategies could therefore reduce manual tuning and improve robustness. Third, as a differentiable solver for nonconvex optimization layers with general constraints, lapanda does not yet exploit the temporal sparsity and dynamical structure specific to OCPs, leaving room for further scalability improvements. Finally, the current implementation targets lightweight CPU execution. Extending lapanda to GPU-parallel and batched computation represents a natural next step.
