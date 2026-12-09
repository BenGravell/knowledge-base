<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Reachability-Guided Sequential Quadratic Programming-Guarded Model Predictive Path Integral for Safe Nonlinear Predictive Control

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Safe robot control often requires combining long-horizon performance optimization with hard state and input constraints, but existing approaches tend to address this tradeoff partially. Sampling-based model predictive control (MPC) methods such as model predictive path integral (MPPI) are effective in handling nonlinear and nonconvex environments, yet their finite-sample rollouts and unconstrained weighted-average update can return an unsafe control. Deterministic nonlinear MPC can explicitly incorporate constraints, but its real-time safety and performance depends strongly on warm starts and local convergence. Hamilton-Jacobi reachability (HJR) provides rigorous safety certificates, but offline value-function computation remains practical only for reduced-order models. We propose ReSQ-MPPI, a reachability-informed generation - refinement architecture that combines these complementary strengths. An HJR value function computed offline for a reduced-order model guides online MPPI sampling toward safe, promising trajectory candidates. The MPPI solution is then refined by a small number of sequential quadratic programming (SQP) iterations in a full-order MPC problem.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

A key observation is that the standard MPPI inference step is an unconstrained weighted least-squares problem; ReSQ-MPPI replaces it with a constrained MPC refinement that recovers the MPPI update when it is feasible and minimally modifies it otherwise. Simulations in cluttered navigation and autonomous racing environments demonstrate that ReSQ-MPPI improves safety and performance over standalone MPPI, MPC, and reachability-filtered sampling-based control baselines.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Model predictive control (MPC) has become a powerful framework for solving complex decision-making problems in robotics, including whole-body control and locomotion, mobile manipulation, and autonomous driving. A key advantage of MPC is its ability to naturally incorporate safety requirements, such as collision avoidance and actuator limits, as constraints within the optimization problem, making it well suited for safety-critical robotic applications. However, one of the crucial challenges with MPC for systems with complex dynamics is the complexity of nonlinear optimization that it entails inherently to be solved online.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Optimization-based methods, particularly those based on sequential quadratic programming (SQP), have emerged as promising approaches for efficiently solving nonlinear MPC problems. However, these methods remain susceptible to infeasibility and rely heavily on a good initialization to achieve rapid convergence. In practice, the optimization is typically warm-started using the solution from the previous control loop. When the solver fails to find a feasible solution within the limited number of optimization iterations in real-time, the resulting control input may violate safety constraints and compromise system safety.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

On the other hand, sampling-based MPC has emerged as an effective framework for approximately solving nonlinear optimization problems. Model predictive path integral (MPPI) and other variational inference MPC frameworks pose optimal control as a variational inference of the distribution of optimal control trajectories. While these methods can effectively handle complex nonlinear dynamics and constraints within the finite prediction horizon, they lack principled mechanisms for ensuring long-term safety, such as recursive feasibility guarantees. Furthermore, as the system dimensionality increases and the feasible region becomes increasingly complex and nonconvex, a finite set of sampled trajectories may fail to contain any feasible solution. Finally, another key limitation of sampling-based MPC for safety is that, although individual sampled trajectories may each satisfy the safety constraints, the final control solution obtained by aggregating these samples can still violate safety during the inference step.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Another school of control methods for safety assurance is to employ safety certificate functions, typically computed offline. These methods verify a control invariant set and subsequently synthesize an online feedback controller that guarantees the system remains within this set, thereby satisfying the prescribed safety constraints. Hamilton-Jacobi reachability (HJR) and control barrier functions (CBFs) are prominent methodologies for designing safety certificates. However, both approaches suffer from poor scalability with respect to system dimensionality and the complexity of the dynamics, making them most suitable for reduced-order models. For high-dimensional, full-order robotic systems, safety is often achieved through robust formulations and layered control architectures; however, this approach inherently entails additional conservatism in the resulting closed-loop system due to margins addressing model errors.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: Overview of ReSQ-MPPI. An offline-computed HJ reachability value function and safety filter are used in the MPPI trajectory sampling. The three proposed interactions of MPPI with sequential quadratic programming (SQP) are depicted with green arrows: 1) using the MPPI solution as a reference in the MPC optimization problem, 2) as a warmstart for the SQP solver, and 3) using the SQP optimal trajectory as a nominal input in MPPI.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Motivated by the limitations of existing approaches, this work proposes a new safe MPC framework, ReSQ-MPPI, that combines three key components: an offline-computed HJR safety certificate based on a reduced-order model, an MPPI that generates an initial solution candidate by sampling trajectories guided by the safety certificate, and a small number of SQP iterations that refine the candidate solution to satisfy the constraints of the full-order system dynamics.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our key observation is that the inference step in MPPI, which aggregates sampled control sequences into a single control solution, is an unconstrained weighted least-squares optimization. Consequently, even if all sampled trajectories individually satisfy the safety constraints, the aggregated solution is not guaranteed to remain safe. Previous works address this issue by introducing a post-processing safety filter that projects the aggregated control onto the safe set. In contrast, our key idea is to unify control aggregation and safety enforcement into a single optimization problem. Specifically, we formulate the inference step as a constrained weighted least-squares problem within the SQP framework of nonlinear MPC. Below, we detail how the proposed framework overcomes the individual limitations of existing SQP-based MPC, MPPI, and safety certificate methods.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

ReSQ-MPPI vs. SQP & Sampling-based MPC: HJR-guided MPPI generates an initial solution that closely approximates the long-horizon optimal solution while accounting for safety. This warm start substantially improves the convergence and robustness of SQP. Unlike conventional MPPI, the proposed SQP formulation incorporates safety constraints directly into the control aggregation step, ensuring that the final control solution satisfies the desired safety requirements. Furthermore, the control sequence refined by SQP is used as the nominal input sequence for the MPPI at the next sampling instant, establishing a bidirectional coupling between MPPI sampling and SQP refinement. This interconnection significantly reduces the likelihood that either MPPI fails to sample a feasible trajectory or SQP fails to converge to a feasible solution within the limited number of optimization iterations.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

ReSQ-MPPI vs. HJR: While conventional numerical HJR cannot be applied to higher-dimensional systems without neural network approximations, MPPI and MPC can impose hard safety constraints based on full-order dynamics.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Predictive Control for Safety Assurance", "weight": 1.0} -->

MPC has long been regarded as one of the principal frameworks for safety due to its ability to explicitly incorporate state and input constraints into the online optimization. In classical MPC, safety is typically established through *recursive feasibility*, ensuring that the optimization problem remains feasible at every sampling time by designing terminal constraint sets that are control invariant. However, constructing such terminal sets is often challenging, particularly for complex nonlinear systems and safety constraints. Moreover, the resulting nonlinear optimization can be computationally demanding and may fail to converge to a feasible solution in real-time. Predictive safety filters (PSF) have extended MPC to a supervisory safety layer that minimally modifies a nominal controller while maintaining safety through recursive feasibility. More recently, sampling-based MPC methods such as MPPI have emerged as alternatives for optimization-based MPC and PSF for safety. Nevertheless, because these methods rely on a finite set of sampled trajectories, they generally lack formal recursive feasibility guarantees. Consequently, when feasible trajectories are not sampled or the final aggregated control input does not preserve feasibility, long-term safety is not ensured.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Safety Certificates + Sampling-based MPC", "weight": 1.0} -->

To improve the safety of sampling-based MPC, various approaches are proposed which integrate safety certificates into the trajectory sampling process. The methods in integrate CBFs with MPPI; however, the employed CBFs are typically simple distance-based functions that do not certify control invariance. The work of integrates HJR least-restrictive safety filtering with MPPI. However, the approach is limited to low-dimensional system models because of the poor scalability of HJR. To improve scalability, recent methods have proposed usage of learning-based certificates, including neural CBFs and neural approximations of HJR value functions. While these approaches can be applied to higher-dimensional systems, formally verifying the safety guarantees of learned certificates remains an open challenge. More recently, uses CBFs to encourage safety during the training of a generative model that produces the proposal distribution for MPPI.

<!-- chunk {"id": "body-0015", "role": "body", "section": "I-B Notation", "weight": 1.0} -->

We denote a sequence of vectors $x_{i}$ as $\bm{x}\coloneqq\{x_{i}\}_{i=0}^{N}$, where $N$ is the length of the sequence. Optimization variables at time step $k$ predicting $i$ steps ahead are denoted as $x_{i|k}$ and the corresponding sequence of optimization variables is denoted as $\bm{x}_{k}$. An optimal solution of a given optimization problem with variables $x_{i|k}$ is denoted as $x^{*}_{i|k}$.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-A Problem Formulation", "weight": 1.0} -->

We consider discrete-time dynamical systems with state $x_{k}\in\mathbb{R}^{n}$, input $u_{k}\in\mathbb{R}^{m}$ and discrete-time dynamics $f:\mathbb{R}^{n}\times\mathbb{R}^{m}\rightarrow\mathbb{R}^{n}$. The system is subject to state and input constraints, such that $\forall k\geq 0$ it holds that where $c_{x}$ is the signed distance function of the state constraint set $\mathcal{X}$. The input constraints $\mathcal{U}$ capture physical actuator limitations, while the state constraints encode safety-critical considerations such as obstacles or velocity limits.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-A Problem Formulation", "weight": 1.0} -->

The aim is to ensure that the constraints of the system are satisfied during operation while minimizing a performance objective of the form where $l:\mathbb{R}^{n}\times\mathbb{R}^{m}\rightarrow\mathbb{R}$ is a stage cost incurred at every time step. This results in the following optimal control problem: While such optimal control problems are generally intractable to solve, we aim to propose an approximate solution in this paper that satisfies the system constraints during operation.

<!-- chunk {"id": "body-0018", "role": "body", "section": "II-B Hamilton-Jacobi Reachability", "weight": 1.0} -->

We leverage Hamilton-Jacobi reachability (HJR) analysis to compute the maximal control invariant set and the safe optimal controller that maintains the system within the invariant set. Given the constraint set $\mathcal{X}=\{x\in\mathbb{R}^{n}\mid c_{x}(x)\leq 0\}$, a value function given as characterizes the maximal control invariant set in $\mathcal{X}$ as its zero-sublevel set, $\mathcal{S}:=\{x\in\mathbb{R}^{n}\mid V(x)\leq 0\}$, which we denote as the maximal safe set. Moreover, the value function induces the safe optimal controller $u_{\mathrm{s}}(x)$: which can be used to ensure that the system remains safe if $V(x)\leq 0$.

<!-- chunk {"id": "body-0019", "role": "body", "section": "II-C Model Predictive Path Integral Control", "weight": 1.0} -->

Model predictive path integral (MPPI) is a receding horizon approach to obtain an approximate solution to the optimal control problem in for unconstrained systems. The optimal control problem is approximated with an optimization problem of finite horizon $N$ through a terminal cost, i.e., where the terminal cost $m:\mathbb{R}^{n}\rightarrow\mathbb{R}$ aims to capture the cost-to-go of the infinite horizon tail. It is shown in that can be approximately solved by rolling out $M$ random input disturbances, aggregating their cost and performing a weighted average update to the input sequences.

<!-- chunk {"id": "body-0020", "role": "body", "section": "II-C Model Predictive Path Integral Control", "weight": 1.0} -->

Each randomly sampled trajectory $\tau^{j}_{k}$, consisting of a nominal input sequence $\bm{u}_{\mathrm{nom,k}}$ and random Gaussian perturbations $\delta\bm{u}_{k}^{j}$ along with their corresponding state sequence $\bm{x}_{k}^{j}$, results in a cost This results in the following update rule where $\lambda$ is a user-defined temperature that allows tuning the effective number of trajectories contributing to the weighted average.

<!-- chunk {"id": "body-0021", "role": "body", "section": "II-C Model Predictive Path Integral Control", "weight": 1.0} -->

A crucial observation is that the MPPI update in is precisely the solution of an unconstrained weighted least-squares problem.

<!-- chunk {"id": "body-0022", "role": "body", "section": "II-D HJR-guided MPPI (Dualguard-MPPI)", "weight": 1.0} -->

One way to improve the safety of MPPI is to bias the trajectory sampling process using safety certificates. Existing approaches achieve this by either augmenting the trajectory cost in (4a) with barrier or value-function penalties, or by rejecting unsafe samples through safety filtering. Neither of which guarantees closed-loop constraint satisfaction as discussed; thus, we leverage the HJR-based safety filtering to generate safe trajectory samples as proposed, named Dualguard-MPPI. Specifically, for each sampled input sequence $\bm{u}_{k}^{j}$, at time step $i$, if the state at the next time step $x_{i+1|k}^{j}$ is not within $\mathcal{S}$, we override $u_{i|k}^{j}$ with the safe optimal control input $u_{\mathrm{s}}(x_{i|k}^{j})$, making sure that the trajectory stays within the maximal invariant set.

<!-- chunk {"id": "body-0023", "role": "body", "section": "II-D HJR-guided MPPI (Dualguard-MPPI)", "weight": 1.0} -->

The main limitation of this approach is the poor scalability of the computation of the HJR value function $V$. Due to the curse of dimensionality, we can only use a reduced-order model of $f$ for its computation, which results in errors in the computed maximal safe set $\mathcal{S}$ and the safe controller $u_{\mathrm{s}}$. Thus, the safety for the full-order system is compromised with this approach itself, as we will see in our results.

<!-- chunk {"id": "body-0024", "role": "body", "section": "II-E Model Predictive Control", "weight": 1.0} -->

Another receding horizon approach to approximate is model predictive control (MPC), see for an overview. In contrast to MPPI, which proposes a sampling-based solution approach to, MPC leverages numerical optimization in order to solve constrained optimization problems of the form Similarly to MPPI, the terminal cost $m(x_{N|k})$ is employed to approximate the cost to go, while an invariant terminal set $\mathcal{X}_{f}$, as e.g. described in Section II-B, is used in (7f) to ensure that the optimization problem is recursively feasible.

<!-- chunk {"id": "body-0025", "role": "body", "section": "II-E Model Predictive Control", "weight": 1.0} -->

In order to solve online in real-time, we consider sequential quadratic programming (SQP) approaches such as described. SQP is an iterative optimization approach where the problem is approximated as a quadratic program at the current solution iterate $\bar{\bm{x}}_{j|k}$ and $\bar{\bm{u}}_{j|k}$. The solution of the quadratic program provides the next update step, until the iterates converge to a local KKT point.

<!-- chunk {"id": "body-0026", "role": "body", "section": "II-E Model Predictive Control", "weight": 1.0} -->

Due to the local quadratic approximations, the solution quality of SQP solvers heavily depends on the initial warmstart of the solution iterates $\bar{\bm{x}}_{0|k}$ and $\bar{\bm{u}}_{0|k}$. For MPC methods, the initial iterates are typically a time shifted solution obtained at the previous time step $k-1$. This can result in closed-loop solutions which are stuck in local optima for non-convex problems and may often fail to find feasible solutions. In this work, we aim to leverage the exploration capabilities of MPPI samples to resolve local optima issues.

<!-- chunk {"id": "body-0027", "role": "body", "section": "METHOD", "weight": 1.0} -->

In this section, we introduce our method, Reachability-guided SQP-guarded model predictive path integral (ReSQ-MPPI) as illustrated in Figure 1. The aim is to augment HJR-guided MPPI as described in Section II-D ‣ II Preliminaries ‣ Reachability-Guided Sequential Quadratic Programming-Guarded Model Predictive Path Integral for Safe Nonlinear Predictive Control") with constraint satisfaction guarantees. We achieve this through a best of both worlds approach, where MPPI allows escaping local optima through its sampling-based solution approach, the potentially unsafe solution of which we then refine using SQP to achieve a high performance safe control framework for non-convex optimal control problems. We propose three interconnections between MPPI and MPC through SQP: (A) recovering the MPPI solution through a reference tracking MPC formulation, (B) using the MPPI solution as a warmstart for SQP iterations, and (C) lastly feeding back the converged SQP solution as the nominal input sequence in MPPI at the next sampling time.

<!-- chunk {"id": "body-0028", "role": "body", "section": "III-A MPPI Solution via MPC", "weight": 1.0} -->

We first consider the MPC formulation which recovers the optimal solution of MPPI if it satisfies the system constraints and modifies it as little as possible if it is unsafe. Such an approach is similar to predictive safety filters as described, although we consider the weighted average solution of MPPI over multiple time steps: The objective of the MPC is exactly identical to; however, the crucial difference is the incorporation of the constraints (8d)-(8f) for safety guarantees. If the inputs lead the system to an unsafe region, the optimal solution of will track the inputs as closely as possible such that state and input constraints are satisfied. Thus, the formulation in can be considered a constrained version of the weighted least-squares MPPI update rule in for safety. Clearly, if the MPC does not modify the MPPI output if it already satisfies the system constraints.

<!-- chunk {"id": "body-0029", "role": "body", "section": "III-A MPPI Solution via MPC", "weight": 1.0} -->

For many systems, rather than track an input sequence, it is desirable to track the resulting states instead.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Remark 3 (Hierarchical Structure)", "weight": 1.0} -->

For high-dimensional systems, HJR-guided MPPI can become computationally intractable as noted in II-D ‣ II Preliminaries ‣ Reachability-Guided Sequential Quadratic Programming-Guarded Model Predictive Path Integral for Safe Nonlinear Predictive Control"). Furthermore, with increasing input dimensions, the likelihood of sampling meaningful random input sequences decreases. Our approach naturally allows decoupling the MPPI and SQP approach into a hierarchical framework. With a reduced order model, we can use HJR-guided MPPI as a higher-level planner, providing a reference $\tilde{\bm{x}}_{k}^{\mathrm{red}}$. This can then be used in the tracking formulation, allowing the online optimization to obtain a control sequence for the full-order model. We show that this hierarchical structure can provide competitive performance in an autonomous racing example in Section IV.

<!-- chunk {"id": "body-0031", "role": "body", "section": "III-B MPPI as Warmstart for SQP", "weight": 1.0} -->

While the MPPI update rule can be recovered through a predictive optimization problem as shown in Section III-A, the suboptimality of the MPPI solution grows second-order with the input sampling uncertainty. Thereby, the MPPI solution may lose accuracy if the samples are under large noise perturbations, or the samples are too sparse in high-dimensional state space. In order to remedy these effects, we propose refining the MPPI solution by using it as the initial iterate in a sequential quadratic formulation. By minimizing the same objective in MPPI as in the following SQP, the MPPI solution can be guided towards the closest local KKT point. The tracking cost in can then additionally be used as a regularizer to ensure local optimization of the objective in environments with multiple local optima such as, e.g., the cluttered environment simulation in Section IV.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Remark 4", "weight": 1.0} -->

In, it is shown that the MPPI update corresponds to a preconditioned gradient step on the performance objective. By using the MPPI solution as a warmstart to an SQP, we apply a gradient step followed by SQP updates (which correspond to Gauss-Newton steps in the unconstrained setting based on the Hessian approximation) with respect to the control objective. Investigating the convergence properties of this approach is an interesting research direction for future work.

<!-- chunk {"id": "body-0033", "role": "body", "section": "III-C SQP Solution as MPPI Nominal Sequence", "weight": 1.0} -->

The MPPI update rule in requires a nominal input sequence to which the weighted average of the randomly sampled input trajectories is added to. As this nominal input sequence biases the distribution of random samples for exploration, this nominal sequence can play a large role in the closed-loop performance of MPPI. The third element of our approach is to use the time-shifted optimal solution of the SQP as the nominal solution of MPPI at the next time step. This interaction, together with the first two elements, closes the loop between MPPI and SQP.

<!-- chunk {"id": "body-0034", "role": "body", "section": "III-C SQP Solution as MPPI Nominal Sequence", "weight": 1.0} -->

The overall ReSQ-MPPI control architecture, which is composed of the three types of interactions between HJR-guided MPPI and SQP, is illustrated in Figure 1.

<!-- chunk {"id": "body-0035", "role": "body", "section": "SIMULATIONS", "weight": 1.0} -->

In this section, we evaluate ReSQ-MPPI on a vehicle navigating a cluttered environment and in an autonomous racing task with random cluttered obstacles on the track.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-A System Models & Offline Computation", "weight": 1.0} -->

We consider two vehicle models as considered. First, we consider a kinematic bicycle model, which captures the vehicle's nonholonomic motion, for the navigation task and as the reduced-order model for the racing task. Secondly, we consider a dynamic bicycle model with Pacejka tire force models which captures realistic tire slip during high-speed racing maneuvers.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-A System Models & Offline Computation", "weight": 1.0} -->

The kinematic bicycle model is given as where $\beta(t)\!=\!\arctan\!\left(\frac{l_{r}}{l_{r}+l_{f}}\tan(\delta(t))\!\right)$ is the slip angle and the control inputs consist of the steering angle $\delta$ and the acceleration $a$.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-A System Models & Offline Computation", "weight": 1.0} -->

We compute the HJR value functions for the cluttered navigation environment and the race track using the hj_reachability_torch library. Computing the value function for each environment instance takes approximately 20 minutes on an NVIDIA GeForce RTX 5090 GPU.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-A System Models & Offline Computation", "weight": 1.0} -->

The full-order model with Pacejka tire forces is detailed. We additionally augment the model with first-order actuator dynamics for the torque and the steer. This results in an eight-dimensional state, with the torque and steer rate commands serving as control inputs.

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-B Baselines & Metrics", "weight": 1.0} -->

As baselines, we compare our approach to plain MPPI, HJR-guided MPPI (Dualguard-MPPI), and SQP-based MPC. For plain MPPI and Dualguard-MPPI, we included a penalty based on the HJR value function as done in the original Dualguard work. Computing the HJR value function for the eight-dimensional full-order model is computationally prohibitive with current computational resources. For the racing task, Dualguard-MPPI is not included in the reported results since its reduced-order-based implementation performed poorly under full-order simulation compared to other methods. For MPCs, the constraints are implemented as soft constraints, which are solved with the SQP solver. If a feasible solution is not found, we use the solution from the previous control loop as a backup solution. The collision rate is given as the percentage of episodes with at least one collision with the environment. The success rate is defined as the percentage of collision-free episodes reaching the goal in the cluttered environment or completing a lap in the racing task before a 20s timeout.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-C Experiment 1: Navigation in Cluttered Environment", "weight": 1.0} -->

The first simulation study considers the kinematic bicycle model in a planar navigation setting. We use the cluttered environment from as depicted in Figure 2. For 100 randomly generated start and goal points, the goal is to minimize the following cost function, consisting of a tracking cost with respect to the goal position $p_{\mathrm{goal}}$ as well as a penalty on steering and acceleration of the system, Each episode is terminated if the goal is reached within $0.1$m. For all MPPI implementations, we use 100 samples and a prediction horizon of 50 time steps.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-C Experiment 1: Navigation in Cluttered Environment", "weight": 1.0} -->

Fig. 2: Two examples of simulated episodes. MPC suffers from local optima, resulting in collisions with the obstacles, while the HJR-based safety filter can lead to performance agnostic actions (left). The proposed SQP can improve performance compared of obtained MPPI solutions.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-D Experiment 2: Racing with obstacles", "weight": 1.0} -->

The second simulation study is performed on autonomous racing on a track with random obstacles. The aim is to achieve the lowest possible lap time, while avoiding collision. We generate 50 random configurations of obstacles, an example of which is depicted in Figure 3. In order to approximate the time-optimal objective, we employ a contouring control formulation. Instead of Cartesian position and global heading coordinates as described, a curvilinear parametrization is employed, capturing the progress $s$, lateral deviation $e$ and relative angle $\mu$ along the centerline of the considered track as derived similarly. as where $\kappa(s)$ denotes the curvature of the centerline. The generated obstacles are implemented as quadratic in this curvilinear representation.

<!-- chunk {"id": "body-0044", "role": "body", "section": "IV-D Experiment 2: Racing with obstacles", "weight": 1.0} -->

The cost considered in the MPPI and MPC formulations is then given as We run simulations both for the kinematic model as well as the dynamic model with Pacejka tire forces as described in Section IV-A. The lap times as well as obstacle collisions for the kinematic model are reported in Table II with 60 MPPI samples and a prediction horizon of 1s. In this setting, MPPI struggles to sample the bang-bang torque control required for a fast lap time in the racing application. This also impacts the ReSQ-MPPI controllers, where the reference is used in the cost formulation. We find that using the MPPI as warmstart and looping back the SQP solution as the nominal controller results in the fast lap times while keeping the system safe from collisions. An additional benefit of the proposed approach is that with the guidance of HJR certificate, we can significantly reduce the prediction horizon of the MPPI and SQP formulations, while preserving similar performance, as shown in Table III.

<!-- chunk {"id": "body-0045", "role": "body", "section": "IV-D Experiment 2: Racing with obstacles", "weight": 1.0} -->

For the eight-dimensional dynamic bicycle model, we leverage the flexibility of our approach, using the HJR value function of the reduced-order model as an additional cost in the full-order MPPI sampling. The lap times and failure rates are reported in Table IV, where the proposed ReSQ-MPPI with all three interactions as proposed in Section III demonstrates the fastest lap time while remaining safe across all episodes, failing only a single episode due to simulation timeout. In comparison, MPPI on its own struggles to find solutions due to the low number of samples and either collides or times out in all episodes. MPC, while fast lap times, incurs a lot of collisions in this setting.

<!-- chunk {"id": "body-0046", "role": "body", "section": "IV-D Experiment 2: Racing with obstacles", "weight": 1.0} -->

Fig. 3: Closed-loop trajectories for the dynamic bicycle model with Pacejka tire forces on the considered track for four random obstacle configuration. The HJR value function level set computed for the kinematic model capturing the track boundaries and the obstacles is depicted (black).

<!-- chunk {"id": "body-0047", "role": "body", "section": "IV-D Experiment 2: Racing with obstacles", "weight": 1.0} -->

Avg. Lap Time [s] TABLE II: Kinematic Model Racing with Obstacles Comparison Avg. Lap Time [s] TABLE III: Kinematic Model ReSQ-MPPI Prediction Horizon Study Avg. Lap Time [s] ReSQ-MPPI (ref. + ws. + nom.)

<!-- chunk {"id": "body-0048", "role": "body", "section": "IV-E Real-time implementation", "weight": 1.0} -->

We test the proposed ReSQ-MPPI approach on a real-time simulation of the Chronos miniature race car in using ROS2 for one of the seeds in the racing simulation in Section IV-D. We test the proposed ReSQ-MPPI approach with 40 samples with a prediction horizon of 40 time steps and 3 SQP iterations, running at 40Hz on a Intel i9-13900KS CPU. The average computation time of ReSQ-MPPI over 1000 time steps is 20.37ms, with a maximum time of 28.33ms. In comparison, MPPI alone with the HJR value function-based safety cost requires on average 8.58ms with a maximum time of 11.53ms and MPC with 3 SQP iterations averages 1.06ms with a maximum of 1.79ms. While MPPI and MPC both collide in the real-time simulation, ReSQ-MPPI has an average 5.9s lap time over 10 consecutive laps without collision.

<!-- chunk {"id": "body-0049", "role": "body", "section": "CONCLUSIONS", "weight": 1.0} -->

We propose ReSQ-MPPI, a control framework leveraging Hamilton-Jacobi reachability for safe reduced-order model-based sample generation in MPPI, whose optimal control sequence is enhanced for safety and performance through sequential quadratic programming iterations. We leverage the MPPI solution as a reference in a tracking MPC formulation and as a warmstart for the SQP iterations, feeding back the optimal SQP solution as the nominal MPPI input. We show that the proposed approach can alleviate local optimality issues in nonlinear MPC formulations as well as improve the safety and performance of MPPI in extensive simulation studies, including navigation in a cluttered environment as well as racing with static obstacles. The results are additionally validated in a real-time vehicle simulation.
