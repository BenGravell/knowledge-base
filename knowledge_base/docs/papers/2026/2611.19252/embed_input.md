<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Exploration as Feedback in Model Predictive Path Integral Control

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

This paper investigates how exploration affects closed-loop stability in model predictive path integral (MPPI) control. With a warm start, MPPI optimizes a control sequence by sampling candidates around the previous solution, and their covariance, the exploration covariance, is typically tuned to balance solution quality and computational cost. Small exploration is attractive because most samples then contribute to the solution, and existing stability analyses treat reduced exploration only as a bias toward the previous solution. Whether insufficient exploration can destabilize the closed loop has therefore remained open. We show that, for linear quadratic (LQ) problems with infinitely many samples, the exploration covariance also determines the feedback gain, i.e., how strongly MPPI updates the previous solution in response to the current state. With small exploration at a fixed temperature, MPPI nearly repeats the previous solution and fails to stabilize an exponentially unstable plant. Because a single covariance governs both exploration and feedback, stability and sample efficiency are in structural conflict: stabilization requires large exploration, which leaves few samples that contribute to the solution.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

To resolve this conflict, we propose Stabilizing Subspace MPPI (SS-MPPI), which computes the control inputs required for stabilization and samples only the rest. For LQ problems, SS-MPPI remains stable with small exploration and is thus sample-efficient. Simulations of an inverted pendulum and a quadruped robot confirm the analysis, showing that MPPI fails under small exploration, whereas SS-MPPI remains stable even with few samples.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Is exploration in sampling-based model predictive control (MPC) only a means of finding better solutions? Exploration is usually regarded as such and is tuned in terms of solution quality and computational cost. Model predictive path integral (MPPI) control, a representative sampling-based MPC method, solves a finite-horizon optimal control problem as probabilistic inference over control sequences. MPPI draws candidate control sequences from a Gaussian distribution centered at the nominal control sequence and updates the solution by weighting the candidates according to their costs. In this way, MPPI explores the space of control sequences to find a better solution than the nominal one. The covariance of this Gaussian distribution, which we call the *exploration covariance*, determines how widely the candidates spread around the nominal control sequence and, at the same time, how far the solution moves away from the nominal one. Within the finite-horizon optimization at one time step, this covariance is merely a hyperparameter that tunes how widely MPPI explores and how large the update is.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

MPPI, however, is usually implemented with a warm start. MPPI performs one update per time step and shifts the updated sequence by one step to form the next nominal control sequence. The finite-horizon optimizations at successive time steps are therefore not independent, since each update starts from the previous solution. In effect, the warm start turns MPPI into a dynamical controller that carries the previous control sequence as its internal state and forms a closed loop with the plant. *What, then, does exploration do in this closed loop across time steps?* In this paper, we show that exploration in MPPI with a warm start is not only a search for solutions but also *feedback* that stabilizes the closed loop. The exploration covariance determines which control sequences are explored at each time step. In a single optimization, the same covariance merely sets the size of the update; across time steps, however, this update corrects the nominal control sequence inherited from the previous time step, so its size acts as the feedback gain of the closed loop. A single covariance thus plays two roles at once; exploration within the horizon and feedback across time steps.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our central claim is that making this dual role explicit allows the stability and the sample efficiency of MPPI to be understood within a single framework. In particular, since one covariance carries both stabilization and exploration, the conflict between stability and sample efficiency is a structural problem, not a matter of hyperparameter tuning.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

The first contribution is to show theoretically that the exploration covariance of MPPI determines the feedback gain of the dynamical controller formed by the warm start. We establish this for linear quadratic (LQ) problems in the limit of infinitely many samples, where the MPPI update can be expressed as an interpolation between the warm-started nominal sequence and the exact MPC solution, that is, the exact minimizer of the same finite-horizon problem. The interpolation gain is set by the exploration covariance, i.e., large exploration brings the update close to exact MPC, whereas small exploration leaves it close to the warm start. In particular, for an exponentially unstable plant, too little exploration leaves the feedback insufficient and destabilizes the closed loop. For a fixed covariance shape and temperature, stabilization therefore requires exploration above a threshold. This instability persists even with infinitely many samples and is thus distinct from sampling error.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

The second contribution is to show that setting the exploration covariance involves a structural conflict between closed-loop stability and sample efficiency. Stabilization requires large exploration to strengthen the feedback. Enlarging the same covariance, however, causes the importance weights to degenerate. For LQ problems, we quantify this loss by an upper bound on the normalized effective sample size (ESS) expressed in terms of the feedback gain. Moreover, we show that the temperature enters both the closed loop and the bound only as a scale of the covariance, so tuning the temperature at a fixed feedback gain does not improve the bound.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

The third contribution is to propose Stabilizing Subspace MPPI (SS-MPPI), which resolves the conflict between stability and sample efficiency. Rather than sampling the entire control sequence, SS-MPPI computes its components in the directions required for closed-loop stabilization and samples only the remaining directions, thereby separating stabilization from exploration. For LQ problems, an appropriate choice of this stabilizing subspace keeps the closed loop stable with small exploration and brings the normalized ESS close to one. We further extend this construction to nonlinear models and test SS-MPPI on an inverted pendulum on a cart and a quadruped robot. The results show that SS-MPPI keeps the closed loop stable with small exploration and few samples.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Preliminary", "weight": 1.0} -->

We consider the finite-horizon optimal control problem where the horizon is a positive integer $T$, the state $x_{\tau}\in\mathbb{R}^{n}$ evolves from the initial state $\bar{x}\in\mathbb{R}^{n}$ under the control input $u_{\tau}\in\mathbb{R}^{m}$ by a map $f:\mathbb{R}^{n}\times\mathbb{R}^{m}\to\mathbb{R}^{n}$, and the cost function $J:\mathbb{R}^{n(T+1)}\times\mathbb{R}^{mT}\to[0,+\infty]$ evaluates the state and control input sequences.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Preliminary", "weight": 1.0} -->

The trajectory in is determined by $\bar{x}$ and the control sequence $U:=[u_{0}^{\top},\dots,u_{T-1}^{\top}]^{\top}\in\mathbb{R}^{d}$, $d:=mT$, whose first control input is $E_{0}U$, $E_{0}:=[I_{m}\ 0\ \cdots\ 0]$. The cost is thus a function $J(x,U)$ of the initial state $\bar{x}=x$ and $U$. At each time step $t$, MPC solves from the current state $\bar{x}=x_{t}$, applies the first control input of the solution to the plant, and repeats from the new state. We call the controller that applies the first control input of an exact minimizer of $J(x_{t},\cdot)$ *exact MPC*.

<!-- chunk {"id": "body-0012", "role": "body", "section": "MPPI", "weight": 1.0} -->

MPPI instead approximates the minimization by sampling, without derivatives. At the time step $t$, MPPI draws $K$ independent control sequences $U^{(k)}$ from the Gaussian prior $p=\mathcal{N}(\mu_{t|t-1},\Sigma)$ around the nominal control sequence $\mu_{t|t-1}\in\mathbb{R}^{d}$ with the exploration covariance $\Sigma\succ 0$. Each sample is weighted by the likelihood $w(U):=e^{-J(x_{t},U)/\lambda}$ with a temperature $\lambda>0$, and the weighted average $\hat{\mu}_{t|t}:=\sum_{k}\bar{w}_{k}U^{(k)}$ with the normalized weights $\bar{w}_{k}:=w(U^{(k)})/\sum_{j}w(U^{(j)})$ estimates the optimal control sequence.

<!-- chunk {"id": "body-0013", "role": "body", "section": "MPPI", "weight": 1.0} -->

The prior and the likelihood define the optimal control distribution $\pi(U\mid x_{t})\propto w(U)\,p(U)$, which we assume to be normalizable, with the mean

<!-- chunk {"id": "body-0014", "role": "body", "section": "Warm start and sample efficiency", "weight": 1.0} -->

MPPI applies $u_{t}=E_{0}\hat{\mu}_{t|t}$ and warm-starts the next update at $\mu_{t+1|t}=S\hat{\mu}_{t|t}$, where the nilpotent shift matrix $S\in\mathbb{R}^{d\times d}$ gives $SU=[u_{1}^{\top},\dots,u_{T-1}^{\top},0]^{\top}$. The subscripts $t|t$ and $t+1|t$ denote the control sequence after the update at the time step $t$ and before the next update. MPPI carries over only the mean and resets the covariance to the design parameter $\Sigma$ at every time step.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Warm start and sample efficiency", "weight": 1.0} -->

With the plant equal to the model $f$, the closed loop has the state $(x_{t},\mu_{t|t-1})$ and closes through the warm start as well as through the plant, and as $K\to\infty$ it becomes the deterministic system $x_{t+1}=f(x_{t},E_{0}\mu_{t|t})$, $\mu_{t+1|t}=S\mu_{t|t}$. For finite $K$, the estimate degenerates when a few samples carry most of the weight. We measure the sample efficiency by the almost sure limit of the normalized effective sample size (ESS) $1/(K\sum_{k}\bar{w}_{k}^{2})$, Since the prior is both the proposal and a factor of the target $\pi$, $\Sigma$ changes the target, not only the proposal.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Warm start and sample efficiency", "weight": 1.0} -->

How the exploration covariance $\Sigma$ determines the stability of this closed loop, and how this relates to the sample efficiency, has not been characterized.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

To characterize how the exploration covariance determines the closed-loop stability and the sample efficiency of MPPI, we first consider LQ problems. For a linear plant with quadratic costs, the cost $J(x,U)$ is quadratic in $U$, so the mean has a closed form and the closed-loop system becomes explicit. This LQ instance of is also the model of a smooth problem near an equilibrium, which Section 5.2 uses to treat nonlinear plants.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

In this instance, the cost function and the map in are where the weights $Q\in\mathbb{R}^{n\times n}$ and $R\in\mathbb{R}^{m\times m}$ satisfy $Q\succeq 0$ and $R\succ 0$, the matrices $A\in\mathbb{R}^{n\times n}$ and $B\in\mathbb{R}^{n\times m}$ form a stabilizable pair $(A,B)$, the pair $(A,Q)$ is detectable, and the terminal weight $P=P^{\top}\succeq 0$ is the stabilizing solution of the discrete algebraic Riccati equation (DARE) $P=Q+A^{\top}PA-A^{\top}PB(R+B^{\top}PB)^{-1}B^{\top}PA$.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

The terminal weight from the DARE is the standard choice of stabilizing MPC, under which the finite-horizon problem reproduces the infinite-horizon LQ regulator for every horizon. The horizon therefore plays no role in the stability of exact MPC, and any instability of MPPI comes from its update.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

In this setting, exact MPC is the LQ regulator. The predicted state trajectory is linear in the state $x$ and the control sequence $U$, so the cost is quadratic in $U$, where $M\succ 0$ and $N$ are given in Appendix A.1 and $c(x)$ does not depend on $U$. We call $M$ the curvature, the control-side counterpart of the posterior curvature in estimation, which decides how sharply the measurements determine the estimate. The minimizer of is $U^{\star}(x)=-Fx$ with the gain $F:=M^{-1}N$. The first input of $U^{\star}(x)$ is that of the LQ regulator for every $T\geq 1$, $E_{0}F=K_{\mathrm{lq}}:=(R+B^{\top}PB)^{-1}B^{\top}PA$ (Appendix A.1).

<!-- chunk {"id": "body-0021", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

To characterize the closed-loop system of MPPI, we derive the mean. Completing the square in gives $J(x,U)=(U-U^{\star}(x))^{\top}M(U-U^{\star}(x))+x^{\top}Px$ (Appendix A.1), so the likelihood $w$ is a Gaussian function centered at the control sequence $U^{\star}(x_{t})$ of exact MPC with the precision $\alpha M$, where $\alpha:=2/\lambda$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

With the prior precision $\Sigma^{-1}$, the mean is therefore the precision-weighted average of the nominal control sequence $\mu_{t|t-1}$ and $U^{\star}(x_{t})$, written as the update where the weight $\Gamma=(\Sigma^{-1}+\alpha M)^{-1}\Sigma^{-1}$ of $\mu_{t|t-1}$ is the share of the prior precision in the total precision. We call $\mu_{t|t-1}$ the memory, since it carries the past through the warm start. The update feeds back the gap between the memory and exact MPC with the gain $I-\Gamma$, which we call the feedback gain, so MPPI follows its memory for a small covariance and exact MPC for a large one.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

The covariance counts as small or large only relative to the curvature, since $\Gamma$ depends on the product $\alpha\Sigma M$ alone. To compare the two precisions by direction, we whiten the prior by the change of coordinates $\Sigma^{-1/2}U$, in which the prior has the precision $I$, the likelihood has the precision $\hat{S}:=\alpha\Sigma^{1/2}M\Sigma^{1/2}$, and $\Gamma$ becomes $(I+\hat{S})^{-1}$. In the eigendirection of $\hat{S}$ with the eigenvalue $s_{i}$, the likelihood is $s_{i}$ times as precise as the prior, so exact MPC and the memory have the weights $\kappa_{i}:=s_{i}/(1+s_{i})$ and $1-\kappa_{i}$. We call $\kappa_{i}$ the regulator weights since exact MPC is the regulator.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

In this setting, MPPI with the warm start is a linear dynamical controller. Since $U^{\star}(x_{t})=-Fx_{t}$, the mean is $\mu_{t|t}=\Gamma\mu_{t|t-1}-\Lambda x_{t}$ with the gain $\Lambda:=(I-\Gamma)F$, so the exploration covariance sets the gains of the controller through the weight $\Gamma$.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Stability and Sample Efficiency of MPPI for LQ Problems", "weight": 1.0} -->

Combining the mean with the plant $x_{t+1}=Ax_{t}+BE_{0}\mu_{t|t}$ and the warm start $\mu_{t+1|t}=S\mu_{t|t}$, we obtain the closed-loop system of the plant and MPPI with infinitely many samples, the system of Section 3 in this setting, where the augmented state $\xi_{t}:=(x_{t},\mu_{t|t-1})\in\mathbb{R}^{n+d}$ collects the plant state and the memory.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Sketch", "weight": 1.0} -->

\(a\) Every $s_{i}$ is proportional to $\eta$, so $\Gamma\to I$ and $\Lambda\to 0$ as $\eta\to 0$, and $\Gamma\to 0$ and $\Lambda\to F$ as $\eta\to\infty$, where $E_{0}F=K_{\mathrm{lq}}$. Both limits are block triangular, and their lower-right blocks $S$ and $0$ are nilpotent. (b) The spectral radius $\rho(\mathcal{A}(\eta\Sigma_{0}))$ is continuous in $\eta$ and tends to $\rho(A)>1$ as $\eta\to 0$ and to $\rho(A-BK_{\mathrm{lq}})<1$ as $\eta\to\infty$ (Appendix A.2).

<!-- chunk {"id": "body-0027", "role": "body", "section": "Sketch", "weight": 1.0} -->

∎ Theorem 2 shows that the exploration covariance moves the controller from replaying its memory with the plant in open loop to the regulator $u_{t}=-K_{\mathrm{lq}}x_{t}$. For $\rho(A)>1$, the exploration must therefore exceed a threshold, although the stable set need not be an interval since the spectral radius need not be monotone in $\eta$. At each state and memory, more samples only bring the update of MPPI closer to the closed-loop system, which is unstable below the threshold (Appendix A.2).

<!-- chunk {"id": "body-0028", "role": "body", "section": "Sketch", "weight": 1.0} -->

The same covariance also sets the sample efficiency, as the following proposition shows.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Sketch", "weight": 1.0} -->

Both moments in are Gaussian integrals (Appendix A.3). Their determinant factors give $\prod_{i}(1+2s_{i})^{1/2}/(1+s_{i})$, which is the product in since $1+2s=(1+s)^{2}-s^{2}$, and their exponents give a factor at most one, with equality if and only if $\mu_{t|t-1}=U^{\star}(x_{t})$. ∎ Theorem 2 and Proposition 3 show that the feedback and the inference pull the exploration covariance in opposite directions, which we call the conflict between stability and sample efficiency.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Sketch", "weight": 1.0} -->

Closed forms of the ESS are known for Gaussian importance sampling, and the point here is that the factors of the bound are set by the regulator weights of Theorem 2. Enlarging the covariance raises every weight $\kappa_{i}$, which a plant with $\rho(A)>1$ needs by Theorem 2(b), and lowers every factor $(1-\kappa_{i}^{2})^{1/2}$, which vanishes as $\kappa_{i}\to 1$. The loss of ESS at the threshold depends on the plant and can be nearly total (Appendix B). For an isotropic covariance, the weights are largest in the stiff directions of the cost, the eigendirections of $M$ with large eigenvalues, so the ESS collapses there first. Neither more samples nor the temperature lifts the bound at a fixed gain, since the temperature enters and only through the product $\alpha\Sigma$ (Appendix A.3).

<!-- chunk {"id": "body-0031", "role": "body", "section": "Stabilizing Subspace MPPI", "weight": 1.0} -->

To resolve the conflict shown in Section 4, this section proposes Stabilizing Subspace MPPI (SS-MPPI), as shown in Figure 1. In the directions where stability requires large regulator weights, SS-MPPI minimizes the cost instead of sampling, so that these weights no longer reduce the ESS. Formally, SS-MPPI places an improper flat prior proportional to one on a subspace containing these directions, the stabilizing subspace, integrates over the subspace analytically, and samples the rest with a small covariance. By Theorem 2, the flat prior, the limit of large exploration, makes the stabilizing subspace carry the feedback, and the computed coordinates drop out of the bound.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Stabilizing Subspace MPPI", "weight": 1.0} -->

In Section 5.1, we specialize $\mathcal{H}$ to the span of the first few control inputs, as illustrated in Figure 1. SS-MPPI computes the mean of in which only the sampled coordinates have a Gaussian prior, with the exploration covariance $\Sigma_{s}\succ 0$ around their nominal value $m_{t|t-1}$ replacing $\mu_{t|t-1}$ since the flat prior has no center. The controller applies $u_{t}=E_{0}U_{t|t}$ from the mean $U_{t|t}$ and keeps $m_{t+1|t}=V_{s}^{\top}SU_{t|t}$ as the memory.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Extension to nonlinear plants", "weight": 1.0} -->

The integral over the computed coordinates then has no closed form, so SS-MPPI replaces the marginal of by the profile, weighting each sample by the cost at the minimizer $z_{h}^{\star}$, and approximates the minimizer by one Gauss--Newton step. For this step, the cost is $J(x,U)=\|\mathcal{R}(x,U)\|^{2}$, where the residual map $\mathcal{R}:\mathbb{R}^{n}\times\mathbb{R}^{d}\to\mathbb{R}^{q}$ is of class $C^{2}$ and stacks the residuals of the states and the inputs along the predicted state trajectory. The residual is linearized at the full warm start $\mu_{t|t-1}$, which SS-MPPI therefore keeps as the memory.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Extension to nonlinear plants", "weight": 1.0} -->

With $r_{0}:=\mathcal{R}(x_{t},\mu_{t|t-1})$ and $H:=\partial\mathcal{R}/\partial U(x_{t},\mu_{t|t-1})$, each sample consists of a perturbation $\delta_{s}\sim\mathcal{N}(0,\Sigma_{s})$ and the Gauss--Newton step and the sample $U=\mu_{t|t-1}+V_{s}\delta_{s}+V_{h}\delta_{h}$ is weighted by its cost $J(x_{t},U)$. In the LQ setting of Section 4, where $\mathcal{R}$ is affine in $U$, the step is exact, and the controller with infinitely many samples is the mean of (Appendix A.6). The controller takes the stabilizing subspace and the terminal weight from a linearization (Algorithm 5.2).

<!-- chunk {"id": "body-0035", "role": "body", "section": "Extension to nonlinear plants", "weight": 1.0} -->

The following proposition transfers the stability condition of Theorem 4 at the linearization to the nonlinear closed-loop system.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Numerical Experiments", "weight": 1.0} -->

This section verifies the analysis and evaluates SS-MPPI with finitely many samples. On an inverted pendulum on a cart, near the upright equilibrium where the theory applies, we verify the threshold of Theorem 2, the bound of Proposition 3, and the stability of SS-MPPI at small exploration. On a Go2 quadruped, we test whether the subspace selected at standing stabilizes walking with few samples. We compare SS-MPPI with two baselines: MPPI with $\Sigma=\sigma^{2}I$ and CoVO-MPC, which shapes the covariance as $\Sigma\propto M^{-1/2}$ with the determinant of $\sigma^{2}I$, to test whether shaping the covariance alone resolves the conflict. All three use the same cost, temperature, horizon, and DARE terminal weight at the linearization, with the models and settings in Appendices B and C.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Inverted pendulum", "weight": 1.0} -->

The control objective is to stabilize the pendulum at its upright equilibrium, whose linearization has the unstable pole $1.08$. To exclude sampling error and nonlinearity, we first sweep $\sigma^{2}$ from $10^{-4}$ to $10$ on this linearization and compute the spectral radius of and the bound at zero gap, which matches Monte Carlo to one percent (Figure 2(a,b)). MPPI is stable only above the threshold $\sigma^{2}=0.033$, as Theorem 2(b) predicts, while its ESS falls below one half at $\sigma^{2}=2.0$. CoVO-MPC raises the ESS but moves the threshold tenfold to $\sigma^{2}=0.33$, so shaping the covariance trades stability for sample efficiency. SS-MPPI, which computes the first input ($k_{b}=1$), is stable throughout with the ESS above $0.6$, so a single computed input removes the threshold.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Inverted pendulum", "weight": 1.0} -->

To test whether the threshold persists with finitely many samples, we next run the nonlinear model for 1000 time steps from an initial angle of $0.05$ rad over ten seeds and count the failures, defined as $|\theta|>\pi/2$ (Figure 2(c)). MPPI fails for all ten seeds when $\sigma^{2}\leq 0.032$ and for none when $\sigma^{2}\geq 0.1$, for $K=64$, $256$, and $1024$. The threshold thus persists, and more samples do not compensate for insufficient exploration. CoVO-MPC with $K=256$ fails for $\sigma^{2}$ up to $0.32$, again close to its predicted threshold, whereas SS-MPPI with $K=256$ does not fail at any tested value.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Quadruped", "weight": 1.0} -->

To test whether SS-MPPI maintains closed-loop stability far from equilibrium, where Proposition 6 provides no guarantee, we make a Unitree Go2 walk forward at $0.5$ m/s in the Genesis simulator, using the prediction model and cost described in Appendix C. Because walking has no fixed equilibrium, the stabilizing subspace and terminal weight are computed once from the linearization about the standing configuration, for which Algorithm 5.2 selects the first two input blocks. We run each controller for $12$ s over five seeds and measure the distance traveled and the maximum pitch, which we use as an indicator of instability, while sweeping the exploration variance and the number of samples (Figure 3 and Table 1).

<!-- chunk {"id": "body-0040", "role": "body", "section": "Quadruped", "weight": 1.0} -->

MPPI without the terminal weight (denoted MPPI w/o $P$) pitches forward. The terminal weight enables MPPI to walk steadily, with the pitch below $10^{\circ}$, at $\sigma^{2}=1$, but reduces the ESS at $\sigma^{2}=0.1$ from $0.63$ to $0.012$. Since $P$ increases the curvature $M$, the conflict of Section 4 reappears in walking. MPPI and CoVO-MPC stand still or fall for $\sigma^{2}\leq 0.1$ and walk steadily only for $\sigma^{2}\geq 1$. SS-MPPI walks for every variance from $10^{-3}$ to $3$, walks steadily from $0.3$ to $3$, and covers up to $5.1$ m, so the subspace selected at standing removes the threshold in walking within the tested range.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Quadruped", "weight": 1.0} -->

Next, to test whether SS-MPPI needs fewer samples, we reduce $K$ at $\sigma^{2}=\sigma_{s}^{2}=1$, where all controllers with $P$ walk steadily. At $K=16$, MPPI and CoVO-MPC lose over a third of their distance and reach pitches of about $10^{\circ}$, whereas SS-MPPI maintains its distance at about $5^{\circ}$. This gain is not due to more rollouts: SS-MPPI with $K=16$ evaluates $257$ rollouts per step, yet walks farther than MPPI with $K=256$ ($3.46$ m) or $1024$, though at higher computational cost (Appendix C). Without sampling, SS-MPPI walks only $2.54$ m, while computing the full sequence ($k_{b}=T$) yields $3.45$ m versus $4.68$ m with $K=1024$, so sampling the remaining coordinates is essential.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Conclusion", "weight": 1.5} -->

In this work, we have shown that exploration in MPPI with the warm start acts as feedback. For LQ problems with infinitely many samples, the exploration covariance sets the closed-loop feedback gain, so an exponentially unstable plant requires exploration above a threshold, whereas the same covariance lowers the bound on the ESS. This conflict between stability and sample efficiency is structural, and more samples do not resolve it. The proposed SS-MPPI resolves it by computing the control sequence in a stabilizing subspace and sampling the rest, and it kept the closed loop stable at small exploration and with few samples on an inverted pendulum and a quadruped robot.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Generative AI Use", "weight": 1.0} -->

Anthropic's Claude was used to assist in writing the experiment code and to improve readability. The authors reviewed and verified all AI-assisted content and take responsibility for the paper.
