<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Autonomous driving requires policies that can handle different road layouts, traffic conditions, and the behavior of surrounding vehicles. However, training across these diverse scenarios in an advanced simulator can be computationally expensive. In this work, we investigate whether the policy structure can compensate for simplified training environments and support transfer to more complex driving conditions. We propose a structured, continuous-action driving policy modeled as a learned trajectory optimizer. Specifically, we develop a learned variant of the cross-entropy method (LCEM), trained exclusively in a lightweight simulator containing only straight roads using a combination of Imitation and Reinforcement Learning. Operating on privileged information - specifically instantaneous actor positions, velocities, and lane boundaries - the policy transfers directly to CARLA without fine-tuning. On the standard Longest6 v2 benchmark, the transferred policy achieves a driving score of 61 and 91\% route completion, with results comparable to other evaluated baselines and higher scores than Think2Drive and Roach on both metrics. Moreover, in custom scenarios involving slow-moving traffic and static parked vehicles, our approach substantially outperforms all evaluated baselines. We also discuss several factors that help or prevent the successful transfer from simple training environments to more complex CARLA scenarios.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Specifically, we show that route reference waypoints play a key role - preprocessing the agent's reference lines on Longest6 v2 improves the driving score to 68 and route completion to 98\%, leaving a five-point driving score gap to PDM-Lite and CaRL.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Autonomous driving policies need to adapt to different road layouts and traffic situations, while following their intended route. This requires adjusting driving speed to match other vehicles, overtaking slower vehicles, and rounding to avoid collisions with stationary vehicles. To learn to handle these situations, a driving policy must be exposed to a variety of scenarios during training. High-fidelity simulators such as CARLA allow the creation of driving scenarios in a controlled environment with different road layouts, traffic participants, and environmental conditions. However, collecting large amounts of driving experience in high-fidelity simulators is computationally costly, especially when policies must interact with the environment multiple times during training.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Different approaches have shown that strong driving performance can be achieved using supervised learning approaches and representations. For example, PlanT combines imitation learning and efficient object-level representations, whereas CaRL investigates scaling up reinforcement learning with privileged information and simple reward functions. However, these were trained either directly in CARLA or using CARLA-collected data, where they saw different road layouts and traffic-scenario combinations similar to their evaluation cases.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

In contrast, some previous studies have also shown that driving policies can learn useful behaviors in one simulator and transfer them to another. Most of them rely on training environments that cover a wide range of driving scenarios, often close to those found in the more complex simulators used for evaluation. For example, GIGAFLOW trains policies through large-scale multi-agent self-play and transfers them directly to CARLA, nuPlan, and Waymax without further training. The key idea is to expose the policy to different combinations of road layouts and traffic scenarios using a fast, computationally efficient simulator. Other studies have explored using lightweight simulators to reduce training costs. In particular, the approach in first trains a reinforcement learning policy in their simplified environment, SUMO, before transferring it to CARLA for further training under more realistic driving conditions. While this reduces the amount of training needed in CARLA, the policy still requires additional training to adapt better to the new environment.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

This leads to the main research question of this work: Can policy structure compensate for a simplified training environment in autonomous driving? We hypothesize that incorporating a planning process into the policy can reduce how much it needs to learn from either collected data or trial and error in the simulator. If the hypothesis holds, a policy trained on simple road layouts may still handle more complex roads and traffic situations, or at least perform close to policies trained using more advanced simulators.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

To investigate this, we develop a continuous-action driving policy based on latent-space cross-entropy optimization. Rather than learning the entire planning process, we keep the search procedure fixed and learn the components that guide it, including the latent representation, the plan generator, and the context-dependent cost weights and parameters. We train these components end-to-end using a combination of imitation learning (IL) and reinforcement learning (RL).

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

We study how well this policy transfers from a lightweight simulator containing only straight roads to CARLA---that is, all data for IL training and interactions for RL fine-tuning are collected exclusively in the lightweight simulator. The training road layout contains no curves, junctions, or other complex geometry, and surrounding traffic is governed by a simple rule-based controller. However, rather than moving only in straight lines, environment vehicles also cross the road at various angles and merge into the straight road. The policy takes privileged scene information as input, including the current positions, headings, and velocities of nearby vehicles, as well as lane boundaries. Once trained, the policy is evaluated directly in CARLA without any additional fine-tuning. To handle curved roads during CARLA evaluations, we apply Frenet-frame transformations to align the planned driving trajectories on straight roads with the actual road curvature. We subsequently use the differential flatness property of the kinematic bicycle model to obtain the CARLA-aligned control sequence from the transferred state trajectory.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

In summary, our main contributions are: A learned latent-space trajectory optimizer. We develop a continuous-action driving policy based on latent-space cross-entropy optimization with learned latent representations, plan generation, and context-dependent cost weights and parameters.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

An IL--RL training framework using simplified simulation. A training pipeline that uses IL to train base networks, followed by learning policy residuals via RL fine-tuning---all in a simplified, highly GPU-parallelizable simulator.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

Direct transfer to CARLA and analysis of generalization. We evaluate the policy in CARLA without additional in-simulator fine-tuning. On the standard Longest6 v2 benchmark, it achieves a driving score of 61 and 91% route completion. Its driving score is close to that of PlanT, and its route completion is higher than that of CaRL. LCEM outperforms Think2Drive and Roach on both metrics. Moreover, we outperform all evaluated baselines across two custom benchmarks designed to explicitly test the policy's capability to generate complex overtaking and lane-change maneuvers.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

We further analyze the factors that assist or hinder successful transfer from simplified environments to CARLA. For example, we show that preprocessing the agent's reference lines on Longest6 v2 raises the driving score to 68 and route completion to 98%, leaving a five-point driving-score gap to PDM-Lite and CaRL in Table V.

<!-- chunk {"id": "body-0014", "role": "body", "section": "II-A Structured Policies and Learned Trajectory Optimization", "weight": 1.0} -->

Optimization-based policies incorporate an explicit planning computation into the learned decision process. Differentiable MPC learns controller costs and dynamics through a differentiable optimization layer. Amos and Yarats extend this principle to sampling-based optimization through the differentiable cross-entropy method (DCEM). Their approach learns a low-dimensional action-sequence decoder and supports policy-gradient updates to the decoder and reward model through the embedded optimizer. In autonomous driving, DIPP jointly trains motion prediction and planning through a differentiable nonlinear optimizer, including learnable planning-cost weights, using human driving demonstrations. Differentiable optimization-based driving policies have also been combined with generative models for autonomous driving,.

<!-- chunk {"id": "body-0015", "role": "body", "section": "II-A Structured Policies and Learned Trajectory Optimization", "weight": 1.0} -->

A learned sampling-based optimizer can also be used as a structured navigation policy. For example, Sacks and Boots learn a normalizing-flow distribution and a warm-start model, carrying out sampling-distribution updates in latent space while optimizing prescribed task costs. FlowPlan learns a scene-conditioned sampling distribution over a latent space of driving trajectories. Its trajectory autoencoder is pretrained on human demonstrations and held fixed during sampling-model training, while a prescribed planning objective provides the training signal. FlowPlan also examines CEM refinement of the generated candidates. These methods establish the relevance of learned trajectory representations and sampling distributions to planning.

<!-- chunk {"id": "body-0016", "role": "body", "section": "II-A Structured Policies and Learned Trajectory Optimization", "weight": 1.0} -->

Our work builds upon differentiable CEM and uses soft cost weights to refit the latent sampling distribution. Our driving policy combines learned latent representations, candidate generation, and context-dependent cost weights and parameters within a fixed CEM search, using IL and RL in a simplified driving simulator.

<!-- chunk {"id": "body-0017", "role": "body", "section": "II-B IL and RL for Autonomous Driving", "weight": 1.0} -->

We focus on approaches that use privileged information such as lane boundaries, route information, and the current state of neighboring agents. PlanT uses a transformer to predict waypoints from object-level inputs, trained with a privileged rule-based expert in CARLA. CaRL learns privileged policies using PPO, with a reward centered on route completion, collecting training experience in CARLA. Think2Drive learns a latent world model from CARLA experience, and trains its driving policy on imagined rollouts. Roach learns a privileged RL coach that is then used to train a camera-based imitation policy. GRI learns from a combination of demonstration transitions and online exploration in a shared replay buffer, assigning demonstrations a high reward, and using an off-policy RL objective to process both types of experience. The CARLA autopilot generates the driving demonstrations for GRI. Lu et al. combine behavioral cloning with soft actor-critic, using human driving demonstrations and simple safety rewards to improve robustness in challenging driving scenarios.

<!-- chunk {"id": "body-0018", "role": "body", "section": "II-B IL and RL for Autonomous Driving", "weight": 1.0} -->

We extend hybrid IL--RL training to the internal components of a structured trajectory optimizer. Our approach treats the RL part as learning a residual correction over the IL policy, providing a natural way to fuse both learning mechanisms. Moreover, while the above-cited works train directly in the deployment environment, we generate all demonstrations and RL experience in a lightweight simulator that can be massively parallelized across GPUs to enable scalable RL. Finally, our demonstrations come from a simple rule-based approach, and thus our training pipeline does not use any real-world driving logs. We evaluate the resulting policy directly in CARLA without fine-tuning, enabling us to investigate whether simplified simulation and supervision are sufficient for policy transfer.

<!-- chunk {"id": "body-0019", "role": "body", "section": "II-C Cross-Simulator Transfer for Autonomous Driving", "weight": 1.0} -->

Cross-simulator transfer explores whether driving skills learned in a simple, fast simulator remain effective when deployed in a more realistic one. For example, Gutiérrez-Moreno et al. first train a reinforcement learning policy in the lightweight SUMO traffic simulator before transferring it to CARLA for additional training under more realistic conditions. While this two-stage approach reduces the time spent training in CARLA, the policy still requires fine-tuning to adapt to the new environment. In contrast, our work investigates whether a structured policy trained entirely on straight roads in a lightweight simulator can transfer directly to CARLA without any fine-tuning.

<!-- chunk {"id": "body-0020", "role": "body", "section": "II-C Cross-Simulator Transfer for Autonomous Driving", "weight": 1.0} -->

At a much larger scale, GIGAFLOW trains policies through multi-agent self-play in a fast simulator and transfers them directly to CARLA, nuPlan, and Waymax. Crucially, however, GIGAFLOW's training simulator still replicates complex urban road networks, including 128 map variants derived from eight CARLA towns. Operating with discrete low-level jerk actions and evaluated on the original Longest6 benchmark, GIGAFLOW demonstrates that direct transfer is possible when the fast training simulator preserves rich road geometries and diverse traffic interactions.

<!-- chunk {"id": "body-0021", "role": "body", "section": "II-C Cross-Simulator Transfer for Autonomous Driving", "weight": 1.0} -->

Even when training and testing within CARLA itself, policies can struggle to generalize to minor changes in the driving scene. For instance, PlanT 2.0 shows that learned policies often overfit to rigid expert demonstrations and struggle when obstacle diversity is limited. These findings suggest that road geometry and traffic interactions play distinct roles during training---raising the question of whether we can separate the two, exposing the policy to diverse vehicle interactions while keeping the road layout simple.

<!-- chunk {"id": "body-0022", "role": "body", "section": "II-C Cross-Simulator Transfer for Autonomous Driving", "weight": 1.0} -->

Our work explores this exact question by training a continuous-action, structured driving policy exclusively on straight roads. Unlike GIGAFLOW, which relies on diverse urban maps during training, we strip away complex road geometry and rely on a learned trajectory optimizer to handle curves and intersections at test time. Moreover, our driving policy produces continuous action commands in contrast to the discrete action choices produced by GIGAFLOW. Finally, rather than evaluating only on short, isolated maneuvers, we test our policy on sustained, long-horizon urban driving via the standard Longest6 v2 benchmark without fine-tuning on CARLA. Finally, by evaluating on custom scenarios with slow-moving traffic and parked vehicles, we highlight both the capabilities that transfer seamlessly from simple environments and the conditions that limit generalization.

<!-- chunk {"id": "body-0023", "role": "body", "section": "II-C Cross-Simulator Transfer for Autonomous Driving", "weight": 1.0} -->

Fig. 2: Latent-space CEM for one planning decision. The context encoder and cost map run once. Candidate rollout costs guide the Gaussian update at each iteration. The same generator produces candidate controls during the search and maps the final latent mean to the output plan. Teal boxes denote learned maps and orange boxes denote sampling and distribution updates.

<!-- chunk {"id": "body-0024", "role": "body", "section": "II-C Cross-Simulator Transfer for Autonomous Driving", "weight": 1.0} -->

Fig. 3: Network components of the planning policy. The upper branch generates control sequences from latent samples, and the lower branch computes the weights and parameters used to score them. Both branches use the scene context. Teal networks are trained with IL and frozen during RL. Purple residual networks are trained with RL.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Symbols and Notations", "weight": 1.0} -->

Scalars are written in italics, vectors in bold lowercase, and matrices in bold uppercase letters. The cost vector $\mathbf{C}$ is an exception. Learned and fixed maps are written in upper-case italic letters, with a subscript for their trainable parameters (e.g., $E_{\eta}$). Subscript $k$ indexes time steps along the planning horizon, and superscript $(j)$ indexes CEM iterations.

<!-- chunk {"id": "body-0026", "role": "body", "section": "III-A Structured Planning Policy", "weight": 1.0} -->

Our closed-loop driving policy involves solving the following trajectory optimization problem in a receding-horizon manner: where the observation $\mathcal{O}$ contains the ego state, road boundaries, and nearby actor states. The state at time step $k$ is $\mathbf{x}_{k}=(x_{k},y_{k},\psi_{k},v_{k})^{\top}$, which consists of the longitudinal and lateral positions, heading, and forward speed, respectively. The control input at time step $k$ is $\mathbf{u}_{k}=(a_{k},\delta_{k})^{\top}$, consisting of the acceleration and steering commands.

<!-- chunk {"id": "body-0027", "role": "body", "section": "III-A Structured Planning Policy", "weight": 1.0} -->

We stack $\mathbf{x}_{1},\ldots,\mathbf{x}_{H}$ and $\mathbf{u}_{0},\ldots,\mathbf{u}_{H-1}$ into $\mathbf{x}\in\mathbb{R}^{4H}$ and $\mathbf{u}\in\mathbb{R}^{2H}$, respectively. The planning objective (1a) is a weighted sum of individual cost terms, stacked in $\mathbf{C}$ (with weights $\mathbf{w}$), including penalties on road-boundary violation, predicted obstacle overlap, control magnitude, control variation, target-speed error, corridor-center error, and speed-limit violation, as well as a term that encourages route progress. The vector $\boldsymbol{\theta}$ defines the obstacle margin, lane margin, barrier softness, and target speed, which parameterize several of these cost terms. We use a standard bicycle kinematics model to define $\mathbf{f}$.

<!-- chunk {"id": "body-0028", "role": "body", "section": "III-A Structured Planning Policy", "weight": 1.0} -->

The interval in (1b) is componentwise, with effective bound $\mathbf{b}=\mathbf{b}^{\mathrm{dec}}+s_{u}\mathbf{b}^{\mathrm{res}}$. Here $\mathbf{b}^{\mathrm{dec}}$ and $\mathbf{b}^{\mathrm{res}}$ are the componentwise magnitude limits of the nominal decoder output and the unscaled control residual, respectively.

<!-- chunk {"id": "body-0029", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

To solve (1a)-(1b), we use a differentiable variant of the cross-entropy method equipped with several learnable modules which are trained using a combination of IL and RL. We explain the training process in later sections, but here we describe the solution process assuming the following learned models are in place.

<!-- chunk {"id": "body-0030", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

A cost parameter map that produces the cost weights and parameters: $(\mathbf{w},\boldsymbol{\theta})=A_{\rho}(\mathcal{O},\mathbf{c})$. The $A_{\rho}$ is again divided into a nominal cost model $C_{\beta}$ and a residual block $\mathcal{R}_{\mathrm{cost},\boldsymbol{\phi}_{c}}$, so $\rho=(\beta,\boldsymbol{\phi}_{c})$.

<!-- chunk {"id": "body-0031", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Input: 𝒪, xinit, uprev; learned maps Eη, Gγ, Aρ; solver settings Output: Planned control sequence $\widehat{\mathbf{u}}$ 14 $\widehat{\mathbf{u}}\leftarrow G_{\gamma}(\boldsymbol{\mu}^{(K)},\mathcal{O},\mathbf{c})$; 15 return $\widehat{\mathbf{u}}$; Algorithm 1 Learned latent-space CEM planning Fig. 2 and Alg. 1 show the computation at one planning cycle. The CEM solver receives the current observation, the initial ego state, and the previous control input. It performs $K$ search iterations with $N$ candidate plans per iteration.

<!-- chunk {"id": "body-0032", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Context and cost parameters (lines 1--2). We first obtain the context vector $\mathbf{c}$ by calling the encoder $E_{\eta}$ on the scene observation and the control input computed at the previous planning cycle: $(\mathcal{O},\mathbf{u}_{\mathrm{prev}})$. Subsequently, the cost parameter map $A_{\rho}$ produces the cost weights and parameters through the following computations (lower branch of Fig. 3): The fixed map $\operatorname{CostAdj}$ uses the residuals $(\mathbf{r}_{w},\mathbf{r}_{\theta})$ to adjust the nominal outputs $(\mathbf{w}^{0},\boldsymbol{\theta}^{0})$ and obtain the cost weights and parameters $(\mathbf{w},\boldsymbol{\theta})$. It has no trainable parameters and keeps the adjusted cost parameters within their valid bounds.

<!-- chunk {"id": "body-0033", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

These outputs are computed once per planning decision and used to score all candidate plans.

<!-- chunk {"id": "body-0034", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Initial distribution and search loop (lines 3--5). At iteration $j$, we define the following sampling distribution where $\boldsymbol{\mu}^{(j)}$ and $\boldsymbol{\sigma}^{(j)}$ contain the latent mean and standard deviations. The operator $\odot$ denotes elementwise multiplication, and superscript $\odot 2$ denotes elementwise squaring. Line 3 sets $\boldsymbol{\mu}^{}=\mathbf{0}$ and $\boldsymbol{\sigma}^{}=\sigma_{\mathrm{init}}\mathbf{1}$, with $\sigma_{\mathrm{init}}>0$. Thus, each latent coordinate has the same initial spread. The previous control input affects the search through $\mathbf{c}$. Lines 4--5 start the search loop and the candidate loop.

<!-- chunk {"id": "body-0035", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Latent sampling and plan generation (lines 6--7). We draw latent vector samples as follows.

<!-- chunk {"id": "body-0036", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Each latent vector sample is mapped by the *Generate plans* block (Figs. 2 and 3) to a full control sequence through the following computations, where $s_{u}$ is a constant scaling factor.

<!-- chunk {"id": "body-0037", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Dynamics rollout and cost evaluation (lines 8--10). The *Roll out dynamics* block computes $\mathbf{x}_{i}=F(\mathbf{x}_{\mathrm{init}},\mathbf{u}_{i})$. The operation $F$ applies the model $\mathbf{f}$ repeatedly over the horizon: | | $\displaystyle\mathbf{x}_{0,i}$ | $\displaystyle=\mathbf{x}_{\mathrm{init}},$ | | \(7\) | | | $\displaystyle\mathbf{x}_{k+1,i}$ | $\displaystyle=\mathbf{f}(\mathbf{x}_{k,i},\mathbf{u}_{k,i}),\quad k=0,\ldots,H-1.$ | | | All candidate rollouts start from the same ego state. The *Score plans* block then evaluates each state and control sequence using (1a).

<!-- chunk {"id": "body-0038", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

This gives the scalar cost $J_{i}$ in line 9. The candidate loop ends after all $N$ plans have been scored.

<!-- chunk {"id": "body-0039", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Soft cost weights (line 11). At iteration $j$, the solver converts the costs into normalized weights: Lower-cost control sequence candidates receive larger weights. The temperature $\tau_{j}$ controls how strongly the update favors these candidates. For $K>1$, we use $\tau_{j}=\tau_{\mathrm{init}}(\tau_{\mathrm{final}}/\tau_{\mathrm{init}})^{j/(K-1)}$ for $j=0,\ldots,K-1$, with endpoints 10 and 1. For $K=1$, we use $\tau_{\mathrm{final}}$. The weights sum to one. This soft weighting avoids the discrete elite-selection step typically associated with CEM and is crucial for the end-to-end learning described later.

<!-- chunk {"id": "body-0040", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Gaussian update (lines 12--13). The *Update Gaussian* block fits the next distribution to the weighted latent samples: The exponent $\odot 1/2$ denotes the elementwise square root. The variance calculation uses the updated mean $\boldsymbol{\mu}^{(j+1)}$. The latent vectors at the next iteration are sampled from this updated Gaussian.

<!-- chunk {"id": "body-0041", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

Final plan and execution (lines 14--15). After $K$ iterations, we apply the same plan generator as in to the final latent mean, including both the latent and control residuals.

<!-- chunk {"id": "body-0042", "role": "body", "section": "III-B Latent-Space CEM Solver", "weight": 1.0} -->

The algorithm returns this control sequence. The policy applies the average of the first few control inputs and repeats the procedure at the next planning decision with an updated observation.

<!-- chunk {"id": "body-0043", "role": "body", "section": "III-C Two-Stage Imitation Learning", "weight": 1.0} -->

We use IL to learn the context encoder $E_{\eta}$, trajectory decoder $D_{\omega}$, and the nominal cost model $C_{\beta}$. We assume access to an expert dataset $\mathcal{D}$, wherein each sample contains the current observation $\mathcal{O}$, the initial ego state $\mathbf{x}_{\mathrm{init}}$, the previous control input $\mathbf{u}_{\mathrm{prev}}$, and the expert state and control sequences $(\mathbf{x}^{\star},\mathbf{u}^{\star})$.

<!-- chunk {"id": "body-0044", "role": "body", "section": "III-C Two-Stage Imitation Learning", "weight": 1.0} -->

We adopt a two-stage process, as shown in Fig. 4. The first stage learns the context encoder $E_{\eta}$ and decoder $D_{\omega}$ through a conditional variational autoencoder (CVAE). The second stage fixes these networks and learns the nominal cost model $C_{\beta}$ through the unrolled CEM solver. We describe both steps below.

<!-- chunk {"id": "body-0045", "role": "body", "section": "III-C Two-Stage Imitation Learning", "weight": 1.0} -->

Fig. 4: Two-stage imitation learning. (a) The CVAE learns to reconstruct expert controls and trajectories. (b) The cost model learns through unrolled CEM with the encoder and decoder frozen. The Stage 2 loss matches the final plan to the expert demonstration and applies lane and collision penalties to the final trajectory.

<!-- chunk {"id": "body-0046", "role": "body", "section": "III-C1 Stage 1: CVAE Representation Learning", "weight": 1.0} -->

In the first stage, we use a CVAE to embed expert control sequences into a smooth latent space. Given the current observation and previous control input, the context encoder extracts a conditioning vector $\mathbf{c}=E_{\eta}(\mathcal{O},\mathbf{u}_{\mathrm{prev}})$.

<!-- chunk {"id": "body-0047", "role": "body", "section": "III-C1 Stage 1: CVAE Representation Learning", "weight": 1.0} -->

$\displaystyle=\mathcal{N}\!\left(\mathbf{m},\operatorname{diag}(\mathbf{s}^{\odot 2})\right),$ | | | The posterior encoder uses five features per expert state, comprising two scaled ego-relative position coordinates, the sine and cosine of heading, and scaled speed.

<!-- chunk {"id": "body-0048", "role": "body", "section": "III-C1 Stage 1: CVAE Representation Learning", "weight": 1.0} -->

Here $\mathbf{m}$ and $\mathbf{s}$ denote the posterior mean and positive standard deviations.

<!-- chunk {"id": "body-0049", "role": "body", "section": "III-C1 Stage 1: CVAE Representation Learning", "weight": 1.0} -->

Using the reparameterization trick, we sample a latent vector from the posterior, decode it into a control sequence, and roll it out through the planner's dynamics model $F$: | | $\displaystyle\boldsymbol{\epsilon}$ | $\displaystyle\sim\mathcal{N}(\mathbf{0},\mathbf{I}),$ | | \(12\) | | | $\displaystyle\mathbf{z}$ | $\displaystyle=\mathbf{m}+\mathbf{s}\odot\boldsymbol{\epsilon},$ | | | | | $\displaystyle\mathbf{u}$ | $\displaystyle=D_{\omega}(\mathbf{z},\mathbf{c}),$ | | | | | $\displaystyle\mathbf{x}$ | $\displaystyle=F(\mathbf{x}_{\mathrm{init}},\mathbf{u}).$

<!-- chunk {"id": "body-0050", "role": "body", "section": "III-C1 Stage 1: CVAE Representation Learning", "weight": 1.0} -->

$\mathbf{W}_{u},\mathbf{W}_{x}$ are fixed, nonnegative diagonal matrices that balance the relative scales and weights of each error term.

<!-- chunk {"id": "body-0051", "role": "body", "section": "III-C2 Stage 2: Cost Learning Through CEM", "weight": 1.0} -->

In the second stage, we freeze the encoder and decoder parameters ($\eta$ and $\omega$) and train only the nominal cost parameters $\beta$ through the CEM pipeline shown in Fig. 4(b). Given an observation, the frozen context encoder produces $\mathbf{c}$, from which the cost model predicts $(\mathbf{w}^{0},\boldsymbol{\theta}^{0})=C_{\beta}(\mathbf{c})$. These cost parameters are held fixed across all iterations of a single planning decision.

<!-- chunk {"id": "body-0052", "role": "body", "section": "III-C2 Stage 2: Cost Learning Through CEM", "weight": 1.0} -->

To evaluate the predicted cost, we unroll the $K$ CEM iterations in Alg. 1. At each iteration, latent samples are drawn from the current Gaussian distribution, decoded via $D_{\omega}$, rolled out through $F$, and scored under $(\mathbf{w}^{0},\boldsymbol{\theta}^{0})$. The resulting soft cost weights update the latent Gaussian's mean and variance, from which the next iteration samples. After $K$ iterations, we decode the final latent mean and roll out the resulting controls: Let $\mathbf{h}_{\mathrm{lane}}$ and $\mathbf{h}_{\mathrm{coll}}$ denote constraint values stacked over the horizon for lane boundaries and nearby traffic actors, respectively. Non-positive values satisfy the constraints.

<!-- chunk {"id": "body-0053", "role": "body", "section": "III-C2 Stage 2: Cost Learning Through CEM", "weight": 1.0} -->

We train $C_{\beta}$ through the following loss function.

<!-- chunk {"id": "body-0054", "role": "body", "section": "III-C2 Stage 2: Cost Learning Through CEM", "weight": 1.0} -->

The unrolled CEM computation is differentiable almost everywhere. Automatic differentiation propagates gradients end-to-end from $\mathcal{L}_{\mathrm{CEM}}$ through the rollout to the final decoder, and all $K$ CEM iterations back to $C_{\beta}$. Although the parameters of $D_{\omega}$ and $F$ remain frozen, we retain their input derivatives so gradients can propagate through the latent space. In effect, Stage 2 teaches $C_{\beta}$ how to rank candidates within the latent representation shaped in Stage 1, updating only $\beta$ without requiring gradients through the simulator that generated the expert data.

<!-- chunk {"id": "body-0055", "role": "body", "section": "III-C2 Stage 2: Cost Learning Through CEM", "weight": 1.0} -->

Fig. 5: ARS fine-tuning of the latent, control, and cost residuals. Within each planning decision, CEM scores corrected plans and refits the Gaussian over the original latent samples. Across training episodes, paired returns guide the residual updates. The nominal networks remain frozen.

<!-- chunk {"id": "body-0056", "role": "body", "section": "III-D RL Fine-Tuning", "weight": 1.0} -->

Following the two-stage imitation learning pipeline, we use reinforcement learning (RL) to fine-tune closed-loop driving behavior within the same lightweight training simulator. During this phase, we keep the nominal encoder $E_{\eta}$, decoder $D_{\omega}$, and cost model $C_{\beta}$ frozen, optimizing only the three residual networks parameterized by Fig. 5 illustrates how these residual modules enter the planning loop and how closed-loop episode returns guide their optimization.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Residual policy", "weight": 1.0} -->

At each planning step, the frozen encoder $E_{\eta}$ first extracts the context vector $\mathbf{c}$, and the cost residual network $\mathcal{R}_{\mathrm{cost},\boldsymbol{\phi}_{c}}$ adjusts the nominal cost outputs $(\mathbf{w}^{0},\boldsymbol{\theta}^{0})$ from the frozen $C_{\beta}$ via $\operatorname{CostAdj}$ (described in Appendix). The resulting weights and parameters $(\mathbf{w},\boldsymbol{\theta})$ remain fixed across all CEM iterations for this planning step.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Residual policy", "weight": 1.0} -->

Within the CEM loop, each sampled latent vector $\mathbf{z}$ is perturbed by the latent residual network $\mathcal{R}_{z,\boldsymbol{\phi}_{z}}$ before decoding through $D_{\omega}$, and the resulting control sequence is further refined by the control residual network $\mathcal{R}_{u,\boldsymbol{\phi}_{u}}$. The planner then rolls out and scores these corrected trajectories while updating the sampling Gaussian over the original, unperturbed latent samples. After $K$ iterations, the same generator applies both residuals to produce the final control sequence, $\widehat{\mathbf{u}}=G_{\gamma}(\boldsymbol{\mu}^{(K)},\mathcal{O},\mathbf{c})$.

<!-- chunk {"id": "body-0059", "role": "body", "section": "Closed-loop evaluation", "weight": 1.0} -->

To evaluate a given residual parameter vector $\boldsymbol{\phi}$, we roll out the complete policy in closed loop within the training simulator. At each decision step, the agent executes the average of the initial controls from the final plan $\widehat{\mathbf{u}}$, receives the next observation, and replans. While the internal planning objective $J$ continues to score candidate trajectories inside CEM, the simulator reward accumulates into a scalar episode return that evaluates the overall driving behavior and serves as the learning signal for RL.

<!-- chunk {"id": "body-0060", "role": "body", "section": "ARS update", "weight": 1.0} -->

We optimize $\boldsymbol{\phi}$ using augmented random search (ARS). At each update step, we sample $n_{\mathrm{d}}$ random directions in parameter space to form symmetric perturbations: | | $\displaystyle\mathbf{d}_{i}$ | $\displaystyle\sim\mathcal{N}(\mathbf{0},\mathbf{I}),$ | | \(19\) | | | $\displaystyle\boldsymbol{\phi}_{i}^{\pm}$ | $\displaystyle=\boldsymbol{\phi}\pm\nu\mathbf{d}_{i},\qquad i=1,\ldots,n_{\mathrm{d}},$ | | | where $\mathbf{d}_{i}$ matches the dimension of $\boldsymbol{\phi}$ and $\nu>0$ sets the perturbation scale.

<!-- chunk {"id": "body-0061", "role": "body", "section": "ARS update", "weight": 1.0} -->

Holding each perturbed parameter vector fixed throughout an episode, we evaluate every pair in closed loop to obtain the corresponding episode returns $r_{i}^{+}$ and $r_{i}^{-}$.

<!-- chunk {"id": "body-0062", "role": "body", "section": "ARS update", "weight": 1.0} -->

We then rank the sampled directions by $\max(r_{i}^{+},r_{i}^{-})$ and retain the index set $\mathcal{I}_{b}$ of the top $b\leq n_{\mathrm{d}}$ directions. Given a return standard deviation $\sigma_{r}>0$ computed across the $2b$ selected rollouts, we update the residual parameters via where $\alpha_{\mathrm{ARS}}>0$ denotes the step size.

<!-- chunk {"id": "body-0063", "role": "body", "section": "ARS update", "weight": 1.0} -->

By relying purely on episode returns, ARS updates the residual parameters without differentiating through either the simulator or the CEM solver. This allows us to optimize the residuals directly on closed-loop driving performance while preserving the latent representation and decoder learned from demonstrations.

<!-- chunk {"id": "body-0064", "role": "body", "section": "ARS update", "weight": 1.0} -->

(b) Changing lane count Fig. 6: Representative scenes from the custom JAX-based training simulator. Red denotes the ego vehicle, blue denotes forward traffic, purple denotes opposing traffic, and teal denotes crossing and merging vehicles. White arrowheads show vehicle travel direction. Dashed teal arrows show future simulated positions, and the dashed red line shows the reference line.

<!-- chunk {"id": "body-0065", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

We evaluate each RL rollout through the episode return Each term includes its weight and is summed over the episode. The progress term rewards forward motion. The passing term rewards lateral clearance during a pass and completed overtakes. The collision and off-road terms penalize vehicle overlap, road departure, and proximity to road edges. The smoothness term penalizes steering magnitude and changes in acceleration or steering.

<!-- chunk {"id": "body-0066", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

The numerical values of the reward and penalty terms influence the learned behavior. For example, a large collision penalty and a small progress reward can encourage slow, conservative driving. These are typically set manually through trial and error. We adopt an ensemble approach that combines Conservative and Aggressive policy variants with different reward settings or training conditions. We vary the relative importance of progress with respect to collision and off-road penalties (see Appendix B). The two policy types are as follows.

<!-- chunk {"id": "body-0067", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

Conservative: This is the base policy. It is designed to prioritize safety, with less emphasis on progress.

<!-- chunk {"id": "body-0068", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

Aggressive: This policy emphasizes progress to encourage opportunistic lane changes and overtaking.

<!-- chunk {"id": "body-0069", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

At each planning step, each ensemble member generates a control sequence. We assess each predicted trajectory for obstacle contact and road-boundary clearance. If no member has a finite plan, we apply full braking. Otherwise, $\mathcal{A}$ contains the members with finite plans, excluding those with predicted contact when at least one contact-free plan is available.

<!-- chunk {"id": "body-0070", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

We assess the retained members and their trajectories with a common score $s_{i}$, based on obstacle clearance, time to a predicted collision, and road-boundary clearance. Let $\Delta x_{i}\geq 0$ denote the predicted forward progress of member $i$. We compute separate blending weights for acceleration and steering: where $T_{\mathrm{e}}>0$ is the blending temperature. We use $\lambda_{a}>\lambda_{\delta}$, so progress has more influence on the acceleration weights than on the steering weights. These coefficients control blending and are separate from the training reward weights.

<!-- chunk {"id": "body-0071", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

We sort the retained members by predicted lateral displacement at $1.0\,\mathrm{s}$ and split the list wherever adjacent displacements differ by more than $1.75\,\mathrm{m}$. We keep the group with the largest total preliminary steering weight and denote it by $\mathcal{G}\subseteq\mathcal{A}$. Starting from the preliminary weights, we zero the weights outside $\mathcal{G}$, smooth the weights within it, drop small weights, and renormalize each channel. We denote the resulting final weights by $w_{i}^{(a)}$ and $w_{i}^{(\delta)}$. They are nonnegative, zero outside $\mathcal{G}$, and sum to one for each control channel.

<!-- chunk {"id": "body-0072", "role": "body", "section": "III-D1 Reward and Policy Ensemble", "weight": 1.0} -->

Let $\widehat{\mathbf{u}}_{i}$ denote the control sequence planned by member $i\in\mathcal{A}$. Furthermore, let $(a_{\mathrm{cmd},i},\delta_{\mathrm{cmd},i})$ be the one-step commanded acceleration and steering computed from this sequence. The blended command is then given: An active brake request from a member can override $a_{\mathrm{ens}}$. The resulting command is sent to the controller without a second collision or road-boundary check. Table XV gives the assessment and blending constants.

<!-- chunk {"id": "body-0073", "role": "body", "section": "III-D2 Simplified Training Environment", "weight": 1.0} -->

Closed-loop ARS episodes use a custom lightweight simulator built on JAX that can be batched across GPUs for scalable RL fine-tuning. Its roads are straight and follow the longitudinal $x$-axis. Road edges set the lateral limits along the y-axis. The simulator provides the ego state, nearby actor states, and road bounds as numerical observations to the policy.

<!-- chunk {"id": "body-0074", "role": "body", "section": "III-D2 Simplified Training Environment", "weight": 1.0} -->

The lightweight simulator is configurable. For each episode, it samples the speed limit, traffic density, longitudinal goal, and the length and width of nearby vehicles. Some vehicles move in the ego direction. Opposing traffic appears in some episodes, as shown in Fig. 6(a). The number of open lanes can change in both travel directions (Fig. 6(b)). Other vehicles can cross the road (Fig. 6(c)) or merge into the forward flow at different angles (Fig. 6(d)). The reference line moves between lanes at sampled locations and over sampled transition lengths.

<!-- chunk {"id": "body-0075", "role": "body", "section": "III-D2 Simplified Training Environment", "weight": 1.0} -->

Background vehicles use the Intelligent Driver Model (IDM) for longitudinal car following. The Minimizing Overall Braking Induced by Lane Changes (MOBIL) model selects lane changes based on predicted acceleration gain and safety checks for nearby vehicles. Vehicles leave lanes that end ahead when a sufficient gap is available in the adjacent inner lane. A steering controller moves each vehicle toward its target lane center. Crossing and merging traffic use hand-crafted car-following and yielding rules based on vehicle gaps and predicted path conflicts. Some crossing vehicles also move at a fixed speed, providing scenarios of non-cooperating traffic.

<!-- chunk {"id": "body-0076", "role": "body", "section": "IV-A Implementation Details", "weight": 1.0} -->

We built our training and inference pipeline on JAX and Equinox, with the CEM trajectory optimizer planning over a horizon of $H=60$ steps (a 6 s time frame). To collect expert data for IL, we adapted the method in to an autonomous driving setting and ran it in our custom simulator. Each data collection episode used a local longitudinal goal randomly sampled between 30 and 80 m and variable traffic moving at speeds between 0--15 m/s. After filtering out scenarios with collisions, the final training corpus totaled 3,740 episodes and 1.18 million samples. Each sample comprises the ego state, road bounds (points sampled from the upper and lower boundaries), up to ten surrounding actors, the previous control input, and a 60-step expert trajectory with its corresponding acceleration and steering sequences.

<!-- chunk {"id": "body-0077", "role": "body", "section": "IV-A1 IL and RL Training Details", "weight": 1.0} -->

The hyperparameters used for both IL and RL training are provided in Table XVII in Appendix D.

<!-- chunk {"id": "body-0078", "role": "body", "section": "IV-A1 IL and RL Training Details", "weight": 1.0} -->

Imitation learning. We use AdamW for both stages of IL training, with minibatches sampled uniformly at random from the expert dataset $\mathcal{D}$. In the first stage, we jointly train $E_{\eta}$, $Q_{\kappa}$, and $D_{\omega}$ for 5,000 steps using a batch size of 1,024. In the second stage, we unroll $K=5$ CEM iterations, each with $N=64$ samples, starting from a unit-variance Gaussian distribution in the latent space. The softmax temperature gradually decreases from 10 to 1 across these iterations, to allow the search to consider a wider range of samples initially before focusing more on those with lower costs. Gradients are propagated through all five CEM iterations to train $C_{\beta}$ for 1,000 steps using a batch size of 1,024.

<!-- chunk {"id": "body-0079", "role": "body", "section": "IV-A1 IL and RL Training Details", "weight": 1.0} -->

RL fine-tuning. Starting from the IL-trained policy, we train each ensemble member separately using Augmented Random Search (ARS), with the corresponding reward settings given in Appendix B. At each ARS iteration, we sample $n_{\mathrm{d}}=256$ perturbation directions over the 24,116 residual parameters. This yields $2n_{\mathrm{d}}=512$ perturbed policies, which we evaluate in parallel on a single GPU. Each policy runs for one episode of 500 simulation steps (50 s), giving a total of 256,000 simulator steps per iteration. We then select the top $b=25$ directions to update the policy, while gradually reducing the step size from 0.02 to 0.005 using a cosine schedule. During both RL training and deployment, CEM uses the same number of samples ($N=64$) and iterations ($K=5$).

<!-- chunk {"id": "body-0080", "role": "body", "section": "IV-A2 Transfer to Curved Roads", "weight": 1.0} -->

We assume that the straight-road scenario used in training is, in fact, a Frenet-frame representation of a curved road. As a result, we can take the position, velocity, and heading trajectories obtained on the straight roads and align them with the road curvature using the simple Frenet-to-Global transformation rules (see Fig. 7). More specifically, given the straight-road position, velocity, acceleration, steering, etc., we use (specifically eqn. from it) to compute the global-frame acceleration and steering. Moreover, we employ additional post-processing, such as clipping the control inputs to satisfy the bounds and limiting vehicle speed during steep 90-degree turns.

<!-- chunk {"id": "body-0081", "role": "body", "section": "IV-A2 Transfer to Curved Roads", "weight": 1.0} -->

Fig. 7: The same lane-change plan in (a) Frenet and (b) world coordinates. Red marks the ego vehicle, blue marks surrounding traffic, and the dashed red line marks the reference. Dark blue shows the selected plan and light blue shows sampled CEM trajectories. Other lanes, their traffic, and one candidate outside the two shown lanes are omitted.

<!-- chunk {"id": "body-0082", "role": "body", "section": "IV-B1 Longest6 v2", "weight": 1.0} -->

Longest6 v2 adapts the original Longest6 routes to Leaderboard 2.0 and comprises 36 routes across --, with predefined Leaderboard scenarios. Each route is repeated three times (108 LCEM runs) for better statistical validation. CARLA 0.9.15 was used with the Leaderboard's Lincoln MKZ 2020 ego settings, and scores came directly from the Leaderboard 2.0 evaluator, including minimum-speed penalties, 180 s blocked termination, route-deviation termination, route time limits, and scenario timeouts.

<!-- chunk {"id": "body-0083", "role": "body", "section": "IV-B2 Custom Dynamic Benchmark", "weight": 1.0} -->

The Longest6 v2 involves high-speed traffic and thus creates limited opportunities for overtaking and lane changes. To explicitly test our approach and the baselines' ability to generate these behaviors, we created a benchmark with slow-moving traffic, which we call the dynamic benchmark. We created 18 routes---six each in and Town10HD---in which neighboring vehicles drive at 10--50% of the road speed limit using the CARLA traffic manager. Background traffic density is 15 vehicles per driving-lane kilometer with 10% random variation and a floor of 100 vehicles. The benchmark also stages pedestrian crossings at 2 m/s and bicycle crossings at 3 m/s. It places three crossing events per route kilometer, at least 60 m apart, and activates a crossing when the ego comes within 20 m. The main six-sweep comparison schedules 360 crossings per method.

<!-- chunk {"id": "body-0084", "role": "body", "section": "IV-B2 Custom Dynamic Benchmark", "weight": 1.0} -->

This benchmark has a 2,400 s budget per episode. The benchmark ends an episode as completed after at least 99% recorded progress. An episode ends as off-route if the ego vehicle is 30 m or more away from the reference line, or if the route progress it makes while more than 15 m from the reference line exceeds 30% of the route length. Infractions are recorded but do not terminate the episode. The 180 s Leaderboard agent-blocked termination is not applied to evaluations in this benchmark.

<!-- chunk {"id": "body-0085", "role": "body", "section": "IV-B3 Custom Static Benchmark", "weight": 1.0} -->

We create a dedicated set of evaluations wherein the neighboring vehicles are static. The main motivation was to test our approach and the baselines' ability to navigate around parked cars. We used the same route and towns as the custom dynamic benchmark. Each episode has 110--120 vehicles, including 8--41 parked along the route at least 33--43 m apart. It has no staged pedestrian or bicycle crossings. Furthermore, the evaluation does not score traffic-light and stop-sign infractions.

<!-- chunk {"id": "body-0086", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

We compare our approach with the following baselines: PlanT: This is an imitation-learned, object-centric planning transformer. For Longest6 v2, we report the PlanT results from Jaeger et al.. The custom dynamic benchmark uses the original PlanT-medium 3$\times$ MAP-track checkpoint (epoch 47).

<!-- chunk {"id": "body-0087", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

PDM-Lite: This is the privileged rule-based expert introduced with DriveLM. It uses the HD map and ground-truth information about neighboring vehicles to perform collision checks and lane adherence at 20 Hz replanning.

<!-- chunk {"id": "body-0088", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

CaRL: This is a privileged reinforcement-learning planner trained in CARLA with PPO and a route-completion reward. It consumes bird's-eye-view semantic inputs and predicts vehicle controls with a convolutional policy. We use CaRL v1.1, report its published Longest6 v2 result, and evaluate the released checkpoint on custom benchmarks.

<!-- chunk {"id": "body-0089", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

Think2Drive: This is a privileged reinforcement-learning planner based on the DreamerV3 latent world model and an actor--critic policy. In the reproduction by Jaeger et al., it receives bird's-eye-view and scalar inputs with observation history and selects from 30 discrete actions at a 10 Hz decision rate.

<!-- chunk {"id": "body-0090", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

Roach: This is a privileged reinforcement-learning planner trained with PPO. It maps bird's-eye-view inputs to continuous vehicle controls and uses a shaped driving reward.

<!-- chunk {"id": "body-0091", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

These baselines cover the main policy designs considered in our analysis.

<!-- chunk {"id": "body-0092", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

PDM-Lite: Whether learning maneuver generation and evaluation can improve driving behavior beyond manually specified planning rules.

<!-- chunk {"id": "body-0093", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

PlanT: Whether online search over a learned trajectory representation improves maneuver selection compared with directly predicting expert-like waypoints.

<!-- chunk {"id": "body-0094", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

CaRL and Roach: Whether learning to guide an explicit trajectory optimizer offers advantages over learning a direct mapping from observations to vehicle controls.

<!-- chunk {"id": "body-0095", "role": "body", "section": "IV-C Baselines", "weight": 1.0} -->

Think2Drive: Whether evaluating and refining alternative trajectories during deployment offers advantages over using model-based rollouts to train an action-selection policy.

<!-- chunk {"id": "body-0096", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

missed stop signs($n_{\mathrm{stop}}$), scenario timeouts ($n_{\mathrm{to}}$), and failures to yield ($n_{\mathrm{yield}}$).

<!-- chunk {"id": "body-0097", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

The term $p_{\mathrm{out}}$ represents the percentage of the route taken outside the allowed lanes. The product runs over the $n_{\mathrm{ms}}$ minimum-speed infractions. To detect them, we divide the route into segments, and $m_{s}$ denotes the mean speed of the ego vehicle in the $s$th infracting segment as a percentage of the mean speed of the surrounding traffic.

<!-- chunk {"id": "body-0098", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

For the custom datasets, we evaluate $\mathrm{IP}_{i}$ by setting $n_{\mathrm{to}}=n_{\mathrm{yield}}=0$ since these scenarios are created to explicitly test the ego-vehicle's ability to overtake and change lanes among slow-moving traffic. For the same reason, we also remove the minimum-speed infraction penalty (last term in ).

<!-- chunk {"id": "body-0099", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

We report the number of pedestrian collisions (Ped), vehicle collisions including bicycles (Veh), and minimum-speed infractions (MS) per kilometer driven. We also report the average planner runtime (Time) in milliseconds. For our local evaluations, DS and RC are given as percentages, with the mean and population standard deviation computed across sweeps and rounded to the nearest integer. We run three sweeps of 36 routes each on Longest6 v2. For the main dynamic and static experiments on our custom benchmarks, we run six and three sweeps, respectively, with 18 routes per sweep. All methods evaluated on the custom benchmarks use the same scene seeds.

<!-- chunk {"id": "body-0100", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

We consider a run to be a clean success if the vehicle completes the route without any charged collisions and stays within the permitted lanes throughout the run. The percentage of such runs is reported as Clean (Fig. 8). We do not count red-light or stop-sign violations when computing this metric.

<!-- chunk {"id": "body-0101", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

For Longest6 v2, we run our own evaluations of LCEM and its unstructured ablation. Results for the other methods are taken from Table 5 of Jaeger et al., with the CaRL results taken from the version hosted by the authors. Where available, we also include the standard deviations reported across training seeds in the original work.

<!-- chunk {"id": "body-0102", "role": "body", "section": "IV-D Metrics", "weight": 1.0} -->

We measure runtime from the start of the timed call to the point at which the control command is ready. Depending on the method, this includes observation preparation, frame conversion, ensemble safety checks, and control postprocessing. Note that for LCEM, we only measure the calls where a new plan is computed, whereas the reported runtime for other methods may also include calls where a previous control command is reused.

<!-- chunk {"id": "body-0103", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

In this section, we evaluate whether LCEM can sustain effective driving in CARLA after being trained exclusively in a lightweight simulator with straight roads. The evaluation includes Longest6 v2 and custom benchmarks with slow-moving traffic and static parked vehicles. We organize the results around three research questions: Transfer performance: Can LCEM achieve competitive performance against established driving baselines in CARLA?

<!-- chunk {"id": "body-0104", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

Capabilities and limits: What factors explain variations in LCEM's performance across benchmarks, and what can be learned about the limitations and potential of zero-shot transfer?

<!-- chunk {"id": "body-0105", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

Role of policy structure: What do the findings from RQ1 and RQ2 reveal about the importance of embedding an explicit trajectory optimization process in the policy architecture?

<!-- chunk {"id": "body-0106", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

$39{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 19}$ Table I: Driving performance and planner runtime on Longest6 v2.

<!-- chunk {"id": "body-0107", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

The LCEM ensemble uses the original route references. In the results tables, bold marks the best values, including ties. Underlining marks the next distinct value where shown.

<!-- chunk {"id": "body-0108", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

$48{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ $67{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ $61{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 7}$ $77{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 8}$ $57{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $83{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ Table II: Driving performance and planner runtime on the custom dynamic benchmark, where slow-moving traffic creates opportunities for overtaking and lane changes.

<!-- chunk {"id": "body-0109", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

$74{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $76{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $26{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 5}$ $27{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ Table III: Driving performance and planner runtime on the custom static benchmark, where the ego vehicle must navigate around parked vehicles along the route.

<!-- chunk {"id": "body-0110", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Tables V--V report results on Longest6 v2 and the custom benchmarks with slow-moving traffic and static vehicles. Since the evaluation rules differ slightly across the three benchmarks, we compare methods within each benchmark.

<!-- chunk {"id": "body-0111", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Longest6 v2. Table V shows that LCEM achieves a driving score of $61\pm 2$ and a route completion of $(91\pm 2)\%$. Its mean driving score is one point below PlanT and twelve points below CaRL, while its route completion is eight percentage points above CaRL and five percentage points below PlanT. LCEM also outperforms Roach and Think2Drive on both metrics. CaRL and PDM-Lite share the highest driving score at $73$. PDM-Lite has the highest route completion at $100\%$.

<!-- chunk {"id": "body-0112", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Custom dynamic benchmark. Table V compares LCEM with PDM-Lite, CaRL, and PlanT in slow-moving traffic. We did not include Think2Drive and Roach, as they performed poorly on the Longest6 v2 benchmark. This benchmark requires the ego vehicle to frequently overtake slower vehicles and change lanes to maintain progress toward its goal while remaining within the lanes permitted for its direction of travel. LCEM achieves the highest mean driving score and route completion among the evaluated methods, at $77\pm 5$ and $(86\pm 3)\%$, respectively. Its driving score exceeds that of PDM-Lite, the next-best method on this metric, by about $17$ points. LCEM also records the lowest vehicle-collision rate, at $0.09$ collisions per kilometer driven, compared with $0.17$ for PlanT, $0.29$ for PDM-Lite, and $0.96$ for CaRL. CaRL's route completion is $83\%$, which is about $3$ percentage points below that of LCEM, but its driving score is about $20$ points lower.

<!-- chunk {"id": "body-0113", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Custom static benchmark. Table V compares LCEM with PDM-Lite and CaRL in scenes containing stationary vehicles along the route. We did not evaluate PlanT on this benchmark. LCEM achieves a driving score of $99\pm 1$ and a route completion of $(99\pm 1)\%$. PDM-Lite reaches a driving score of $74$ and a route completion of $76\%$, while CaRL reaches $26$ and $27\%$, respectively. LCEM therefore outperforms PDM-Lite by about $26$ driving-score points and CaRL by about $73$ points.

<!-- chunk {"id": "body-0114", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Fig. 8 compares clean success rates on the custom benchmarks using the definition in Section IV-D.

<!-- chunk {"id": "body-0115", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

On the dynamic benchmark, LCEM achieves a clean success rate of $60.19\%$, compared with $42.59\%$ for PDM-Lite, $27.78\%$ for PlanT, and $16.67\%$ for CaRL. LCEM therefore outperforms PDM-Lite, the strongest baseline on this measure, by $17.60$ percentage points. Although CaRL and LCEM have similar mean route completion in Table V, LCEM completes a much larger share of runs without the specified violations, as is evident from the clean success rate in Fig. 8(a).

<!-- chunk {"id": "body-0116", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

On the static benchmark, LCEM achieves a clean success rate of $90.74\%$, compared with $48.15\%$ for PDM-Lite and $5.56\%$ for CaRL. Its advantage over PDM-Lite is $42.59$ percentage points. These results show that LCEM's gains on the custom benchmarks extend to completing entire routes while meeting both the collision-avoidance and lane-adherence criteria.

<!-- chunk {"id": "body-0117", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Together, these results provide a clear affirmative answer to RQ1. Despite being trained exclusively in simple scenes, the LCEM policy transfers zero-shot to complex CARLA benchmarks---achieving results comparable to several baselines on Longest6 v2 and outperforming the evaluated baselines on custom benchmarks that demand maneuvers beyond simple vehicle following.

<!-- chunk {"id": "body-0118", "role": "body", "section": "V-A Overall Transfer Performance in CARLA", "weight": 1.0} -->

Fig. 8: Clean success on the custom dynamic (a) and static (b) benchmarks. Bars show mean clean success, and error bars show population standard deviations across six dynamic and three static sweeps. PlanT was evaluated on dynamic traffic only.

<!-- chunk {"id": "body-0119", "role": "body", "section": "V-B Understanding Performance Across Benchmarks", "weight": 1.0} -->

Tables V--V compare LCEM with the evaluated baselines and address RQ1. In addition to these overall results, we examine why LCEM performs differently across the benchmarks (RQ2). We first consider the factors that limit its performance in Longest6 v2 and then discuss the driving behaviors that help explain its stronger results in custom benchmarks. Through this analysis, we aim to understand better where zero-shot transfer works well and where it struggles. The findings also help us discuss the role of explicit trajectory optimization in the policy architecture (RQ3).

<!-- chunk {"id": "body-0120", "role": "body", "section": "V-B Understanding Performance Across Benchmarks", "weight": 1.0} -->

Fig. 9: Three-lane change on Longest6 v2 route 30 with the original (a) and stretched (b) reference lines. Bold blue shows the plan of the member with the largest sum of acceleration and steering blend weights. Faint blue lines show sampled CEM trajectories. The black box marks the ego vehicle, and the red line marks the reference. Travel is from left to right.

<!-- chunk {"id": "body-0121", "role": "body", "section": "V-B1 Reference Line Geometry Plays a Key Role", "weight": 1.0} -->

LCEM uses a Frenet-to-world transformation to map trajectories planned in the straight-road representation onto CARLA roads. The reference line determines how well these trajectories follow the actual road geometry, which in turn affects the acceleration and steering commands derived from them. However, some default reference lines in Longest6 v2 contain sharp changes in direction that disrupt this transformation (see Fig.9). In these situations, the vehicle may slow down considerably or collide while attempting to follow the planned trajectory. $61{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 2}$ $91{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 2}$ Table IV: LCEM with original and smoothed reference lines on Longest6 v2. Both rows use the same ensemble, evaluator routes, scenarios, and scoring. The original result is from Table V.

<!-- chunk {"id": "body-0122", "role": "body", "section": "V-B1 Reference Line Geometry Plays a Key Role", "weight": 1.0} -->

To test our hypothesis, we repeated the Longest6 v2 comparison (Table V-B1) by smoothing the reference route waypoints. Specifically, we stretch the reference line's lane change over 60 m per lane and taper the corridor over 30 m per lane where the lane count changes. This combined pre-processing increased the driving score from 61 to 68 and route completion from 91% to 98%, while retaining the original evaluator routes, route lengths, scenarios, and scoring. These results demonstrate the importance of the geometric representation used to transfer our learned policy to the target environment.

<!-- chunk {"id": "body-0123", "role": "body", "section": "V-B1 Reference Line Geometry Plays a Key Role", "weight": 1.0} -->

For the custom benchmarks, we use reference lines that avoid such sharp bends, providing better conditions for the Frenet-based transformation. This partly explains why LCEM performs better in these scenarios. Overall, the results show that successful transfer depends not only on the driving behavior learned during training, but also on how the planned trajectories are mapped onto the target environment.

<!-- chunk {"id": "body-0124", "role": "body", "section": "V-B2 Differences in Neighboring Vehicle Motion Affect Transfer", "weight": 1.0} -->

Another important difference between the training and evaluation environments is how surrounding vehicles respond to the ego vehicle. The lightweight simulator models traffic behavior using IDM for car-following and MOBIL for lane changes. This allows nearby vehicles to adjust their speeds and lanes in response to the ego vehicle's actions. As a result, some interactions during training are resolved partly because surrounding vehicles react in ways that help avoid collisions. Vehicles in the CARLA benchmark follow different rules, hence creating a difference between the interactions experienced during training and those encountered during evaluation.

<!-- chunk {"id": "body-0125", "role": "body", "section": "V-B2 Differences in Neighboring Vehicle Motion Affect Transfer", "weight": 1.0} -->

Especially in Longest6 v2, where vehicles can move at high speeds in some scenarios without slowing down, our LCEM policy has less time to adapt and correct itself when neighboring vehicles do not react as they did during training. In contrast, vehicles in the dynamic benchmark move more slowly, allowing interactions to develop more gradually. The slower interactions may contribute to the stronger results on the dynamic benchmark. Reference geometry, scenario composition, and scoring also differ between the benchmarks.

<!-- chunk {"id": "body-0126", "role": "body", "section": "V-B2 Differences in Neighboring Vehicle Motion Affect Transfer", "weight": 1.0} -->

In the static benchmark, interaction mostly results from the ego vehicle rounding the parked vehicles. With the other vehicles parked, this benchmark removes the need to anticipate their reactions. LCEM performs better than the baselines evaluated in these scenes.

<!-- chunk {"id": "body-0127", "role": "body", "section": "V-B2 Differences in Neighboring Vehicle Motion Affect Transfer", "weight": 1.0} -->

These observations suggest that a policy's ability to transfer from a simplified simulator also depends on how closely the traffic behavior during training represents what happens in the target environment.

<!-- chunk {"id": "body-0128", "role": "body", "section": "V-B3 Overtaking and Lane Changes on the Custom Benchmarks", "weight": 1.0} -->

In our Longest6 v2 evaluations, surrounding traffic generally moves faster, allowing the ego vehicle to make reasonable progress by following the vehicle ahead. However, the custom benchmarks demand more frequent overtaking and lane changes to maintain progress. In slow-moving traffic, the ego vehicle must find suitable opportunities to overtake, while in the static benchmark, it needs to navigate around parked vehicles blocking its route. A policy would have to coordinate its speed and lateral movement more in such traffic scenarios while remaining within the lanes permitted for its travel direction without colliding with other vehicles.

<!-- chunk {"id": "body-0129", "role": "body", "section": "V-B3 Overtaking and Lane Changes on the Custom Benchmarks", "weight": 1.0} -->

Rather than learning every driving behavior directly from training data, LCEM learns the components that guide its trajectory optimizer. The optimizer then uses these learned components to search for suitable control sequences based on the current road layout and surrounding traffic. The observed overtakes illustrate how this search can select maneuvers suited to the current scene.

<!-- chunk {"id": "body-0130", "role": "body", "section": "V-B3 Overtaking and Lane Changes on the Custom Benchmarks", "weight": 1.0} -->

Fig. 10 shows an example of such a scenario, where CaRL and LCEM encounter the same bus on a curved road. CaRL overtakes the bus using the opposing lane and continues driving beyond the center line. LCEM, on the other hand, initially follows the bus before moving into an adjacent lane that permits travel in the same direction, completing the overtake without crossing into opposing traffic. Table V-B2 shows the large observed difference in lane departures between CaRL and LCEM in the custom dynamic benchmark. CaRL records 104 lane departures in 69 of the 108 episodes, compared with 20 departures in 15 episodes for LCEM, corresponding to 1.05 departures per kilometer for CaRL and 0.19 for LCEM.

<!-- chunk {"id": "body-0131", "role": "body", "section": "V-B3 Overtaking and Lane Changes on the Custom Benchmarks", "weight": 1.0} -->

Unlike LCEM, PDM-Lite uses hand-crafted rules to generate overtaking maneuvers safely within permissible lanes, hence achieving the lowest lane-departure rate in Table V-B2, with just 0.08 departures per kilometer. However, its vehicle-collision rate is higher than LCEM's, at 0.29 compared with 0.09 collisions per kilometer (Table V). Fig. 11 illustrates one such case, where PDM-Lite approaches a fire truck and collides with its rear. LCEM instead moves into the adjacent lane before reaching the truck and completes the overtake. Therefore, remaining within the permitted lanes alone is not enough; the policy must also make appropriate decisions about speed and lateral movement to know when to overtake safely and when not to.

<!-- chunk {"id": "body-0132", "role": "body", "section": "V-B3 Overtaking and Lane Changes on the Custom Benchmarks", "weight": 1.0} -->

Together, these results help to understand the role that policy structure may play in the transfer (RQ3). Unlike the other baselines, LCEM relies not only on behaviors learned during training but also on inference-time planning embedded in its policy pipeline. This may also help to reduce the amount of training experience needed to handle the different spatial relationships. Although our experiments do not isolate the effect of each component, the findings are consistent with our hypothesis that incorporating trajectory optimization into the policy can help it adapt to more complex driving situations, particularly when overtaking obstacles while staying within the permitted lanes.

<!-- chunk {"id": "body-0133", "role": "body", "section": "V-B3 Overtaking and Lane Changes on the Custom Benchmarks", "weight": 1.0} -->

Fig. 12: Motion smoothness across methods on the custom dynamic benchmark. (a) Weighted acceleration exposure aw. (b) Heading variation per 100 m driven. Bars show means and error bars show population standard deviations across six sweeps.

<!-- chunk {"id": "body-0134", "role": "body", "section": "VI-A Motion Smoothness Comparison", "weight": 1.0} -->

We evaluate motion smoothness on the custom dynamic benchmark using weighted acceleration exposure and heading variation per distance traveled. Figs. 12 and 13 use a common $10\,\mathrm{Hz}$ analysis grid. LCEM telemetry is recorded at $10\,\mathrm{Hz}$ and baseline telemetry at $20\,\mathrm{Hz}$. We unwrap heading at the native rate and keep every other baseline sample of speed, position, and heading, starting with the first.

<!-- chunk {"id": "body-0135", "role": "body", "section": "VI-A Motion Smoothness Comparison", "weight": 1.0} -->

The weighted acceleration exposure combines longitudinal and lateral accelerations while the vehicle is moving: where $r_{x,s}$ and $r_{y,s}$ are the root-mean-square values of the frequency-weighted longitudinal and lateral accelerations in segment $s$, and $N_{s}$ is the number of samples in that segment. We clip accelerations to $\pm 10\,\mathrm{m/s^{2}}$ and use contiguous segments of at least 64 samples with speed above $0.1\,\mathrm{m/s}$ on the common grid. Before downsampling each $20\,\mathrm{Hz}$ acceleration segment, we apply a centered 75-tap Kaiser-windowed low-pass filter ($4.5\,\mathrm{Hz}$ cutoff, $\beta=5.65326$, replicated endpoint padding).

<!-- chunk {"id": "body-0136", "role": "body", "section": "VI-A Motion Smoothness Comparison", "weight": 1.0} -->

For each axis and segment, we remove the mean, apply the ISO 2631-1:1997 horizontal weighting $W_{d}$ in the Fourier domain, and zero bins above $4\,\mathrm{Hz}$.

<!-- chunk {"id": "body-0137", "role": "body", "section": "VI-A Motion Smoothness Comparison", "weight": 1.0} -->

We report heading variation in radians per $100\,\mathrm{m}$ as $100\sum_{t\in\mathcal{M}}|\widetilde{\psi}_{t+1}-\widetilde{\psi}_{t}|/d_{\mathcal{M}}$, where $\widetilde{\psi}_{t}$ is the unwrapped heading and $d_{\mathcal{M}}$ is the planar distance in meters over consecutive-sample intervals $\mathcal{M}$ with both endpoint speeds above $0.1\,\mathrm{m/s}$. We compute heading variation for $d_{\mathcal{M}}>1\,\mathrm{m}$ and $a_{w}$ for episodes with a qualifying segment. We average valid episode values per sweep and report the mean and population standard deviation of the six sweep means.

<!-- chunk {"id": "body-0138", "role": "body", "section": "VI-A Motion Smoothness Comparison", "weight": 1.0} -->

Fig. 12(a) shows that LCEM records a weighted acceleration exposure of $2.93\,\mathrm{m/s^{2}}$, compared with $5.07\,\mathrm{m/s^{2}}$ for PDM-Lite and $3.80\,\mathrm{m/s^{2}}$ for CaRL. LCEM also has lower heading variation than those two baselines, at $1.28\,\mathrm{rad}/100\,\mathrm{m}$ compared with $2.53\,\mathrm{rad}/100\,\mathrm{m}$ for PDM-Lite and $3.22\,\mathrm{rad}/100\,\mathrm{m}$ for CaRL (Fig. 12(b)). LCEM ranks second to PlanT on both motion measures and achieves higher route completion and clean success.

<!-- chunk {"id": "body-0139", "role": "body", "section": "VI-A Motion Smoothness Comparison", "weight": 1.0} -->

$68{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ $85{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 6}$ $62{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 5}$ $80{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ Table VI: LCEM ensemble and individual members on the custom dynamic benchmark. The ensemble has the highest clean success rate and the fewest vehicle collisions per kilometer, with a higher planner runtime than either individual member.

<!-- chunk {"id": "body-0140", "role": "body", "section": "VI-B Performance of the Individual Ensemble Members", "weight": 1.0} -->

Using the same routes and evaluations, we evaluate the Conservative and Aggressive members separately on the custom dynamic benchmark to better understand the benefits of the ensemble policy.

<!-- chunk {"id": "body-0141", "role": "body", "section": "VI-B Performance of the Individual Ensemble Members", "weight": 1.0} -->

The ensemble achieves a driving score of $77\pm 5$, compared with $68\pm 4$ for the Conservative member and $62\pm 5$ for the Aggressive member. Table VI-A suggests that this improvement comes mainly from fewer driving infractions, with the ensemble recording only $0.09$ collisions per kilometer compared with $0.50$ and $0.58$ for the individual members, rather than a large increase in route progress, where the values are comparably close. A similar pattern appears in the clean success column, where the ensemble achieves a clean success rate of $60.19\%$, compared with $45.37\%$ and $40.74\%$.

<!-- chunk {"id": "body-0142", "role": "body", "section": "VI-B Performance of the Individual Ensemble Members", "weight": 1.0} -->

The ensemble maintains comparable weighted acceleration exposure while reducing heading variation (Fig. 13). Its exposure of $2.93\,\mathrm{m/s^{2}}$ is slightly above the Conservative member's $2.88\,\mathrm{m/s^{2}}$ and below the Aggressive member's $3.12\,\mathrm{m/s^{2}}$. It also achieves the lowest heading variation among the three, at $1.28\,\mathrm{rad}/100\,\mathrm{m}$.

<!-- chunk {"id": "body-0143", "role": "body", "section": "VI-B Performance of the Individual Ensemble Members", "weight": 1.0} -->

However, the ensemble does not improve every aspect. Across the 108 evaluation episodes, it runs 24 red lights, compared with 12 for the Conservative member and 23 for the Aggressive member. It also requires more computational cost, taking $21.41$ ms per planning call, compared with approximately $15$ ms for each member.

<!-- chunk {"id": "body-0144", "role": "body", "section": "VI-B Performance of the Individual Ensemble Members", "weight": 1.0} -->

Despite these limitations, both individual members achieve higher mean driving scores than PDM-Lite, the strongest baseline in this benchmark. Their vehicle-collision rates of $0.50$ and $0.58$ per kilometer are higher than those of PDM-Lite ($0.29$) and PlanT ($0.17$). This shows that even an individual LCEM policy can achieve competitive driving performance, while combining multiple members provides a substantial improvement in collision avoidance and overall driving score.

<!-- chunk {"id": "body-0145", "role": "body", "section": "VI-B Performance of the Individual Ensemble Members", "weight": 1.0} -->

Fig. 13: Motion smoothness of the LCEM ensemble and its individual members on the custom dynamic benchmark. Panels show (a) weighted acceleration exposure and (b) heading variation per 100 m, with the same evaluation and error-bar conventions as Fig. 12.

<!-- chunk {"id": "body-0146", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

The LCEM policy is built in three steps: two-stage IL (Section III-C), RL fine-tuning of the residuals (Section III-D), and the policy ensemble (Section III-D1). To measure what each step adds, we evaluate the three policy stages on all three benchmarks. The IL-only policy sets the final layers of $\mathcal{R}_{z,\boldsymbol{\phi}_{z}}$, $\mathcal{R}_{u,\boldsymbol{\phi}_{u}}$, and $\mathcal{R}_{\mathrm{cost},\boldsymbol{\phi}_{c}}$ to zero, which recovers the nominal policy of Appendix C. The IL+RL policy is a single policy fine-tuned from these nominal networks, without the ensemble. Tables VI-C--VI-C report the results.

<!-- chunk {"id": "body-0147", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

$31{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 1}$ $40{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $60{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ $89{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 1}$ Table VII: LCEM configurations on Longest6 v2. The comparison shows how RL fine-tuning and ensembling affect driving performance.

<!-- chunk {"id": "body-0148", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

$64{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $81{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 7}$ $68{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 4}$ $85{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 6}$ Table VIII: LCEM configurations in slow-moving traffic on the custom dynamic benchmark. Clean success varies more across configurations than route completion.

<!-- chunk {"id": "body-0149", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

$25{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $26{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 3}$ $98{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 2}$ $98{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 2}$ Table IX: LCEM configurations on the custom static benchmark with parked vehicles. RL fine-tuning substantially improves route completion, and the single fine-tuned policy achieves the highest clean success rate.

<!-- chunk {"id": "body-0150", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

Longest6 v2. RL fine-tuning substantially improves this benchmark (Table VI-C), nearly doubling the driving score. The IL-only policy reaches a DS of $31\pm 1$ and an RC of $(40\pm 3)\%$. The Conservative member alone raises the DS to $60\pm 4$ and the RC to $(89\pm 1)\%$, and it completes 82 routes. The ensemble only provides a little improvement, with a DS of $61\pm 2$ and an RC of $(91\pm 2)\%$. The IL-only policy has the lowest observed collision and minimum-speed rates, with substantially less route completion and exposure to later scenarios.

<!-- chunk {"id": "body-0151", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

Custom dynamic benchmark. In slow-moving traffic, the IL-only policy already scores close to the Conservative member (Table VI-C). Its DS is $64\pm 3$, compared with $68\pm 4$, and its RC is $81\%$, compared with $85\%$. However, a closer examination shows a subtle difference between IL-only and RL fine-tuning. For example, the IL-only policy drives outside the permitted lanes in $38.89\%$ of episodes, compared with $12.04\%$ for the Conservative member of the RL policy. Moreover, the clean success of the IL-only policy is $27.78\%$, compared with $45.37\%$ obtained after RL fine-tuning. The RL ensemble raises the DS to $77\pm 5$ and clean success to $60.19\%$, while lowering the vehicle-collision rate to $0.09$ per kilometer.

<!-- chunk {"id": "body-0152", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

Custom static benchmark. RL fine-tuning gives the largest gain with parked vehicles (Table VI-C). The IL-only policy mostly stops behind a parked vehicle and stays stopped, leading to timeouts; thus, its RC is only $26\%$. The IL+RL policy can go around the parked vehicles more and reaches a DS of $98\pm 2$. The ensemble slightly increases DS to $99\pm 1$ and RC from $98\%$ to $99\%$, while clean success decreases from 50 to 49 of 54 episodes.

<!-- chunk {"id": "body-0153", "role": "body", "section": "VI-C Contribution of RL Fine-Tuning", "weight": 1.0} -->

These results show that RL fine-tuning provides most of the gain over IL on Longest6 v2 and the static benchmark, where it roughly doubles and nearly quadruples the DS, respectively. In slow-moving traffic, RL fine-tuning mainly improves lane keeping.

<!-- chunk {"id": "body-0154", "role": "body", "section": "VI-D Unstructured Policy Ablation", "weight": 1.0} -->

To evaluate the contribution of LCEM's planning structure to zero-shot transfer (RQ3), we compare the LCEM policy (conservative member) with a baseline without the differentiable CEM-embedded policy structure. This baseline replaces the CEM search with the uniform average of generated control sequences. The baseline uses the same imitation-learned trajectory representation and latent and control residual networks as the Conservative LCEM policy. This ablation evaluates whether learned candidate generation and residual control adaptation are sufficient for transfer to CARLA without cost-guided trajectory search.

<!-- chunk {"id": "body-0155", "role": "body", "section": "VI-D Unstructured Policy Ablation", "weight": 1.0} -->

As illustrated in Fig. 14, the baseline method computes a scene context $\mathbf{c}$ for each decision, and samples $N=64$ Gaussian variables from the latent distribution. For each sample, conditioned on $\mathbf{c}$, we add the latent residual, apply the trajectory decoder (frozen during training), and apply the control residual, resulting in a 60-step control sequence. These sequences are then averaged uniformly to compute $\widehat{\mathbf{u}}$, without using a cost function to rank the candidates or iteratively refine the sampling distribution. Finally, we apply a single dynamics rollout to the average control sequence to compute the trajectory required for Frenet-to-world control conversion.

<!-- chunk {"id": "body-0156", "role": "body", "section": "VI-D Unstructured Policy Ablation", "weight": 1.0} -->

We initialize the scene encoder and trajectory decoder from the IL checkpoint from Stage 1 CVAE (see Section III-C and Fig. 4(a)), and keep them frozen. We then only train the latent and control residual networks using ARS. We run ARS training for 100,000 iterations on the straight road simulator. We use the same uniform averaging operation as in training and evaluation for both policies. Finally, we evaluate the two policies on Longest6 v2 using the same routes, traffic seeds, and scoring procedures.

<!-- chunk {"id": "body-0157", "role": "body", "section": "VI-D Unstructured Policy Ablation", "weight": 1.0} -->

Removing CEM search significantly reduces transfer performance (Table VI-D). The mean driving score drops from 60 to 8, and the mean route completion from 89% to 14%. The unstructured baseline times out on 103 out of 108 evaluation episodes and has a mean of 3.13 vehicle collisions per kilometer, versus 0.36 for the Conservative LCEM policy. We thus observe that LCEM significantly increases route completion while reducing vehicle collisions per kilometer.

<!-- chunk {"id": "body-0158", "role": "body", "section": "VI-D Unstructured Policy Ablation", "weight": 1.0} -->

Both policies are trained in the simplified environment and use the same imitation-learned trajectory representation. The pronounced difference in performance indicates that LCEM's cost-guided search is a material contributor to its ability to transfer to CARLA; in this ablation, learned trajectory generation and RL residual adaptation are not sufficient to recover the full planner's performance. This supports the conclusion that explicit trajectory optimization embedded within the neural policy pipeline contributes to generalization beyond the training environment.

<!-- chunk {"id": "body-0159", "role": "body", "section": "VI-D Unstructured Policy Ablation", "weight": 1.0} -->

Fig. 14: Inference pipeline of the unstructured policy. The averaging block combines the candidate control sequences before a single dynamics rollout. Teal and purple mark the frozen networks trained with IL and ARS, respectively. $8{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 0}$ $14{\scriptstyle\,\color[rgb]{0.45,0.45,0.45}\pm 0}$ Table X: Unstructured policy ablation on Longest6 v2. The comparison pairs the Conservative LCEM planner with the separately trained averaging policy. Both policies use the same routes, traffic seeds, and scoring.

<!-- chunk {"id": "body-0160", "role": "body", "section": "VI-E Simulator Throughput", "weight": 1.0} -->

In our training approach, efficient parallel simulation is key, as each iteration of ARS requires evaluating hundreds of different perturbed policies. To evaluate the scalability of our lightweight training environment, we benchmark our JAX simulator on a single NVIDIA RTX 5090 GPU, running batches of 1, 32, 128, 512, and 1,024 parallel environments. Each environment runs for 500 scheduled steps at 10 Hz, corresponding to 50 seconds of simulated driving.

<!-- chunk {"id": "body-0161", "role": "body", "section": "VI-E Simulator Throughput", "weight": 1.0} -->

We isolate simulator execution time by precomputing the control sequences for all environments with a fixed LCEM policy and replaying them from the corresponding initial states. The deterministic simulator reproduces the original trajectories under these commands. We report the median runtime over 5 repetitions after JIT warm-up, excluding the time for policy inference and environment resets. We compute the aggregate throughput as the total number of scheduled environment steps in the batch divided by the runtime.

<!-- chunk {"id": "body-0162", "role": "body", "section": "VI-E Simulator Throughput", "weight": 1.0} -->

As shown in Fig. 15, simulator throughput increases with the number of parallel environments up to 512, reaching a maximum of 428,000 environment steps/s. This is the same batch size we use to train ARS, advancing 256,000 total steps in just 0.60 seconds. Running 1,024 environments in parallel increases the runtime to 2.68 seconds, reducing throughput to 191,000 steps/s. Thus, running 512 parallel environments achieves the highest throughput among the configurations we tested. Overall, we can advance a batch of environments matching our ARS training configuration in well under a second, providing an efficient simulation component for parallel policy evaluation on a single GPU.

<!-- chunk {"id": "body-0163", "role": "body", "section": "VI-E Simulator Throughput", "weight": 1.0} -->

Fig. 15: Simulator throughput on one RTX 5090 while replaying precomputed controls. (a) Wall time per batch of 500-step rollouts. (b) Aggregate environment steps per second. Both panels use logarithmic axes.

<!-- chunk {"id": "body-0164", "role": "body", "section": "Conclusion", "weight": 1.5} -->

LCEM combines a learned trajectory representation and cost model with CEM search and uses ARS to fine-tune the planner's residual networks. Trained in a lightweight simulator with straight roads, LCEM transferred to CARLA without further training. It achieved the highest driving scores among the evaluated methods on the custom benchmarks with slow-moving traffic and parked vehicles. On Longest6 v2, LCEM scored 61 with 91% route completion. Smoothing the reference lines and tapering the planning corridor increased the driving score to 68 and route completion to 98%.

<!-- chunk {"id": "body-0165", "role": "body", "section": "Conclusion", "weight": 1.5} -->

A limitation of the approach is that it is sensitive to abrupt changes in reference geometry and can struggle when surrounding vehicles react differently from those in training. It also relies on privileged scene information, leaving its robustness to perception errors open. Future work will improve the mapping of planned trajectories onto curved roads, broaden the range of traffic responses in the lightweight simulator, and evaluate the policy with scene estimates from perception.
