<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

FAME-QP: A GPU-Accelerated Quadratic-Programming Solver for Real-Time Model Predictive Control

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

We present FAME-QP, a GPU-accelerated solver for dense quadratic programs arising in linear model predictive control. FAME-QP combines constraint-dependent operator representations with fused single- and two-kernel iterations replayed through CUDA graphs, automatically selecting the execution configuration through device calibration and problem-specific timing. It probes a cached operator bank to select the initial penalty and updates operators lazily when problem matrices change. Numerical benchmarks and simulated humanoid and quadrotor control experiments demonstrate reduced latency relative to competing GPU solvers while maintaining solution accuracy and control performance.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Quadratic programming (QP) problems arise in a wide range of applications, including statistics, machine learning, finance, and model predictive control (MPC) for robotic and control systems. They also appear as subproblems in nonlinear optimization algorithms, such as sequential quadratic programming (SQP). Many of these applications lead to convex QP problems. Among these applications, MPC requires solving an optimization problem within each control sampling period, making computational efficiency critical for real-time operation. With linear prediction models, convex quadratic costs, and linear constraints, each MPC update requires solving a convex QP problem, yielding a formulation commonly referred to as linear MPC (LMPC).

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Common solution approaches for QP problems include interior-point (IP), active-set (AS), operator-splitting (OS), and proximal methods. Representative IP methods include HPIPM, qpSWIFT, PIQP, and Clarabel (with QP as a special case). Although IP methods often converge in relatively few iterations, each iteration requires solving a potentially expensive linear system. They are also generally more difficult to warm start, limiting their ability to exploit similarities between successive QP problems in MPC.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

AS methods, such as qpOASES and DAQP, readily support warm starting and can be highly efficient when initialized with the correct active set. However, their combinatorial worst-case complexity in the number of constraints can limit their scalability to large-scale QPs. OS methods based on the alternating direction method of multipliers (ADMM), such as OSQP, and related proximal methods, such as ProxQP, are increasingly used in robotic MPC owing to their ease of warm starting and suitability for applications requiring moderate solution accuracy. Moreover, their computational structure offers opportunities for parallelization. Nevertheless, their convergence rates can be slower than those of other methods, particularly when high-accuracy solutions are required.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: Cold-solve times on dense random QPs at matched accuracy, excluding setup. Lines show medians and bands min–max ranges across five instances, each timed by its median over repeated cold solves. All solvers use float64 except cuOSQP (float32).

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Although most established QP solvers are CPU-based, GPUs offer opportunities to accelerate large-scale QP solving through massive parallelism and higher memory bandwidth, enabling concurrent execution of independent computations and faster data movement. Growing interest in MPC for robotics and control using world models, locally linear latent dynamics, and Koopman-based linear, bilinear, or semi-linear representations further motivates GPU acceleration to meet the real-time computational demands of large-scale MPCs. Moreover, modern robotics increasingly relies on GPUs for parallel simulation, inference, and learning. Integrating CPU-native QP solvers into such pipelines can introduce additional latency through frequent CPU--GPU data transfers. Together, these considerations motivate GPU-native QP solvers that keep optimization data and computations on the device.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

This work presents $\mathrm{FAME}\text{-}\mathrm{QP}$, Fused ADMM with Multimode Execution for QP solution, a GPU solver for the dense QPs of linear MPC. Its contributions are: (i) constraint-dependent operator representations that reduce operator storage by up to $4\times$ and iteration time by up to $3\times$, relative to treating all constraint rows as dense; (ii) fused single- and two-kernel iterations with CUDA graph replay and automatic selection using device calibration and problem-specific timing; (iii) initial penalty selection through cached-operator probing and lazy operator updates for changing QP matrices; (iv) numerical and simulated robotic MPC evaluations demonstrating lower latency than the competing GPU methods evaluated in each benchmark, with matched solution accuracy on random QPs and comparable closed-loop control performance; and (v) an open-source implementation.

<!-- chunk {"id": "body-0009", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

GPU QP solvers. cuOSQP parallelizes OSQP through indirect linear solves, while qpax and CuPIQP implement IP methods on GPUs, with CuPIQP exploiting kernel fusion and CUDA graph replay. The closest approach is ReLU-QP, which reformulates ADMM as a weight-tied neural network and caches pre-inverted operators for penalty adaptation. Its dense operator and repeated dispatch introduce computational and execution overhead, while its offline precomputation limits online matrix updates. $\mathrm{FAME}\text{-}\mathrm{QP}$ retains the pre-inversion and penalty-bank approach but uses smaller, constraint-dependent operators, fused graph-replayed iterations, and lazy operator updates.

<!-- chunk {"id": "body-0010", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

GPU MPC solvers. MPCGPU and TurboMPC accelerate nonlinear MPC through GPU implementations of SQP and structured linear algebra. $\pi$MPC exploits parallelism across the prediction horizon through consensus ADMM, while CUDA MPC reduces execution overhead using a persistent cooperative kernel and CUDA graphs. These methods exploit structure at the optimal-control level, whereas $\mathrm{FAME}\text{-}\mathrm{QP}$ accepts dense convex QPs directly, including general constraint matrices and online matrix changes.

<!-- chunk {"id": "body-0011", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

Positioning. Our contribution lies in combining constraint-dependent operator representations with automatic selection between fused single- and two-kernel iterations, initial penalty probing, and lazy matrix updates. The execution configuration is selected through device calibration and problem-specific timing, targeting the latency of individual MPC solves.

<!-- chunk {"id": "body-0012", "role": "body", "section": "II-B LMPC as a QP Problem", "weight": 1.0} -->

With the predicted states and inputs stacked into the decision vector $z=\operatorname{col}(x_{0},u_{0},\ldots,x_{N-1},u_{N-1},x_{N})$, the OCP admits a sparse QP formulation of the general form \[31, Sec. 14.2.2\]. The sparse QP formulation of LMPC has $n=(N+1)n_{x}+Nn_{u}$ decision variables and $m=Nn_{x}+n$ constraint rows. Eliminating the predicted states through the dynamics yields a condensed QP formulation of with only $n=Nn_{u}$ input variables, whose dense matrix structure is well suited to GPU-accelerated operations in standard machine-learning libraries. Let $U=\operatorname{col}(u_{0},\ldots,u_{N-1})$ and $X=\operatorname{col}(x_{1},\ldots,x_{N})$.

<!-- chunk {"id": "body-0013", "role": "body", "section": "II-B LMPC as a QP Problem", "weight": 1.0} -->

With $\mathcal{Q}\!=\!\operatorname{blkdiag}(Q,\ldots,Q,Q_{N})\in\mathbb{R}^{Nn_{x}\times Nn_{x}}$ and $\mathcal{R}\!=\!\operatorname{blkdiag}(R,\ldots,R)$, the condensed QP takes the form with $z=U$ and where $\underline{X},\overline{X}\in\mathbb{R}^{Nn_{x}}$ and $\underline{U},\overline{U}\in\mathbb{R}^{Nn_{u}}$ stack the state and input bounds over the horizon, so $G$ has $m=N(n_{x}+n_{u})$ rows. The constant terms independent of $U$ are omitted from the objective.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-B LMPC as a QP Problem", "weight": 1.0} -->

We use the condensed QP formulation of LMPC in this work and recommend LQR pre-stabilization \[35, Sec. IV\] where needed to mitigate ill-conditioning for open-loop unstable systems.

<!-- chunk {"id": "body-0015", "role": "body", "section": "$\\mathrm{FAME}\\text{-}\\mathrm{QP}$ Method", "weight": 1.0} -->

$\mathrm{FAME}\text{-}\mathrm{QP}$ implements the ADMM iteration with the pre-inverted matrix $M=K^{-1}$, and concentrates on how that iteration is executed on the GPU. At setup, the problem is scaled once by a modified Ruiz equilibration: $P\to cTPT$, $q\to cTq$, $G\to VGT$, $(l,h)\to(Vl,Vh)$, with positive diagonal $T\in\mathbb{R}^{n\times n}$ and $V\in\mathbb{R}^{m\times m}$ equilibrating the columns and rows of $\bigl[\begin{smallmatrix}P&G^{\top}\\G&\mathbf{0}\end{smallmatrix}\bigr]$ in ten passes and $c>0$ normalizing the cost.

<!-- chunk {"id": "body-0016", "role": "body", "section": "$\\mathrm{FAME}\\text{-}\\mathrm{QP}$ Method", "weight": 1.0} -->

The iteration runs on the scaled problem, whose solution $(z^{\prime},s^{\prime},\lambda^{\prime})$ maps back as $z=Tz^{\prime}$, $s=V^{-1}s^{\prime}$, $\lambda=c^{-1}V\lambda^{\prime}$; the test is evaluated on the unscaled residuals, and later problem data are scaled with the same $T,V,c$. The penalty matrix is parameterized by a single scalar $\rho>0$ as $\bm{\rho}=\rho\diag(b)$. For each $i\in[1:m]$, let $b_{i}$, $l_{i}$, and $h_{i}$ denote the $i$th entries of $b$, $l$, and $h$, respectively.

<!-- chunk {"id": "body-0017", "role": "body", "section": "$\\mathrm{FAME}\\text{-}\\mathrm{QP}$ Method", "weight": 1.0} -->

We set $b_{i}=10^{3}$ if $l_{i}=h_{i}$ (an equality constraint) and $b_{i}=1$ otherwise. Algorithm 1 summarizes the setup and solve phases.

<!-- chunk {"id": "body-0018", "role": "body", "section": "III-A Constraint Structures", "weight": 1.0} -->

$\mathrm{FAME}\text{-}\mathrm{QP}$ exploits constraint rows that act on individual decision variables and distinguishes three structures of $G\in\mathbb{R}^{m\times n}$: *box*, $G=D:=\diag(d)$ with $d\in\mathbb{R}^{n}$, $d_{i}\neq 0$ for all $i\in[1:n]$, so $m=n$; *split*, $G=[D;C]$ after a row permutation, with $D\in\mathbb{R}^{n\times n}$ nonsingular diagonal and $C\in\mathbb{R}^{m_{c}\times n}$ the remaining rows, $m_{c}>0$, so $m=n+m_{c}$; and *general*, with no complete diagonal block, where all rows are handled as dense, $C=G$ and $m_{c}=m$.

<!-- chunk {"id": "body-0019", "role": "body", "section": "III-A Constraint Structures", "weight": 1.0} -->

Under standard condensing, LMPC with input bounds alone has the box structure and adding state bounds yields the split structure. LQR pre-stabilization couples the input constraints and produces the general structure. In split form, for each $i\in[n+1:m]$ (corresponding to the rows of $C$ only), we set $b_{i}=10^{3}\gamma$ if $l_{i}=h_{i}$ (equality constraints) and $b_{i}=\gamma$ otherwise, with $\gamma>0$.

<!-- chunk {"id": "body-0020", "role": "body", "section": "III-B Two Operator Forms", "weight": 1.0} -->

The first two updates in couple different entries through matrix--vector products; the remaining updates are elementwise because $\bm{\rho}$ is diagonal and $\mathcal{C}$ is a box. Omitting the iteration index $j$, we describe the operators for each constraint structure.

<!-- chunk {"id": "body-0021", "role": "body", "section": "III-B Two Operator Forms", "weight": 1.0} -->

*General structure.* With $C=G$ and $m_{c}=m$, define $r=[\sigma z-q;\;\bm{\rho}s-\lambda]\in\mathbb{R}^{n+m}$. Then (8a) and (8b) admit the *stacked form* which computes both updates in one matrix--vector product. The *factored form* stores $F=[M,\;MG^{\top}]$ and $G$, and computes $\tilde{z}=Fr$ followed by $\tilde{s}=G\tilde{z}$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "III-B Two Operator Forms", "weight": 1.0} -->

Both recover $\tilde{s}_{d}=d\circ\tilde{z}$, so $D$ need not be stored in either operator.

<!-- chunk {"id": "body-0023", "role": "body", "section": "III-B Two Operator Forms", "weight": 1.0} -->

*Box structure.* With $G=D$ and $m_{c}=0$, define $r=\sigma z-q+d\circ(\bm{\rho}s-\lambda)$. Both forms reduce to $\tilde{z}=Mr$ and $\tilde{s}=d\circ\tilde{z}$, using one fused kernel per iteration. Only the dense matrix $M$ and the diagonal vector $d$ are stored, requiring $n^{2}+n$ entries in total. Compared with treating $D$ as dense, this reduces storage from $4n^{2}$ entries for the stacked form or $3n^{2}$ for the factored form. After exploiting the diagonal structure, the two forms are identical.

<!-- chunk {"id": "body-0024", "role": "body", "section": "III-B Two Operator Forms", "weight": 1.0} -->

For the split and general structures, the stacked operator contains $(n+m_{c})^{2}$ entries, whereas $F$ and $C$ together contain $n(n+2m_{c})$. Thus, the factored form reads fewer operator entries per iteration, at the cost of two sequential kernels instead of one fused kernel.

<!-- chunk {"id": "body-0025", "role": "body", "section": "III-C The Penalty Bank: Adaptation and Probing", "weight": 1.0} -->

$\mathrm{FAME}\text{-}\mathrm{QP}$ precomputes the operators for a bank of five penalties, spaced by factors of $10$ and initially centered at $\rho_{0}=0.1$. Adapting $\rho$ during a solve therefore selects a stored operator rather than recomputing an inverse. After each convergence check, OSQP's residual-balancing rule proposes $\rho_{\rm new}=\rho\sqrt{r_{\rm prim}\eta_{\rm d}/(r_{\rm dual}\eta_{\rm p})}$, using the residual norms and scales. If the proposal differs from the current $\rho$ by more than a factor of $5$, it is snapped to the nearest bank entry. The multiplier $\lambda$ is retained across switches, since its optimal value is independent of $\rho$. The penalty grid remains fixed during each solve.

<!-- chunk {"id": "body-0026", "role": "body", "section": "III-C The Penalty Bank: Adaptation and Probing", "weight": 1.0} -->

The same bank is also used to select the starting penalty. At setup, each entry initializes a trial of at most $400$ iterations from zero, with adaptation enabled. Each trial records the time and iteration count needed to satisfy $1/100$, $1/10$, and $1$ times the requested tolerances. Trials are compared at the tightest tolerance reached by any trial; the fastest determines the starting $\rho$, and its iteration count provides the estimate $j_{\rm est}$ used in Sec. III-E. Ties favor the first tested entry. If an endpoint wins, the bank is re-centered there and probed again, with at most two rebuilds. This search adds setup cost but no per-solve probing.

<!-- chunk {"id": "body-0027", "role": "body", "section": "III-C The Penalty Bank: Adaptation and Probing", "weight": 1.0} -->

For split constraints, input bounds are often active while state bounds are mostly inactive, so a common penalty can overweight the dense rows. We therefore probe $\gamma\in\{10^{-3},\ldots,10\}$ at the selected $\rho$, then re-probe $\rho$ with the selected $\gamma$. The resulting $\gamma$ is fixed in every bank entry; in-solve adaptation changes only the scalar $\rho$.

<!-- chunk {"id": "body-0028", "role": "body", "section": "III-D Execution Modes", "weight": 1.0} -->

Both modes perform the complete ADMM iteration on the GPU, fusing the elementwise updates with the operator products.

<!-- chunk {"id": "body-0029", "role": "body", "section": "III-D Execution Modes", "weight": 1.0} -->

*Single-kernel iteration.* With the stacked operator, one fused kernel computes $Wr$ and completes the iteration. Each thread block evaluates its assigned output rows, then immediately applies the corresponding updates: primal rows relax $\tilde{z}$ to update $z$; constraint rows form $\zeta$, project it onto $[l,h]$ to update $s$, and update $\lambda$. For split constraints, the primal rows also compute $\tilde{s}_{d}=d\circ\tilde{z}$ and complete the diagonal constraint updates. Each block then constructs its portion of the next $r$. Two buffers alternate as input and output, preventing writes from overwriting entries that other blocks are still reading. For box constraints, the same kernel uses $M$ and handles all constraint updates elementwise.

<!-- chunk {"id": "body-0030", "role": "body", "section": "III-D Execution Modes", "weight": 1.0} -->

*Two-kernel iteration.* With the factored operator, the first kernel computes $\tilde{z}=Fr$, updates $z$, and completes any diagonal constraint updates. It stores $\tilde{z}$ for the second kernel, which computes $\tilde{s}_{c}=C\tilde{z}$ and immediately performs the dense constraint projection and dual update. Each kernel constructs the corresponding portion of the next $r$. The kernel boundary ensures that all entries of $\tilde{z}$ are available before evaluating $C\tilde{z}$. Box constraints require no second kernel.

<!-- chunk {"id": "body-0031", "role": "body", "section": "III-D Execution Modes", "weight": 1.0} -->

*CUDA-graph replay.* At setup, $j_{\rm chk}$ complete iterations followed by the termination test are captured as a CUDA graph. Each replay executes this sequence with one host (CPU) call, preserving the dependencies between kernels and iterations. The test computes $Pz$, $Gz$, and $G^{\top}\lambda$ on the device, followed by two reduction kernels that produce the residual norms, their scales $\eta_{\rm p},\eta_{\rm d}$, and a stop flag. The host reads these five values once per replay to terminate, declare a stall (no $10\%$ residual decrease in $12$ checks), or adapt $\rho$ using the penalty bank. After a penalty switch, $r$ is rebuilt before replay resumes. Thus, fusion reduces kernels per iteration, while graph replay reduces host dispatch and synchronization to once per $j_{\rm chk}$ iterations.

<!-- chunk {"id": "body-0032", "role": "body", "section": "III-E Automatic Mode Selection", "weight": 1.0} -->

$\mathrm{FAME}\text{-}\mathrm{QP}$ selects the operator form and tunes its kernel tile configuration once per problem shape. The iteration-time model is where $n_{\rm ker}\in\{1,2\}$, $\tau$ is the overhead per kernel node in a replayed graph, and $b_{\rm op}$ is the operator size in bytes. Once per device and precision, $\mathrm{FAME}\text{-}\mathrm{QP}$ measures $\tau$, the host-read cost $t_{\rm read}$, and $t_{\rm stream}$ over feasible operator sizes from $0.25\text{--}64\,\mathrm{MB}$, stopping if memory allocation fails. Outside the measured range, $t_{\rm stream}$ is extrapolated linearly at the bandwidth of the nearest endpoint. These measurements are cached.

<!-- chunk {"id": "body-0033", "role": "body", "section": "III-E Automatic Mode Selection", "weight": 1.0} -->

For box constraints, the forms coincide and only the single-kernel configuration is tuned. For split and general constraints, stacking saves one launch but reads $\beta m_{c}^{2}$ additional bytes, where $\beta$ is the number of bytes per value. Under a constant-bandwidth approximation, the stacked form is predicted to be faster when $m_{c}<\sqrt{\tau\,{\rm BW}/\beta}$, with ${\rm BW}$ denoting the effective memory bandwidth.

<!-- chunk {"id": "body-0034", "role": "body", "section": "III-E Automatic Mode Selection", "weight": 1.0} -->

An operator form is first excluded if its estimated penalty-bank storage exceeds $60\%$ of currently free GPU memory; setup fails if neither form fits. Among feasible forms, those predicted more than $1.5$ times slower than the best are discarded. The remaining forms and their tile configurations are timed inside CUDA graphs using placeholder operators of the actual dimensions. The single-kernel mode is retained unless the measured two-kernel time is more than $10\%$ shorter. Thus, the model prunes the search, while measured timings determine the final selection. Using the measured $t_{\rm iter}$, the predicted time for $j_{\rm est}$ iterations is where $t_{\rm check}$ is the device-side termination-test time.

<!-- chunk {"id": "body-0035", "role": "body", "section": "III-F Updates, Warm Starts, and Precision", "weight": 1.0} -->

Between solves, new $q,l,h$ are scaled using the stored $T,V,c$, and $r$ is rebuilt. Changes to $P$ or $G$ that preserve the constraint structure trigger rescaling and in-place re-inversion of either the full bank or, in lazy mode, only the active entry. Other entries are marked stale and recomputed when selected by a penalty switch. The captured graph is retained, and $\rho$ carries over between solves. A warm start initializes $z,\lambda$ and reconstructs $s=\Pi_{\mathcal{C}}(Gz)$, optionally after shifting the previous solution one stage along the horizon.

<!-- chunk {"id": "body-0036", "role": "body", "section": "III-F Updates, Warm Starts, and Precision", "weight": 1.0} -->

The bank is always inverted in float64, while operators and iterates use float32 or float64. Single-precision residuals may stagnate near $10^{-6}$; a stalled solve returns solved_inaccurate if it satisfies the termination test at $100$ times the requested tolerances.

<!-- chunk {"id": "body-0037", "role": "body", "section": "III-F Updates, Warm Starts, and Precision", "weight": 1.0} -->

The working precision is either fixed by the user or selected automatically before the setup of Algorithm 1. In automatic mode, $\mathrm{FAME}\text{-}\mathrm{QP}$ estimates the condition number $\kappa(K)=\lambda_{\max}(K)/\lambda_{\min}(K)$ by power iterations. For target accuracy $\epsilon$ and $u_{32}=2^{-24}$, it selects float32 if $u_{32}\kappa(K)\leq 0.01\epsilon$ and float64 if $u_{32}\kappa(K)\geq\epsilon$. Otherwise, the setup is run in both precisions, which are compared by $T_{\rm graph}$, preferring float64 when its prediction is within $20\%$ of float32.

<!-- chunk {"id": "body-0038", "role": "body", "section": "III-F Updates, Warm Starts, and Precision", "weight": 1.0} -->

1: data P, q, G, l, h; tolerances $\epsilon_{\rm abs},\epsilon_{\rm rel}$; parameters σ, α; check interval $j_{\rm chk}$; iteration limit jmax; precision 4: Detect constraint structure; Ruiz-scale data ⊳ Sec. III-A 5: Select execution mode ⊳ Sec. III-E 6: Build penalty bank; capture $j_{\rm chk}$ iterations and test as a CUDA graph ⊳ Sec. III-C, III-D 7: Probe ρ (and γ if split); re-center bank as needed 9: Scale new data; if P or G changed, refresh the bank fully or lazily ⊳ Sec. III-F 10: Initialize z, λ from zero or a warm start; s ← Π𝒞(Gz) 11: Form r as in Sec. III-B; j ← 0 12: repeat⊳ one graph replay per pass 13: for $j_{\rm chk}$ iterations do 16: else if stacked form then ⊳ single-kernel 18: else⊳ factored form, two-kernel 25: Evaluate on the

<!-- chunk {"id": "body-0039", "role": "body", "section": "III-F Updates, Warm Starts, and Precision", "weight": 1.0} -->

GPU; $j\leftarrow j+j_{\rm chk}$ 26: Host reads the norms, scales, and stop flag 27: if continuing then adapt ρ as in Sec. III-C 28: if ρ switched then refresh a stale entry; rebuild r 29: until converged, stalled, or j ≥ jmax 30: return unscaled (z, s, λ) and status

<!-- chunk {"id": "body-0040", "role": "body", "section": "Experimental Results", "weight": 1.0} -->

We evaluate $\mathrm{FAME}\text{-}\mathrm{QP}$ through numerical benchmarks and closed-loop robotic control experiments in high-fidelity MuJoCo simulations. The CPU QP baselines are OSQP, PIQP, ProxQP, Clarabel, and DAQP. The GPU baselines include the QP solvers cuOSQP, ReLU-QP, qpax, and CuPIQP, and the MPC solvers CUDA MPC and $\pi$MPC. We use the original implementations, except for CUDA MPC, which we reimplement because its source code was unavailable. All experiments run on a system equipped with an NVIDIA RTX 3080 Laptop GPU (48 SMs, $16\,\mathrm{GB}$ VRAM) and an Intel Core i7-11850H processor with $32\,\mathrm{GB}$ RAM.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Experimental Results", "weight": 1.0} -->

Unless stated otherwise, $\mathrm{FAME}\text{-}\mathrm{QP}$ runs in float64 with $\sigma=10^{-6}$, $\alpha=1.6$, $\epsilon_{\rm abs}=\epsilon_{\rm rel}=\epsilon$ for a stated tolerance $\epsilon$, $j_{\rm chk}=10$, and $j_{\max}=2\times 10^{4}$ ($10^{5}$ in the closed-loop random-LMPC and Unitree G1 experiments), with penalty adaptation and probing enabled; lazy updates are used where the QP matrices change at every step (KQ-LMPC).

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

Dense random QPs. We use the dense random QPs of, with $n/4$ dense equality rows and $n/4$ dense one-sided inequality rows (approximately $30\%$ of the inequalities active), using five random seeds per problem size $n$. To match solution accuracy across solvers, we sweep each solver's tolerance over $\{10^{-3},\ldots,10^{-8}\}$ and select the loosest value yielding an $\ell_{\infty}$ solution error of at most $10^{-3}$ on all five instances, relative to Clarabel solutions computed at tolerance $10^{-10}$. We report the mean across instances of their median solve times. $\mathrm{FAME}\text{-}\mathrm{QP}$ is set up, including penalty probing, on a held-out instance of the same size. Setup time is excluded for all solvers; only solve time is reported. Figure 1 shows the median across five instances of their per-instance median cold-solve times, with min--max bands.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

Using the mean of these per-instance medians for numerical comparisons, $\mathrm{FAME}\text{-}\mathrm{QP}$ in float64 outperforms all GPU baselines at every tested size and all CPU baselines for $n\geq 220$. Over $n=220$--$1400$, its speedups are $1.2$--$25.9\times$ over DAQP and $1.5$--$4.3\times$ over ReLU-QP, the best CPU and competing GPU baselines, respectively.

<!-- chunk {"id": "body-0044", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

Since cuOSQP's native implementation uses float32, we also evaluate $\mathrm{FAME}\text{-}\mathrm{QP}$ in this precision under the same accuracy criterion. Single precision further reduces its solve time at most sizes, although float64 remains faster at $n=600$ and $800$. At $n=1400$, the mean solve time is $1.95$ ms in float32, compared with $5.01$ ms in float64 and $326$ ms for cuOSQP.

<!-- chunk {"id": "body-0045", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

GPU LMPC on random systems. Following, we consider random unstable linear systems with $n_{u}\in\{10,20,30,40,50\}$, $n_{x}=3n_{u}$, spectral radius $1.05$, and horizon $N=40$, with $Q=I$, $R=0.1I$, an LQR terminal cost, and input bounds $|u|\leq 1$. Initial states are chosen so that input bounds are active on at least $30\%$ of the steps under exact MPC. We compare $\mathrm{FAME}\text{-}\mathrm{QP}$ with ReLU-QP and CuPIQP, the two fastest GPU QP baselines in the random-QP benchmark, and with the GPU MPC methods CUDA MPC and $\pi$MPC. The QP solvers receive the same LQR pre-stabilized condensed QP ($n=40n_{u}$); the MPC methods receive the original OCP.

<!-- chunk {"id": "body-0046", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

Each method runs $50$ closed-loop steps in float64 after one untimed solve at $x_{0}$. Where supported, step 0 reuses that solution and later steps shift the previous solution one stage; CuPIQP accepts no starting point and uses its native IP initialization. The QP solvers use tolerance $10^{-3}$ in their native stopping tests: absolute and relative for $\mathrm{FAME}\text{-}\mathrm{QP}$ and CuPIQP, and absolute only for ReLU-QP, whose thresholds scale with $\sqrt{m}$ and $\sqrt{n}$. $\pi$MPC uses its native fixed-point test with tolerance $10^{-6}$ at every iteration, and CUDA MPC, which has no convergence test, its fixed budget of $500$ iterations. Timings exclude setup and the initialization solve but include data updates, warm-start shifts, and transfer of the first input to the host.

<!-- chunk {"id": "body-0047", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

Table I shows that $\mathrm{FAME}\text{-}\mathrm{QP}$ achieves the lowest mean step time at every size, from $0.658$ to $4.23$ ms. It is $3.2$--$7.3\times$ faster than ReLU-QP, the closest QP baseline, and $3.2$--$13.8\times$ faster than $\pi$MPC, the fastest MPC baseline, with smaller timing standard deviations than both at every size.

<!-- chunk {"id": "body-0048", "role": "body", "section": "IV-A Numerical Experiments: Random QP and LMPC", "weight": 1.0} -->

Since the stopping tests are not equivalent, we also compare the accuracy achieved: closed-loop costs of all methods agree within $0.06\%$, and the largest bound violation of the returned input is at most $2.0\times 10^{-3}$ for $\mathrm{FAME}\text{-}\mathrm{QP}$, against $1.4$--$4.3\times 10^{-2}$ for ReLU-QP, about $10^{-4}$ for $\pi$MPC, and below $10^{-6}$ for CuPIQP and CUDA MPC.

<!-- chunk {"id": "body-0049", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

Unitree G1 humanoid push recovery. We evaluate balance recovery of the Unitree G1 in MuJoCo (29 position-controlled joints, 70 states) at a $2\,\mathrm{ms}$ control period. The prediction model is the discrete linearization of the full MuJoCo step about a bent-knee stance. The cost penalizes CoM displacement and joint deviations, with an LQR terminal cost and pre-stabilizing gain. Joint-target offsets are bounded by rated torque divided by actuator gain ($0.01\text{--}0.28\,\mathrm{rad}$). The resulting condensed QP has $n=m=29N$ and general constraint structure. We compare against ReLU-QP, the fastest competing GPU QP solver in the random-QP benchmark. Both use float64 and tolerance $10^{-4}$, with convergence checked every $10$ and $25$ iterations, respectively.

<!-- chunk {"id": "body-0050", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

An $80\,\mathrm{N}$ torso push lasting $0.1\,\mathrm{s}$ tests recovery over $5\,\mathrm{s}$ (Figure 2). $\mathrm{FAME}\text{-}\mathrm{QP}$ reduces mean QP time by $2.3$--$3.1\times$, remaining below the $2\,\mathrm{ms}$ control period at every tested horizon, whereas ReLU-QP exceeds it for $N\geq 15$. Thus, $\mathrm{FAME}\text{-}\mathrm{QP}$ doubles the largest tested horizon within the mean-time budget, from $N=10$ to $N=20$. Both methods achieve comparable balance recovery, with CoM RMS deviations of $18.7\text{--}20.5\,\mathrm{mm}$ (Table II).

<!-- chunk {"id": "body-0051", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

Fig. 2: Unitree G1 push recovery in MuJoCo with FAME-QP: torso push, maximum lean, return, and final stance.

<!-- chunk {"id": "body-0052", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

Quadrotor trajectory tracking in MuJoCo. We evaluate $\mathrm{FAME}\text{-}\mathrm{QP}$ with changing prediction matrices using KQ-LMPC, which constructs time-varying LMPC from analytically derived Koopman-lifted dynamics. The Skydio X2 tracks the supplied lemniscate trajectory for $20\,\mathrm{s}$, starting on the reference, at $50\,\mathrm{Hz}$. With four inputs and $N=70$, the condensed QP has $n=280$ variables, and a $1.4\,\mathrm{s}$ prediction horizon. Both the Hessian and the constraint matrix change at every step.

<!-- chunk {"id": "body-0053", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

We compare against CuPIQP, the second-fastest GPU QP baseline in the random-QP benchmark. ReLU-QP is excluded because its native interface does not support matrix updates between solves. Both solvers use float64 and tolerance $10^{-4}$, with setup and one initial solve performed before timing. $\mathrm{FAME}\text{-}\mathrm{QP}$ uses shifted warm starts; CuPIQP computes its own IP starting point at each solve.

<!-- chunk {"id": "body-0054", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

Fig. 3: Skydio X2 trajectory tracking in MuJoCo with FAME-QP.

<!-- chunk {"id": "body-0055", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

Including matrix updates, warm-start shifts, and host transfer, $\mathrm{FAME}\text{-}\mathrm{QP}$ achieves a mean QP time of $12.5\pm 3.2$ ms (mean $\pm$ standard deviation), compared with $59.2\pm 4.8$ ms for CuPIQP, a $4.7\times$ speedup. Its 99th-percentile latency is $17.6\,\mathrm{ms}$, below the $20\,\mathrm{ms}$ control period, versus $72.1\,\mathrm{ms}$ for CuPIQP. Despite the changing QP matrices, $\mathrm{FAME}\text{-}\mathrm{QP}$ maintains accurate tracking, with position RMSE of $2.7\,\mathrm{mm}$ versus $3.4\,\mathrm{mm}$ for CuPIQP; both have a maximum tracking error of $8.5\,\mathrm{mm}$.

<!-- chunk {"id": "body-0056", "role": "body", "section": "IV-B Closed-Loop LMPC on MuJoCo Robotic Systems", "weight": 1.0} -->

Figure 3 shows the Skydio X2 quadrotor tracking the lemniscate trajecotry with $\mathrm{FAME}\text{-}\mathrm{QP}$.

<!-- chunk {"id": "body-0057", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

We isolate GPU execution, constraint structure, operator selection, penalty probing, and matrix updates. Fixed-budget experiments time $200$ iterations at a fixed penalty without termination checks; complete solves include convergence checks and transfer of the solution to the host. Within each comparison, the problem data and all other settings are identical.

<!-- chunk {"id": "body-0058", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Fusion and graph replay. We compare separate operations and fused kernels, each with ordinary launches or CUDA graph replay, on the same stacked operator with $m_{c}=n/4$. Table III shows that the two are complementary: at $n=128$, replay reduces the unfused iteration time from $140$ to $24.6\,\mu$s and fusion further to $4.37\,\mu$s, replacing $14$ kernels per iteration with one. The gain shrinks as the operator grows and the matrix--vector product dominates. All variants produce the same iterates to within $3\times 10^{-10}$.

<!-- chunk {"id": "body-0059", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Execution time per iteration [μs] Starting-penalty probing, common bank, ϵ = 10−5 TABLE III: Execution and penalty ablations. Execution: median device time per iteration over 100 repetitions. Probing: mean iteration counts and mean per-instance median wall times over five test instances, with 20 cold solves per instance. Setup is excluded.

<!-- chunk {"id": "body-0060", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Constraint structure. For QPs with $G=[I;C]$, $m_{c}\in\{0,n/4,n\}$, and both operator forms, we compare treating every row as dense against extracting the diagonal rows. Extraction reduces operator storage by $1.67$--$4.00\times$ and iteration time by $1.07$--$3.03\times$, with unchanged iteration counts and solutions (within $10^{-12}$). At $n=512$ and $m_{c}=128$, the stacked operator shrinks from $10.1$ to $3.12$ MiB and the iteration time from $49.8$ to $17.3\,\mu$s, whereas ReLU-QP's $(n+2m)^{2}$ operator needs $24.5$ MiB and $86.3\,\mu$s under the same graph replay; overall, it is $1.6$--$5.8\times$ slower per iteration than the extracted operator.

<!-- chunk {"id": "body-0061", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Automatic operator selection. We sweep $m_{c}$ from $16$ to $1024$ for $n\in\{128,512,1028\}$ and compare the stacked, factored, and automatically selected forms. Automatic selection picks the faster form at $30$ of $36$ points; the six misses fall within the $10\%$ retention margin of Sec. III-E, and the selected configuration is at most $9.5\%$ slower than the faster fixed form, whereas always stacking or always factoring is up to $2.2\times$ or $1.5\times$ slower. Pruning never excludes the faster form, but the model alone misplaces the crossover by about a factor of two, hence the final choice by measured timings.

<!-- chunk {"id": "body-0062", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Penalty probing. To separate the starting penalty from bank re-centering, we compare default and probed starts on the dense random QPs, with one bank spanning both ranges. At tolerance $10^{-5}$, the probed start reduces iterations by $1.6$--$3.2\times$ and complete-solve time by $1.4$--$3.3\times$ (Table III); widening the bank alone changes iteration counts by at most $5\%$. A separate run crosses unfused and fused iterations with and without the full probe (start and re-centered bank). Iteration counts do not depend on fusion, so the gains multiply: from $n=250$ to $1000$, fusion contributes $2.00\times$ falling to $1.26\times$ and the probe $1.40\times$ rising to $3.35\times$, for $2.8$--$4.2\times$ combined, with the setup cost recovered after about $36$--$122$ solves.

<!-- chunk {"id": "body-0063", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Probed $\mathrm{FAME}\text{-}\mathrm{QP}$ and default ReLU-QP reach $10^{-3}$ accuracy in similar iteration counts ($30$--$38$ versus $30$--$32$), so the speedup over ReLU-QP stems mainly from per-iteration cost.

<!-- chunk {"id": "body-0064", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

For split constraints, we replay a recorded quadrotor KQ-LMPC sequence ($N=50$) whose QP matrices change at every step. Probing $\rho$ lowers the median and tail step times relative to the default penalty; probing $\gamma$ as well leaves the median essentially unchanged but further shortens the tail and nearly eliminates in-solve penalty switches.

<!-- chunk {"id": "body-0065", "role": "body", "section": "IV-C Ablation Study", "weight": 1.0} -->

Lazy matrix updates. In KQ-LMPC, $P$ and $G$ change at every step, so the pre-inverted operators must be rebuilt before each solve. Replaying the recorded quadrotor QPs with identical data and warm starts, we compare full refresh, which re-inverts all five bank entries at every step, with lazy refresh, which re-inverts only the active entry and the others when a penalty switch selects them. Full refresh makes the update, not the iterations, the dominant cost of a step; lazy refresh roughly halves the update and median step times and shortens the tail, with identical iteration counts, solutions equal to numerical precision, and unchanged closed-loop tracking error.

<!-- chunk {"id": "body-0066", "role": "body", "section": "Conclusion", "weight": 1.5} -->

FAME-QP accelerates dense MPC quadratic programs through constraint-dependent operators, fused GPU execution with automatic configuration selection, penalty probing, and lazy matrix updates. Numerical and simulated robotic experiments demonstrate reduced latency while maintaining solution accuracy and control performance, including with changing prediction matrices. Future work will explore sparse and horizon-structured formulations to improve scalability.
