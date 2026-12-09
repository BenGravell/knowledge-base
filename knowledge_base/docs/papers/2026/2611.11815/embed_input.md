<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Generalizable Output Feedback Optimal Control via Transformers without Explicit State Estimation

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Classical optimal control is used to design a separate controller for each plant. This paper asks a different question. Can one learned policy serve a whole family of partially observed, noisy linear systems? We show that one transformer can. The policy is trained to imitate optimal LQG control on a heterogeneous family of Linear Time-Invariant (LTI) systems with Multiple Inputs and Multiple Outputs (MIMO), whose dimensions, cost matrices, and noise levels all vary. A shared representation with system-wise standardization, zero-padding, masking, and an encoding of the cost and noise covariances lets one set of weights control every member of the family. At run time, a short window of noisy measurements is all the policy needs to produce a control action, with no plant matrices and no state estimator. We characterize the relation between the optimal LQG policy (represented as a dynamic state-space model) and a static transformer acting on a finite window of measurements. We then express the closed-loop excess cost of any causal policy as the energy of its deviation from the optimal action. Finally, we evaluate the approach on 28 simulated systems.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

The trained policy reaches the optimal cost to within a median gap of 0.4% for seen systems. For unseen systems, a light fine-tuning step brings the median gap to 1.0%.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Linear Quadratic Gaussian (LQG) control is a standard optimal control method. This formulation is used to design output feedback controllers in the presence of sensor noise and process disturbance. The optimal controller is designed based on a (nominal) model of the plant dynamics. The optimal controller combines a Kalman filter with the Linear Quadratic Regulator (LQR) gain. A key issue is that the plant dynamics often deviate from the nominal design model due to operating-point shifts, environmental effects, and system aging / wear. Robust control was developed to handle such model errors, but these methods can be conservative if the model variation is large. Alternatively, a controller can be designed for each plant. For example, each possible plant is identified via experimental data. An LQG controller is then designed for the identified plant model. We ask whether a single learned policy can replace this per-plant design. Specifically, can one transformer map a short window of noisy output measurements to a near-optimal control action across an entire family of linear systems?

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our earlier work answered this question in the deterministic full-state setting. In, a single transformer imitates optimal LQR state feedback for a set of MIMO LTI systems whose state dimensions, input dimensions, and cost objectives differ. That policy reads a window of past states and the cost matrices, and it needs no plant matrices at run time. A companion letter supplies closed-loop certificates for that policy. Both works assume a noise-free plant whose state is measured exactly. This paper removes both assumptions.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Output feedback changes the learning problem in three ways. First, the optimal controller is no longer static. The LQR action depends only on the current state, whereas the LQG action depends on the entire measurement history through the filter. A policy with a finite window must therefore perform implicit filtering in addition to implicit system identification. Second, the windowed measurements are noisy. The dynamics must be inferred from data corrupted by the same disturbances that the controller is rejecting. Third, the optimal action depends on the noise statistics as well as on the cost. The same plant and cost call for a different controller when the sensors are less reliable.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: One transformer policy πϕ replaces the per-plant LQG design of a filter gain L⋆ and a control gain K⋆. It maps a window of noisy outputs and the matrices (Q, R, Σd, Σv) to the control ut.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

We cast cross-system LQG control as sequence-to-control learning as shown in Figure 1. A single transformer policy is trained on closed-loop rollouts of optimal LQG controllers over many systems, cost settings, and noise levels. At each sample, the policy computes the control action from the window of recent measurements together with encodings of the cost matrices and the noise covariances. It uses no plant matrices, no explicit state estimator, and no Riccati solution at run time. Sequence models are a natural fit for this task. Recurrent architectures carry memory in a hidden state but are difficult to train through time. Transformers let all elements of the measurement window interact directly through self-attention. They train in parallel on millions of short windows from many systems.

<!-- chunk {"id": "body-0009", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

The LQG controller is optimal for a known model, but it comes with no guaranteed robustness margins. Robust control addresses model uncertainty, but the designs can be conservative if there is a large uncertainty set. Gain-scheduled design addresses variations in plant dynamics across an operating envelope, but in principle this requires separate designs for every plant (or grid of plants). In all of these model-based methods, the design is repeated whenever the model, the cost, or the noise statistics change.

<!-- chunk {"id": "body-0010", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

A learning-based line of work treats the unknown partially observed plant directly. Certainty-equivalent design identifies a model and then solves the Riccati equations, with a sub-optimality that scales with the square of the identification error. Sample-complexity and regret guarantees are available for a single unknown system. A second route skips the model and optimizes the controller parameters directly. Policy optimization for LQG has a more intricate landscape than its LQR counterpart. Policy gradient can still be applied after the dynamic controller is rewritten as a static gain acting on a finite input-output history. A similar lifting extends it to a collection of LQG tasks. In all of these, the learned object is a model or a controller for one plant, or a shared controller whose sub-optimality grows with task heterogeneity. The state, input, and output dimensions are fixed throughout.

<!-- chunk {"id": "body-0011", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

Generalist neural policies provide an alternative to LQG designs. Such policies pursue breadth across platforms. Policies trained with dynamics randomization use memory or an explicit adaptation module to infer unobserved plant parameters from recent observations. Transformers trained across embodiments, and foundation models for low-level dynamics and control, carry this idea to many robots. These policies are trained by reinforcement learning or by imitation of human or learned teachers. None of them distills optimal output-feedback control into one policy or measures performance against a known optimum. Closer to this paper, transformers have been studied as estimators and controllers for linear systems. One transformer trained across random LTI systems learns output prediction in context and approaches the performance of the Kalman filter. In-context learning has also produced class models for system identification. On the representation side, an explicit transformer construction approximates the Kalman filter, and its use in measurement feedback approximates the LQG controller. That result assumes a known system and establishes what a transformer can represent. Transformers have also been used to cast decision making as sequence modeling and to learn decision rules in context by supervised pretraining.

<!-- chunk {"id": "body-0012", "role": "body", "section": "I-A Related Work", "weight": 1.0} -->

Two gaps remain. First, no existing method distills optimal output-feedback control for a family of heterogeneous systems into one policy and evaluates it in closed loop against each instance's own LQG optimum. Second, no analysis relates a static policy on a finite measurement window to the dynamic LQG controller and to the closed-loop excess cost. This paper addresses both gaps.

<!-- chunk {"id": "body-0013", "role": "body", "section": "I-B Contributions and Organization", "weight": 1.0} -->

The paper has three main contributions. First, we extend the results in to output feedback. The expert and the learned policy read the same measurements before each action, so the LQG optimum is an appropriate reference for the learned closed loop. The policy reads standardized, zero-padded, and masked measurements, conditioned on the cost matrices and the noise covariances. The problem is formulated in Section II and the proposed method is described in Section III. Second, we characterize the class of finite-window controllers (Subsection IV-A). We show that the optimal LQG action is a linear function of the measurement window plus a remainder governed by the dynamics of the optimal controller. Third, we analyze the closed-loop excess cost (Subsection IV-B). We use a classical completion-of-squares identity to write the excess cost of any causal output-feedback policy as the weighted energy of its deviation from the optimal action along its own closed loop. The identity is classical. We use it to link the imitation error to the closed-loop cost and to obtain a per-rollout measure of sub-optimality that is nonnegative by construction.

<!-- chunk {"id": "body-0014", "role": "body", "section": "I-B Contributions and Organization", "weight": 1.0} -->

In addition, we validate the approach on 28 simulated systems (Section V). For seen systems, the median gap to the optimal cost is $0.4\%$. For unseen systems it is $1.0\%$ after fine-tuning.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

Consider the discrete-time LTI system where $x_{t}\in\mathbb{R}^{n_{x}}$ is the state, $u_{t}\in\mathbb{R}^{n_{u}}$ is the control input, and $y_{t}\in\mathbb{R}^{n_{y}}$ is the measured output at time $t$. The process disturbance $d_{t}\in\mathbb{R}^{n_{x}}$ and the measurement noise $v_{t}\in\mathbb{R}^{n_{y}}$ are independent and identically distributed processes. They are zero-mean Gaussian with covariances They are independent of each other and of the initial state $x_{0}\sim\mathcal{N}(0,\Sigma_{0})$. This is the standard LQG setting. The state is not measured. The control $u_{t}$ is computed before the output $y_{t}$ is processed.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

At time $t$ the controller therefore knows the past outputs $y_{0},\ldots,y_{t-1}$ and its own past inputs $u_{0},\ldots,u_{t-1}$. A causal output-feedback policy $\pi=\{\pi_{t}\}_{t\geq 0}$ maps this information to the control, $u_{t}=\pi_{t}(y_{0},\ldots,y_{t-1})$. The past inputs are functions of the past outputs under $\pi$, so they are not listed as separate arguments. The policy has to stabilize the plant while minimizing the infinite-horizon average cost where $Q\succeq 0$ and $R\succ 0$, and the expectation is over the disturbance, the noise, and the initial state. Unlike the deterministic LQR cost, $\mathcal{J}(\pi)$ does not depend on the initial condition, whose contribution vanishes in the time average.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

We assume that (i) $(A,B)$ is stabilizable, (ii) $(Q^{1/2},A)$ is detectable, (iii) $(C,A)$ is detectable, and (iv) $(A,\Sigma_{d}^{1/2})$ is stabilizable. This is the infinite-horizon, discrete-time LQG problem. The assumptions ensure that the optimal controller exists and stabilizes the plant.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

By the separation principle, the optimal policy $\pi^{\star}$ applies the LQR gain to a state estimate $\hat{x}_{t}$, where $P$ solves the control Algebraic Riccati Equation (ARE) The estimate $\hat{x}_{t}$ uses the outputs $y_{0},\ldots,y_{t-1}$. It is generated by the steady-state Kalman filter with the filter gain where $\Sigma$ is the steady-state covariance of the estimation error $x_{t}-\hat{x}_{t}$. It solves the dual ARE The optimal cost is (see, e.g.,) with $\mathcal{W}:=R+B^{\top}PB$. The first term is the cost of optimal state feedback under the disturbance, and the second is the price of partial observation.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

The expert in acts on $y_{0},\ldots,y_{t-1}$, so $u_{t}^{\star}=\pi^{\star}_{t}(y_{0},\ldots,y_{t-1})$. The learned policy defined below also uses the plant measurements, but only over a finite window. The closed loop with the optimal LQG policy, which uses all past measurement history, serves as a reference for the learned closed loop. The impact of using a finite measurement window in the learned policy is discussed in Subsection IV-A.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

Consider $N$ such LQG problems, whose state, input, and output dimensions $(n_{x}^{(i)},n_{u}^{(i)},n_{y}^{(i)})$ may differ, and where $\pi^{\star,(i)}$ is the optimal controller of problem $i$. The superscript identifies the problem instance. We omit it whenever one instance is fixed.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

We seek one universal policy with parameter vector $\phi\in\mathbb{R}^{n_{\phi}}$. It must stabilize every instance and come close to the optimal cost of each. The policy is a static map of the $w+1$ most recent past outputs, where $w\in\mathbb{N}$ sets the window length. It also receives the cost matrices and the noise covariances of the instance. Both are known to the designer. The policy receives no plant matrices $(A,B,C)$, no state estimate, and no past controls.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Problem Formulation", "weight": 1.0} -->

The design goal is the smallest total closed-loop sub-optimality over the $N$ instances, where $\mathcal{J}^{(i)}$ is the LQG cost of problem $i$. Every term is nonnegative, because $\pi^{\star,(i)}$ is optimal among all causal output-feedback policies and $\pi_{\phi}$ is one of them. We seek a policy $\pi_{\phi}$ that makes as small as possible. This policy also initializes the fine-tuned policies for unseen systems.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Method", "weight": 1.0} -->

We learn the universal policy by supervised imitation of optimal LQG controllers. Closed-loop rollouts of these controllers provide the training data. A shared representation brings the data of all instances to one standardized input format. A transformer realizes the policy, and unseen systems are handled by fine-tuning. A fuller account of the representation, the architecture, and the training is given.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Method", "weight": 1.0} -->

Fix an LQG problem $i\in\{1,\ldots,N\}$ with data $(A^{(i)},B^{(i)},C^{(i)},Q^{(i)},R^{(i)},\Sigma_{d}^{(i)},\Sigma_{v}^{(i)})$. We simulate the plant and in closed loop with its optimal controller $\pi^{\star,(i)}$ for $M$ independent draws of the initial state, the disturbances, and the measurement noise.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Method", "weight": 1.0} -->

This yields the length-$T_{\mathrm{tr}}$ ($T_{\mathrm{tr}}\in\mathbb{N}$) output and control sequences $\{y_{t}^{(i,j)}\}_{t=0}^{T_{\mathrm{tr}}-1}$ and $\{u_{t}^{(i,j)}\}_{t=0}^{T_{\mathrm{tr}}-1}$, $j=1,\ldots,M$. The recorded control $u_{t}^{(i,j)}$ is a function of $y_{0}^{(i,j)},\ldots,y_{t-1}^{(i,j)}$. These outputs are available to the learned policy at time $t$. The states and the state estimates are used only inside the simulation and are not recorded. The $N$ instances are drawn from mechanical, electrical, and robotic LTI systems, so that the training family is broad.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Method", "weight": 1.0} -->

We do not vary the plant parameters. The process disturbance and the measurement noise already drive every rollout away from the nominal trajectories. The noise covariances are fixed per system. An instance is the full tuple of plant, cost, and noise data. Changing the cost alone therefore yields a new instance with a different optimal controller. The cost changes the gain $K^{\star}$, and the noise covariances change the filter gain $L^{\star}$. We therefore vary the cost settings of every system. The policy receives $(Q,R,\Sigma_{d},\Sigma_{v})$ as input. It therefore learns how the optimal feedback depends on the cost and noise specification, instead of memorizing one fixed design.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Method", "weight": 1.0} -->

The data of different instances live in different spaces and on different scales. We bring them to one input format in four steps. In the first step, every system is standardized using its own statistics. We fix one problem $i$ and omit its superscript. Let $\mu_{y},\sigma_{y}\in\mathbb{R}^{n_{y}}$ be the entrywise mean and standard deviation of the recorded outputs, and let $\mu_{u},\sigma_{u}\in\mathbb{R}^{n_{u}}$ be the same statistics of the recorded controls. The statistics are pooled over all training trajectories of that system and are computed once. The standardized output and control of trajectory $j$ at time $t$ are where $\oslash$ is entrywise division and every entry of $\sigma_{y}$ and $\sigma_{u}$ is positive. The same statistics are used at inference to map the predicted control back to physical units.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Method", "weight": 1.0} -->

In the second step, all dimensions are brought to common sizes by zero-padding. Let $\mathrm{Pad}(\cdot,\,n)$ denote the operator that extends its argument with trailing zeros to dimension $n$, and let $n_{x}^{\mathrm{max}}:=\max_{i}n_{x}^{(i)}$, $n_{u}^{\mathrm{max}}:=\max_{i}n_{u}^{(i)}$, and $n_{y}^{\mathrm{max}}:=\max_{i}n_{y}^{(i)}$ be the largest dimensions in the family. The padded data are For $t\leq w$ the missing past outputs are also zero-padded, so that every window has length $w+1$.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Method", "weight": 1.0} -->

In the third step, the objective and the noise level are encoded. In all instances considered here these matrices are diagonal with positive entries, $Q=\mathrm{diag}(q)$, $R=\mathrm{diag}(r)$, $\Sigma_{d}=\mathrm{diag}(s_{d})$, and $\Sigma_{v}=\mathrm{diag}(s_{v})$, with $q,s_{d}\in\mathbb{R}^{n_{x}}_{>0}$, $r\in\mathbb{R}^{n_{u}}_{>0}$, and $s_{v}\in\mathbb{R}^{n_{y}}_{>0}$. The four vectors $(q,r,s_{d},s_{v})$ thus specify the objective and the noise statistics exactly. Their entries span many orders of magnitude across systems.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Method", "weight": 1.0} -->

We therefore apply the logarithm entrywise, which brings them to a comparable scale, and then zero-pad, The encodings form the vector $c:=\bar{q}\oplus\bar{r}\oplus\bar{s}_{d}\oplus\bar{s}_{v}$ of dimension $d_{c}=2n_{x}^{\mathrm{max}}+n_{u}^{\mathrm{max}}+n_{y}^{\mathrm{max}}$, where $\oplus$ denotes vector concatenation. The vector $c$ is attached to every padded output in the window, which gives the input of fixed size $(w+1)\times d_{\mathrm{in}}$ with $d_{\mathrm{in}}=n_{y}^{\mathrm{max}}+d_{c}$. The entries $\bar{q}$ and $\bar{s}_{d}$ refer to state coordinates that the policy never observes.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Method", "weight": 1.0} -->

They act as a descriptor of the objective and of the disturbance level within a system family, and the policy learns their effect on the optimal action from data.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Method", "weight": 1.0} -->

In the fourth step, padded control entries are excluded from the loss by the binary mask $\kappa:=\mathrm{Pad}(1_{n_{u}},\,n_{u}^{\mathrm{max}})$, where $1_{n}\in\mathbb{R}^{n}$ is the all-ones vector. A training sample is the triplet $(S_{t}^{(i,j)},\bar{u}_{t}^{(i,j)},\kappa^{(i)})$, with the current control as the target. The dataset $\mathcal{D}$ collects these triplets over all $t\in\{0,\dots,T_{\mathrm{tr}}-1\}$, trajectories $j\in\{1,\dots,M\}$, and problems $i\in\{1,\dots,N\}$.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Method", "weight": 1.0} -->

On the standardized data, the transformer implements the map $\bar{\pi}_{\phi}:\mathbb{R}^{(w+1)\times d_{\mathrm{in}}}\to\mathbb{R}^{n_{u}^{\mathrm{max}}}$ with parameter vector $\phi$. Its input is $S_{t}$, with the superscript $j$ omitted, and its output is the predicted standardized control $\hat{\bar{u}}_{t}=\bar{\pi}_{\phi}(S_{t})$. We use the architecture of and summarize it here.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Method", "weight": 1.0} -->

The rows of $S_{t}$ are embedded into width $d_{\mathrm{m}}$ by an affine map, and a learned positional matrix $\mathcal{P}\in\mathbb{R}^{(w+1)\times d_{\mathrm{m}}}$ is added to encode temporal order, where $W_{\mathrm{in}}\in\mathbb{R}^{d_{\mathrm{m}}\times d_{\mathrm{in}}}$ and $b_{\mathrm{in}}\in\mathbb{R}^{d_{\mathrm{m}}}$. A transformer block maps $H$ to an output of the same size. It applies multi-head self-attention with $h$ heads, a residual connection followed by layer normalization, a position-wise feed-forward network of width $d_{\mathrm{ff}}$ with GELU activation, and a second residual connection followed by layer normalization.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Method", "weight": 1.0} -->

We denote this map by $\mathrm{Block}(H)$. The policy uses $n_{\mathrm{b}}\in\mathbb{N}$ such blocks, each with its own parameters, applied in parallel to the same embedded sequence, The last row of each block output corresponds to the current time step. We write it as a column vector $z^{(\ell)}\in\mathbb{R}^{d_{\mathrm{m}}}$. These vectors are stacked and passed through one linear readout that produces the control, with $W_{\mathrm{out}}\in\mathbb{R}^{n_{u}^{\mathrm{max}}\times(n_{\mathrm{b}}d_{\mathrm{m}})}$ and $b_{\mathrm{out}}\in\mathbb{R}^{n_{u}^{\mathrm{max}}}$.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Method", "weight": 1.0} -->

All weights of the embedding, the positional matrix, the blocks, and the readout together form the parameter vector $\phi$. Self-attention lets the representation of the current time step weight the outputs in the window in a data-dependent way. This gives a single set of weights the flexibility to realize instance-dependent linear maps from the window to the action.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Method", "weight": 1.0} -->

The parameters are fitted by minimizing a masked Cauchy loss over mini-batches $\mathcal{B}$ of sample indices $(i,j,t)$ drawn from $\mathcal{D}$, where $\xi>0$ is a scale parameter and $\odot$ denotes the entrywise product. The mask removes the padded entries from the loss, and the logarithm limits the influence of large residuals. The optimizer is AdamW. The design objective is not optimized directly. The supervised loss serves as its stand-. Section IV relates the two.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Method", "weight": 1.0} -->

After training, the policy is placed in closed loop with the plant. At each time step the window of past outputs is standardized, padded, and joined with the encoding $c$ to form $S_{t}$. The control is applied. The newest output $y_{t}$ is then appended to the window. The physical control for problem $i$ is recovered by de-standardizing the first $n_{u}^{(i)}$ entries of the prediction, No state estimator runs alongside the policy, and no plant matrices are used. The only system-specific quantities at run time are the standardization statistics and the encoding $c$. During closed-loop operation, the window holds outputs generated by the learned policy rather than by the expert.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Method", "weight": 1.0} -->

A system outside the training family is handled by fine-tuning. We collect a small set of expert rollouts on that system, compute its standardization statistics from these rollouts, and update the trained weights on the resulting samples with the same loss. The result is a copy of the policy that is specialized to the new system.

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-A What a Window of Outputs Can Represent", "weight": 1.0} -->

The optimal LQG controller is a dynamic system, whereas the policy sees only $w+1$ outputs. We now make precise which part of the optimal action is available in the window. Fix an instance. Along an expert rollout, substituting $u_{t-1}^{\star}=-K^{\star}\hat{x}_{t-1}$ into gives a recursion driven by the outputs alone, Unrolling over the window and applying yields The first term is a linear function of the window. Its coefficients $K^{\star}F^{k}L^{\star}$ depend on the instance, and the plant matrices that determine them are not given to the policy. The transformer must infer them from the window and from the encoding $c$ within the structured family it is trained. This is the implicit identification step, and it now takes place on noisy data. The second term is the part of the optimal action that the window cannot see. For $t\leq w+1$ there is no remainder.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-A What a Window of Outputs Can Represent", "weight": 1.0} -->

The filter starts from $\hat{x}_{0}=0$, so the sum stops at $k=t-1$. For $t>w+1$ the remainder decays geometrically in $w$ whenever the spectral radius of $F$ is below one.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-A What a Window of Outputs Can Represent", "weight": 1.0} -->

The eigenvalues of $F$ are the poles of the optimal controller itself. They differ from the closed-loop poles, which are the eigenvalues of $A-BK^{\star}$ and of $A-L^{\star}C$. The window length $w$ trades approximation accuracy for computation, and the required length depends on the slowest controller mode. We treat $w$ as a design parameter.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-A What a Window of Outputs Can Represent", "weight": 1.0} -->

Relation also clarifies the role of past controls. A window of past outputs and past controls is an alternative input. The policy would remain a static map on that window, but its own past actions would then enter its input. Its remainder is governed by $A-L^{\star}C$, which is stable under the standing assumptions, whereas the remainder in is governed by $F$. Along expert rollouts, past controls are determined by past outputs, so they add no information. We use outputs only, so that the policy never feeds back its own actions, and leave the comparison for future work.

<!-- chunk {"id": "body-0044", "role": "body", "section": "IV-B Closed-Loop Excess Cost", "weight": 1.0} -->

The training loss measures the imitation error on expert rollouts, whereas the design objective concerns the cost of the learned closed loop. The following classical identity links the two. Fix an instance and write $\|z\|_{\mathcal{W}}^{2}:=z^{\top}\mathcal{W}z$, with $\mathcal{W}$ as.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

We evaluate the policy on the 28 simulated mechanical, electrical, and robotic LTI systems listed in Table I. The first 15 systems are seen during training, and the remaining 13 are unseen. The state dimension ranges from 2 to 12. The input and output dimensions range from 1 to 6. Each system measures only part of its state through $C$. The padded dimensions are $n_{x}^{\mathrm{max}}=12$, $n_{u}^{\mathrm{max}}=6$, and $n_{y}^{\mathrm{max}}=6$. All systems are discrete-time models with a sampling time of $0.02$ seconds. Initial states are drawn uniformly from a system-specific box. The covariance of this distribution is $\Sigma_{0}$. The noise covariances $\Sigma_{d}$ and $\Sigma_{v}$ are diagonal and fixed per system. Each system contributes nine cost settings from a $3\times 3$ palette over $(Q,R)$. The first $Q$ and $R$ palettes are the nominal diagonals.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

The other palettes scale each diagonal entry by a factor drawn log-uniformly between $1/3$ and $3$.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Seen Systems: 1. Simple Pendulum, 2. Two Link Arm, 3. Spring Damper, 4. Suspension System, 5. DC Motor, 6. Three Link Manipulator, 7. Differential Drive Robot, 8. SCARA Robot, 9. Omnidirectional Robot, 10. Cable Driven Robot, 11. Flexible Joint Robot, 12. Six DOF Manipulator, 13. Dual Arm Robot, 14. Double Integrator, 15. Lotka Volterra.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Unseen Systems: 16. Inverted Pendulum, 17. Segway Robot, 18. Asymmetric Oscillator, 19. Active Mass Damper, 20. Coupled Oscillators, 21. Damped Oscillator, 22. Triple Mass Spring, 23. Electromechanical Actuator, 24. Thermal System, 25. Fluid Tank, 26. Vibrating Beam, 27. Motor Generator, 28. Mechanical Linkage.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Expert rollouts of the optimal controllers on the 15 seen systems last up to $T_{\mathrm{tr}}=1250$ steps and stop at settling. Rollouts are added until each system has 750 thousand training windows, 11.25 million in total. The window length is $w=19$ steps. Each window holds the 20 most recent past outputs. A trajectory-level split holds out $5\%$ of the data for validation, and windows from a validation trajectory never appear in training. The policy has four parallel transformer blocks with embedding width 64, eight attention heads, and feed-forward width 256, for about 204 thousand parameters. The Cauchy scale is $\xi=1$. Training uses AdamW with peak learning rate $5\times 10^{-6}$, weight decay $10^{-5}$, gradient clipping at norm 2, and batch size 4096. It runs for two iterations of 500 epochs, about 12 hours on three NVIDIA A40 GPUs. For each unseen system we fine-tune the model of the trained policy.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

The demonstrations are expert rollouts from its nine cost settings with six initial conditions each and 500 steps per rollout. Fine-tuning runs two epochs of Adam with learning rate $10^{-4}$ and batch size 256. The standardization statistics of an unseen system come from the same rollouts. Seen systems use the shared policy and unseen systems use their fine-tuned models.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Consider instance $i$ and one rollout of horizon $T_{i}$ under the learned policy. Let $\hat{x}_{t}$ be the estimate of the Kalman filter driven by the outputs and the controls of this rollout. The *relative sub-optimality* of the rollout is where $(x_{t}^{\star},u_{t}^{\star})$ is the rollout of the optimal controller from the same initial state and with the same disturbance and noise realizations. The numerator is the sampled right-hand side of (26. ‣ IV-B Closed-Loop Excess Cost ‣ IV Analysis ‣ Generalizable Output Feedback Optimal Control via Transformers Without Explicit State Estimation")), so $\Delta^{(i)}$ is nonnegative by construction. The denominator is the realized optimal cost over the same horizon. Each system is evaluated on its nine trained cost settings with 25 random initial conditions each. This gives 225 rollouts per system and 6300 rollouts in total.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Each rollout runs for $T_{i}$ steps, at which the optimal rollout settles, or $T_{\max}=500$ when it does not settle within that time. The optimal rollout settles when its state changes by less than $5\times 10^{-3}$ per step for 15 consecutive steps.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

The distribution of $\Delta^{(i)}$ over the rollouts of every system is shown in Fig. 2. The Segway (unseen $\#17$) and the vibrating beam (unseen $\#26$) are the most challenging systems. They required a small extra fine-tuning budget, about 7 minutes each on an Apple M4 chip, against 5 minutes for all others. Their medians are $2.7\%$ and $2.3\%$. On the seen systems the pooled median is $0.4\%$. On the unseen systems the pooled median after fine-tuning is $1.0\%$. Over all 6300 rollouts of the 28 systems the pooled median is $0.6\%$. No divergence is observed within the evaluation in any of the rollouts.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Fig. 2: Relative sub-optimality Δ(i) of for each system in Table I. Boxes span the interquartile range. The line inside each box is the median. Whiskers extend from the 5th to the 95th percentile. Dots are outliers. Blue boxes show the seen systems and orange boxes show the unseen systems after fine-tuning. The values of the suspension system (seen #4) lie below 10−6, so its box collapses onto the lower limit of the axis.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Fig. 3shows representative closed-loop rollouts. Each panel compares the learned policy with the optimal LQG controller. Both controllers start from the same initial state and receive identical process and measurement noise. The left plot shows the states, the right plot the controls. In the top panel of Fig. 3, the base (before fine-tuning) policy reproduces the optimal output-feedback behavior on the three-link manipulator (seen $\#6$) almost exactly. In the bottom panel, the fine-tuned policy stabilizes the inverted pendulum (unseen $\#16$) and tracks the optimal trajectories closely.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Experimental Validation", "weight": 1.0} -->

Fig. 3: Closed-loop rollouts on the three-link manipulator (seen #6, top) and the inverted pendulum (unseen #16, fine-tuned, bottom). Solid lines show the optimal LQG controller. Dashed lines show the learned policy. Both receive identical noise.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Conclusions", "weight": 1.0} -->

This paper showed that a single transformer policy can serve a family of partially observed, noisy linear systems. The policy imitates optimal LQG controllers across systems with different dimensions, costs, and noise levels. At run time, the only inputs are a short window of noisy measurements and an encoding of $(Q,R,\Sigma_{d},\Sigma_{v})$. No plant matrices and no state estimator are needed. A finite-window analysis identified which part of the optimal action the window can represent. Moreover, we provided an exact identity to express the closed-loop excess cost as the energy of the deviation from the optimal action. Across 28 simulated systems, the median gap to the optimal cost is $0.4\%$ for seen systems and $1.0\%$ for unseen systems after fine-tuning. Over all rollouts it is $0.6\%$. No divergence is observed within the evaluation horizon. Future work includes closed-loop stability and near-optimality theoretical certificates in this output-feedback setting.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Statement on AI usage", "weight": 1.0} -->

Generative AI tools were used only for editing and proofreading. All technical content and conclusions were developed and verified by the authors.
