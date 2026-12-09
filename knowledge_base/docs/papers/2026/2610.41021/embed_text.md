<!-- arxiv-full-text:v1 {"arxiv_id": "2610.41021", "source": "arxiv-html"} -->

## Introduction

Quadratic programs lie on the critical path of many robot control tasks. QP solvers have traditionally been designed to minimize the online latency for solving one or a tiny batch of problems. Existing solvers such as qpOASES, OSQP, HPIPM, ProxQP and PIQP are highly effective under this execution model.

Nonetheless, an increasingly important class of robot learning and control workloads follows a different execution model, where optimization is embedded in an offline training pipeline and evaluated concurrently over a large number of instances. In such workloads, the same optimization layer is applied across problem instances arising from parallel environments or sampled trajectories. The resulting computational primitive is a batch of $B$ independent QPs $\{\mathcal{P}_{j}\}_{j=1}^{B}$, where the $j$-th problem $\mathcal{P}_{j}$ is given by | | $\displaystyle\min_{x_{j}}$ | $\displaystyle\tfrac{1}{2}x_{j}^{\top}P_{j}x_{j}+c_{j}^{\top}x_{j},$ | | \(1\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle A_{j}x_{j}=b_{j},$ | | | where $P_{j}\in\mathbb{S}_{+}^{n}$, $A_{j}\in\mathbb{R}^{p\times n}$, and $G_{j}\in\mathbb{R}^{m\times n}$. The dimensions $n$, $p$, and $m$, as well as the sparsity patterns of $P_{j}$, $A_{j}$, and $G_{j}$, are shared across the batch, whereas the numerical values of the problem data may vary across instances. Consequently, the relevant objective is not only low latency for an individual QP, but also high throughput over the batch while preserving the solution and termination status of each problem. This highly concurrent workload is naturally well suited to execution on Graphics Processing Units (GPUs) because the independence of the QPs exposes abundant problem-level parallelism. The case for a GPU-native solver is further strengthened by data locality. In robot learning pipelines, QP data are often produced on the GPU by a policy, dynamics model, or simulator, and the solutions are immediately consumed there. A CPU solver introduces device--host transfers and host-side synchronization, interrupting device-resident execution and precluding end-to-end CUDA Graph capture across the solver boundary. A GPU-native batched solver instead keeps the complete optimization workflow on the device, avoiding these transfers and synchronization boundaries.

### I-A Related Work

### I-A1 GPU solvers for single large sparse problems

A class of GPU-enabled solvers targets individual large-scale sparse optimization problems where sparse linear algebra is sufficiently intensive to amortize GPU kernel-launch and synchronization overheads, and reducing such overheads is therefore not a primary design objective. By contrast, these overheads can dominate when solving large batches of small-scale QPs. Moreover, they do not explicitly support batched solving. Although independent QPs can be assembled into a single block-diagonal problem, this formulation represents repeated structure as generic sparsity rather than exploiting it through batch-oriented operations, potentially resulting in suboptimal performance.

### I-A2 Batched solvers for general QP

Another class of solvers treats the batch as an explicit computational dimension for general QPs. QPTH and QPAX implement a differentiable interior-point method that solves batches of dense QPs concurrently on GPUs. Moreau is a differentiable solver for sparse conic optimization problems with shared sparsity pattern, providing both CPU and GPU backends. However, each solver is specialized for a single problem structure and does not provide unified support for dense, sparse, and multistage QPs.

### I-A3 Batched solvers for MPC

A complementary line of work exploits batching at the level of the complete nonlinear MPC pipeline. Recent GPU-based frameworks provide batched and differentiable sequential quadratic programming (SQP) implementations for large-batch MPC. These frameworks generate a batch of structurally homogeneous QP subproblems at each SQP iteration, making an efficient batched QP solver a core primitive of the overall pipeline. On CPUs, acados provides a batched and differentiable interface by parallelizing independent solves across multiple processor cores.

### I-B Contributions

We present cuPIQP as an open-source software^11^ 1 BSD-2-Clause license.. Its main technical contributions are summarized as follows: Batch-native GPU execution. We design the solver around batches of independent QPs, exploiting problem-level parallelism for high throughput while retaining independent iterates, convergence decisions, solutions, and termination statuses for all problems in the batch.

Structure-specialized QP backends. cuPIQP supports dense, sparse, and multistage QPs through specialized data layouts and linear algebra backends under a unified solver interface, allowing users to exploit the structure of a variety of problem classes.

GPU-resident integration and differentiation. Problem data, solver iterates, per-problem statuses, and adjoint computations remain on the GPU. The solver interoperates directly with CUDA-resident arrays without host staging, provides implicit differentiation through a PyTorch interface, and supports CUDA Graph capture on compatible execution paths to reduce CPU orchestration and kernel-launch overhead.

*Notation:* $\mathbb{S}^{n}_{+}$ and $\mathbb{S}^{n}_{++}$ denote symmetric positive semi-definite and positive definite matrices. For a vector $x$, $X\coloneqq\operatorname{diag}(x)$, $x\circ y$ is the element-wise product, $\mathbf{0}_{n}$ and $\mathbf{1}_{n}$ are the $n$-dimensional vector of zeros and ones, respectively. Subscript $j$ indexes the problem in the batch and $k$ the interior-point iteration.

## Preliminaries: Proximal Interior-Point Method for A Single QP

This section recalls the proximal interior-point method of PIQP for a single QP. The batch index $j$ is omitted for convenience.

### II-A Proximal Method of Multipliers

We introduce slack variables $s\in\mathbb{R}^{m}$ to rewrite the QP as | | $\displaystyle\min_{x,s}$ | $\displaystyle\tfrac{1}{2}x^{\top}Px+c^{\top}x$ | | \(2\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle Ax=b,\quad Gx-h+s=0,\quad s\geq 0.$ | | | Its augmented Lagrangian with penalty parameter $\delta>0$ is | | | $\displaystyle\mathcal{L}^{\mathrm{ALM}}_{\delta}(x,s;\lambda,\nu)\coloneqq\tfrac{1}{2}x^{\top}Px+c^{\top}x+\lambda^{\top}(Ax\!-b)$ | | \(3\) | | | | $\displaystyle+\tfrac{1}{2\delta}\|Ax\!-\!b\|_{2}^{2}\!+\nu^{\top}\!(Gx\!-h\!+s)\!+\tfrac{1}{2\delta}\|Gx\!-h\!+s\|_{2}^{2},$ | | | where $\lambda$ and $\nu$ are the multipliers of the equality and inequality constraints. The proximal method of multipliers iterates with proximal weight $\rho>0$. One interior-point iteration is applied to solve the subproblem (4a). Replacing $s\geq 0$ by a logarithmic barrier gives, at iteration $k$ with proximal centers $(\xi_{k},\lambda_{k},\nu_{k})$, where $\mu_{k}\!>\!0$ is the barrier parameter and $\sigma_{k}\in(0,1]$ is the centering parameter defined below. With the auxiliary variables $y\coloneqq\lambda_{k}+\frac{1}{\delta_{k}}(Ax-b)$ and $z\coloneqq\nu_{k}+\tfrac{1}{\delta_{k}}(Gx-h+s)$, its first-order optimality conditions read Applying Newton's method to at the current iterate $\omega_{k}=(x_{k},y_{k},z_{k},s_{k})$ yields the linear system where $r_{k}$ is the residual. The regularization terms $\rho_{k}I$ and $-\delta_{k}I$ make $J_{k}$ nonsingular for any $P\in\mathbb{S}_{+}^{n}$ and any $A$, $G$, including the rank-deficient constraint sets and singular task Jacobians that are common in practice.

### Remark 1

When solving the KKT system, we never directly factorize the non-symmetric matrix $J_{k}$. Eliminating $\Delta s_{k}$ yields the symmetric quasi-definite *augmented* system with $W_{k}=Z_{k}^{-1}S_{k}$ and $\bar{r}_{k}^{z}=r_{k}^{z}-Z_{k}^{-1}r_{k}^{s}$, which admits an $LDL^{\top}$ factorization. Alternatively, further eliminating $\Delta y_{k},\Delta z_{k}$ gives the *Schur complement* system where $\bar{r}_{k}^{x}=r_{k}^{x}+\delta_{k}^{-1}A^{\top}r_{k}^{y}+G^{\top}(W_{k}+\delta_{k}I)^{-1}\bar{r}_{k}^{z}$. The matrix $J_{k}^{\text{com}}\in\mathbb{S}_{++}^{n}$ admits a Cholesky factorization. We discuss the choice of factorization strategy in Sec. IV-C.

### II-B Mehrotra Predictor--corrector

Each iteration solves twice with the same factorization of $J_{k}$. The *predictor* solves with $\sigma_{k}\mu_{k}=0$ for the affine direction $\Delta\omega^{\mathrm{a}}_{k}$ and computes the fraction-to-the-boundary step lengths | | $\displaystyle\alpha^{\mathrm{a}}_{p}$ | $\displaystyle=\max\{\alpha\in\mid s_{k}+\alpha\Delta s^{\mathrm{a}}_{k}\geq(1-\tau)s_{k}\},$ | | \(9\) | | | $\displaystyle\alpha^{\mathrm{a}}_{d}$ | $\displaystyle=\max\{\alpha\in\mid z_{k}+\alpha\Delta z^{\mathrm{a}}_{k}\geq(1-\tau)z_{k}\},$ | | | with $\tau=0.995$. The centering parameter follows from the predicted complementarity reduction, | | $\displaystyle\eta_{k}$ | $\displaystyle=\frac{(s_{k}+\alpha^{\mathrm{a}}_{p}\Delta s^{\mathrm{a}}_{k})^{\top}(z_{k}+\alpha^{\mathrm{a}}_{d}\Delta z^{\mathrm{a}}_{k})}{s_{k}^{\top}z_{k}},$ | | \(10\) | | | $\displaystyle\sigma_{k}$ | $\displaystyle=\max\{0,\min\{1,\eta_{k}\}\}^{3}.$ | | | The *corrector* sets $\mu_{k}=s_{k}^{\top}z_{k}/m$ and solves again with the complementarity residual replaced by giving $\Delta\omega^{\mathrm{c}}_{k}$ and step lengths $(\alpha^{\mathrm{c}}_{p},\alpha^{\mathrm{c}}_{d})$ from with $\Delta\omega^{\mathrm{a}}_{k}$ replaced by $\Delta\omega^{\mathrm{c}}_{k}$. The iterate is updated as | | $\displaystyle(x_{k+1},s_{k+1})$ | $\displaystyle\leftarrow(x_{k},s_{k})+\alpha^{\mathrm{c}}_{p}(\Delta x^{\mathrm{c}}_{k},\Delta s^{\mathrm{c}}_{k}),$ | | \(12\) | | | $\displaystyle(y_{k+1},z_{k+1})$ | $\displaystyle\leftarrow(y_{k},z_{k})+\alpha^{\mathrm{c}}_{d}(\Delta y^{\mathrm{c}}_{k},\Delta z^{\mathrm{c}}_{k}).$ | | |

### II-C Parameter Updates and Termination Criteria

After each step, the proximal centers $(\xi_{k},\lambda_{k},\nu_{k})$ and the parameters $(\rho_{k},\delta_{k})$ are updated as implemented in PIQP \[5, Alg. 2\]: the dual centers $(\lambda,\nu)$ are moved to $(y_{k+1},z_{k+1})$ and $\delta$ is reduced aggressively only if the primal residual has decreased by a fixed factor, and otherwise $\delta$ is reduced more cautiously; the primal center $\xi$ and $\rho$ are treated in the same way based on the dual residual. Both parameters are bounded below by $\underline{\delta},\underline{\rho}>0$ for numerical stability.

The termination is checked according to the absolute and relative residuals as follows: | | $\displaystyle r_{\mathrm{p}}$ | $\displaystyle=\max\{\left\|Ax-b\right\|_{\infty},~\left\|Gx-h+s\right\|_{\infty}\},$ | | \(13\) | | | $\displaystyle r_{\mathrm{d}}$ | $\displaystyle=\left\|Px+A^{\top}y+G^{\top}z+c\right\|_{\infty},$ | | | | | $\displaystyle r_{\mathrm{g}}$ | $\displaystyle=\left|x^{\top}Px+c^{\top}x+b^{\top}y+h^{\top}z\right|,$ | | | and their problem-dependent scales | | $\displaystyle\gamma_{\mathrm{p}}$ | $\displaystyle=\max\{\|Ax\|_{\infty},\|b\|_{\infty},\|Gx\|_{\infty},\|h\|_{\infty},\|s\|_{\infty}\},$ | | \(14\) | | | $\displaystyle\gamma_{\mathrm{d}}$ | $\displaystyle=\max\{\|Px\|_{\infty},\|A^{\top}y\|_{\infty},\|G^{\top}z\|_{\infty},\|c\|_{\infty}\},$ | | | | | $\displaystyle\gamma_{\mathrm{g}}$ | $\displaystyle=\max\{|x^{\top}Px|,|c^{\top}x|,|b^{\top}y|,|h^{\top}z|\},$ | | | The solver terminates when

## Differentiation through QPs

For learning applications, we differentiate the primal--dual solution $\omega(\theta)\coloneqq(x,y,z,s)$ with respect to the QP data $\theta\coloneqq(P,A,G,c,b,h)$, aiming at computing $\frac{\partial\omega}{\partial\theta}$. Let $F(\theta,\omega)$ denote the optimality residual, obtained from by setting $\rho=\delta=0$ and the complementarity target $\mu=0$. Together with $s,z\geq 0$, the equation $F(\theta,\omega)=0$ gives the KKT conditions for the QP. At a solution where $\partial F/\partial\omega$ is non-singular, the implicit function theorem gives Notice that $\frac{\partial F}{\partial\omega}$ can be approximated by $J_{k}$ in since they only differ by the regularization terms on the diagonal: where $\rho_{k},\delta_{k}$ are small at the final iteration. Additionally, the regularization terms ensure that $J_{k}$ is non-singular. Therefore, we approximate the solution sensitivity by Let $\ell(\omega)$ be a scalar loss that depends on $\theta$ through $\omega$. Given the incoming gradient $\nabla_{\omega}\ell$, its gradient w.r.t. $\theta$ is where the adjoint variable $\eta$ is computed by solving

### Remark 2

If factors corresponding to $J_{k}^{\text{aug}}$ or $J_{k}^{\text{com}}$ at the same $\omega_{k},\rho_{k},\delta_{k}$ are available, they can be reused for the adjoint solve. Otherwise, $J_{k}$ must be refactorized during the backward pass.

By reading off the partition $\eta=(\eta_{x},\eta_{y},\eta_{z},\eta_{s})$, the individual data gradients are | | $\displaystyle\nabla_{P}\ell$ | $\displaystyle=\tfrac{1}{2}(\eta_{x}x^{\top}+x\eta_{x}^{\top}),$ | $\displaystyle\quad\nabla_{c}\ell$ | $\displaystyle=\eta_{x},$ | | \(21\) | | | $\displaystyle\nabla_{A}\ell$ | $\displaystyle=y\eta_{x}^{\top}+\eta_{y}x^{\top},$ | $\displaystyle\nabla_{b}\ell$ | $\displaystyle=-\eta_{y},$ | | | | | $\displaystyle\nabla_{G}\ell$ | $\displaystyle=z\eta_{x}^{\top}+\eta_{z}x^{\top},$ | $\displaystyle\nabla_{h}\ell$ | $\displaystyle=-\eta_{z}.$ | | | The expression for $\nabla_{P}\ell$ is symmetrized because $P$ is parameterized as a symmetric matrix.

### Remark 3

For sparse matrices with fixed sparsity patterns, the gradients with respect to $P$, $A$, and $G$ are obtained by gathering the corresponding dense expressions in only at their structural nonzeros.

## Batched GPU Execution and Implementation

The cuPIQP solver executes the proximal interior-point method described in Section II through batched operations. The solver is implemented in Python and uses NVIDIA Warp for managing device arrays and generating GPU kernels, with a shared iteration loop and dedicated linear algebra backends for dense, sparse, and multistage problems.

### IV-A GPU-Resident Batch Execution and Termination Control

cuPIQP is GPU-resident in both numerical data and iteration control. ^22^ 2 The current sparse backend retains GPU-resident numerical data and computations, but limitations of cuDSS still require a host-side continuation check between iterations. A batch consists of QPs with common dimensions and structural patterns but potentially different numerical data. Problem data and solver variables are stored in device arrays with an explicit batch dimension. All numerical problem data, solver states, and intermediate quantities remain in device memory throughout the solve. The interface accepts device arrays supporting the CUDA array interface through zero-copy views, avoiding intermediate host staging.

Each instance maintains its own primal--dual iterate, proximal centers, regularization parameters, step lengths, and solver status, and advances according to the update rules in Section II. Since instances generally require different numbers of iterations, a device-resident activity indicator $a_{j}\in\{0,1\}$ records whether problem $\mathcal{P}_{j}$ requires further iterations. After each iteration, the convergence conditions in are evaluated independently for each active instance. An instance becomes inactive upon convergence or detection of another terminal solver status, including unboundedness and infeasibility. Subsequent updates to its iterate, proximal centers, and solver parameters are disabled, preserving its final solution and termination status.

Step lengths, parameter updates, termination checks, and activity updates are computed on the GPU. The activity indicators are reduced on the device to form the aggregate continuation flag $a^{\mathrm{batch}}=\bigvee_{j=1}^{B}a_{j}$. The shared loop terminates when this flag is false, or the prescribed iteration limit is reached. Both per-instance numerical decisions and batch-level loop control therefore remain on the device, avoiding per-iteration host intervention and host--device synchronization unless verbose output is enabled to print solver progress at each iteration.

### IV-B Execution Overhead Reduction

For batches of small QPs, kernel dispatch and memory allocation can account for a substantial fraction of the solve time. cuPIQP makes efforts to reduce these costs through kernel fusion, workspace reuse, and CUDA graph replay.

Operations for residual evaluation, variable updates, step-length computation, regularization updates, and termination checks are grouped into a small number of Warp kernels, reducing kernel launches and intermediate memory traffic. The required reductions are performed independently within each QP using per-problem block reductions.

During the setup phase, cuPIQP allocates reusable solver workspaces, generates and compiles the required Warp kernels, and performs structure-dependent preprocessing like re-ordering and symbolic analysis where required. The allocated workspaces, compiled kernels, and preprocessing results are reused across subsequent update, solve, and optional backward phases, keeping allocation, compilation, and preprocessing outside repeated solves. The persistent workspaces also provide stable memory addresses for CUDA graph capture and replay.

The device-side iteration control described in Section IV-A is implemented using CUDA conditional graph nodes to determine whether to execute another iteration. A complete iteration is captured once and replayed for subsequent iterations, reducing the host-side overhead of dispatching individual kernels and library calls. Verbose execution instead uses a host-controlled loop to report progress at each iteration. The interface also supports capturing update and solve within a user-defined CUDA graph when full-solve capture is supported and verbose output is disabled. This allows simulation, QP construction, solution, and actuation to form a single replayable pipeline in robotic applications.

### IV-C Problem Representations and Linear Algebra Backends

cuPIQP provides dedicated interfaces for dense, sparse, and multistage QPs. All three follow the batched algorithm of Section IV and share the surrounding implementation, but differ in input representation, data layout, and KKT solution strategy.

### IV-C1 Dense solver

All problem data are given as dense arrays and stored, together with all solver variables, as contiguous device arrays with a leading batch dimension, so that every operation of the iteration is a uniform batched operation without indirect memory access. The dense solver uses the Schur complement system, which is factorized and solved with the batched Cholesky routines. The matrix $A_{j}^{\top}A_{j}$ is computed once and cached for reuse across iterations. For small matrices (empirically smaller than $32\times 32$), we use shape-specialized kernels for linear algebra operations, while using cuBLAS and cuSOLVER for larger matrices.

### IV-C2 Sparse solver

The matrices $P_{j}$, $A_{j}$, and $G_{j}$ are given in compressed sparse rows (CSR) format with one sparsity pattern for the whole batch. The index arrays are stored once, and the nonzero values are stored as contiguous batched device arrays. The sparse solver uses the augmented system and performs $LDL^{\top}$ factorization through cuDSS. The symbolic analysis is performed once in the setup phase and reused for the subsequent numerical factorization and triangular solve.

### IV-C3 Multistage solver

The multistage solver targets batched QPs arising from multistage optimization problems following, such as optimal control problems (OCPs). For $j=1,\ldots,B$, each $\mathcal{P}_{j}$ has the form where $x_{j,i}\in\mathbb{R}^{n_{i}}$ denotes the decision variable at stage $i$ of $\mathcal{P}_{j}$, and $N$ is the horizon length. We assume uniform stage sizes, with $p_{i}$ equality constraints and $m_{i}$ inequality constraints at every stage.^33^ 3 For OCPs, the terminal stage typically has no control input and therefore fewer variables. We can pad it to obtain a uniform stage size. All QPs in the batch share $N$, $n_{i}$, $p_{i}$, $m_{i}$, while their numerical data may vary with $j$. The stage blocks are given directly and stored as batched dense arrays and never assembled into big sparse matrices.

With the Schur complement formulation, the matrix $J_{k}^{\text{com}}$ has a block-tri-diagonal structure. We solve it using the parallel method proposed in and its open-source implementation socu, which achieves an $\mathcal{O}(\log N)$ time complexity ^44^ 4 The $\mathcal{O}(\log N)$ time complexity assumes sufficient hardware resources to execute the operations concurrently. With a sufficiently large batch size, the GPU can saturate the available parallelism and the wall-clock time no longer exhibits logarithmic scaling w.r.t. $N$. thanks to the parallelism exploited both across the batch and along the horizon, while the sequential approaches in have $\mathcal{O}(N)$ time complexity.

### IV-D Constraint Handling and Numerical Robustness

Two-sided inequalities $h_{l}\leq Gx\leq h_{u}$ and variable bounds $x_{l}\leq x\leq x_{u}$ arise frequently in robotics. cuPIQP accepts both forms directly and incorporates their contributions using the treatment in \[28, Ch. 3\], avoiding enlarging the Schur complement system.

To improve numerical conditioning, cuPIQP applies Ruiz equilibration. Optional iterative refinement is available after each linear solve. The maximum number of refinement iterations is user-configurable.

### IV-E Implicit Differentiation

We implement the implicit differentiation method in Section III. When factors of the KKT system at the differentiation point are available, they can be reused for the adjoint solve without an additional factorization, as mentioned in Remark 2. However, when differentiating through closed-loop trajectories generated by an optimization-based policy, as demonstrated in Sec. V-C, retaining the factors from every forward solve can require substantial memory. We therefore only save the problem coefficients and solutions needed to reconstruct each system and perform numerical factorization again during the backward pass, trading additional computation for reduced memory usage. We also implement dedicated PyTorch and JAX interfaces to integrate the forward solve and backward computation into their respective automatic differentiation pipelines.

Fig. 1: Batched solve time (top) and distribution of iterations at B = 16384 (bottom) for the IK and WBC problems, with the median marked by solid black bars. The iteration limit is marked with a red dashed line. The hollow markers indicate that for at least one QP in the batch, the solver failed to converge to the required tolerance within the maximum number of iterations.

## Experimental results

We comprehensively evaluate the cuPIQP solver on batched QPs from multiple robotic applications, including inverse kinematics, whole-body control, and differentiable linear MPC.

### V-A Experimental Setting

All experiments run on Ubuntu 24.04 with an Intel Ultra 9 285K CPU, 64 GB of RAM, and an NVIDIA GeForce RTX 5090 (32 GB), under float64 arithmetic. We compare cuPIQP against QPAX and Moreau, with the latter using cuDSS as its linear-system solver. Iterative refinement is disabled if applicable. We additionally include PIQP 's sparse backend and HPIPM^55^ 5 We use its balance mode, same as the default setting in acados. as CPU solver baselines, using custom C++ bindings to create 8 solver instances pinned onto 8 performance cores of the CPU to solve the batched QPs concurrently with OpenMP.

For all solvers, we use absolute tolerance $10^{-6}$ and relative tolerance $10^{-7}$, except QPAX because it struggles to converge to high accuracy and frequently runs to the maximum iteration. Therefore, we relax its tolerance to $10^{-4}$, giving it a potential advantage in both iteration count and solve time.

We report steady-state wall time with solver data already resident in host or device memory. Data preparation, setup, JIT compilation, and CUDA-graph capture are excluded. The first call warms up the solvers under every configuration. Reported times are medians of at least 20 solves in Sec. V-B and 10 solves in Sec. V-C.

### V-B Batched Inverse Kinematics and Whole-body Control

### V-B1 Inverse kinematics

We form IK QPs such that each QP is a linearized SQP step of the nonlinear IK problem at the current configuration $q$. Given the Jacobian $J_{i}(q)$ and pose error $d_{i}(q)$ of each end-effector $i$, we compute a joint increment $\Delta q$ by weighting its task-space tracking residual with $W_{i}\succeq 0$. We set the damping weight to $w=10^{-3}$ and use $\gamma=0.95$ to retain a margin from the joint limits: The two Unitree G1 benchmark datasets record the QPs generated by GMR while retargeting all 77 motion-capture sequences from the LAFAN1 dataset that span diverse motions including walking, running, and fighting. Each recorded QP is sampled from a different motion frame, while the dataset collectively covers different SQP iterations. Together, these variations yield a diverse benchmark dataset that captures both the changing robot configurations and the different numerical regimes encountered throughout SQP convergence in practical applications. The benchmark datasets for Franka and ALOHA robots are constructed in the same manner using real-world teleoperation data and, respectively.

### V-B2 Batched whole-body control

We form inverse dynamics WBC QPs for the 29-DoF Unitree G1, generated from LAFAN1 motions retargeted to the robot. Following a standard inverse dynamics formulation, each QP has 76 variables comprising generalized accelerations, joint torques, and two 6D sole wrenches; 47 rigid-body-dynamics and contact-acceleration equalities; 20 friction, center-of-pressure, and torsional inequalities; and joint, torque, acceleration, and wrench bounds. Left support, right support, flight, and double support are represented with a common dimension and sparsity pattern by setting airborne contact wrenches to zero. The objective tracks the recorded whole-body motion and regularizes torques and contact wrenches.

### V-B3 Results

We compare cuPIQP-dense, cuPIQP-sparse, Moreau, QPAX, and PIQP for $B=64,128,\ldots,16384$. Recomputed constraint violations are below $10^{-6}$ and objectives agree with each other within $10^{-5}$, except for QPAX, which reaches the iteration limit without converging on some problems. At $B=16384$, QPAX fails on 56 G1 problems and 215 G1-with-hands problems.

Fig. 1 reports the batch-scaling solver time and the distribution of iterations for problems in the largest batch. Among the dense solvers, cuPIQP-dense consistently achieves lower solve times than QPAX, despite using a stricter stopping tolerance. The difference is most pronounced on the G1 IK and WBC problems, where QPAX reaches the iteration limit for a subset of instances. Among the sparse solvers, cuPIQP-sparse consistently outperforms Moreau with up to $18.8\times$ speedup.

Importantly, the speedups are not obtained by reducing the number of interior-point iterations: the iteration distributions of both cuPIQP backends exhibit tightly clustered iteration counts, with medians comparable to those of Moreau and PIQP. Therefore, the substantial timing advantage over Moreau and QPAX is consistent with the emphasis on performance optimization in Section IV-B.

The cuPIQP dense solver remains preferable for the small problems, whereas its sparse solver becomes about $1.65\times$ faster than the dense solver for the G1-with-hands problems, demonstrating the benefit of exploiting sparsity once the problem is sufficiently large.

Compared to the CPU solver PIQP, 8-core PIQP is faster at small batch sizes across all five benchmarks, but is surpassed by cuPIQP as the batch size increases due to the improved GPU utilization and amortization of fixed execution costs. At the largest batch, cuPIQP is faster than PIQP by $1.81\times$ on Franka IK, $2.47\times$ on G1 IK, $1.29\times$ on G1--with--hands IK, and $4.26\times$ on ALOHA.

### V-C Learning Differentiable Linear MPC for Quadrotors

Fig. 2: Learning the MPC weights at B = 256. (a) Top-down paths of a closed-loop rollout with the initial weights (top) and with the learned weights (bottom). The dot marks the starting position. (b) Training loss versus Adam step. (c) Loss versus wall-clock training time; markers show the end of the 60 steps with the training time.

TABLE I: Time per Adam step (seconds) at multiple batch sizes, and its percentage share of each component, including QP solves for the forward rollout, QP backward passes, and everything else. For HPIPM, only its forward QP solve time is reported. Shaded: fastest QP forward time per batch size among the GPU solvers.

To evaluate cuPIQP in the end-to-end differentiable learning pipeline, we optimize the cost weights of a linear MPC for a Crazyflie quadrotor tracking a figure-eight trajectory with a period of $4\text{\,}\mathrm{s}$.

### V-C1 MPC formulation

The MPC uses a hover-linearized model with state $x=(p,\phi,v,\omega)\in\mathbb{R}^{12}$, comprising position, roll--pitch--yaw angles, linear velocity, and body-frame angular velocity. The input $u\in\mathbb{R}^{4}$ contains the four rotor thrusts. The prediction horizon of $1\text{\,}\mathrm{s}$ is discretized into $N=20$ steps, with dynamics $x_{k+1}=\hat{A}x_{k}+\hat{B}u_{k}+\hat{b}$ and initial state $x_{0}=\hat{x}$. With $e_{k}:=x_{k}-x_{k}^{\mathrm{ref}}$, the objective is Roll and pitch are bounded by $\pm$0.45\text{\,}\mathrm{r}\mathrm{a}\mathrm{d}$$, body-frame angular velocities by $\pm$5\text{\,}\mathrm{r}\mathrm{a}\mathrm{d}\mathrm{/}\mathrm{s}$$, and each rotor thrust by $[$0\text{\,}\mathrm{N}$,$0.149\text{\,}\mathrm{N}$]$. To ensure feasibility, all state constraints are softened with linear and quadratic slack penalties with coefficients fixed throughout training. The input constraints remain hard.

We fix $R\!=\!I_{4}$ and parameterize the diagonal state weights as $Q(\varphi)=\operatorname{diag}(q_{1},\ldots,q_{12})$ with $q_{i}=10^{-3}+\epsilon_{i}\operatorname{softplus}(\varphi_{i})$, where $\epsilon_{i}>0$ are fixed scales. We deliberately initialize $\varphi$ to yield poor tracking performance. QPAX and cuPIQP-dense solve the condensed QP obtained by eliminating the state variables, and the other solvers retain both states and inputs as decision variables.

### V-C2 Learning problem

The MPC weights are trained to minimize a closed-loop objective defined by the per-step loss where $\phi_{k}^{\mathrm{rp}}$ contains roll and pitch, and $\mathrm{viol}_{k}$ is the sum of squared violations of the tilt, angular-rate, and altitude limits. The training objective averages this loss over $T=40$ rollout steps and $B=256$ trajectories: We optimize $\varphi$ with 60 Adam steps. Each step evaluates a batch of $2\text{\,}\mathrm{s}$ closed-loop rollouts using a nonlinear quadrotor simulation model, with randomized initial conditions and figure-eight dimensions. The controller solves a new MPC problem at each rollout step, yielding 40 batched QP solves per Adam step. Gradients propagate through these solves and the nonlinear model in the simulator to the entries of $Q$. All solvers use identical training batches, initial weights, loss functions, and Adam optimizer settings.

### V-C3 Results

We evaluate the controllers on 64 test trajectories not used during training. Each closed-loop simulation lasts $12\text{\,}\mathrm{s}$ and covers three complete cycles of the figure-eight reference. During training, all QPs are solved to the specified tolerance. After training, the root-mean-square (RMS) position error decreases from $187\text{\,}\mathrm{m}\mathrm{m}$ to $55\text{\,}\mathrm{m}\mathrm{m}$ with the learned weights for all five solvers, as illustrated by Fig. 2(a). Moreover, the loss curves versus Adam step nearly coincide across solvers as shown in Fig. 2(b). Despite differences in QP formulation and differentiation implementation, the solvers therefore produce essentially the same learning progress. This agreement is consistent with numerically consistent forward solutions and backward gradients in this experiment. The solvers therefore achieve essentially the same control performance and differ primarily in computational time, as shown in Fig. 2(c).

On the condensed formulation, cuPIQP-dense reduces training time by $25\%$ relative to QPAX, even under stricter convergence requirements. On the uncondensed formulation, cuPIQP-sparse provides a $4.6\times$ speedup over Moreau. The cuPIQP-multistage provides a further $1.7\times$ speedup over cuPIQP-sparse and completes training $4.6\times$ and $7.8\times$ faster than QPAX and Moreau, respectively, showing the advantages of explicitly exploiting the multistage structure in optimal control problems.

While Fig. 2 reports training at $B=256$, Table I additionally evaluates $B=64$ and $B=1024$ to examine how the per-step computational cost scales with batch size and breaks down the total time into QP forward solves, QP backward passes, and the remaining computation. Forward QP solves account for $60$--$94\%$ of the total time across the differentiable solvers and batch sizes, whereas backward passes account for only approximately $5$--$6\%$ for cuPIQP. The multistage backend achieves the lowest total time at all three batch sizes, with its relative advantage increasing as the batch grows. At $B=1024$, an Adam step takes $3.31\text{\,}\mathrm{s}$, giving speedups of $1.8\times$ and $4.7\times$ over the sparse and dense cuPIQP backends, and $5.8\times$ and $12.0\times$ over QPAX and Moreau, respectively.

We additionally report the forward QP solve time of HPIPM in Table I since it does not support differentiation. HPIPM is faster at $B=64$ and $B=256$, while cuPIQP-multistage becomes competitive at $B=1024$. At this batch size, its forward time is $2.88\text{\,}\mathrm{s}$, compared with $3.13\text{\,}\mathrm{s}$ for HPIPM.

## Conclusions

We presented cuPIQP, a batched and differentiable QP solver on GPUs that supports dense, sparse, and multistage problems within a unified framework. Benchmark results demonstrate solve-time speedups of up to $18.8\times$ over Moreau and $4.26\times$ over eight-core PIQP. In differentiable quadrotor MPC, these computational gains translated into end-to-end training speedups of $4.6\times$ over QPAX and $7.8\times$ over Moreau. By reducing the computational cost of integrating model-based optimization into large-scale robot learning and control, cuPIQP provides a reusable foundation for future research and applications.

Future work will extend this foundation to differentiable sequential quadratic programming for nonlinear MPC and broader optimization-based applications.
