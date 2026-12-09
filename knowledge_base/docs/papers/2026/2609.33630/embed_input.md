<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Differentiable optimization brings the structural guarantees of mathematical optimization to network pipelines, allowing them to be trained end-to-end. However, its application remains challenging for nonconvex constrained problems, as existing differentiable solvers often suffer from limited modeling expressiveness due to their reliance on specialized problem structures, while also incurring substantial computation time and memory overhead in both the forward and backward passes. To address these challenges, we propose lapanda, a matrix-free differentiable solver for nonconvex optimization with general constraints. It reformulates the problem to a sequence of augmented Lagrangian subproblems, each handled by a first-order inner solver through a proximal averaged quasi-Newton algorithm with adaptive linesearch, thus enabling efficient forward optimization. We establish local well-posedness of the solution map and convergence of the outer iterations, and further derive a sensitivity alignment between the original problem and the final subproblem in the backward pass, demonstrating that the subproblem sensitivity, which can be computed efficiently in a matrix-free manner, provides a principled approximation to the exact optimizer sensitivity.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

We evaluate lapanda on nonconvex constrained Rosenbrock benchmarks, imitation learning with several representative constrained optimal control problems, and embedded robotic obstacle-avoidance tasks. Compared with state-of-the-art differentiable solvers, lapanda delivers substantial reductions in computation time and memory footprint while maintaining reliable constraint satisfaction and learning performance.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Differentiable optimization serves as a bridge between optimization and machine learning, enabling structural priors and constraints to be embedded into learning frameworks. This paradigm has been applied to a wide range of learning and control problems and safety-critical applications, such as learning personalized driving behaviors from demonstrations, integrating model-based planning into end-to-end autonomous driving systems, and combining reinforcement learning with optimal control for robotic systems.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Despite its promise, differentiable optimization faces two practical bottlenecks. First, many existing differentiable solvers gain computational efficiency by tailoring their formulations to specific problem structures, including convexification, least-squares objectives, and temporal structure in optimal control problems (OCPs). Second, both optimization and sensitivity computation typically rely on explicit KKT matrix construction and factorization, resulting in substantial computational and memory overhead. These bottlenecks are particularly restrictive for general nonconvex constrained problems with limited resources. We therefore propose lapanda, a matrix-free differentiable solver for nonconvex optimization layers with general constraints. The contributions are summarized as follows: Efficient Optimization. To enable efficient optimization under general constraints, lapanda combines the augmented Lagrangian method (ALM) with a first-order PANDA solver. ALM handles the constraints, while PANDA takes care of the resulting subproblems. We theoretically proved that the forward solution is locally well-posed and convergent.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Matrix-Free Differentiation. To differentiate through the optimizer without constructing derivative matrices, we analyzed the alignment between the differential KKT systems of the original problem and the last ALM subproblem, then derived an error bound for approximating the exact solution sensitivity by the one of the final ALM subproblem. This leads to a backward pass based only on matrix-vector product operators.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Comprehensive Evaluation. To evaluate lapanda from multiple perspectives, we considered three classes of optimization problems with distinct structures: nonconvex constrained Rosenbrock benchmarks, imitation learning via parametric constrained OCP, and embedded mobile robot obstacle-avoidance tasks. The results show that lapanda reliably completes the tasks while achieving competitive computational and memory efficiency.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Cross-Platform Software. To facilitate practical deployment, we developed a C-based solver core with user-friendly Python and MATLAB interfaces, together with engineering optimizations that reduce cross-language interface overhead.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

We consider a parametric constrained optimization problem of the form | | $\displaystyle u^{\star}(\theta)\in\underset{u\in\mathbf{U}}{\operatorname{argmin}}$ | $\displaystyle\ell(u,\theta)$ | | \(P\) | | | $\displaystyle\mathrm{s.t.}$ | $\displaystyle c(u,\theta)=0,$ | | | | | | $\displaystyle h(u,\theta)\leq 0,$ | | | where $u\in\mathbb{R}^{n_{u}}$ is the decision variable and $\theta\in\mathbb{R}^{n_{\theta}}$ denotes the learnable parameter.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

In differentiable optimization, the *forward pass* corresponds to solving (P) for a given parameter $\theta$, yielding an optimizer $u^{\star}(\theta)$. In many learning problems, $\theta$ must also be adjusted so that the resulting optimizer minimizes a smooth task-level objective $\Phi(\theta)$. This leads to the outer learning problem where $\mathcal{L}_{\mathrm{out}}$ can be an imitation loss or performance loss. Differentiating the outer objective yields the chain rule as follows The main computational challenge in evaluating Eq. lies in the optimizer sensitivity $\frac{\partial u^{\star}(\theta)}{\partial\theta},$ whose efficient computation constitutes the *backward pass* of (P).

<!-- chunk {"id": "body-0011", "role": "body", "section": "lapanda", "weight": 1.0} -->

This section details the algorithmic principle of lapanda, as shown in Figure 1. The *forward pass* is detailed in Section 4.1, where the nonconvex constrained problem is reformulated into ALM subproblems and reduced to a composite form handled by PANDA. In Section 4.2, we derive the *backward pass* by comparing the sensitivity systems of the original problem and the final ALM subproblem, thereby motivating a matrix-free approximate implementation.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Forward Pass: Augmented Lagrangian with PANDA", "weight": 1.0} -->

We now describe the forward pass of lapanda for solving the parameterized problem (P). To make the following calculation and analysis well defined, we impose the standing assumptions below.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

Let $u^{\star}$ be a local solution of problem (P). We assume that: The functions $\ell(u,\theta)$, $c(u,\theta)$, and $h(u,\theta)$ are continuously differentiable and their derivatives are locally Lipschitz continuous. The simple set $\mathbf{U}$ is nonempty and closed.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

The functions $\ell(u,\theta)$, $c(u,\theta)$, and $h(u,\theta)$ are $C^{2,1}$ (twice continuously differentiable with locally Lipschitz second derivatives) in a neighborhood of $u^{\star}$. The set $\mathbf{U}$ admits a local $C^{2,1}$ active-constraint representation near $u^{\star}$. With this representation, the full constrained problem satisfies the linear independence constraint qualification (LICQ), the second-order sufficient condition (SOSC), and strict complementarity at $u^{\star}$.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Slack reformulation and augmented Lagrangian", "weight": 1.0} -->

Firstly, we rewrite the general equality and inequality constraints in a unified set-membership form by defining Then the constraints in (P) can be compactly written as $G(u,\theta)\in\mathcal{D}$.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Slack reformulation and augmented Lagrangian", "weight": 1.0} -->

By introducing an auxiliary slack variable $z\in\mathcal{D}$, problem (P) is equivalently written as | | $\displaystyle\min_{u\in\mathbf{U},\ z\in\mathcal{D}}$ | $\displaystyle\ell(u,\theta)$ | | \(3\) | | | $\displaystyle\mathrm{s.t.}$ | $\displaystyle G(u,\theta)-z=0.$ | | | With a penalty parameter $\rho>0$ and multiplier $\lambda\in\mathbb{R}^{n_{c}+n_{h}}$, its augmented Lagrangian is given as At the $r$-th ALM iteration, given $(\lambda_{r},\rho_{r})$, the corresponding augmented Lagrangian subproblem reads Then, the ALM forward pass proceeds as follows: (i) Solve (P-sub); (ii) Update the multiplier using the resulting feasibility residual; and (iii) Increase the

<!-- chunk {"id": "body-0017", "role": "body", "section": "Slack reformulation and augmented Lagrangian", "weight": 1.0} -->

penalty parameter only when the residual fails to decrease sufficiently. The complete calculation steps are summarized in Algorithm 1.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Slack reformulation and augmented Lagrangian", "weight": 1.0} -->

1: Input: parameter θ, initial primal variable u0, multiplier λ0, penalty ρ0, constants κdec ∈, τρ > 1, tolerances εALM > 0, and maximum number of ALM iterations Rmax ∈ ℕ+ 4: Solve the ALM subproblem (ur + 1, zr + 1) ≈ arg minu ∈ U, z ∈ 𝒟ℒρr(u, z, λr; θ) 7: Set ρr + 1 = ρr if ∥sr + 1∥ ≤ κdec∥sr∥, and ρr + 1 = τρρr otherwise Algorithm 1 Forward pass of lapanda

<!-- chunk {"id": "body-0019", "role": "body", "section": "Remark 1 (Inner subproblem solved by PANDA)", "weight": 1.0} -->

The main computational burden in Algorithm 1 arises from solving the ALM subproblem. Following the reduction in Pas et al., we eliminate $z$ before invoking the inner solver, yielding a reduced problem only in $u$ Since $\mathbf{U}$ typically represents simple control-input constraints, often in the form of box constraints, this reduced problem is equivalently written as the smooth-plus-nonsmooth composite problem which can be handled efficiently in a matrix-free manner by PANDA. The $z$-elimination derivation and the inner PANDA procedure are given in Appendix B.1 and Appendix B.2, respectively.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Remark 2 (Warm start)", "weight": 1.0} -->

Warm-starting plays a key role in the computational efficiency of lapanda. The initial primal variable, multiplier, and penalty parameter affect both the number of ALM outer iterations and the conditioning of the subproblem. An overly small penalty may require repeated penalty increases, whereas an overly large penalty can make the inner problem ill-conditioned. Thus, warm-starting with information from previous solves is an effective strategy.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Remark 2 (Warm start)", "weight": 1.0} -->

For the forward pass computation described above, we draw on local augmented Lagrangian theory to establish the following local well-posedness and convergence result.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Backward Pass: Sensitivity Alignment and Matrix-Free Differentiation", "weight": 1.0} -->

This subsection derives the backward pass of lapanda through sensitivity alignment and matrix-free differentiation. As shown in the outer-gradient expression Eq., the key computational quantity is the solution sensitivity $D_{\theta}u^{\star}$. We first characterize this sensitivity through the optimality conditions of the original constrained problem.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Exact sensitivity from the original KKT system", "weight": 1.0} -->

Under Assumption 1, strict complementarity implies local active-set identification. Let $\mathcal{A}_{h}$ be the active set of $h(u,\theta)\leq 0$ at $u^{\star}$. We write the locally active smooth constraints as where $\phi(u)=0$ represents the identified active manifold of the simple set $\mathbf{U}$.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Exact sensitivity from the original KKT system", "weight": 1.0} -->

Let $A=\nabla_{u}a(u^{\star},\theta)$, $C=\nabla_{u}\phi(u^{\star})$, and let $\eta^{\star},\mu^{\star}$ be the corresponding multipliers. The local active-set KKT system of Problem (P) is Applying the implicit function theorem to Eq. and differentiating with respect to $\theta$ gives where $H:=\nabla_{uu}^{2}(\ell+\eta^{\star\top}a+\mu^{\star\top}\phi),\quad B:=\nabla_{u\theta}^{2}(\ell+\eta^{\star\top}a+\mu^{\star\top}\phi),$ and $D:=\nabla_{\theta}a.$ Eq. characterizes the exact sensitivity required by the backward pass.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Exact sensitivity from the original KKT system", "weight": 1.0} -->

Instead of explicitly forming and solving this saddle-point system, which would incur substantial memory overhead, we align it with the optimality conditions of the last ALM subproblem. Such alignment exposes the same composite structure exploited by PANDA in the forward solution pass, thereby enabling a matrix-free backward pass with substantially reduced memory requirements.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Sensitivity alignment through the final ALM subproblem", "weight": 1.0} -->

For the final ALM subproblem (P-sub), let $\eta_{r}$ denotes the components of the incoming ALM multiplier $\lambda_{r}$ associated with the equality and locally active inequality constraints. Define the corresponding shifted multiplier as $\bar{\eta}_{r+1}:=\eta_{r}+\rho_{r}a(u_{r+1},\theta).$ The local optimality conditions of the final reduced lapanda subproblem are where $A_{r+1}:=\nabla_{u}a(u_{r+1},\theta)$ and $C_{r+1}:=\nabla_{u}\phi(u_{r+1})$.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Sensitivity alignment through the final ALM subproblem", "weight": 1.0} -->

-- is provided in Appendix B.4. Comparing Eq. with Eq., the two systems differ only through the ALM regularization block $-\rho_{r}^{-1}I$ and the finite-iterate mismatch from the original primal-dual solution. This motivates the following theory.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Experiments", "weight": 1.0} -->

We evaluate lapanda through three groups of experiments on representative nonconvex problems with general constraints, focusing on computational efficiency and sensitivity accuracy, learning performance, and embeddable implementation. For each experimental setting, we compare with representative solvers from Table 1 that support the corresponding problem structure.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Nonconvex Constrained Rosenbrock Benchmark", "weight": 1.0} -->

CasADi-IPOPT is a widely used baseline for general nonlinear programs, while Explicit KKT explicitly forms the original problem's KKT sensitivity system in Eq. and solves this indefinite saddle-point system using MINRES. With the relative gradient error kept below $2\%$, we compare their computation times and memory consumption.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Nonconvex Constrained Rosenbrock Benchmark", "weight": 1.0} -->

The main results are reported in Table 2. lapanda is generally faster than both baselines, particularly for larger problem instances. The forward speedup mainly stems from the efficient PANDA inner solver, while the backward advantage comes from the lightweight operator-based implementation. Its matrix-free formulation also provides a clear memory advantage. In the representative case shown in Fig. 2, most nonlinear constraints are active and are handled well by the augmented Lagrangian method of lapanda. Appendix C.1 details the experimental settings, analyzes the sensitivity-error behavior predicted by Theorem 2. ‣ Sensitivity alignment through the final ALM subproblem. ‣ 4.2 Backward Pass: Sensitivity Alignment and Matrix-Free Differentiation ‣ 4 lapanda ‣ lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers"), and describes both the strategies used to control this error and the accuracy-matching protocol used in this benchmark to ensure a fair comparison.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Imitation Learning with Constrained OCPs", "weight": 1.0} -->

We next evaluate lapanda on imitation learning tasks built from constrained OCPs. The goal is to learn problem parameters such that the MPC solution matches the target trajectory generated by a teacher controller. Accordingly, the imitation loss measures the discrepancy between the planned state-control trajectory and the demonstrated trajectory: where $N_{\mathrm{demo}}$ is the number of demonstrations, and $X^{\star}(\theta;\xi_{j}),U^{\star}(\theta;\xi_{j})$ denote the solution trajectory under parameter $\theta$ and initial condition $\xi_{j}$. We consider three representative constrained OCPs: CartPole: nonlinear underactuated dynamics with force bounds and a total control-energy constraint.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Imitation Learning with Constrained OCPs", "weight": 1.0} -->

Quadrotor: nonlinear flight dynamics with thrust and torque bounds, altitude and horizontal-position bounds, and attitude constraints.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Imitation Learning with Constrained OCPs", "weight": 1.0} -->

Robot Arm: linear joint-space dynamics with joint-velocity bounds and joint-position limits, together with nonlinear, nonconvex end-effector obstacle-avoidance geometry.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Open-loop learning", "weight": 1.0} -->

We first conduct open-loop imitation learning experiments. In this setting, each sample starts from an independent initial condition, and learning is driven by the discrepancy between the OCP solutions obtained with the current parameters and the teacher solutions generated using the target parameters. This setting evaluates whether the computed sensitivities support stable and efficient parameter learning across different initial conditions.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Open-loop learning", "weight": 1.0} -->

As shown in Fig. 3, we summarize the loss trends and average solve times on different constrained OCPs, comparing lapanda with SafePDP, an efficient PMP-based differentiable OCP solver, and TurboMPC, a recent GPU-parallel differentiable MPC solver. TurboMPC fails to converge on the CartPole task because it mainly supports pointwise inequalities, whereas this task includes a trajectory-level control-energy constraint. Across the tested tasks, lapanda achieves stable learning and the fastest solve time for these OCPs with multiple constraints. In comparison, the GPU implementation of TurboMPC is less effective at this problem scale, consistent with its reported constant-factor overhead from sparse direct linear solves.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Closed-loop learning", "weight": 1.0} -->

We further evaluate closed-loop imitation learning. Given a demonstration trajectory generated by the target parameters, the learner repeatedly rolls out the system using the current parameters in a receding-horizon manner. Learning is driven by minimizing the discrepancy between the resulting closed-loop trajectory and the demonstration, thereby directly evaluating whether the learned parameters recover the desired closed-loop policy.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Closed-loop learning", "weight": 1.0} -->

As shown in Fig. 4, lapanda achieves stable policy learning in the closed-loop setting. The constraint evolution shows that lapanda maintains the imposed constraints within the prescribed tolerance throughout training. In the Robot Arm task, the learned behavior also involves learning the constraint-related parameter, as reflected by the change in the obstacle-avoidance constraint during training. More detailed computational results are reported in Table 3.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Closed-loop learning", "weight": 1.0} -->

The solver runtimes exhibit a trend similar to that observed in the open-loop experiments. For memory usage, we report the sum of the solver construction overhead and the peak temporary memory overhead during the solve. TurboMPC incurs a heavier memory footprint due to its GPU and parallel implementation, whereas lapanda remains substantially more lightweight. Detailed problem formulations and additional experimental results are provided in Appendix C.2, and all solvers in the above experiments use the same stopping tolerance of $10^{-3}$.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Embedded Deployment", "weight": 1.0} -->

Finally, we evaluate lapanda on an embedded mobile robot equipped with a six-core Arm^®^ Cortex^®^-A78AE processor. We consider two obstacle-avoidance tasks: circular obstacle avoidance with smooth nonlinear constraints and rectangular obstacle avoidance formulated as an MPCC. We compare lapanda with acados, a representative embedded nonlinear optimal control solver, and summarize the results in Table 4.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Embedded Deployment", "weight": 1.0} -->

As summarized in Table 4, both lapanda and acados successfully solve the circular obstacle-avoidance task. The rectangular task is more challenging because its MPCC formulation violates LICQ and thereby induces a singular KKT matrix. Consequently, acados, which relies on local KKT models, fails to converge under the tested configurations. In contrast, the first-order PANDA inner solver of lapanda relies on a proximal-residual optimality measure rather than KKT systems. Combined with ALM constraint penalization, it can progressively approach the feasible set from infeasible iterates, empirically converging outside our theoretical assumptions and supporting successful imitation learning. The learning process is shown in Fig. 6. We further evaluate both solvers using a smooth approximation of the rectangular-obstacle constraint in Appendix C.3, where the detailed problem formulations and solver configurations are provided.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We proposed lapanda, a matrix-free differentiable solver for nonconvex optimization layers with general constraints. We established its optimization and sensitivity principles and validated its effectiveness through extensive experiments, demonstrating fast computation, low memory consumption, reliable constraint satisfaction, and stable learning performance. With efficient implementations and user-friendly interfaces across multiple platforms (Appendix D), lapanda provides a practical foundation for extending differentiable optimization to broader learning and control applications.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Limitations and future work. First, the finite ALM penalties used in lapanda introduce approximation errors in the backward sensitivity. Although stable learning is observed across most experiments, further theoretical characterization and matrix-free differentiation of the original KKT system warrant investigation. Second, lapanda requires careful tuning of multiplier initialization, penalty updates, and PANDA parameters. Adaptive parameter strategies could therefore reduce manual tuning and improve robustness. Third, as a differentiable solver for nonconvex optimization layers with general constraints, lapanda does not yet exploit the temporal sparsity and dynamical structure specific to OCPs, leaving room for further scalability improvements. Finally, the current implementation targets lightweight CPU execution. Extending lapanda to GPU-parallel and batched computation represents a natural next step.
