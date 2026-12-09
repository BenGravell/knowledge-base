<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

CuPIQP: A Batched and Differentiable QP Solver on GPUs for Robot Learning and Control

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Quadratic programs (QPs) are fundamental building blocks of many robotic tasks such as inverse kinematics, whole-body control, and model predictive control. Extending these methods to large-scale robot learning and control requires solving many QPs concurrently and, for end-to-end learning, differentiating through their solutions. Efficient batched optimization is therefore essential to bringing established model-based methods into GPU-based robotics pipelines. We present \textsc{cuPIQP}, a batched and differentiable QP solver on GPUs based on a proximal interior-point method, with unified support for dense, sparse, and multistage problems. The solver exploits parallelism across independent QPs and their internal structure while preserving per-problem numerical updates and termination decisions. Benchmarks with up to 16384 QPs per batch demonstrate solve-time speedups of up to 18.8x over \textsc{Moreau} and 4.26x over eight-core \textsc{PIQP}.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

In an end-to-end learning task, \textsc{cuPIQP} accelerates training by 4.6x over \textsc{QPAX} and 7.8x over \textsc{Moreau}. By reducing the computational cost, \textsc{cuPIQP} provides efficient, reusable infrastructure for integrating model-based optimization into large-scale robot learning and control.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Quadratic programs lie on the critical path of many robot control tasks. QP solvers have traditionally been designed to minimize the online latency for solving one or a tiny batch of problems. Existing solvers such as qpOASES, OSQP, HPIPM, ProxQP and PIQP are highly effective under this execution model.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Nonetheless, an increasingly important class of robot learning and control workloads follows a different execution model, where optimization is embedded in an offline training pipeline and evaluated concurrently over a large number of instances. In such workloads, the same optimization layer is applied across problem instances arising from parallel environments or sampled trajectories.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

The dimensions $n$, $p$, and $m$, as well as the sparsity patterns of $P_{j}$, $A_{j}$, and $G_{j}$, are shared across the batch, whereas the numerical values of the problem data may vary across instances. Consequently, the relevant objective is not only low latency for an individual QP, but also high throughput over the batch while preserving the solution and termination status of each problem. This highly concurrent workload is naturally well suited to execution on Graphics Processing Units (GPUs) because the independence of the QPs exposes abundant problem-level parallelism. The case for a GPU-native solver is further strengthened by data locality. In robot learning pipelines, QP data are often produced on the GPU by a policy, dynamics model, or simulator, and the solutions are immediately consumed there. A CPU solver introduces device--host transfers and host-side synchronization, interrupting device-resident execution and precluding end-to-end CUDA Graph capture across the solver boundary.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

A GPU-native batched solver instead keeps the complete optimization workflow on the device, avoiding these transfers and synchronization boundaries.

<!-- chunk {"id": "body-0008", "role": "body", "section": "I-A1 GPU solvers for single large sparse problems", "weight": 1.0} -->

A class of GPU-enabled solvers targets individual large-scale sparse optimization problems where sparse linear algebra is sufficiently intensive to amortize GPU kernel-launch and synchronization overheads, and reducing such overheads is therefore not a primary design objective. By contrast, these overheads can dominate when solving large batches of small-scale QPs. Moreover, they do not explicitly support batched solving. Although independent QPs can be assembled into a single block-diagonal problem, this formulation represents repeated structure as generic sparsity rather than exploiting it through batch-oriented operations, potentially resulting in suboptimal performance.

<!-- chunk {"id": "body-0009", "role": "body", "section": "I-A2 Batched solvers for general QP", "weight": 1.0} -->

Another class of solvers treats the batch as an explicit computational dimension for general QPs. QPTH and QPAX implement a differentiable interior-point method that solves batches of dense QPs concurrently on GPUs. Moreau is a differentiable solver for sparse conic optimization problems with shared sparsity pattern, providing both CPU and GPU backends. However, each solver is specialized for a single problem structure and does not provide unified support for dense, sparse, and multistage QPs.

<!-- chunk {"id": "body-0010", "role": "body", "section": "I-A3 Batched solvers for MPC", "weight": 1.0} -->

A complementary line of work exploits batching at the level of the complete nonlinear MPC pipeline. Recent GPU-based frameworks provide batched and differentiable sequential quadratic programming (SQP) implementations for large-batch MPC. These frameworks generate a batch of structurally homogeneous QP subproblems at each SQP iteration, making an efficient batched QP solver a core primitive of the overall pipeline. On CPUs, acados provides a batched and differentiable interface by parallelizing independent solves across multiple processor cores.

<!-- chunk {"id": "body-0011", "role": "body", "section": "I-B Contributions", "weight": 1.0} -->

We present cuPIQP as an open-source software^11^ 1 BSD-2-Clause license.. Its main technical contributions are summarized as follows: Batch-native GPU execution. We design the solver around batches of independent QPs, exploiting problem-level parallelism for high throughput while retaining independent iterates, convergence decisions, solutions, and termination statuses for all problems in the batch.

<!-- chunk {"id": "body-0012", "role": "body", "section": "I-B Contributions", "weight": 1.0} -->

Structure-specialized QP backends. cuPIQP supports dense, sparse, and multistage QPs through specialized data layouts and linear algebra backends under a unified solver interface, allowing users to exploit the structure of a variety of problem classes.

<!-- chunk {"id": "body-0013", "role": "body", "section": "I-B Contributions", "weight": 1.0} -->

GPU-resident integration and differentiation. Problem data, solver iterates, per-problem statuses, and adjoint computations remain on the GPU. The solver interoperates directly with CUDA-resident arrays without host staging, provides implicit differentiation through a PyTorch interface, and supports CUDA Graph capture on compatible execution paths to reduce CPU orchestration and kernel-launch overhead.

<!-- chunk {"id": "body-0014", "role": "body", "section": "I-B Contributions", "weight": 1.0} -->

*Notation:* $\mathbb{S}^{n}_{+}$ and $\mathbb{S}^{n}_{++}$ denote symmetric positive semi-definite and positive definite matrices. For a vector $x$, $X\coloneqq\operatorname{diag}(x)$, $x\circ y$ is the element-wise product, $\mathbf{0}_{n}$ and $\mathbf{1}_{n}$ are the $n$-dimensional vector of zeros and ones, respectively. Subscript $j$ indexes the problem in the batch and $k$ the interior-point iteration.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-A Proximal Method of Multipliers", "weight": 1.0} -->

The proximal method of multipliers iterates with proximal weight $\rho>0$. One interior-point iteration is applied to solve the subproblem (4a). Replacing $s\geq 0$ by a logarithmic barrier gives, at iteration $k$ with proximal centers $(\xi_{k},\lambda_{k},\nu_{k})$, where $\mu_{k}\!>\!0$ is the barrier parameter and $\sigma_{k}\in(0,1]$ is the centering parameter defined below.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-A Proximal Method of Multipliers", "weight": 1.0} -->

With the auxiliary variables $y\coloneqq\lambda_{k}+\frac{1}{\delta_{k}}(Ax-b)$ and $z\coloneqq\nu_{k}+\tfrac{1}{\delta_{k}}(Gx-h+s)$, its first-order optimality conditions read Applying Newton's method to at the current iterate $\omega_{k}=(x_{k},y_{k},z_{k},s_{k})$ yields the linear system where $r_{k}$ is the residual. The regularization terms $\rho_{k}I$ and $-\delta_{k}I$ make $J_{k}$ nonsingular for any $P\in\mathbb{S}_{+}^{n}$ and any $A$, $G$, including the rank-deficient constraint sets and singular task Jacobians that are common in practice.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-C Parameter Updates and Termination Criteria", "weight": 1.0} -->

After each step, the proximal centers $(\xi_{k},\lambda_{k},\nu_{k})$ and the parameters $(\rho_{k},\delta_{k})$ are updated as implemented in PIQP \[5, Alg. 2\]: the dual centers $(\lambda,\nu)$ are moved to $(y_{k+1},z_{k+1})$ and $\delta$ is reduced aggressively only if the primal residual has decreased by a fixed factor, and otherwise $\delta$ is reduced more cautiously; the primal center $\xi$ and $\rho$ are treated in the same way based on the dual residual. Both parameters are bounded below by $\underline{\delta},\underline{\rho}>0$ for numerical stability.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Differentiation through QPs", "weight": 1.0} -->

For learning applications, we differentiate the primal--dual solution $\omega(\theta)\coloneqq(x,y,z,s)$ with respect to the QP data $\theta\coloneqq(P,A,G,c,b,h)$, aiming at computing $\frac{\partial\omega}{\partial\theta}$. Let $F(\theta,\omega)$ denote the optimality residual, obtained from by setting $\rho=\delta=0$ and the complementarity target $\mu=0$. Together with $s,z\geq 0$, the equation $F(\theta,\omega)=0$ gives the KKT conditions for the QP.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Differentiation through QPs", "weight": 1.0} -->

At a solution where $\partial F/\partial\omega$ is non-singular, the implicit function theorem gives Notice that $\frac{\partial F}{\partial\omega}$ can be approximated by $J_{k}$ in since they only differ by the regularization terms on the diagonal: where $\rho_{k},\delta_{k}$ are small at the final iteration. Additionally, the regularization terms ensure that $J_{k}$ is non-singular. Therefore, we approximate the solution sensitivity by Let $\ell(\omega)$ be a scalar loss that depends on $\theta$ through $\omega$. Given the incoming gradient $\nabla_{\omega}\ell$, its gradient w.r.t. $\theta$ is where the adjoint variable $\eta$ is computed by solving

<!-- chunk {"id": "body-0020", "role": "body", "section": "Remark 2", "weight": 1.0} -->

If factors corresponding to $J_{k}^{\text{aug}}$ or $J_{k}^{\text{com}}$ at the same $\omega_{k},\rho_{k},\delta_{k}$ are available, they can be reused for the adjoint solve. Otherwise, $J_{k}$ must be refactorized during the backward pass.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Remark 3", "weight": 1.0} -->

For sparse matrices with fixed sparsity patterns, the gradients with respect to $P$, $A$, and $G$ are obtained by gathering the corresponding dense expressions in only at their structural nonzeros.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Batched GPU Execution and Implementation", "weight": 1.0} -->

The cuPIQP solver executes the proximal interior-point method described in Section II through batched operations. The solver is implemented in Python and uses NVIDIA Warp for managing device arrays and generating GPU kernels, with a shared iteration loop and dedicated linear algebra backends for dense, sparse, and multistage problems.

<!-- chunk {"id": "body-0023", "role": "body", "section": "IV-A GPU-Resident Batch Execution and Termination Control", "weight": 1.0} -->

cuPIQP is GPU-resident in both numerical data and iteration control. ^22^ 2 The current sparse backend retains GPU-resident numerical data and computations, but limitations of cuDSS still require a host-side continuation check between iterations. A batch consists of QPs with common dimensions and structural patterns but potentially different numerical data. Problem data and solver variables are stored in device arrays with an explicit batch dimension. All numerical problem data, solver states, and intermediate quantities remain in device memory throughout the solve. The interface accepts device arrays supporting the CUDA array interface through zero-copy views, avoiding intermediate host staging.

<!-- chunk {"id": "body-0024", "role": "body", "section": "IV-A GPU-Resident Batch Execution and Termination Control", "weight": 1.0} -->

Each instance maintains its own primal--dual iterate, proximal centers, regularization parameters, step lengths, and solver status, and advances according to the update rules in Section II. Since instances generally require different numbers of iterations, a device-resident activity indicator $a_{j}\in\{0,1\}$ records whether problem $\mathcal{P}_{j}$ requires further iterations. After each iteration, the convergence conditions in are evaluated independently for each active instance. An instance becomes inactive upon convergence or detection of another terminal solver status, including unboundedness and infeasibility. Subsequent updates to its iterate, proximal centers, and solver parameters are disabled, preserving its final solution and termination status.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-A GPU-Resident Batch Execution and Termination Control", "weight": 1.0} -->

Step lengths, parameter updates, termination checks, and activity updates are computed on the GPU. The activity indicators are reduced on the device to form the aggregate continuation flag $a^{\mathrm{batch}}=\bigvee_{j=1}^{B}a_{j}$. The shared loop terminates when this flag is false, or the prescribed iteration limit is reached. Both per-instance numerical decisions and batch-level loop control therefore remain on the device, avoiding per-iteration host intervention and host--device synchronization unless verbose output is enabled to print solver progress at each iteration.

<!-- chunk {"id": "body-0026", "role": "body", "section": "IV-B Execution Overhead Reduction", "weight": 1.0} -->

For batches of small QPs, kernel dispatch and memory allocation can account for a substantial fraction of the solve time. cuPIQP makes efforts to reduce these costs through kernel fusion, workspace reuse, and CUDA graph replay.

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-B Execution Overhead Reduction", "weight": 1.0} -->

Operations for residual evaluation, variable updates, step-length computation, regularization updates, and termination checks are grouped into a small number of Warp kernels, reducing kernel launches and intermediate memory traffic. The required reductions are performed independently within each QP using per-problem block reductions.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B Execution Overhead Reduction", "weight": 1.0} -->

During the setup phase, cuPIQP allocates reusable solver workspaces, generates and compiles the required Warp kernels, and performs structure-dependent preprocessing like re-ordering and symbolic analysis where required. The allocated workspaces, compiled kernels, and preprocessing results are reused across subsequent update, solve, and optional backward phases, keeping allocation, compilation, and preprocessing outside repeated solves. The persistent workspaces also provide stable memory addresses for CUDA graph capture and replay.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B Execution Overhead Reduction", "weight": 1.0} -->

The device-side iteration control described in Section IV-A is implemented using CUDA conditional graph nodes to determine whether to execute another iteration. A complete iteration is captured once and replayed for subsequent iterations, reducing the host-side overhead of dispatching individual kernels and library calls. Verbose execution instead uses a host-controlled loop to report progress at each iteration. The interface also supports capturing update and solve within a user-defined CUDA graph when full-solve capture is supported and verbose output is disabled. This allows simulation, QP construction, solution, and actuation to form a single replayable pipeline in robotic applications.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-C Problem Representations and Linear Algebra Backends", "weight": 1.0} -->

cuPIQP provides dedicated interfaces for dense, sparse, and multistage QPs. All three follow the batched algorithm of Section IV and share the surrounding implementation, but differ in input representation, data layout, and KKT solution strategy.

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-C1 Dense solver", "weight": 1.0} -->

All problem data are given as dense arrays and stored, together with all solver variables, as contiguous device arrays with a leading batch dimension, so that every operation of the iteration is a uniform batched operation without indirect memory access. The dense solver uses the Schur complement system, which is factorized and solved with the batched Cholesky routines. The matrix $A_{j}^{\top}A_{j}$ is computed once and cached for reuse across iterations. For small matrices (empirically smaller than $32\times 32$), we use shape-specialized kernels for linear algebra operations, while using cuBLAS and cuSOLVER for larger matrices.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-C2 Sparse solver", "weight": 1.0} -->

The matrices $P_{j}$, $A_{j}$, and $G_{j}$ are given in compressed sparse rows (CSR) format with one sparsity pattern for the whole batch. The index arrays are stored once, and the nonzero values are stored as contiguous batched device arrays. The sparse solver uses the augmented system and performs $LDL^{\top}$ factorization through cuDSS. The symbolic analysis is performed once in the setup phase and reused for the subsequent numerical factorization and triangular solve.

<!-- chunk {"id": "body-0033", "role": "body", "section": "IV-C3 Multistage solver", "weight": 1.0} -->

The multistage solver targets batched QPs arising from multistage optimization problems following, such as optimal control problems (OCPs). For $j=1,\ldots,B$, each $\mathcal{P}_{j}$ has the form where $x_{j,i}\in\mathbb{R}^{n_{i}}$ denotes the decision variable at stage $i$ of $\mathcal{P}_{j}$, and $N$ is the horizon length. We assume uniform stage sizes, with $p_{i}$ equality constraints and $m_{i}$ inequality constraints at every stage.^33^ 3 For OCPs, the terminal stage typically has no control input and therefore fewer variables. We can pad it to obtain a uniform stage size. All QPs in the batch share $N$, $n_{i}$, $p_{i}$, $m_{i}$, while their numerical data may vary with $j$. The stage blocks are given directly and stored as batched dense arrays and never assembled into big sparse matrices.

<!-- chunk {"id": "body-0034", "role": "body", "section": "IV-C3 Multistage solver", "weight": 1.0} -->

With the Schur complement formulation, the matrix $J_{k}^{\text{com}}$ has a block-tri-diagonal structure. We solve it using the parallel method proposed in and its open-source implementation socu, which achieves an $\mathcal{O}(\log N)$ time complexity ^44^ 4 The $\mathcal{O}(\log N)$ time complexity assumes sufficient hardware resources to execute the operations concurrently. With a sufficiently large batch size, the GPU can saturate the available parallelism and the wall-clock time no longer exhibits logarithmic scaling w.r.t. $N$. thanks to the parallelism exploited both across the batch and along the horizon, while the sequential approaches in have $\mathcal{O}(N)$ time complexity.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-D Constraint Handling and Numerical Robustness", "weight": 1.0} -->

Two-sided inequalities $h_{l}\leq Gx\leq h_{u}$ and variable bounds $x_{l}\leq x\leq x_{u}$ arise frequently in robotics. cuPIQP accepts both forms directly and incorporates their contributions using the treatment in \[28, Ch. 3\], avoiding enlarging the Schur complement system.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-D Constraint Handling and Numerical Robustness", "weight": 1.0} -->

To improve numerical conditioning, cuPIQP applies Ruiz equilibration. Optional iterative refinement is available after each linear solve. The maximum number of refinement iterations is user-configurable.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-E Implicit Differentiation", "weight": 1.0} -->

We implement the implicit differentiation method in Section III. When factors of the KKT system at the differentiation point are available, they can be reused for the adjoint solve without an additional factorization, as mentioned in Remark 2. However, when differentiating through closed-loop trajectories generated by an optimization-based policy, as demonstrated in Sec. V-C, retaining the factors from every forward solve can require substantial memory. We therefore only save the problem coefficients and solutions needed to reconstruct each system and perform numerical factorization again during the backward pass, trading additional computation for reduced memory usage. We also implement dedicated PyTorch and JAX interfaces to integrate the forward solve and backward computation into their respective automatic differentiation pipelines.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-E Implicit Differentiation", "weight": 1.0} -->

Fig. 1: Batched solve time (top) and distribution of iterations at B = 16384 (bottom) for the IK and WBC problems, with the median marked by solid black bars. The iteration limit is marked with a red dashed line. The hollow markers indicate that for at least one QP in the batch, the solver failed to converge to the required tolerance within the maximum number of iterations.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Experimental results", "weight": 1.0} -->

We comprehensively evaluate the cuPIQP solver on batched QPs from multiple robotic applications, including inverse kinematics, whole-body control, and differentiable linear MPC.

<!-- chunk {"id": "body-0040", "role": "body", "section": "V-A Experimental Setting", "weight": 1.0} -->

All experiments run on Ubuntu 24.04 with an Intel Ultra 9 285K CPU, 64 GB of RAM, and an NVIDIA GeForce RTX 5090 (32 GB), under float64 arithmetic. We compare cuPIQP against QPAX and Moreau, with the latter using cuDSS as its linear-system solver. Iterative refinement is disabled if applicable. We additionally include PIQP 's sparse backend and HPIPM^55^ 5 We use its balance mode, same as the default setting in acados. as CPU solver baselines, using custom C++ bindings to create 8 solver instances pinned onto 8 performance cores of the CPU to solve the batched QPs concurrently with OpenMP.

<!-- chunk {"id": "body-0041", "role": "body", "section": "V-A Experimental Setting", "weight": 1.0} -->

For all solvers, we use absolute tolerance $10^{-6}$ and relative tolerance $10^{-7}$, except QPAX because it struggles to converge to high accuracy and frequently runs to the maximum iteration. Therefore, we relax its tolerance to $10^{-4}$, giving it a potential advantage in both iteration count and solve time.

<!-- chunk {"id": "body-0042", "role": "body", "section": "V-A Experimental Setting", "weight": 1.0} -->

We report steady-state wall time with solver data already resident in host or device memory. Data preparation, setup, JIT compilation, and CUDA-graph capture are excluded. The first call warms up the solvers under every configuration. Reported times are medians of at least 20 solves in Sec. V-B and 10 solves in Sec. V-C.

<!-- chunk {"id": "body-0043", "role": "body", "section": "V-B1 Inverse kinematics", "weight": 1.0} -->

We form IK QPs such that each QP is a linearized SQP step of the nonlinear IK problem at the current configuration $q$. Given the Jacobian $J_{i}(q)$ and pose error $d_{i}(q)$ of each end-effector $i$, we compute a joint increment $\Delta q$ by weighting its task-space tracking residual with $W_{i}\succeq 0$. We set the damping weight to $w=10^{-3}$ and use $\gamma=0.95$ to retain a margin from the joint limits: The two Unitree G1 benchmark datasets record the QPs generated by GMR while retargeting all 77 motion-capture sequences from the LAFAN1 dataset that span diverse motions including walking, running, and fighting. Each recorded QP is sampled from a different motion frame, while the dataset collectively covers different SQP iterations. Together, these variations yield a diverse benchmark dataset that captures both the changing robot configurations and the different numerical regimes encountered throughout SQP convergence in practical applications.

<!-- chunk {"id": "body-0044", "role": "body", "section": "V-B1 Inverse kinematics", "weight": 1.0} -->

The benchmark datasets for Franka and ALOHA robots are constructed in the same manner using real-world teleoperation data and, respectively.

<!-- chunk {"id": "body-0045", "role": "body", "section": "V-B2 Batched whole-body control", "weight": 1.0} -->

We form inverse dynamics WBC QPs for the 29-DoF Unitree G1, generated from LAFAN1 motions retargeted to the robot. Following a standard inverse dynamics formulation, each QP has 76 variables comprising generalized accelerations, joint torques, and two 6D sole wrenches; 47 rigid-body-dynamics and contact-acceleration equalities; 20 friction, center-of-pressure, and torsional inequalities; and joint, torque, acceleration, and wrench bounds. Left support, right support, flight, and double support are represented with a common dimension and sparsity pattern by setting airborne contact wrenches to zero. The objective tracks the recorded whole-body motion and regularizes torques and contact wrenches.

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-B3 Results", "weight": 1.0} -->

We compare cuPIQP-dense, cuPIQP-sparse, Moreau, QPAX, and PIQP for $B=64,128,\ldots,16384$. Recomputed constraint violations are below $10^{-6}$ and objectives agree with each other within $10^{-5}$, except for QPAX, which reaches the iteration limit without converging on some problems. At $B=16384$, QPAX fails on 56 G1 problems and 215 G1-with-hands problems.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-B3 Results", "weight": 1.0} -->

Fig. 1 reports the batch-scaling solver time and the distribution of iterations for problems in the largest batch. Among the dense solvers, cuPIQP-dense consistently achieves lower solve times than QPAX, despite using a stricter stopping tolerance. The difference is most pronounced on the G1 IK and WBC problems, where QPAX reaches the iteration limit for a subset of instances. Among the sparse solvers, cuPIQP-sparse consistently outperforms Moreau with up to $18.8\times$ speedup.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-B3 Results", "weight": 1.0} -->

Importantly, the speedups are not obtained by reducing the number of interior-point iterations: the iteration distributions of both cuPIQP backends exhibit tightly clustered iteration counts, with medians comparable to those of Moreau and PIQP. Therefore, the substantial timing advantage over Moreau and QPAX is consistent with the emphasis on performance optimization in Section IV-B.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-B3 Results", "weight": 1.0} -->

The cuPIQP dense solver remains preferable for the small problems, whereas its sparse solver becomes about $1.65\times$ faster than the dense solver for the G1-with-hands problems, demonstrating the benefit of exploiting sparsity once the problem is sufficiently large.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-B3 Results", "weight": 1.0} -->

Compared to the CPU solver PIQP, 8-core PIQP is faster at small batch sizes across all five benchmarks, but is surpassed by cuPIQP as the batch size increases due to the improved GPU utilization and amortization of fixed execution costs. At the largest batch, cuPIQP is faster than PIQP by $1.81\times$ on Franka IK, $2.47\times$ on G1 IK, $1.29\times$ on G1--with--hands IK, and $4.26\times$ on ALOHA.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-C Learning Differentiable Linear MPC for Quadrotors", "weight": 1.0} -->

Fig. 2: Learning the MPC weights at B = 256. (a) Top-down paths of a closed-loop rollout with the initial weights (top) and with the learned weights (bottom). The dot marks the starting position. (b) Training loss versus Adam step. (c) Loss versus wall-clock training time; markers show the end of the 60 steps with the training time.

<!-- chunk {"id": "body-0052", "role": "body", "section": "V-C Learning Differentiable Linear MPC for Quadrotors", "weight": 1.0} -->

To evaluate cuPIQP in the end-to-end differentiable learning pipeline, we optimize the cost weights of a linear MPC for a Crazyflie quadrotor tracking a figure-eight trajectory with a period of $4\text{\,}\mathrm{s}$.

<!-- chunk {"id": "body-0053", "role": "body", "section": "V-C1 MPC formulation", "weight": 1.0} -->

The MPC uses a hover-linearized model with state $x=(p,\phi,v,\omega)\in\mathbb{R}^{12}$, comprising position, roll--pitch--yaw angles, linear velocity, and body-frame angular velocity. The input $u\in\mathbb{R}^{4}$ contains the four rotor thrusts. The prediction horizon of $1\text{\,}\mathrm{s}$ is discretized into $N=20$ steps, with dynamics $x_{k+1}=\hat{A}x_{k}+\hat{B}u_{k}+\hat{b}$ and initial state $x_{0}=\hat{x}$.

<!-- chunk {"id": "body-0054", "role": "body", "section": "V-C1 MPC formulation", "weight": 1.0} -->

With $e_{k}:=x_{k}-x_{k}^{\mathrm{ref}}$, the objective is Roll and pitch are bounded by $\pm$0.45\text{\,}\mathrm{r}\mathrm{a}\mathrm{d}$$, body-frame angular velocities by $\pm$5\text{\,}\mathrm{r}\mathrm{a}\mathrm{d}\mathrm{/}\mathrm{s}$$, and each rotor thrust by $[$0\text{\,}\mathrm{N}$,$0.149\text{\,}\mathrm{N}$]$. To ensure feasibility, all state constraints are softened with linear and quadratic slack penalties with coefficients fixed throughout training. The input constraints remain hard.

<!-- chunk {"id": "body-0055", "role": "body", "section": "V-C1 MPC formulation", "weight": 1.0} -->

We fix $R\!=\!I_{4}$ and parameterize the diagonal state weights as $Q(\varphi)=\operatorname{diag}(q_{1},\ldots,q_{12})$ with $q_{i}=10^{-3}+\epsilon_{i}\operatorname{softplus}(\varphi_{i})$, where $\epsilon_{i}>0$ are fixed scales. We deliberately initialize $\varphi$ to yield poor tracking performance. QPAX and cuPIQP-dense solve the condensed QP obtained by eliminating the state variables, and the other solvers retain both states and inputs as decision variables.

<!-- chunk {"id": "body-0056", "role": "body", "section": "V-C2 Learning problem", "weight": 1.0} -->

The MPC weights are trained to minimize a closed-loop objective defined by the per-step loss where $\phi_{k}^{\mathrm{rp}}$ contains roll and pitch, and $\mathrm{viol}_{k}$ is the sum of squared violations of the tilt, angular-rate, and altitude limits. The training objective averages this loss over $T=40$ rollout steps and $B=256$ trajectories: We optimize $\varphi$ with 60 Adam steps. Each step evaluates a batch of $2\text{\,}\mathrm{s}$ closed-loop rollouts using a nonlinear quadrotor simulation model, with randomized initial conditions and figure-eight dimensions. The controller solves a new MPC problem at each rollout step, yielding 40 batched QP solves per Adam step. Gradients propagate through these solves and the nonlinear model in the simulator to the entries of $Q$. All solvers use identical training batches, initial weights, loss functions, and Adam optimizer settings.

<!-- chunk {"id": "body-0057", "role": "body", "section": "V-C3 Results", "weight": 1.0} -->

We evaluate the controllers on 64 test trajectories not used during training. Each closed-loop simulation lasts $12\text{\,}\mathrm{s}$ and covers three complete cycles of the figure-eight reference. During training, all QPs are solved to the specified tolerance. After training, the root-mean-square (RMS) position error decreases from $187\text{\,}\mathrm{m}\mathrm{m}$ to $55\text{\,}\mathrm{m}\mathrm{m}$ with the learned weights for all five solvers, as illustrated by Fig. 2(a). Moreover, the loss curves versus Adam step nearly coincide across solvers as shown in Fig. 2(b). Despite differences in QP formulation and differentiation implementation, the solvers therefore produce essentially the same learning progress. This agreement is consistent with numerically consistent forward solutions and backward gradients in this experiment. The solvers therefore achieve essentially the same control performance and differ primarily in computational time, as shown in Fig. 2(c).

<!-- chunk {"id": "body-0058", "role": "body", "section": "V-C3 Results", "weight": 1.0} -->

On the condensed formulation, cuPIQP-dense reduces training time by $25\%$ relative to QPAX, even under stricter convergence requirements. On the uncondensed formulation, cuPIQP-sparse provides a $4.6\times$ speedup over Moreau. The cuPIQP-multistage provides a further $1.7\times$ speedup over cuPIQP-sparse and completes training $4.6\times$ and $7.8\times$ faster than QPAX and Moreau, respectively, showing the advantages of explicitly exploiting the multistage structure in optimal control problems.

<!-- chunk {"id": "body-0059", "role": "body", "section": "V-C3 Results", "weight": 1.0} -->

While Fig. 2 reports training at $B=256$, Table I additionally evaluates $B=64$ and $B=1024$ to examine how the per-step computational cost scales with batch size and breaks down the total time into QP forward solves, QP backward passes, and the remaining computation. Forward QP solves account for $60$--$94\%$ of the total time across the differentiable solvers and batch sizes, whereas backward passes account for only approximately $5$--$6\%$ for cuPIQP. The multistage backend achieves the lowest total time at all three batch sizes, with its relative advantage increasing as the batch grows. At $B=1024$, an Adam step takes $3.31\text{\,}\mathrm{s}$, giving speedups of $1.8\times$ and $4.7\times$ over the sparse and dense cuPIQP backends, and $5.8\times$ and $12.0\times$ over QPAX and Moreau, respectively.

<!-- chunk {"id": "body-0060", "role": "body", "section": "V-C3 Results", "weight": 1.0} -->

We additionally report the forward QP solve time of HPIPM in Table I since it does not support differentiation. HPIPM is faster at $B=64$ and $B=256$, while cuPIQP-multistage becomes competitive at $B=1024$. At this batch size, its forward time is $2.88\text{\,}\mathrm{s}$, compared with $3.13\text{\,}\mathrm{s}$ for HPIPM.

<!-- chunk {"id": "body-0061", "role": "body", "section": "Conclusions", "weight": 1.0} -->

We presented cuPIQP, a batched and differentiable QP solver on GPUs that supports dense, sparse, and multistage problems within a unified framework. Benchmark results demonstrate solve-time speedups of up to $18.8\times$ over Moreau and $4.26\times$ over eight-core PIQP. In differentiable quadrotor MPC, these computational gains translated into end-to-end training speedups of $4.6\times$ over QPAX and $7.8\times$ over Moreau. By reducing the computational cost of integrating model-based optimization into large-scale robot learning and control, cuPIQP provides a reusable foundation for future research and applications.

<!-- chunk {"id": "body-0062", "role": "body", "section": "Conclusions", "weight": 1.0} -->

Future work will extend this foundation to differentiable sequential quadratic programming for nonlinear MPC and broader optimization-based applications.
