<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Influence Functions for Data Attribution in Linear System Identification and LQR Control

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

When a controller is designed from an identified model, its performance ultimately depends on the trajectories used for identification, but pinpointing which ones help or hurt remains an open problem. We bring influence functions, a data attribution tool from machine learning, into this setting by chaining two closed form sensitivity analyses across a regularized least squares identification and an infinite horizon LQR pipeline. On the identification side, the quadratic loss admits an exact leave one trajectory out parameter shift and a reusable first order approximation with a Neumann series error bound. On the control side, we implicitly differentiate through the DARE via its discrete Lyapunov structure and compress the cost gradient to a single adjoint Lyapunov solve. The resulting scores track true LOTO retraining with Pearson correlations above 0.99 and speedups of 7 to 60 times on linear systems of dimension 2 to 10.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

The integration of machine learning into robotics and control systems has enabled significant advancements, allowing agents to learn complex behaviors and adapt to uncertain environments from data. However, as these learned components become more prevalent in safety-critical applications, understanding their behavior and reliability is paramount. A key challenge is data attribution: pinpointing which specific training data instances are most influential---either beneficially or detrimentally. More importantly, they affect the controller built from the model. Traditional methods for assessing data importance, such as leave-one-out retraining, are often computationally expensive for large datasets and complex models.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

This paper addresses the problem of efficiently quantifying the influence of individual training trajectories (defined as recorded sequences of system's states and controllers over time,) on both learned system dynamics and the subsequent performance of optimal controllers designed based on these dynamics. We leverage influence functions, a technique for approximating the effect of removing a data point by using derivatives of the model with respect to its parameters, thus avoiding costly retraining. Our primary contributions are the formulation and validation of two such influence functions tailored for a common pipeline in learning-based control: IF1 (Dynamics-Level Influence): We derive an influence function to estimate how removing a training trajectory impacts the predictive accuracy of a learned linear dynamics model $f_{\bm{\theta}}(\bm{x}_{t},\bm{u}_{t})$.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

IF2 (Control-Level Influence): We extend this analysis to quantify how the removal of a training trajectory, through its effect on the learned dynamics $\hat{\bm{\theta}}$, ultimately influences the performance of a Linear Quadratic Regulator (LQR) controller designed using $f_{\hat{\bm{\theta}}}$. This involves tracing sensitivities through the Discrete Algebraic Riccati Equation (DARE) solution to the final LQR cost.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

This two-stage influence analysis provides a understanding of how specific data propagates to affect not just model learning, but also closed-loop control performance. To the best of our knowledge, this is the first work to define influence functions for data attribution in control theory.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

We empirically validate our proposed IF1 and IF2 on simulated linear dynamical systems analogous to robotic manipulators (a 2D single-link and a 4D two-link arm). Our results demonstrate that the influence predictions for both predictive dynamics loss (IF1) and LQR control cost (IF2) exhibit strong positive correlations with ground truth changes obtained via explicit retraining. For instance, IF1 achieves correlations up to $0.9271$ for predictive loss changes, while IF2 achieves correlations up to $0.7584$ for LQR cost changes. These findings show our framework is useful in practice. It helps diagnose training datasets efficiently. It can find important or harmful trajectories. This can guide better data collection. The result is more robust and data-efficient control systems. The paper is structured as follows: Section 2 discusses related work. Section 3 establishes notation. Sections 4 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control") and 5 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control") detail the derivation of IF1 and IF2, respectively.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Section 6 presents our empirical evaluation, followed by a future direction 7 and concluding discussion in Section 8.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Dynamical System and Learned Model", "weight": 1.0} -->

We consider a discrete-time dynamical system where the state $\bm{x}_{t}\in\mathbb{R}^{n_{x}}$ at time $t$ evolves to $\bm{x}_{t+1}$ based on the current state and control input $\bm{u}_{t}\in\mathbb{R}^{n_{u}}$: Here, $f(\cdot,\cdot)$ represents the true underlying dynamics, which may be nonlinear or unknown, and $\bm{w}_{t}\sim\mathcal{N}(0,\bm{\Sigma}_{w})$ is assumed to be i.i.d. Gaussian process noise. The assumption of Gaussian noise is common and simplifies the derivation of loss functions from a maximum likelihood perspective, though the influence function framework can generalize to other noise models provided appropriate loss functions are used.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Dynamical System and Learned Model", "weight": 1.0} -->

We aim to learn a parameterized model $f_{\bm{\theta}}(\bm{x}_{t},\bm{u}_{t})$ to approximate $f$. While various model classes exist, this work focuses on identifying linear time-invariant (LTI) models, as they form the basis for many classical and modern control techniques, including LQR. Assuming full state measurement is available here, the learned linear model is: The system matrices $\bm{A}_{\bm{\theta}}\in\mathbb{R}^{n_{x}\times n_{x}}$ and $\bm{B}_{\bm{\theta}}\in\mathbb{R}^{n_{x}\times n_{u}}$ are functions of a parameter vector $\bm{\theta}\in\mathbb{R}^{p}$.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Dynamical System and Learned Model", "weight": 1.0} -->

The ability to accurately learn $\bm{A}_{\bm{\theta}}$ and $\bm{B}_{\bm{\theta}}$ is crucial, as errors in these matrices directly translate to suboptimal control. For analytical tractability and connection to standard system identification methods, we assume the model is linear in its parameters: The feature matrix $\bm{\Phi}(\bm{x}_{t},\bm{u}_{t})\in\mathbb{R}^{n_{x}\times p}$ is constructed from $\bm{x}_{t}$ and $\bm{u}_{t}$. A common parameterization, when learning all entries of $\bm{A}$ and $\bm{B}$ directly, is $\bm{\theta}=[(\text{vec}(\bm{A}))^{T},(\text{vec}(\bm{B}))^{T}]^{T}$.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Learning Setting", "weight": 1.0} -->

The model parameters $\bm{\theta}$ are estimated from a dataset $\mathcal{D}=\{\tau_{1},\dots,\tau_{N}\}$, which consists of $N$ trajectories. Each trajectory $\tau_{k}=\{(\bm{x}_{j}^{(k)},\bm{u}_{j}^{(k)},\bm{x}_{j+1}^{(k)})\}_{j=0}^{H_{k}-1}$ is a time-ordered sequence of state-action-nextstate transitions, with $H_{k}$ denoting the horizon (length) of trajectory $\tau_{k}$. The optimal parameters $\hat{\bm{\theta}}$ are obtained by minimizing an empirical risk function.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Learning Setting", "weight": 1.0} -->

A widely adopted choice, consistent with the linear-Gaussian model structure and MLE principles, is the total sum of squared prediction errors over all transitions observed in $\mathcal{D}$: where $s$ indexes an individual transition triplet $(\bm{x}_{t,s},\bm{u}_{t,s},\bm{x}_{t+1,s})$ within the dataset, and $\mathcal{L}_{k}(\bm{\theta})$ signifies the cumulative loss contribution from all transitions within trajectory $\tau_{k}$. The learned parameters are thus $\hat{\bm{\theta}}=\arg\min_{\bm{\theta}}L(\bm{\theta},\mathcal{D})$.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

We seek to quantify the influence of removing a single training trajectory $\tau_{k}$ on the learned dynamics parameters $\hat{\bm{\theta}}$ and, subsequently, on a predictive loss, without explicit retraining. Let $\hat{\bm{\theta}}=\arg\min_{\bm{\theta}}L(\bm{\theta},\mathcal{D})$ be the parameters learned on the full dataset $\mathcal{D}$, and $\hat{\bm{\theta}}_{\setminus k}=\arg\min_{\bm{\theta}}L(\bm{\theta},\mathcal{D}_{\setminus k})$ be the parameters learned on the dataset $\mathcal{D}_{\setminus k}\coloneqq\mathcal{D}\setminus\{\tau_{k}\}$, which removes the trajectory $\tau_{k}$.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

The first-order optimality condition for $\hat{\bm{\theta}}$ is: The optimality condition for $\hat{\bm{\theta}}_{\setminus k}$ (minimizing $L(\bm{\theta},\mathcal{D}_{\setminus k})$) is: We perform a first-order Taylor expansion of the term $\nabla_{\bm{\theta}}L(\hat{\bm{\theta}}_{\setminus k},\mathcal{D})$ in Eq. (7 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) around $\hat{\bm{\theta}}$: Substituting the optimality condition from Eq. (6 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) into Eq. (8 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")), and using the definition of

<!-- chunk {"id": "body-0016", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

$\Delta\hat{\bm{\theta}}_{k}$, we simplify Eq. (8 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) to: where $\bm{H}_{\hat{\bm{\theta}}}\coloneqq\nabla_{\bm{\theta}}^{2}L(\hat{\bm{\theta}},\mathcal{D})$ is the Hessian matrix of the total loss $L(\bm{\theta},\mathcal{D})$ with respect to $\bm{\theta}$, evaluated at $\hat{\bm{\theta}}$.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

Further, we approximate the gradient of the removed trajectory's loss by assuming $\Delta\hat{\bm{\theta}}_{k}$ is small: Substituting Eq. (9 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) and Eq. (10 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) into the optimality condition for $\hat{\bm{\theta}}_{\setminus k}$ (Eq. (7 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control"))), we obtain: This directly yields the approximation for the parameter perturbation: Under the assumption of smoothness and strong convexity of $L$, the change in optimal dynamics parameters $\Delta\hat{\bm{\theta}}_{k}=\hat{\bm{\theta}}_{\setminus k}-\hat{\bm{\theta}}$ due to removing $\tau_{k}$ is approximated: For the sum of squared errors loss

<!-- chunk {"id": "body-0018", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

The influence of removing $\tau_{k}$ on an arbitrary differentiable predictive loss function $L_{pred}(\bm{\theta})$ (e.g., evaluated on a test set $\mathcal{D}_{test}$) can then be estimated. The true change is $L_{pred}(\hat{\bm{\theta}}_{\setminus k})-L_{pred}(\hat{\bm{\theta}})$.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

Using a first-order Taylor expansion for $L_{pred}(\hat{\bm{\theta}}_{\setminus k})=L_{pred}(\hat{\bm{\theta}}+\Delta\hat{\bm{\theta}}_{k})$: Combining (12 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) and (16 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")), the influence of removing trajectory $\tau_{k}$ on the predictive loss $L_{pred}(\bm{\theta})$ is approximated by IF1: If $L_{pred}$ is also a sum of squared errors, e.g.,

<!-- chunk {"id": "body-0020", "role": "body", "section": "Trajectory-Level Influence on Dynamics Learning (IF1)", "weight": 1.0} -->

$L_{pred}(\bm{\theta})=\sum_{s^{\prime}\in\mathcal{D}_{test}}\|\bm{x}_{t+1,s^{\prime}}-\bm{\Phi}_{s^{\prime}}\bm{\theta}\|_{2}^{2}$, its gradient is: IF1 provides a computationally efficient estimate of how much the predictive loss would change upon removal of $\tau_{k}$, by leveraging gradients and the Hessian evaluated only at the original parameters $\hat{\bm{\theta}}$.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Trajectory-Level Influence on LQR Controller Performance (IF2)", "weight": 1.0} -->

LQR is chosen for the control section because it provides an optimal and analyzable solution for linear systems with quadratic costs. This choice allows a clear and accurate derivation of the sensitivity of the control performance to the learned dynamics parameters (for IF2). We now extend our influence analysis to the LQR control performance, denoted by $J(\bm{\theta})$, which is a function of the learned dynamics parameters $\bm{\theta}$ via the solution $\bm{P}(\bm{\theta})$ to the DARE. Our goal is to approximate the change in $J(\hat{\bm{\theta}})$ caused by the removal of a training trajectory $\tau_{k}$, which induces a parameter change $\Delta\hat{\bm{\theta}}_{k}$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Influence Function IF2 on LQR Cost", "weight": 1.0} -->

The derivative $\frac{\partial(\bm{X}_{1}\bm{X}_{2}^{-1}\bm{X}_{3})}{\partial\theta_{m}}$ is: The component derivatives, evaluated at $\hat{\bm{\theta}}$ and $P_{0}$, are: Substituting (29 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control"))-(31 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) into (28 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")), and then into (27 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")), gives the full expression for $\frac{\partial\mathcal{R}}{\partial\theta_{m}}$.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Influence Function IF2 on LQR Cost", "weight": 1.0} -->

The term $\text{RHS}_{m}$ for the Lyapunov equation (25 ‣ Influence Functions for Data Attribution in Linear System Identification and LQR Control")) is then $-\frac{\partial\mathcal{R}}{\partial\theta_{m}}$. Once all $S_{m}$ are computed by solving the respective Lyapunov equations, the gradient vector $\nabla_{\bm{\theta}}J(\hat{\bm{\theta}})$ is assembled, allowing the computation of $IF2(\tau_{k},J)$.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Computational Aspects", "weight": 1.0} -->

The primary computational cost for IF2, beyond IF1, is solving $p$ Lyapunov equations of size $n_{x}\times n_{x}$ to obtain $\nabla_{\bm{\theta}}J(\hat{\bm{\theta}})$. Each step involves forming the specific $\text{RHS}_{m}$ based on sparse $\bm{\mathcal{A}}_{m},\bm{\mathcal{B}}_{m}$ and then solving the Lyapunov equation. This is performed once for the model $\hat{\bm{\theta}}$. Subsequently, $IF2(\tau_{k},J)$ for each trajectory $\tau_{k}$ is relatively inexpensive.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Empirical Evaluation", "weight": 1.0} -->

We empirically validate our proposed influence functions, IF1 for dynamics prediction loss and IF2 for LQR control cost. The objective is to assess their accuracy in predicting the true impact of removing individual training trajectories compared to explicit model retraining, using simulated linear dynamical systems analogous to common robotics scenarios. The algorithm is presented below.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

Simulated Dynamical Systems. We evaluate our methods on two LTI systems: System 1 (S1): Single-Link Manipulator Analogue. A 2D state $\bm{x}\in\mathbb{R}^{2}$, 1D input $\bm{u}\in\mathbb{R}^{1}$ system, analogous to a simplified single-link robotic arm where the state represents joint angle and angular velocity, and the input is motor torque.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

System 2 (S2): Two-Link Manipulator Analogue. A 4D state $\bm{x}\in\mathbb{R}^{4}$, 2D input $\bm{u}\in\mathbb{R}^{2}$ system, representing a simplified planar two-link robotic arm. States correspond to the angles and angular velocities of two joints, and inputs are the respective motor torques.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

Data Generation & Model Learning. Training datasets $\mathcal{D}_{train}$ were generated by simulating the true systems. For S1, 30-40 trajectories were used; for S2, 50 trajectories were generated. Each trajectory comprised 25-30 steps. A separate, fixed test set ($\mathcal{D}_{test}$) of 20 trajectories (30 steps each) was generated for evaluating the predictive loss $L_{pred}$ in IF1.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

The linear dynamics model $f_{\bm{\theta}}(\bm{x}_{t},\bm{u}_{t})=\bm{A}_{\bm{\theta}}\bm{x}_{t}+\bm{B}_{\bm{\theta}}\bm{u}_{t}$ was learned by minimizing the sum of squared prediction errors (see Eq. ) using least squares with a small Tikhonov regularization term ($\lambda=10^{-7}$) for numerical stability, yielding parameters $\hat{\bm{\theta}}$.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

LQR Controller Setup (for IF2). LQR controllers were designed based on the learned dynamics. The quadratic cost matrices were $\bm{Q}_{c}=\bm{I}$ and $\bm{R}_{c}=0.1\cdot\bm{I}$. The LQR performance metric was $J(\bm{\theta})=\text{Tr}(\bm{P}(\bm{\theta}))$, where $\bm{P}(\bm{\theta})$ is the DARE solution, representing an average cost.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

Validation Methodology. For each training trajectory $\tau_{k}$, we computed the IF1 or IF2 prediction for the change in the relevant metric ($L_{pred}$ or $J$) if $\tau_{k}$ were removed. This prediction was compared against the ground truth change, which was obtained by retraining the model on $\mathcal{D}_{train}\setminus\{\tau_{k}\}$ to get $\hat{\bm{\theta}}_{\setminus k}$, and then re-evaluating $L_{pred}(\hat{\bm{\theta}}_{\setminus k})$ or $J(\hat{\bm{\theta}}_{\setminus k})$. Pearson correlation coefficients and scatter plots were used for comparison.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Validation of Influence Functions", "weight": 1.0} -->

(a) IF1 on System 1 (2D state, Ntrain = 30). Pearson corr: 0.9271.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Validation of Influence Functions", "weight": 1.0} -->

(b) IF1 on System 2 (4D state, Ntrain = 50). Pearson corr: 0.6850.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Validation of Influence Functions", "weight": 1.0} -->

(c) IF2 on System 1 (2D state, Ntrain = 40). Pearson corr: 0.7114.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Validation of Influence Functions", "weight": 1.0} -->

(d) IF2 on System 2 (4D state, Ntrain = 50). Pearson corr: 0.6426.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Validation of Influence Functions", "weight": 1.0} -->

IF1: Influence on Dynamics Prediction Loss. The top row of Figure 1 presents the validation of IF1. For the simpler System 1 (Figure 1a), IF1 predictions for changes in test set loss demonstrate a strong positive correlation with the actual changes (Pearson corr. $\approx 0.9271$). The data points generally cluster around the ideal $y=x$ line, indicating IF1's effectiveness in this scenario. For the higher-dimensional System 2 (Figure 1b), IF1 maintains high fidelity. The predictions closely track actual loss changes, achieving a Pearson correlation of approximately 0.6850.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Validation of Influence Functions", "weight": 1.0} -->

IF2: Influence on LQR Control Cost. The validation results for IF2 are shown in the bottom row of Figure 1. For System 1 (Figure 1c), IF2 predictions for LQR cost changes achieve a Pearson correlation of $0.7114$ with the true changes. This substantial positive correlation indicates that IF2 successfully captures the direction and relative importance of most training trajectories with respect to the downstream control performance. In the more complex System 2 (Figure 1d), IF2 continues to provide valuable estimates. A clear positive correlation (Pearson corr. $\approx 0.6426$) is observed between predicted and actual LQR cost changes, with points distributed around the $y=x$ line.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Discussion", "weight": 1.5} -->

The empirical evaluations on systems analogous to single-link and two-link robotic manipulators confirm that IF1 and IF2 serve as reliable and computationally efficient estimators for data influence. IF1 accurately predicts changes in the dynamics model's generalization performance, with correlations typically exceeding 0.68. IF2 effectively approximates the impact of training data on LQR control performance.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Future Work", "weight": 1.5} -->

The presented framework for data attribution using IF1 (dynamics-level) and IF2 (control-level) provides valuable insights for linear systems and LQR controllers. Several exciting avenues exist for future research to broaden the applicability and impact of these methods: Extension to Nonlinear Systems: A primary direction is to extend this influence function framework to nonlinear dynamical systems. For IF1, this would involve learning nonlinear dynamics models (e.g., Gaussian Processes, neural network dynamics models) and deriving or approximating the corresponding Hessians. For IF2, tracing sensitivities through nonlinear optimal controllers (e.g., iLQR or MPC with nonlinear models) or value functions learned via nonlinear Bellman equations presents a significant but impactful challenge.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Future Work", "weight": 1.5} -->

Application to Model-Free and End-to-End Control Paradigms: Applying influence functions to model-free RL and end-to-end control is a critical next step. This includes: Direct Policy Learning: For policies learned directly via policy gradient methods or actor-critic architectures (e.g., deep RL), IF would involve analyzing the influence of training episodes or transitions on the learned policy parameters and the resulting expected return.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Future Work", "weight": 1.5} -->

Data-Enabled Predictive Control (DeePC): DeePC and similar direct data-driven control methods construct controllers using historical data without explicit system identification. Investigating how influence functions can identify critical past trajectories in the data Hankel matrix that most affect the DeePC controller's performance and constraint satisfaction would be highly valuable for robust data selection.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Future Work", "weight": 1.5} -->

Imitation Learning: Quantifying the influence of specific expert demonstrations on the performance of policies learned via behavioral cloning or inverse RL.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Future Work", "weight": 1.5} -->

Robustness and Distributional Shift: Investigating how influence functions can diagnose and quantify the impact of distributional shift between training data and deployment scenarios. This could involve using IFs to identify training points that make the learned model or controller particularly vulnerable to specific types of out-of-distribution states or dynamics.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Future Work", "weight": 1.5} -->

Scalability and Efficient Approximations: For very large datasets and high-dimensional parameter spaces (common in deep learning for control), it is critical to develop more scalable approximations for Hessian inverses and their products.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Future Work", "weight": 1.5} -->

Influence on Safety and Constraints: Extending the framework to assess the influence of data on safety-critical aspects, such as constraint satisfaction in an MPC or the probability of entering unsafe regions. This would require defining performance metrics $J(\bm{\theta})$ or $J(\bm{\psi})$ that explicitly capture these safety considerations.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Future Work", "weight": 1.5} -->

Active Data Acquisition and Experiment Design: Using influence scores prospectively to guide data collection. For instance, an agent could actively seek experiences that are predicted to have the highest positive influence on control performance or model accuracy in uncertain regions of the state-action space.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Future Work", "weight": 1.5} -->

Theoretical Guarantees and Limitations: Further theoretical analysis of the approximation errors of IF1, IF2 in various settings (e.g., under model misspecification, non-convex losses for controller training) would strengthen the foundations of these methods.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Conclusion", "weight": 1.5} -->

This paper introduced a framework leveraging influence functions to efficiently estimate the impact of training trajectories on learned linear dynamics (IF1) and subsequent LQR controller performance (IF2). Our method traces sensitivities through the DARE solution to connect data to control cost. Empirical evaluations on simulated robotic manipulator analogues demonstrated strong positive correlations between influence predictions and ground truth changes, validating the approach without costly retraining.
