<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Kamino: GPU-based Simulation of Rigid Multi-Body Physics with Kinematic Loops

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

We present Kamino, a GPU-based physics solver for massively parallel simulations of heterogeneous highly-coupled mechanical systems. Implemented in Python using NVIDIA Warp and integrated into the Newton framework, it enables the application of data-driven methods, such as large-scale reinforcement learning, to complex robotic systems that exhibit strongly coupled kinematic and dynamic constraints such as kinematic loops. The latter are often circumvented by approximating the system's topology as a kinematic tree, and incorporating explicit loop-closure constraints or so-called mimic joints. Kamino aims at alleviating this burden by natively supporting these types of couplings. Moreover, Kamino supports heterogeneous worlds, allowing for batched simulation of structurally diverse robots on a single GPU. At its core lies a state-of-the-art constrained optimization algorithm based on ADMM, which computes constraint forces by solving the constrained rigid multi-body forward dynamics transcribed as a nonlinear complementarity problem. This leads to high-fidelity simulations that resolve contact dynamics without resorting to approximate models that simplify or convexify the problem.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

We demonstrate RL policy training on a biped with six nested kinematic loops, generating a feasible walking policy while simulating 4, 096 parallel environments on a single GPU.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

GPU-based physics simulation has revolutionized robot learning in recent years. By running thousands of parallel environments entirely on-device, frameworks such as Isaac Gym, Brax, and MuJoCo, including its GPU-accelerated variants MJX and MuJoCo Warp (MJWarp), reduce Reinforcement Learning (RL) training times from days to minutes. The vast majority of these simulators rely on *minimal-coordinate* formulations that require a *tree-structured* kinematic topology, leading to significantly reduced problem dimensions, and thus enabling the use of $O(n)$ recursive algorithms with purely local data dependencies --- an ideal case for GPU parallelism.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

However, this tree-structured assumption excludes an important class of mechanisms: those with kinematic loops. Closed kinematic loops arise whenever multiple paths in the kinematic graph connect the same pair of bodies, and are ubiquitous in parallel manipulators, legged robots with four-bar linkage transmissions, and hydraulic excavators. While these designs offer superior power-to-weight ratios and structural rigidity, simulating them introduces severe inherent numerical challenges, such as algebraic ill-conditioning stemming from over-constrained topologies as well as couplings of bodies with large mass ratios.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Existing simulators typically handle loops by enforcing additional equality constraints over the kinematic tree. However, because closed loops are rarely the primary focus of these frameworks, comprehensive tooling for model specification, forward and inverse kinematics is often lacking. Furthermore, solving these systems requires tedious parameter tuning and injects inherent topological bias by arbitrarily splitting joints between the kinematic tree and equality constraints.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Beyond these topological complexities lies the critical requirement to accurately resolve the Nonlinear Complementarity Problem (NCP) that governs hard-contact rigid-body interactions. Traditional GPU-accelerated simulators often resort to local, iterative methods like Projected Gauss--Seidel (PGS). While computationally cheap per iteration, PGS struggles with the tight numerical coupling and high algebraic stiffness inherent to simultaneous closed loops and non-penetrating contacts, frequently resulting in constraint drift, artificial compliance, or outright solver divergence. Other frameworks like MuJoCo relax the non-smooth NCP into a strictly convex optimization problem, solved with quadratic convergence using a specialized Newton method. Similarly, Macklin et al. introduced a non-smooth Newton method for GPU-based multi-body simulation that retains the NCP w.r.t. contacts, but still requires regularization to handle ill-conditioning. However, such approaches rely on constraint compliance to maintain well-conditioned optimization gradients; as a result, simulating perfectly rigid joints and hard contacts can still induce numerical instabilities or require extensive parameter tuning.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Recent work has advanced both the modeling of mechanisms with kinematic loops and the solvers needed to accurately simulate them. Schumacher et al. developed inverse kinematics formulations for robots with kinematic loops. Brüdigam and Manchester introduced a linear-time variational integrator in maximal coordinates, which Howell et al. paired with an interior-point NCP solver in the differentiable physics engine Dojo. Maloisel et al. proposed a quaternion-based constrained rigid-body dynamics framework, and Tsounis et al. provided a comprehensive comparison of forward dynamics solvers for constrained multi-body systems with frictional contacts. In particular, proximal algorithms such as the Alternating Direction Method of Multipliers (ADMM) have emerged as highly accurate alternatives to PGS, demonstrating superior convergence properties and exceptional robustness when handling non-smooth contact dynamics and ill-conditioned problems. Tasora et al. applied ADMM to variational inequalities in non-smooth dynamics, and Carpentier et al. developed proximal formulations that unify compliant and rigid contacts.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Yet, while numerical methods for high-fidelity closed-loop simulation are well-established, a GPU implementation capable of scaling these global optimization-based solvers for RL workloads has been missing.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

Kamino fills this gap. It is a GPU-native solver for constrained rigid multi-body systems with arbitrary joint topologies, built on a maximal-coordinate formulation where every body carries its own pose, and kinematic relationships are enforced as explicit algebraic constraints. The forward dynamics problem is cast in the dual space of constraint reactions and solved via Proximal-ADMM (PADMM), naturally unifying bilateral joint constraints, unilateral joint limits, and frictional contacts into a single, robust optimization loop that accurately resolves the underlying NCP. The global coupling introduced by kinematic loops in the Delassus matrix is handled by a linear solve, which constitutes the central computational challenge. It is addressed through either an efficient block-Cholesky decomposition (in the case of small systems) or a warm-started Conjugate Residual solver working with a block-sparse, matrix-free Delassus operator (in the case of large systems). Moreover, due to its maximal-coordinate formulation, Kamino natively supports heterogeneous parallel worlds containing completely arbitrary and distinct robot morphologies. This capability opens new possibilities in batched simulation of structurally diverse robots and environments.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

Kamino is integrated into the open-source Newton physics engine, built on NVIDIA Warp, which compiles Python-defined GPU kernels to CUDA and provides zero-copy tensor interoperability with PyTorch and JAX. This integration allows Kamino to leverage Newton's core infrastructure and to be interfaced with directly in learning workflows via Isaac Lab, making its unique simulation capabilities available for RL. We demonstrate RL policy training on DR Legs, a biped with complex topology, including multiple kinematic loops in each leg (see Fig. 1), using up to $4{,}096$ parallel environments on a single GPU.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

In summary, and to the best of our knowledge, we contribute the first physics solver that simultaneously (i) handles arbitrary rigid multi-body systems with minimal parameter tuning, including those exhibiting complex kinematic loops, by combining a maximal-coordinate formulation with a Proximal-ADMM dual solver; (ii) avoids approximations of the contact model that introduce compliance or alter the physics; (iii) exploits massive parallelism on the GPU, enabling efficient RL policy training; (iv) is available open-source, as part of a flexible ecosystem that provides all necessary supporting functionality for learning workflows.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

We evaluate our framework comprehensively, through rigorous validation of the physics and benchmarking, against state-of-the-art solvers across a broad spectrum of elementary mechanisms and complex robotic topologies. Kamino demonstrates the best overall physics fidelity, while scaling to thousands of parallel environments and integrating seamlessly with RL-based robotics frameworks.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Method", "weight": 1.0} -->

This section provides a high-level overview of Kamino. We first outline its high-level API and integration into Newton (Sec. 2.1). We then introduce the core formulation governing constrained rigid multi-body dynamics in maximal coordinates (Sec. 2.2). Finally, we describe the Proximal-ADMM solver used to efficiently resolve these tightly coupled constraints on the GPU (Sec. 2.3). Expanded implementation details, optimizations, and algorithmic pseudocode are provided in the Appendix, while an exhaustive mathematical treatment of the constrained multi-body formulation can be found in the extended technical report.

<!-- chunk {"id": "body-0015", "role": "body", "section": "High-level API", "weight": 1.0} -->

Kamino is exposed in Newton as a configurable physics backend through SolverKamino, which implements the common SolverBase interface shared by all Newton solvers. The simulation is described by a static Model (geometry, inertia, joints, actuators) and time-varying State, Control and Contacts data containers allocated on the GPU. At each time step, the host calls which advances the dynamics by $\Delta t$: it reads the current configuration and controls, solves the constrained forward-dynamics problem, integrates the result, and writes the next state to state_out.

<!-- chunk {"id": "body-0016", "role": "body", "section": "High-level API", "weight": 1.0} -->

A standard double-buffering pattern swaps state_in and state_out after each step, enabling in-place GPU pipelines and CUDA graph capture. Contacts may be supplied from Newton's shared collision pipeline or, optionally, generated by Kamino's internal detector.

<!-- chunk {"id": "body-0017", "role": "body", "section": "High-level API", "weight": 1.0} -->

In addition to forward simulation, RL applications require the ability to reset the robot to a (randomized) state. For articulated systems, resets are straightforward due to the minimal state representation: a user can directly modify the generalized coordinates and velocities. However, for maximal-coordinate representations, especially for systems with closed loops, manually constructing a kinematically consistent state is challenging. Kamino, therefore, additionally provides which writes a consistent initial configuration into state. Resets can be specified through joint coordinates, actuated DoFs, base body states, or full body states, with an optional per-world mask to support asynchronous multi-environment applications. When only joint-level states are specified, a dedicated forward-kinematics solver reconciles redundant or loop-closure mechanisms so that body poses satisfy all kinematic constraints. Finally, solver-specific parameters (integrator, constraint stabilization, tolerances) are grouped in SolverKamino.Config. Together, this API lets Kamino reuse Newton's asset pipeline, collision module, and visualization while substituting only the dynamics and constraint solution at step time.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Constrained Dynamics in Maximal Coordinates", "weight": 1.0} -->

Kamino adopts a maximal-coordinate formulation in which each rigid body $i$ carries an independent SE pose $\mathbf{q}_{i}$ and a 6D spatial twist $\mathbf{u}_{i}$. The equations of motion follow the impulse--velocity Newton--Euler formulation: $\mathbf{M}\left(\mathbf{u}^{+}-\mathbf{u}^{-}\right)=\Delta{t}\,\mathbf{h}+\mathbf{J}^{\top}\boldsymbol{\lambda}$, where $\mathbf{M}(\mathbf{q})$ is the block-diagonal mass matrix, $\mathbf{h}(\mathbf{q},\mathbf{u})$ comprises gravitational, gyroscopic and external forces, $\mathbf{J}(\mathbf{q})$ is the constraint Jacobian matrix, and $\boldsymbol{\lambda}$ defines the constraint reactions vector.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Constrained Dynamics in Maximal Coordinates", "weight": 1.0} -->

Three categories of constraints are unified into a single system: (i) *Bilateral joint constraints* enforce kinematic relationships between pairs of bodies, or a body and the world, each locking up to $6$ degrees of freedom depending on the joint type. For actuated joints, implicit PD control is supported, where proportional-derivative gains are absorbed into the constraint system for additional numerical stability. Joint reflected inertia, often referred to as armature, as well as viscous joint damping, are handled similarly. (ii) *Unilateral joint limits* enforce inequality bounds on joint coordinates. (iii) *Contacts* are modeled via Signorini-Coulomb-Newton complementarity with the de Saxcé correction, which reformulates the non-associated Coulomb friction law as a complementarity condition on the Cartesian product of Coulomb cones. The detailed constraint formulation, including stabilization via Baumgarte bias terms, follows.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Constrained Dynamics in Maximal Coordinates", "weight": 1.0} -->

At each time step, the equations of motion are advanced using a discrete-time integration scheme. Gathering the resulting system and eliminating the next-step velocity variables via a Schur complement reduces the forward dynamics to a *dual problem in constraint reactions*: where $\boldsymbol{\Gamma}(\cdot)$ is the de Saxcé correction operator, $\mathbf{D}$ is the Delassus matrix, and $\mathbf{v}_{f}$ is the free velocity vector, both detailed in Appendix A.1. The solution is restricted to the feasible cone $\mathcal{K}$. The de Saxcé term renders the objective nonlinear and is a crucial part of formulating the optimization problem that describes rigid-body and hard-contact models. The resulting velocity offset eliminates non-zero velocities along the contact normals, ensuring that sliding contacts do not push bodies into or away from each other.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Constrained Dynamics in Maximal Coordinates", "weight": 1.0} -->

Existing GPU simulators typically require homogeneous environments where all worlds share the same number of simulation entities, such as bodies and joints. Kamino lifts this restriction. All GPU kernels operate on 2D thread grids of shape $(\texttt{num_worlds},\texttt{max_dim})$, where max_dim is the maximum over all worlds of the relevant quantity (bodies, constraints, contacts, etc.). Each world stores its actual dimension, and threads whose index exceeds the per-world count exit early via a mask check.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Proximal-ADMM Solver", "weight": 1.0} -->

The dual problem Eq. is a non-smooth, cone-constrained optimization problem. Following, we solve it via Proximal-ADMM (PADMM), which decouples the global physical coupling of the Delassus matrix from the non-smooth contact formulation via an alternating sequence of primal, consensus, and dual updates. Within this iterative loop, the most significant computational bottleneck lies in the inner linear system solve performed at each iteration to handle the global constraint interactions. Thus, its implementation directly determines how the solver throughput and memory footprint scale with the problem size and number of parallel worlds.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Proximal-ADMM Solver", "weight": 1.0} -->

Kamino provides a few options to the user that control both of these aspects. As the first option, the constraint Jacobian $\mathbf{J}$ can be represented as either a dense or sparse matrix. Second, two approaches to the linear system solve are offered: a) a dense formulation that employs block-Cholesky factorization (LLT) of $\mathbf{D}$, and b) a sparse formulation that realizes a matrix-free Delassus matrix-vector operation used in conjunction with a Conjugate Residual (CR) iterative solver. Which representation is the most appropriate to use depends on the overall system size as well as the expected density of contact constraints compared to those of joints.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Proximal-ADMM Solver", "weight": 1.0} -->

Additionally, several other techniques are combined to make the iterative solver perform well in practice for parallel simulation on the GPU. These and other details about the solver can be found in Appendix A.2, including the solver pseudocode in Alg. 1.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Experimental Results", "weight": 1.0} -->

We evaluate Kamino (SolverKamino) against other state-of-the-art GPU-based physics solvers^22^ 2 All GPU-based Newton solvers used in this work only support $32$-bit single-precision floating-point data and operations, while MuJoCo on CPU is used with its default setting of $64$-bit double-precision. available in the Newton framework, namely MJWarp (SolverMuJoCo) and XPBD (SolverXPBD), as well as MuJoCo on CPU. We assess performance across a diverse set of mechanical and robotic systems, beginning with elementary examples to validate simulator fidelity and extending to more complex robotic systems, including DR Legs, BDX Droid, Olaf robot, and the Iron Man Audio-Animatronics® figure. These simulation models span both tree-structured and closed-loop kinematic topologies. We additionally evaluate variants of the classic Ant model, with different morphologies across parallel worlds to demonstrate Kamino's ability to simulate heterogeneous environments. The different simulation models are shown in Fig. 2 and a detailed overview is provided in Sec. A.3.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Elementary Examples", "weight": 1.0} -->

We validate the core building blocks of our formulation on four elementary examples, evaluating how accurately individual physical phenomena are captured. Specifically, we examine maximally dissipative hard frictional contact using a sliding box, Newtonian impacts using a bouncing ball, robustness to large mass ratios using stacked boxes, and closed-loop kinematics using a passive four-bar linkage (see Fig. A.1). A key advantage of these targeted experiments is that they admit analytical reference solutions derived from first principles. Details and numerical results are provided in Appendix A.4.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Elementary Examples", "weight": 1.0} -->

Across all scenarios, Kamino closely matches the analytical solution without requiring example-specific tuning. The only tuned parameter is the Baumgarte stabilization weight in the kinematic-loop experiment to balance constraint satisfaction and energy preservation. In contrast, the other solvers exhibit distinct physical and numerical trade-offs. MJWarp introduces nonlinear softening into constraints, tightly coupling physical behavior and numerical stability, and, therefore, requiring careful parameter tuning. As a result, it cannot simultaneously reproduce physically correct stick-slip transitions and restitution without significant ground penetration. It also exhibits contact penetration under heavy loads, and the absence of the de Saxcé correction in the contact-force formulation leads to artificial wobbling during sliding. In closed-loop systems, the underlying spring dynamics can introduce resonances that inject energy into the system. XPBD, on the other hand, makes fewer modeling approximations but relies on localized PGS-like iterations rather than a global linear solve. Consequently, it requires a large number of iterations to recover physically accurate behavior, particularly in the presence of large mass ratios. Moreover, its position-level formulation cannot realize true sticking contacts, resulting in premature sliding, and introduces excessive energy dissipation at joint constraints.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Elementary Examples", "weight": 1.0} -->

Overall, these examples demonstrate that Kamino's PADMM-based formulation successfully avoids these limitations, capturing high-fidelity physics without relying on compliant constraints or high iteration counts.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Manipulation", "weight": 1.0} -->

We evaluate Kamino on a cube-stacking manipulation task using a two-finger robotic arm (Fig. 2). The robot uses an inverse-kinematics controller driving PD position setpoints alongside feedforward gravity compensation. The system achieved a $100\text{\,}\mathrm{\%}$ success rate across $100$ runs with randomized initial conditions, demonstrating that Kamino produces the contact stability required for manipulation.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Physical Accuracy on Robotic Systems", "weight": 1.0} -->

* We do not measure rprimal, rcmpl, rvi for MuJoCo CPU as contact forces are unavailable.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Physical Accuracy on Robotic Systems", "weight": 1.0} -->

We further evaluate physical accuracy on full robotics models by measuring residuals along simulated trajectories. We compute configuration-level ($r_{J}$ and $r_{C}$), as well as velocity-level ($r_{kin}$ and $r_{v}$) residuals for joints and contacts. We further compute residuals of the contact NCP ($r_{primal}$, $r_{dual}$, $r_{cmpl}$, and the natural-map residual $r_{vi}$). Because most solvers do not expose internal joint forces, we must omit joint constraints from this second group of residuals. See Appendix A.1.4 for a detailed description of these metrics. For BDX, Olaf, and DR Legs, we use a contact-rich scenario in which each system is actuated with random torques, causing them to quickly fall to the ground. For Iron Man, a fixed-base model, contacts are disabled and the model is simulated without actuation.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Physical Accuracy on Robotic Systems", "weight": 1.0} -->

In addition to comparing the results against the two GPU-based solvers (MJWarp and XPBD), we also compare the accuracy against the CPU implementation of MuJoCo, which can take advantage of 64-bit floating point arithmetic.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Physical Accuracy on Robotic Systems", "weight": 1.0} -->

The results (Tab. 1) show that Kamino achieves the best or near-best residuals throughout, in particular on velocity-level metrics ($r_{kin},r_{vi}$) evaluating the NCP solution accuracy. Joint constraint violations and contact penetration ($r_{J}$ and $r_{C}$) are also consistently low, although MJWarp's and MuJoCo's reduced-coordinate representation keeps joint constraints nearly exact on tree-structured systems like BDX. This supports the central claim that hard-constraint PADMM simulation improves the fidelity of the physics modeling for robotic systems with kinematic loops.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Simulation Throughput", "weight": 1.0} -->

To evaluate the throughput of Kamino, we consider three configurations afforded by the solver: a sparse formulation based on a matrix-free Conjugate Residual (CR) method applied to the Delassus operator, and two dense formulations based on block-Cholesky factorization (LLT) that differ in how the constraint Jacobian is represented (dense vs. sparse).

<!-- chunk {"id": "body-0035", "role": "body", "section": "Simulation Throughput", "weight": 1.0} -->

As shown in Fig. 3, the optimal solver depends on problem size. A dense solver (LLT with sparse or dense Jacobian) performs well on small systems, while the sparse CR solver scales well for larger models such as Iron Man. In Appendix A.5, we additionally report results per model while varying the number of parallel worlds; as well as memory usage. The results confirm that the sparse Jacobian LLT consistently outperforms its dense variant.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Simulation Throughput", "weight": 1.0} -->

We additionally compare throughput on BDX using Kamino (sparse LLT) against MJWarp and XPBD. Kamino achieves $2.4\text{\times}{10}^{5}$ samples per second, compared to $5.8\text{\times}{10}^{5}$ for XPBD and $6.1\text{\times}{10}^{6}$ for MJWarp.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Simulation of Complex Mechanisms", "weight": 1.0} -->

We evaluate Kamino, MJWarp, and XPBD across three scenarios that highlight different aspects of rigid multi-body simulation with kinematic loops (see Sec. A.3 for model details and Sec. A.6 for simulation configuration details).

<!-- chunk {"id": "body-0038", "role": "body", "section": "DR Legs", "weight": 1.0} -->

We simulate DR Legs following a predefined gait using PD control. For this model, MJWarp requires an explicit articulation tree and loop-closure constraints. We evaluate two choices, rooted at the pelvis and at the left foot. Despite identical control inputs, only the pelvis-rooted configuration yields a stable walk, while the foot-rooted variant falls. Maximal-coordinate solvers are not affected by this artifact. Kamino produces a stable walking gait at a time step of $\Delta t=$1.25\text{\,}\mathrm{ms}$$. In contrast, XPBD requires a reduced time step of $\Delta t=$0.2\text{\,}\mathrm{ms}$$ and the animation to be played back at half speed to simulate a successful bipedal gait.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Iron Man", "weight": 1.0} -->

This example, following a predefined animation using PD control, is challenging due to its many kinematic loops and large body mass ratios. As a result, MJWarp requires extensive tuning of loop-closure parameters to achieve a stable and accurate simulation, while XPBD needs $100$ iterations per simulation time step to avoid artificial compliance in the PD control. Both require a small simulation time step of $\Delta t=$0.2\text{\,}\mathrm{ms}$$, whereas Kamino remains robust for a larger time step ($\Delta t=$5\text{\,}\mathrm{ms}$$) with minimal tuning.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Hoberman Sphere", "weight": 1.0} -->

Consisting of a very large number of bodies and kinematic loops, this model serves as a stress test for constraint resolution. We simulate the model spinning in zero gravity, leading to repeated expansion and contraction. While all solvers can simulate this scenario with a time step of $\Delta t=$2\text{\,}\mathrm{ms}$$, MJWarp requires tuning of the loop-closure parameters for larger angular velocities, which in turn necessitates smaller time steps, whereas Kamino and XPBD can handle larger time steps more robustly.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Hoberman Sphere", "weight": 1.0} -->

Overall, we find that for models with kinematic loops, Kamino and XPBD require little parameter tuning. In contrast, MJWarp's tuning demands depend heavily on the scenario. Large velocities and loads, as well as large mass ratios, necessitate a more aggressive tuning of loop-closure constraints, which in turn requires smaller time steps for a robust simulation. Similarly, in the presence of contacts or PD control, XPBD requires more solver iterations and smaller time steps to achieve accurate results.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Reinforcement Learning", "weight": 1.0} -->

We demonstrate Kamino's parallel simulation capabilities by training RL policies for BDX, Olaf, DR Legs, and heterogeneous Ant variants, as shown in the supplementary video. We first validate performance on BDX and Olaf using the learning setups and reward formulations from their respective works. For BDX, which has a simple articulated topology, we observe policy performance similar to that of the original controllers trained in PhysX. For Olaf, previous work relied on a split-control architecture, where RL was applied only to the main robot structure (legs, torso, and head), while components with kinematic loops (shoulders, jaw) were controlled using joint-space PD control. In contrast, Kamino enables training a single end-to-end policy for the entire system. The RL policy trained for DR Legs further demonstrates Kamino's ability to train policies for systems with complex kinematic loops. To assess reproducibility, we retrained the DR Legs walking policy using $10$ independent random seeds.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Reinforcement Learning", "weight": 1.0} -->

All seeds converge to the same gait, achieving an episode survival rate of $98.5\pm 0.4\%$ with a reward variation of less than $2\%$. A detailed overview of the training setup for DR Legs is provided in Sec. A.7.1.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Reinforcement Learning", "weight": 1.0} -->

To demonstrate Kamino's ability to simulate heterogeneous worlds, we consider a family of three variants of Ant: three-, four- and five-legged morphologies. Each world contains one of these three morphologies. A single policy is trained jointly across all variants to track target linear and angular velocity commands. Details are provided in Sec. A.7.2.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Reinforcement Learning", "weight": 1.0} -->

Finally, as depicted in the supplementary video, we deploy policies trained in Kamino on physical BDX and Olaf hardware, demonstrating successful sim-to-real transfer.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Limitations", "weight": 1.5} -->

The current version of Kamino exhibits two main limitations. First, on our current benchmarks, Kamino, which we built with high generality and accuracy as core design principles, generally achieves a lower throughput than MJWarp and XPBD. This is primarily due to our choice of directly solving the full NCP in maximal coordinates with PADMM, which requires repeated solves of a moderately large linear system. Incremental engineering optimizations have, however, already brought substantial improvements to Kamino's performance without compromising accuracy; and future work on hybrid maximal-minimal-coordinate formulations could reduce the size of this linear system while retaining the benefits of our hard-constraint and hard-contact treatment. Second, we have restricted our initial focus to linear 3D Coulomb friction, while torsional and rolling contact friction, as well as joint static friction, are not yet supported.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Limitations", "weight": 1.5} -->

Finally, while not a limitation of Kamino itself, real-world validation in this work remains modest (sim-to-real transfer on BDX and Olaf). We plan to conduct more extensive evaluations in follow-up work, which could also inform the optimal choice of solver parameters and the refinement of heuristics such as warm-starting. We are nonetheless confident that our choice to place our simulator in the hands of the community will allow continuous improvements to the solver's performance, robustness, and scope of applicability.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We presented Kamino, a GPU-based physics solver for constrained rigid multi-body systems with complex kinematic topologies that combines a maximal-coordinate formulation with a PADMM solver. Its integration into Newton makes these capabilities available in massively parallelized simulation workflows, including heterogeneous worlds with structurally different robots.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Our experiments show that this formulation improves physical fidelity on elementary validation problems and applies to complex robotic mechanisms without the extensive example-specific tuning required by alternative formulations. Kamino retains this robustness while scaling to end-to-end RL training on thousands of parallel environments. We believe this combination is important for robot learning: it reduces the need to simplify mechanically rich robots into tree-structured approximations or extensively tune simulation parameters before they can be used in high-throughput training pipelines. Looking forward, the same PADMM perspective may provide similar accuracy and robustness benefits beyond the rigid-body systems studied here, including flexible bodies, transmissions, cables, and granular media.
