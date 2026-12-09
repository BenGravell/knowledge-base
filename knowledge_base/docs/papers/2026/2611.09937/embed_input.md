<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Efficient Learning of Differentiable MPC Policies on the GPU via Smoothed ADMM and First-Order Reinforcement Learning

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Differentiable model predictive control (MPC) enables structured, constraint-aware policies to be optimized end-to-end. However, learning MPC policies faces two bottlenecks: nonsmooth sensitivities at active-set transitions and expensive policy evaluation, since each requires an optimization solve. We first introduce SmoothedTurboMPC, a GPU-parallel differentiable MPC solver combining sequential quadratic programming (SQP) with a log-barrier-smoothed alternating direction method of multipliers (ADMM) inner solver. Its design enables smooth gradients, exact sensitivities at convergence, and efficient execution on GPUs. Second, to efficiently train MPC policies, we pair our solver with first-order reinforcement learning (FORL) using Short-Horizon Actor-Critic (SHAC), which reuses rollout MPC solutions instead of repeatedly re-evaluating them. Comparisons with state of the art solvers show that the approach achieves up to 4.4x higher end-to-end training throughput.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

On a vehicle racing task, our method achieves higher returns than MPC PPO with a 46x speedup, training on 3.3 million transitions in only 7 minutes. Finally, we use the framework to train a more reliable MPC racing policy via RL with domain randomization, and validate it on a full-scale race car. We integrate our advances into the open-source TurboMPC solver.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Model predictive control (MPC) is an attractive structured policy class for learning-based control. By solving optimization problems in real time, MPC incorporates model knowledge, plans over a finite horizon, and explicitly handles state and input constraints. Learning can adapt MPC cost and model parameters to task distributions while retaining this structure, with potential benefits for adaptation, generalization, and robustness. Differentiable MPC further enables these policies to be optimized end-to-end by combining an MPC solve (the forward pass) with sensitivities of its solution map to policy parameters (the backward pass).

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: Overview. (Top) The proposed differentiable MPC solver uses log-barrier regularization to return smooth gradients. A first-order RL framework is co-designed to enable efficient RL training of MPC policies end-to-end. (Bottom) The resulting framework with domain randomization enables reliable vehicle racing of an MPC controller with a neural network cost map.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Two obstacles limit efficient learning with differentiable MPC. 1) Nonsmooth sensitivities. The solution of MPC's underlying constrained nonlinear program (NLP) becomes nonsmooth as the constraint active set changes, resulting in discontinuous or noisy gradients near constraint boundaries, hindering learning. Existing methods primarily address this via log-barrier interior-point methods (IPMs). 2) Expensive policy evaluation. Evaluating a neural network policy is cheap, whereas evaluating an MPC policy requires an optimization solve. RL-MPC methods that repeatedly re-evaluate the policy on collected data reduce environment interactions, but overall increase training time because MPC solves can be expensive.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this work, we co-design a differentiable MPC solver with its learning pipeline (Figure 1) to address these bottlenecks: 1\) A log-barrier-smoothed SQP-ADMM differentiable solver. We introduce SmoothedTurboMPC, a GPU-parallel differentiable MPC solver that builds on TurboMPC and returns smooth gradients, SmoothedTurboMPC replaces its projection-based inequality update with a log-barrier proximal update, enabling efficient solves while enforcing perturbed complementarity. To the best of our knowledge, this is the first integration of log-barrier smoothing with ADMM for differentiable nonlinear MPC, providing a smooth implicit sensitivity model throughout SQP and exact smoothed-NLP sensitivities at convergence through implicit differentiation.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

2\) A computation-efficient RL pipeline for differentiable MPC. We pair SmoothedTurboMPC with solve-efficient FORL using Short-Horizon Actor-Critic (SHAC). Our pipeline retains rollout MPC solutions for a single first-order policy update rather than repeatedly re-evaluating the policy on collected states.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Together, these choices enable efficient MPC policy learning. Across differentiable MPC benchmarks, SmoothedTurboMPC achieves up to $4.4\times$ higher end-to-end training throughput. In simulated autonomous racing, MPC-SHAC achieves higher returns than PPO and a $46\times$ wall-clock speedup, training 3.3 million steps in only 7.0 minutes. We deploy the learned policy on a full-scale Lexus LC500 in closed-course racing with a puddle at a corner's entry or exit. Both controllers approach the puddle at comparable speeds, the learned policy completes all four trials, including 12 puddle passes, while the nominal MPC spins out in all four trials.

<!-- chunk {"id": "body-0010", "role": "body", "section": "II-A Differentiable Optimization through Implicit Differentiation", "weight": 1.0} -->

MPC repeatedly solves optimization problems to compute control inputs actuating the system. Thus, learning with MPC policies requires a method for computing the gradients of the solutions to optimization problems, which we describe next.

<!-- chunk {"id": "body-0011", "role": "body", "section": "II-A Differentiable Optimization through Implicit Differentiation", "weight": 1.0} -->

At each control step, MPC solves a nonlinear program (NLP) of the form: where $x\in\mathbb{R}^{n}$ are the decision variables, $f(x;\theta)\in\mathbb{R}^{m}$ and $g(x;\theta),h(\theta)\in\mathbb{R}^{p}$ define the constraints, and $\theta\in\mathbb{R}^{n_{\theta}}$ denotes problem parameters (e.g., cost weights).

<!-- chunk {"id": "body-0012", "role": "body", "section": "II-A Differentiable Optimization through Implicit Differentiation", "weight": 1.0} -->

For multipliers $(y_{f},y_{g})$, the Lagrangian of the NLP is: Introducing slack variables $\nu:=h-g(x)$, and defining $w:=(x,y_{f},y_{g})$ and the Jacobians $C:=\partial f/\partial x$ and $G:=\partial g/\partial x$, the Karush-Kuhn-Tucker (KKT) conditions of the NLP are: with $\nu\geq 0$, $y_{g}\geq 0$, and the elementwise product $\circ$.

<!-- chunk {"id": "body-0013", "role": "body", "section": "II-A Differentiable Optimization through Implicit Differentiation", "weight": 1.0} -->

The solution $w^{\star}(\theta)$ of the NLP depends on the parameters $\theta$. Implicit differentiation techniques compute the gradient of this solution by differentiating the KKT conditions. Writing as a root-finding problem $F^{\mathrm{NLP}}(w;\theta)=0$, let $\mathcal{M}:=\partial F^{\mathrm{NLP}}/\partial w$, if $\mathcal{M}$ is nonsingular at $(w^{\star},\theta)$, the implicit function theorem (IFT) yields a locally unique $C^{1}$ map $\theta\mapsto w(\theta)$ with Learning introduces an outer scalar task loss $L:\mathbb{R}^{n}\rightarrow\mathbb{R}$, evaluated at the NLP solution, yielding the bilevel problem: Assuming $L$ depends on $\theta$ only through $x^{\star}(\theta)$, its parameter gradient can be computed without explicitly forming $\partial w/\partial\theta$.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-B Active-Set Changes and Barrier Smoothing", "weight": 1.0} -->

At an active-set transition where strict complementarity fails for constraint $i$, both $\nu_{i}=0$ and $y_{g,i}=0$. The column of $\mathcal{M}^{\top}$ in associated with the $i$th inequality multiplier then vanishes, making the KKT Jacobian singular and the standard IFT sensitivity undefined. This can produce discontinuous solution sensitivities as constraints enter or leave the active set. Log-barrier smoothing avoids this by replacing hard complementarity, $\nu\circ y_{g}=0$, with a perturbed condition: The barrier parameter $\kappa$ trades approximation of the original NLP for smoothness. As $\kappa\rightarrow 0^{+}$, the perturbed problem approaches the hard-constrained problem, while $\kappa>0$ prevents $\nu_{i}$ and $y_{g,i}$ from simultaneously vanishing.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-B Active-Set Changes and Barrier Smoothing", "weight": 1.0} -->

(a) Smoothed outer loss (b) Smoothed gradient (c) GD iterates (d) Learning progress Fig. 2: Double-integrator parameter learning from θ0 ∈ {0.1, 10}. Barrier smoothing rounds active-set kinks in the outer loss (a) and gradient (b). This allows gradient descent to reach θ⋆ = 1.10 from both initializations (c) and accelerates convergence (d).

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-B Active-Set Changes and Barrier Smoothing", "weight": 1.0} -->

We illustrate this change's effect on learning via a double-integrator example, where the state $x_{k}=(p_{k},v_{k})$ is position and velocity, and input $u_{k}$ is acceleration. We learn a scalar tracking weight $\theta$ over horizon $H=6$ and choose an unreachable reference under the control bound to induce active-set changes.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-B Active-Set Changes and Barrier Smoothing", "weight": 1.0} -->

Let $L_{\kappa}$ denote the outer loss induced by the barrier-smoothed inner problem, with $\kappa=0$ denoting the original hard NLP. Fig. 2(a),(b) shows that the hard problem exhibits kinks in $L_{\kappa}$ and jumps in its gradient at active-set changes, while increasing $\kappa$ smooths these transitions. Consequently, the hard and weakly smoothed problems stall under gradient descent, whereas sufficient smoothing crosses the active-set transitions and converges to $\theta^{\star}=1.1$ from both initializations (Fig. 2(c)), accelerating convergence (Fig. 2(d)). This example motivates log-barrier smoothing for more reliable gradient-based learning of MPC parameters.

<!-- chunk {"id": "body-0018", "role": "body", "section": "SmoothedTurboMPC: Smoothed SQP--ADMM", "weight": 1.0} -->

We propose an efficient solver returning smooth gradients, by incorporating log-barrier smoothing into TurboMPC's SQP--ADMM solver. Two design choices ensure efficient solves. First, in the SQP loop, we keep the log smoothing term when formulating the convex problems, instead of formulating a quadratic approximation. Second, the inner ADMM solver uses a custom splitting with a closed-form log-barrier proximal update to handle the log smoothing term for efficient updates.

<!-- chunk {"id": "body-0019", "role": "body", "section": "III-A Smoothed SQP Formulation", "weight": 1.0} -->

We incorporate log-barrier smoothing into TurboMPC's SQP--ADMM solver. For a fixed barrier parameter $\kappa>0$, we consider the smoothed NLP, | | $\displaystyle\min_{x,\nu}$ | $\displaystyle\ell(x;\theta)-\kappa\textstyle\sum_{i=1}^{p}\log\nu_{i}$ | | \(11\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle f(x;\theta)=0,$ | | | | | | $\displaystyle g(x;\theta)+\nu=h(\theta),\qquad\nu>0.$ | | | Stationarity with respect to $\nu$ gives $y_{g}=\kappa/\nu$, replacing hard complementarity with $\nu\circ y_{g}=\kappa\mathbf{1}$, $\nu,y_{g}>0$.

<!-- chunk {"id": "body-0020", "role": "body", "section": "III-A Smoothed SQP Formulation", "weight": 1.0} -->

At each SQP iterate $x^{j}$, we form a quadratic model of the original objective $\ell$ and linearize the constraints $f$ and $g$, retaining the convex log-barrier term exactly: | | $\displaystyle\min_{x,\nu}$ | $\displaystyle\tfrac{1}{2}x^{\top}Px+q^{\top}x-\kappa\textstyle\sum_{i=1}^{p}\log\nu_{i}$ | | \(12\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle Cx=c,\qquad\nu=\bar{h}-Gx>0.$ | | | Here $C$ and $G$ are evaluated at $x^{j}$, $P\succeq 0$ approximates the Lagrangian Hessian, typically Gauss--Newton.

<!-- chunk {"id": "body-0021", "role": "body", "section": "III-A Smoothed SQP Formulation", "weight": 1.0} -->

We define, | | $\displaystyle q$ | $\displaystyle:=\nabla_{x}\ell(x^{j};\theta)-Px^{j},$ | $\displaystyle c:=Cx^{j}-f(x^{j};\theta),$ | | \(13\) | | | $\displaystyle\bar{h}$ | $\displaystyle:=h(\theta)-g(x^{j};\theta)+Gx^{j}.$ | | | Although the retained log barrier makes nonquadratic, the subproblem remains convex, enabling efficient ADMM updates through operator splitting.

<!-- chunk {"id": "body-0022", "role": "body", "section": "III-B SAQP: Smoothed ADMM QP Solver", "weight": 1.0} -->

We solve using SAQP (smoothed ADMM QP), which replaces the inequality projection in standard ADMM with a closed-form log-barrier proximal update (Algorithm). SAQP is the inner QP solver of SmoothedTurboMPC, whose outer SQP loop solves the smoothed NLP. We stack the constraint matrices, $A:=\bigl[\begin{smallmatrix}C\\G\end{smallmatrix}\bigr]$, and introduce $z:=(z_{f},z_{g})$.

<!-- chunk {"id": "body-0023", "role": "body", "section": "III-B SAQP: Smoothed ADMM QP Solver", "weight": 1.0} -->

We use multipliers $y:=(y_{f},y_{g})$ and a block-diagonal ADMM penalty $\rho:=\operatorname{blkdiag}(\rho_{f}I_{m},\rho_{g}I_{p})$, with $\rho_{f},\rho_{g}>0$. Following the over-relaxed ADMM updates of, $\sigma>0$ regularizes the primal solve and $\alpha\in$ controls over-relaxation. We use the convergence check and adaptive $\rho$ update.

<!-- chunk {"id": "body-0024", "role": "body", "section": "III-B SAQP: Smoothed ADMM QP Solver", "weight": 1.0} -->

SAQP updates: SAQP modifies standard ADMM's slack update, replacing the projection with a closed-form update resulting from applying the proximal operator to the log-barrier term. One ADMM iteration is\(15b) solves the proximal problem componentwise: With $\nu=\bar{h}-z$, stationarity gives $\nu^{2}-r^{k+1}\nu-\Gamma=0$. Its positive root is

<!-- chunk {"id": "body-0025", "role": "body", "section": "Remark 1 (Per-iteration smoothed complementarity)", "weight": 1.0} -->

For $\Gamma>0$, $b_{\Gamma}(v)>0$ and $b_{\Gamma}^{\prime}(v)\in$, so the slack update is smooth and yields $\nu^{k+1}>0$. Together with the dual update, it gives Smoothed complementarity holds after every ADMM iteration within a SAQP solve for the split slack $\nu^{k+1}=\bar{h}-z_{g}^{k+1}$.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Remark 2 (Recovery of original NLP and QP)", "weight": 1.0} -->

As $\kappa\to 0^{+}$, smoothed complementarity recovers $\nu\circ y_{g}=0$, and any finite limit of smoothed KKT solutions satisfies the original NLP-KKT conditions. The smoothed subproblem recovers For fixed $\rho_{g}>0$, $b_{\Gamma}(v)\to\max(v,0)$, so the slack update recovers the standard ADMM projection.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Remark 3 (Two-sided constraints)", "weight": 1.0} -->

MPC constraints are often two-sided, $h_{l}(\theta)\leq g(x;\theta)\leq h_{u}(\theta)$, e.g., representing input and track bounds. Instead of stacking them as $\bigl[\begin{smallmatrix}G\\-G\end{smallmatrix}\bigr]$, which doubles the number of inequality rows, SmoothedTurboMPC applies the barrier $-\kappa\log\nu_{l}-\kappa\log\nu_{u}$ per row, with $\nu_{l}:=z_{g}-\bar{h}_{l}$ and $\nu_{u}:=\bar{h}_{u}-z_{g}$. The slack update then becomes the unique root of a strictly monotone scalar equation. We compute it elementwise with a fixed number of safeguarded Newton steps, warm-started from $b_{\Gamma}$, to machine precision (Appendix B). Remarks 1.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Remark 3 (Two-sided constraints)", "weight": 1.0} -->

‣ III-B SAQP: Smoothed ADMM QP Solver ‣ III SmoothedTurboMPC: Smoothed SQP–ADMM ‣ Efficient Learning of Differentiable MPC Policies on the GPUvia Smoothed ADMM and First-Order Reinforcement Learning")--2. ‣ III-B SAQP: Smoothed ADMM QP Solver ‣ III SmoothedTurboMPC: Smoothed SQP–ADMM ‣ Efficient Learning of Differentiable MPC Policies on the GPUvia Smoothed ADMM and First-Order Reinforcement Learning") hold per bound, and $\kappa\to 0^{+}$ recovers the box projection of.

<!-- chunk {"id": "body-0029", "role": "body", "section": "III-C Implicit Differentiation and GPU Computation", "weight": 1.0} -->

For the backward pass (Algorithm), we use the exact NLP Lagrangian Hessian $P=\mathcal{H}$ the KKT system of the smoothed subproblem: At SQP convergence, makes this residual equal to the smoothed NLP-KKT residual: Assume twice continuously differentiable problem data, linear independence constraint qualification (LICQ), and second-order sufficient conditions (SOSC) for the smoothed problem at this solution. Together with $\nu\circ y_{g}=\kappa\mathbf{1}$ and $\nu,y_{g}>0$, these conditions make the KKT Jacobian nonsingular. With the exact Hessian, the QP and NLP KKT linearizations coincide at convergence, yielding matching sensitivities of a locally $C^{1}$ solution map.

<!-- chunk {"id": "body-0030", "role": "body", "section": "III-C Implicit Differentiation and GPU Computation", "weight": 1.0} -->

We exploit stagewise sparsity and batch parallelism to compute both solver passes efficiently on GPUs.

<!-- chunk {"id": "body-0031", "role": "body", "section": "III-C Implicit Differentiation and GPU Computation", "weight": 1.0} -->

Forward pass. For fixed QP data and $\rho$, the stage-sparse matrix $S$ in (15a) is constant, enabling reuse of its factorization across iterations. The elementwise slack update preserves the per-iteration complexity of standard ADMM.

<!-- chunk {"id": "body-0032", "role": "body", "section": "III-C Implicit Differentiation and GPU Computation", "weight": 1.0} -->

Backward pass. Eliminating $\lambda_{g}=-D^{-1}G\lambda_{x}$, with $D:=\operatorname{diag}(\nu)$, from yields where $W^{-1}:=\operatorname{diag}(y_{g}/\nu)=\operatorname{diag}(\kappa/\nu^{2})$ provides continuously varying inequality weights. With $\bar{\lambda}_{g}:=W^{-1}G\lambda_{x}$, the parameter VJP is For cost-only parameters, the last two terms vanish.

<!-- chunk {"id": "body-0033", "role": "body", "section": "III-C Implicit Differentiation and GPU Computation", "weight": 1.0} -->

Both systems retain the MPC problem's stagewise sparsity. We refer readers to for numerical methods that exploit this structure. SmoothedTurboMPC reuses TurboMPC's structured GPU kernels and solves independent problems in parallel across the batch.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Efficient Reinforcement Learning with SmoothedTurboMPC", "weight": 1.0} -->

Next, we co-design the RL framework to enable efficient training of differentiable MPC policies.

<!-- chunk {"id": "body-0035", "role": "body", "section": "IV-A MPC Policies for Reinforcement Learning", "weight": 1.0} -->

Given environment state $s$, a neural network with weights $\phi$ predicts state-dependent MPC parameters $\theta(s)=\pi_{\phi}^{\theta}(s)$. For exploration, we use a Gaussian policy: where $\Sigma$ is the exploration covariance. RL optimizes $\phi$ to maximize $J(\phi)=\mathbb{E}_{\pi_{\phi}}[\sum_{t=0}^{\infty}\gamma^{t}r_{t}]$, with reward $r_{t}$ and discount $\gamma\in0,1)$. Differentiating the MPC solution map provides policy sensitivities to the learned parameters and initial state, enabling gradient propagation through both the parameter network and closed-loop rollouts.

<!-- chunk {"id": "body-0036", "role": "body", "section": "IV-B The Computational Cost of Learning MPC Policies", "weight": 1.0} -->

For an MPC policy, each action evaluation requires a forward optimization solve, while differentiating that action requires a backward pass. Consequently, reusing collected states after the policy changes requires additional MPC solves.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-B The Computational Cost of Learning MPC Policies", "weight": 1.0} -->

We compare three learning strategies: FORL, which differentiates a rollout for one policy update \[; PPO, which reuses on-policy data over multiple optimization epochs; and off-policy actor--critic methods, which repeatedly sample replayed states for critic and actor updates (e.g., TD3, SAC).

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-B The Computational Cost of Learning MPC Policies", "weight": 1.0} -->

We approximate the computation of one learning iteration: where $\mathcal{C}_{\mathrm{env}}$, $\mathcal{C}_{\mathrm{fwd}}$, and $\mathcal{C}_{\mathrm{bwd}}$ are the average costs of an environment step, MPC forward solve, and MPC backward pass. The subscripted $n$ terms count each operation.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-B The Computational Cost of Learning MPC Policies", "weight": 1.0} -->

Table 3 reports MPC solver-pass counts for the racing setup in Sec. V-B. FORL differentiates retained rollout solutions once per update; PPO repeats forward and backward passes over $E$ epochs, while TD3/SAC re-evaluates MPC for replayed critic targets and actor updates. Profiled PPO and TD3 updates take approximately $10\times$ and $27\times$ the wall-clock time of FORL, respectively (Fig. 3). The expensive repeated MPC solves imply that data reuse can reduce environment interactions while increasing training time. This reverses the usual balance for direct neural policies, where environment interaction often dominates computation.

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-C Computationally Efficient First-Order RL with MPC", "weight": 1.0} -->

These observations motivate our choice of FORL, instantiated as Short-Horizon Actor-Critic (SHAC). Its actor is the MPC policy, and its critic $V_{\psi}(s)$ learns the expected discounted return from state $s$ under that policy. The target critic $V_{\bar{\psi}}$ is a slowly updated copy of $V_{\psi}$, used to stabilize both policy updates and critic training. SHAC differentiates short-rollout rewards plus the target critic's estimate of the remaining return, avoiding full episode backpropagation. We get environment derivatives from a differentiable simulator and note that learned dynamics can provide surrogate gradients.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-C Computationally Efficient First-Order RL with MPC", "weight": 1.0} -->

Actor update. Each update collects a differentiable rollout of $T$ steps in $B$ parallel environments. For a rollout without resets, the actor maximizes We use reparameterized Gaussian actions and update $\phi$ once per rollout. Gradients flow through the environment, the MPC solution map, and the target critic's state input while its weights remain fixed. We retain the MPC solutions and associated backward-pass data during rollouts, allowing the actor update to compute implicit sensitivities without additional MPC forward solves. States are detached between rollouts.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-C Computationally Efficient First-Order RL with MPC", "weight": 1.0} -->

Critic update. Using the same rollout, we fit $V_{\psi}$ to TD($\lambda$) targets, with $\hat{V}_{T}=V_{\bar{\psi}}(s_{T})$: We bootstrap at rollout truncations, use zero continuation at true terminals, and update the target critic by exponential moving average (EMA). Critic fitting uses detached states and targets, and requires no additional MPC solves. Algorithm summarizes the pipeline.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-C Computationally Efficient First-Order RL with MPC", "weight": 1.0} -->

MPC + FORL (ours) N = BT transitions; profile uses B = 1, 024, T = 8, E = 10, M = 1, 024, n = 1/50, and d = 2. Here, M is the replay minibatch size, and the actor is updated every d critic updates. The conservative update-to-data ratio n understates the off-policy gap. TABLE I: Profiled MPC solver work per learning iteration. Fig. 3: Measured wall-clock breakdown of one learning update (mean over five trials). Lighter blocks denote backward passes. FORL update is magnified.

<!-- chunk {"id": "body-0044", "role": "body", "section": "IV-C Computationally Efficient First-Order RL with MPC", "weight": 1.0} -->

Fig. 4: Constrained linear-system comparison of SmoothedTurboMPC, acados, and mpc.pytorch: (a)–(c) forward-plus-backward time versus batch size B, horizon H, and state–control dimension nx + nu, respectively; (d) end-to-end SHAC throughput versus solver batch size M (B = 1024).

<!-- chunk {"id": "body-0045", "role": "body", "section": "Experiments", "weight": 1.0} -->

We perform a three part evaluation of our approach. First we demonstrate the scalability and throughput of our solver on benchmark tasks. Then, we demonstrate efficient learning of MPC policies on a simulated autonomous racing benchmark. Finally, to assess policy robustness, we train with domain randomization and deploy the policy on a Lexus LC500.

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-A Speed and Scalability", "weight": 1.0} -->

We evaluate on the constrained linear-system benchmark of TurboMPC using a single NVIDIA RTX 5090 GPU and an Intel Core Ultra 9 285K CPU. The nominal settings are state and control dimensions $(n_{x},n_{u})=$, MPC horizon $H=40$, rollout horizon $T=50$, control bound $u_{\max}=10$, and solver tolerance $10^{-3}$. The scaling tests use problem batch size $B=64$ unless varied, while training uses $B=1024$.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-A Speed and Scalability", "weight": 1.0} -->

1\) Solver scaling: Figure 4(a)--(c) compares SmoothedTurboMPC with acados on the CPU and mpc.pytorch on the GPU, measuring the combined time for a 50-step closed-loop rollout and differentiation of its cumulative reward. At problem batch size $B=1$, acados is $2.0\times$ faster than SmoothedTurboMPC. As the problem batch grows to $B=1024$ (Fig. 4(a)), SmoothedTurboMPC achieves speedups of $13.9\times$ over acados and $7.1\times$ over mpc.pytorch. Batched execution therefore benefits such parallel policy training workloads.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-A Speed and Scalability", "weight": 1.0} -->

The horizon sweep in Fig. 4(b) shows similar scaling benefits: at $H=320$, SmoothedTurboMPC achieves speedups of $9.3\times$ over acados and $57.8\times$ over mpc.pytorch. At the largest state--control dimension, $n_{x}+n_{u}=96$ (Fig. 4(c)), SmoothedTurboMPC is $8.1\times$ faster than acados, while mpc.pytorch runs out of GPU memory. We also observe that SmoothedTurboMPC matches TurboMPC's computational performance.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-A Speed and Scalability", "weight": 1.0} -->

2\) Training throughput: Figure 4(d) reports end-to-end throughput for SHAC training of the actor and critic neural networks at fixed problem batch size $B=1024$, varying the solver batch size $M\in\{16,32,64,128,256,512,1024\}$, the number of OCPs processed together. Our throughput increases with $M$, with the highest tested throughput at $M=1024$. The best tested solver batch sizes for acados and mpc.pytorch are $M=16$ and $M=1024$, respectively. Using the best batch size for each method, our pipeline achieves $3.5\times$ the throughput of acados and $4.4\times$ of mpc.pytorch. Thus our scaling advantage carries through to full learning updates.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-A Speed and Scalability", "weight": 1.0} -->

Efficient MPC policy learning depends on both solver speed and the number of solves required by the learning algorithm. Reusing data for additional policy updates can reduce sample requirements while increasing costly MPC solves. Our approach addresses both: SmoothedTurboMPC accelerates batched solves, while FORL limits repeated MPC evaluations during policy updates (Fig. 3).

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

Next, we consider the challenging problem of minimum-time racing of a vehicle with stiff nonlinear dynamics. The problem requires driving at the track bounds and actuator limits, with frequent changes in the active constraints that motivate using log-smoothed constraints. We train the policies in simulation using the same computer as Section V-A.

<!-- chunk {"id": "body-0052", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

1\) Racing setup: We first compare learning algorithms on a closed-oval trajectory-tracking task. The MPC problem is a single-track spatial-domain OCP \[12, Section V\]. The state $x=(r,v,\beta,\omega_{r},e,\Delta\phi,t)$ comprises yaw rate, speed, sideslip, rear-wheel speed, lateral deviation, relative heading, and elapsed time. The control input $u=(\delta,\tau_{r},\tau_{f})$ comprises steering angle, signed rear drive/brake torque, and front braking torque. We use a quadratic running cost where $(Q_{\theta},R_{\theta},W)$ are diagonal matrices. The terminal cost is $\ell_{H}(x_{H})=\|x_{H}-x_{H,\textrm{ref}}\|_{Q^{H}_{\theta}}^{2}+w_{t}t_{H}$.

<!-- chunk {"id": "body-0053", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

The weights $(W,w_{t})$ are fixed and $(Q_{\theta},R_{\theta},Q^{H}_{\theta})$ are output by a neural network.

<!-- chunk {"id": "body-0054", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

To limit model mismatch when comparing learning algorithms, we use a simulator that omits load transfer and shares the MPC's nominal vehicle parameters, with tire-friction coefficients $\mu_{f}=1.02$ (front) and $\mu_{r}=1.08$ (rear). The simulator uses fixed-step Tsit5 integration in Diffrax, whereas the MPC uses implicit trapezoidal integration.

<!-- chunk {"id": "body-0055", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

The reward penalizes weighted squared tracking errors in $(r,v,\beta,\omega_{r},e,\Delta\phi)$, with soft penalties for low speed, track departure, and spinout, plus a penalty for early termination. We sample initial reference states uniformly along the track and add small perturbations. Episodes last up to $1{,}000$ control steps ($20$ s) and terminate early if $v<9.5$ m/s, $|\Delta\phi|>60^{\circ}$, the vehicle remains off track for more than five simulation steps, or a transition becomes nonfinite.

<!-- chunk {"id": "body-0056", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

Fig. 5: Top: normalized return versus environment transitions (mean and 95% confidence interval across five seeds). Bottom: per-step absolute lateral and speed tracking errors, |Δe| = |e − eref| and |Δv| = |v − vref|. Diamonds indicate means and horizontal bars indicate quartiles.

<!-- chunk {"id": "body-0057", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

2\) Policies and training: The MPC policy uses a $44$-dimensional observation of scaled vehicle states, lap-position encoding, a curvature preview covering $96$ m ahead along the track, and last applied controls. Its cost network uses two fully connected hidden layers of 256 units with ReLU activations and a 17-dimensional linear output layer (81,681 parameters). We apply a sigmoid to the network's raw output logits and use the resulting values to interpolate between lower and upper bounds $\theta_{\min}$ and $\theta_{\max}$, ensuring $Q_{\theta},Q_{\theta}^{H}\succeq 0$ and $R_{\theta}\succ 0$. The network's high-dimensional parameter space would make applying Bayesian optimization techniques challenging, motivating the use of RL and differentiable MPC.

<!-- chunk {"id": "body-0058", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

For a fair comparison, direct neural policy baselines add bounded steering and drive/brake torque corrections to fixed PD lateral and PID longitudinal control, so both policy classes improve an existing tracking controller. We compare five methods to assess the benefits of our approach: MPC SHAC (ours) trains the neural MPC cost map with Alg..

<!-- chunk {"id": "body-0059", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

MPC PPO (algorithm ablation) replaces SHAC with PPO, using the same neural cost map and MPC solver.

<!-- chunk {"id": "body-0060", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

Direct SHAC (policy ablation) trains the direct neural policy with SHAC (Alg. ), replacing the MPC policy.

<!-- chunk {"id": "body-0061", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

Direct PPO (baseline) trains the direct neural policy with PPO.

<!-- chunk {"id": "body-0062", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

MPC Nominal (baseline) uses the same MPC solver with manually-tuned fixed weights as a cost adaptation baseline.

<!-- chunk {"id": "body-0063", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

We adapt the PPO implementation from CleanRL. Update horizons are $32$ control steps for SHAC and $128$ for PPO. We select each method's learning rate by grid search.

<!-- chunk {"id": "body-0064", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

3\) Training efficiency: With the same neural cost map and MPC solver, MPC SHAC completes training in 7 min using 3.3 million transitions, showing the efficiency and scalability of the GPU-accelerated solver. In contrast, MPC PPO takes 5.35 h to train using 13 million transitions. MPC SHAC is thus approximately 46$\times$ faster and uses 4$\times$ fewer samples. Direct SHAC and Direct PPO each also use 13 million transitions and take 5.7 min and 2.7 min, respectively. Training times are averaged across five seeds and exclude evaluation. These results show that combining fast MPC solves with FORL updates that limit repeated solves (Fig. 3) brings total MPC training time to the same order of magnitude as direct neural policy training, giving significant speedups over MPC PPO.

<!-- chunk {"id": "body-0065", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

4\) Final policy performance: MPC SHAC achieves a final normalized return of $\approx$ 0.98, versus $0.79$ for MPC PPO and $0.72$ for both direct policies (Fig. 5). The scale assigns zero to the worst observed return and one to zero tracking error. MPC SHAC also achieves the lowest mean and upper-quartile absolute lateral and speed tracking errors, outperforming both the learned baselines and MPC with manually-tuned fixed weights. Thus, MPC structure improves performance over direct policies, while learned costs improve tracking over MPC with manually-tuned fixed weights.

<!-- chunk {"id": "body-0066", "role": "body", "section": "V-B Efficient RL of MPC Policies", "weight": 1.0} -->

5\) Insights on enabling stable training of MPC policies: We observed that backpropagation through long rollouts, as in DiffMPC, did not lead to stable training for this racing task. Instead, SHAC learns successfully with short rollout backpropagation (Fig. 5), as shorter gradient chains limit instability, while a terminal critic accounts for rewards beyond the rollout. Using SHAC could also improve policy performance for TurboMPC. However, as TurboMPC does not include complementarity smoothing, and batched rollouts, different environments and time steps sit on different active sets, the underlying hard NLP's sensitivities will jump whenever a constraint enters or leaves the active set (Fig. 2). This will result in noisy aggregated policy gradients, which can negatively impact training stability, reinforcing the benefits of SmoothedTurboMPC's Log-barrier smoothing.

<!-- chunk {"id": "body-0067", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

Fig. 6: Real-world racing results. Top: one trial per controller per scenario, with puddles shaded blue and nominal trajectory endpoints marked by red crosses. Bottom: state and control traces for all trials.

<!-- chunk {"id": "body-0068", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

1\) Training for robust deployment: We use domain randomization to improve policy robustness to unmodeled conditions and model mismatch for real-world deployment. Unlike learning from open-loop MPC prediction losses, RL with domain randomization directly optimizes closed-loop return. In particular, we train with randomized dry friction and localized puddles while retaining nominal MPC dynamics. We model load transfer $\Delta F_{z}$ in both the simulator and MPC and train with a $10\%$ faster reference, $128$-step SHAC rollouts, and $30$ s episodes. The neural network also outputs linear state cost coefficients $q_{\theta}$ and $q_{\theta}^{H}$, parameterized as $q=-2Q\,\delta x_{\mathrm{ref}}$, using interpretable bounded target offsets to reduce sensitivity differences between quadratic and linear terms. Also, we add path progress to the reward to promote faster racing, and the stall threshold is set to $v<5$ m/s.

<!-- chunk {"id": "body-0069", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

Here $d_{s},d_{e}$ are longitudinal and lateral offsets from the puddle center, with standard deviations $\sigma_{s}\sim U$ m and $\sigma_{e}=4$ m. Neither the actor nor MPC observes these randomized parameters.

<!-- chunk {"id": "body-0070", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

2\) Real-world deployment: We evaluate the method on a 2019 Lexus LC 500 on an oval course. Its onboard computer uses an NVIDIA RTX 4070 Ti Super GPU and an Intel Xeon E-2278GE CPU. State estimates come from a GPS system. We compare MPC nominal (manually-tuned fixed weights) against MPC SHAC with puddles at corner entry or exit, using two trials per controller per scenario.

<!-- chunk {"id": "body-0071", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

As shown in Figure 6, *MPC SHAC completes all four trials*, whereas *the nominal MPC spins out in all four trials* due to model mismatch from the water puddles, demonstrating robustness improvements from RL training with domain randomization. Across the four trials, max sideslip range is $3.5^{\circ}$--$4.2^{\circ}$ for MPC SHAC versus $35^{\circ}$--$169^{\circ}$ for MPC nominal; max absolute yaw rates are $0.77$--$0.85$ versus $1.59$--$1.74$ rad/s, respectively.

<!-- chunk {"id": "body-0072", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

Results show that MPC SHAC brakes earlier on the corner approach, produces smoother torques and steering inputs, and is able to maintain low sideslip throughout. On the initial puddle-free $38$ m approach segment, the learned MPC is as fast as the nominal MPC. Over the $100\,\textrm{m}$ puddle-corner segment, MPC SHAC completes all passes in $6\,\textrm{s}$ with sideslip always below $3.2^{\circ}$, while nominal MPC's completed passes have a mean peak absolute sideslip of $29.3^{\circ}$ and take $8\,\textrm{s}$ on average, demonstrating that RL training of MPC policies enables both faster and more robust racing performance.

<!-- chunk {"id": "body-0073", "role": "body", "section": "V-C Robustness and Real-World Deployment", "weight": 1.0} -->

Comparing the learned cost map with the nominal MPC weights shows that the learned reference yaw-rate and sideslip $(r,\beta)$ tracking weights are about $100\times$ larger on average than the nominal ones. As a result, the learned MPC operates in a desired stable, low $(r,\beta)$ regime, so the policy avoids sliding and spinning out over puddles. Simultaneously, the learned reference speed profile is about $2\,\textrm{m/s}$ faster on average, showing that RL training optimizes for both faster racing performance and robustness through domain randomization.

<!-- chunk {"id": "body-0074", "role": "body", "section": "Conclusion and Future Work", "weight": 1.5} -->

We presented SmoothedTurboMPC, a smoothed SQP--ADMM solver and FORL pipeline for efficient learning of MPC policies on GPUs. Simulation and hardware experiments demonstrate higher training throughput and improved racing performance under model mismatch. In future work we are interested in expanding our evaluation to learn cost and dynamics parameters simultaneously. This raises an open question: how do we balance MPC planning performance with the physical fidelity of the learned model? Future work also envisions extending the approach to incorporate contact.
