<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Global Convergence of Sampling-Based Nonconvex Optimization through Diffusion-Style Smoothing

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Sampling-based optimization (SBO), like cross-entropy method and evolutionary algorithms, has achieved many successes in solving non-convex problems without gradients, yet its convergence is poorly understood. In this paper, we establish a non-asymptotic convergence analysis for SBO through the lens of smoothing. Specifically, we recast SBO as gradient descent on a smoothed objective, mirroring noise-conditioned score ascent in diffusion models. Our first contribution is a landscape analysis of the smoothed objective, demonstrating how smoothing helps escape local minima and uncovering a fundamental coverage-optimality trade-off: smoothing renders the landscape more benign by enlarging the locally convex region around the global minimizer, but at the cost of introducing an optimality gap. Building on this insight, we establish non-asymptotic convergence guarantees for SBO algorithms to a neighborhood of the global minimizer. Furthermore, we propose an annealed SBO algorithm, Diffusion-Inspired Dual-Annealing (DIDA), which is provably convergent to the global optimum. We conduct extensive numerical experiments to verify our landscape results and also demonstrate the compelling performance of DIDA compared to other gradient-free optimization methods.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Lastly, we discuss implications of our results for diffusion models.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Many real-world optimization problems are highly nonconvex or even discontinuous, e.g., in optimal control problems in contact-rich robotics, computer vision and machine learning. While significant research in optimization has yielded methods like interior-point algorithms, sequential convex programming, and sum-of-squares techniques to tackle nonconvexity, they may be computationally intensive, only guarantee convergence to local minima, or struggle with non-smoothness or discontinuities.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Recently, Sampling-based Optimization (SBO) Ernst et al.; Ma et al.; Hansen; Williams et al. has gained considerable popularity as a promising alternative. Their appeal stems from the ability to handle highly nonconvex or even discontinuous objective functions effectively without requiring explicit gradients. Furthermore, they evaluate many candidate solutions in parallel, allowing for massive parallelization on Graphics Processing Units (GPUs). As a result, SBO techniques, such as Model Predictive Path Integral Control (MPPI) and cross-entropy method (CEM), have found successful applications in path planning, image processing and black-box optimization.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Despite this growing empirical success and adoption, several critical gaps remain in the understanding and application of the SBOC. The theoretical side, particularly concerning convergence properties (e.g., guarantees of convergence to global or local optima, convergence rates), are still underdeveloped compared to more traditional optimization methods. Additionally, there is a lack of a systematic framework for designing SBOC algorithms, including principled methods for hyperparameter tuning, adaptive sampling strategies, and variance reduction. In light of the gap, we answer the following: *Why can SBO effectively find global optima in highly non-convex landscapes? How can hyperparameters be designed to achieve optimal convergence?* To answer this question, we leverage a recent discovery: many SBO methods managed to find the optimal $x^{*}$ of the objective function not by optimizing directly on $f(x)$, but rather a smoothed version $g(x;t)$ (defined in Equation 4). The parameter $t$ controls this smoothing and corresponds to the sampling variance in SBO.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

When $t=0$, $g(x;t)=f(x)$ and when $t$ increases, $g(x;t)$ becomes smoothed as demonstrated in Figure 1. Therefore, the convergence of SBO boils down to the properties of the function $g(x;t)$.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Contribution. Our first contribution is that we show the landscape of $g(x;t)$ demonstrates a *"coverage-optimality"* tradeoff: suppose the global optimizer of $x^{*}$ lies in a locally convex region of $f(x)$, then as $t$ increases, the convex region expands, covering a larger region that allows for easier convergence; in the mean while, a larger $t$ also will increase the optimality gap as the optimizer of $g(x;t)$ shifts away from the true optimizer $x^{*}$. Based on this landscape property of $g(x;t)$, we show for the first time the global convergence of a class of SBO algorithms to a neighborhood of the global minimizer. Lastly, the tradeoff also suggests an annealing strategy for the parameter $t$, based on which we propose a new algorithm: DIDA that optimally schedules the smoothing parameter and achieve global convergence to the exact global minimizer. In experiments, we verify the coverage-optimality tradeoff, and also show that the proposed DIDA algorithm achieves state-of-the-art over benchmarks.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Lastly, we show that the SBO has deep connections to the ODE method in diffusion model. Specifically, our results have implications for guidance's role in improving sample quality.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Problem Formulation and Preliminaries", "weight": 1.0} -->

We focus on a general unconstrained optimization problem: Table 1: Comparison of different SBO algorithms with Gaussian as proposal distribution whose kernel parameterized by smoothing parameter t and involve temperature parameter λ.22 2 Blue indicates fixed parameters, Red indicates annealed parameters. ${\color[rgb]{0.9844,0.7383,0.0156}t}^{\text{cov}}$ for CMA-ES denotes t adapted via covariance matrix. where the objective function $f:\mathbb{R}^{d}\to\mathbb{R}$ may be non-convex, and we denote a global optimizer as $x^{*}$ with minimum $f^{*}=f(x^{*})$. We consider a broad class of *sampling-based optimization methods* (SBO). SBO (Algorithm 1) is composed of three steps at each iteration $m$: (a) Update parameters (Algorithm 1): update the sampling parameters $\theta_{m}$ based on the previous iterate $x_{m}$ and the sampling parameters.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Problem Formulation and Preliminaries", "weight": 1.0} -->

(b) Sample (Algorithm 1): at each step $m$, propose $N$ candidate points $\{y_{i}\}_{i=1}^{N}$ from a sampling distribution $P(y|x_{m},\theta_{m})$ and evaluate the corresponding function values $\{f_{i}=f(y_{i})\}_{i=1}^{N}$. One common choice of $P(y|x,\theta)$ is Gaussian distribution $k(y-x,t)=(2\pi t)^{-d/2}e^{-\|y-x\|^{2}/2t}$ with variance $t$ and mean $x$, which is the focus of this paper. (c) Update solution (Algorithm 1): update the current solution estimate $x$ following certain update rules.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Problem Formulation and Preliminaries", "weight": 1.0} -->

Common practice include softmax update rule: and top-k update rule: $x_{m+1}=\frac{1}{N}\sum_{j=1}^{N}y_{i_{j}}$. Crucially, the updates rely solely on the function $f(y_{i})$ evaluation without requiring direct computation of gradients $\nabla f$, making it a *zero-order optimization* method. Based on how the sampling distribution $P(y|x,\theta)$ is updated and the update rules they use, Footnote 2 summarizes the most popular SBO algorithms.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Problem Formulation and Preliminaries", "weight": 1.0} -->

This work proposes that the success of sampling based optimization lies in an implicit connection to gradient-based optimization, but on a modified landscape. Specifically, we show that sampling-based methods effectively perform gradient descent on a *smoothed version* of the original objective function. This implicit smoothing mitigates the challenges posed by non-convexity, facilitating convergence towards better solutions, potentially global minima. In the subsequent subsection, we formally define the smoothed objective function and show its connection to sampling-based optimization.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Problem Formulation and Preliminaries", "weight": 1.0} -->

Roadmap for the rest of the paper. Section 3.1 defines the smoothed objective $g(x;t)$ and its connection to SBO. Then, in Section 4, we will leverage this smoothing framework to analyze the convergence properties of sampling-based optimization methods. Specifically, in Section 4.2, we will provide a landscape analysis of the smoothed objective $g(x;t)$. Based on the landscape result, Section 4.3 we will provide the convergence analysis of SBO. Our analysis also leads to several algorithmic insights on better design of SBO algorithms, which are discussed in Section 4.4. Finally, implications of our results in diffusion models will be discussed in Section 4.5.

<!-- chunk {"id": "body-0015", "role": "body", "section": "3.1Adapted from", "weight": 1.0} -->

Let $p_{t|0}(y\mid x)=\mathcal{N}(x,tI)$ and recall $p_{0}(y)\propto\exp(-f(y)/\lambda)$ and $g(x;t)=-\lambda\log\!\big((p_{0}*k(\cdot;t))(x)\big)$. Then the softmax update Equation 2 can be written as one step of estimated gradient descent on $g(\cdot;t)$: where $w_{i}:=\exp(-f(y_{i})/\lambda)$ (equivalently, $w_{i}\propto p_{0}(y_{i})$; the normalizing constant of $p_{0}$ cancels).

<!-- chunk {"id": "body-0016", "role": "body", "section": "3.1Adapted from", "weight": 1.0} -->

Moreover, $\nabla_{x}g^{}(x;t)$ is a zeroth-order (Monte Carlo) estimator of $\nabla_{x}g(x;t)$ in the sense that, as $N\to\infty$, Proposition 3.1. ‣ 3.1 Preliminaries: Sampling-based optimization is ZO-GD on smoothed objective ‣ 3 Problem Formulation and Preliminaries ‣ Global Convergence of Sampling-Based Nonconvex Optimization through Diffusion-Style Smoothing") shows that SBO updates perform zeroth-order gradient descent on the smoothed objective $g(x;t)$, rather than directly on $f$. Intuitively, smoothing via convolution yields a more benign landscape for optimization. In the next section, we formalize this intuition by analyzing the geometry of $g(x;t)$ (e.g., local strong convexity) and deriving convergence guarantees for SBO.

<!-- chunk {"id": "body-0017", "role": "body", "section": "3.1Adapted from", "weight": 1.0} -->

Connection between Smoothing and Diffusion. Gaussian kernel smoothing is also standard in the diffusion (score-based) literature, where one samples from a potentially complex target distribution $p_{0}(x)$ by progressively corrupting it with Gaussian noise and then approximately reversing this noising process. For concreteness, we adopt the additive Brownian-noise forward process ^33^ 3 Many works instead use a *variance-preserving* parameterization (e.g., an Ornstein--Uhlenbeck/VP-SDE). These formulations are closely related to additive Gaussian smoothing through a rescaling of the state and a reparameterization of the noise level; see Lu and Song for a unified view.: where $w_{t}$ is a standard Brownian motion.

<!-- chunk {"id": "body-0018", "role": "body", "section": "3.1Adapted from", "weight": 1.0} -->

In short, the target distribution $p_{0}(x)$ is corrupted with Gaussian noise $k(x;t)=(2\pi t)^{-d/2}e^{-\|x\|^{2}/2t}$ to generate a smoothed distribution $p(x;t)=p_{0}(x)\ast k(x;t)$. The sampling procedure is done via the backward process, where the sample is guided back following the following ODE that goes in reverse time Song et al.: In the above equation, note that $-\log p(x;t)$ is exactly the smoothed objective $g(x;t)$ we defined in Equation 4 up to the multiplicative factor $\frac{1}{\lambda}$. Therefore, the above ODE is equivalent to the gradient flow on $g(x;t)$ with time-varying $t$, which is similar to SBO except in diffusion model, the quantity $\nabla\log p(x;t)$ is typically estimated by a neural network.

<!-- chunk {"id": "body-0019", "role": "body", "section": "3.1Adapted from", "weight": 1.0} -->

In light of this connection between SBO and diffusion model, we will discuss the implications of our result for diffusion model in Section 4.5.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Main results", "weight": 1.0} -->

As established in Section 3.1, sampling-based optimization methods can be interpreted as zeroth-order gradient descent on a smoothed objective function $g(x;t)$. Building on this foundation, this section presents our core theoretical contributions, where we rigorously analyze the properties of this smoothed landscape and the convergence behavior of SBO that navigates it. Our analysis begins with the key assumptions (Section 4.1). In Section 4.2, we detail our main findings on the landscape of $g(x;t)$, particularly the *coverage-optimality tradeoff* inherent in the smoothing parameter $t$. This tradeoff governs the balance between achieving a more favorable landscape structure and the optimality gap introduced by the smoothing process. Subsequently, we explore the implications of this landscape for sampling-based optimization, showing a global convergence analysis for SBO to an approximate optimizer (Section 4.3). Finally, the coverage-optimality tradeoff also suggests a way to jointly anneal the smoothing parameter $t$ and the temperature parameter $\lambda$ to improve convergence, which we show in (Section 4.4) and we demonstrate their effective convergence to the true optimum.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Main results", "weight": 1.0} -->

To the best of our knowledge, the necessity of co-annealing the temperature parameter $\lambda$ in conjunction with $t$ is not known in the literature and hence we name our new algorithm as Diffusion-Inspired Dual Annealing(DIDA).

<!-- chunk {"id": "body-0022", "role": "body", "section": "Assumptions", "weight": 1.0} -->

To analyze the behavior of our optimization approach, we impose the following assumptions on the problem structure. Our first assumption is on the tail bound of the distribution $p_{0}$.

<!-- chunk {"id": "body-0023", "role": "body", "section": "4.1Global Sub-Gaussian Assumption", "weight": 1.0} -->

There exists a constant $D_{\tau}>0$ such that the tail probability deviating from the optimal solution $x^{*}$ is bounded: $P_{0}(\|x-x^{*}\|\geq a)\leq\exp\left(-\frac{a^{2}}{2\tau^{2}}\right),\quad\forall a\geq D_{\tau},$ where $P_{0}$ is the probability measure induced by the density $p_{0}$. We also denote the total probability of being outside the $D_{\tau}$-ball around $x^{*}$ as $P_{0}(\|x-x^{*}\|\geq D_{\tau})=P_{\text{out}}.$ The sub-Gaussian assumption (Assumption 4.1) describes the target distribution $p_{0}(x)$'s concentration around the global optimum $x^{*}$.

<!-- chunk {"id": "body-0024", "role": "body", "section": "4.1Global Sub-Gaussian Assumption", "weight": 1.0} -->

Weaker than log-concavity, it constrains only tail behavior, accommodating a broader class of non-convex functions. This condition is met in many practical problems, like regularized machine learning losses, or LQR control. Adopting it allows our analysis to cover more non-convex functions, ensuring sufficient probability mass near the optimum. $\tau$ sets the concentration width, and $P_{\text{out}}$ quantifies tail probability.

<!-- chunk {"id": "body-0025", "role": "body", "section": "4.2Local Convexity and Smoothness", "weight": 1.0} -->

We assume that the objective function $f(x)$ is strongly convex and smooth within the ball $B_{\tau}{}$ centered at the optimum $x^{*}$. Specifically, there exists constants $\alpha>0$ and $\beta>0$ such that for all $x,y\in B_{\tau}{}$, the function satisfies $\alpha$-strong convexity: $f(y)\geq f(x)+\nabla f(x)^{\top}(y-x)+\frac{\alpha}{2}\|y-x\|^{2}$, and $\beta$-smoothness: $\|\nabla f(x)-\nabla f(y)\|\leq\beta\|x-y\|$. The ratio $\kappa_{0}=\beta/\alpha$ defines the local condition number of $f(x)$ within $B_{\tau}{}$.

<!-- chunk {"id": "body-0026", "role": "body", "section": "4.2Local Convexity and Smoothness", "weight": 1.0} -->

Assumptions 4.1 and 4.2 provide the necessary structure for our analysis. Specifically, Assumption 4.2 ensures local regularity (strong convexity and smoothness) near the optimum $x^{*}$, while Assumption 4.1 controls the global tail decay of the target distribution $p_{0}$. This combined structure enables a rigorous analysis of the convergence behavior of sampling-based optimization methods within the proposed framework, which we introduce in the subsequent subsections.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Coverage and Optimality Tradeoff: The Role of Smoothing", "weight": 1.0} -->

Here we show that smoothing the original objective $f(x)$ into $g(x;t)$ via the parameter $t$ induces a fundamental tradeoff. This tradeoff balances the coverage of desirable landscape properties (such as convexity) with the optimality gap between the minimizer $x_{t}^{*}$ of $g(x;t)$ and the true global minimizer $x^{*}$ resulting from the smoothing process. Our main results demonstrate that as $t$ increases, the convex region of $g(x;t)$ expands. Concurrently, however, the optimality gap widens, as the minimizer of $g(x;t)$ deviates further from the true optimum of $f(x)$. We detail these findings below.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Coverage and Optimality Tradeoff: The Role of Smoothing", "weight": 1.0} -->

Coverage: Expansion of convex region. We now state our first main result, showing that as $t$ increases, the convex region around $x^{*}$ expands at least on the order of $\sqrt{t}$.

<!-- chunk {"id": "body-0029", "role": "body", "section": "4.3Strongly Convex Bound", "weight": 1.0} -->

Under 4.1 and 4.2, let $d$ denote the dimension of the space and define $\kappa_{0}:=\beta/\alpha$. Fix any $C_{\alpha}\in$ and assume $\lambda\leq\lambda_{\max}$ for some fixed $\lambda_{\max}>0$. Then, for any $t>0$, the function $g(x;t)$ is $\tfrac{C_{\alpha}\lambda}{t+\tfrac{\lambda}{\alpha}}$-strongly convex within the region i.e., for all $x\in\mathcal{R}_{SC}(t)$ we have $\nabla^{2}g(x;t)\succeq\tfrac{C_{\alpha}\lambda}{t+\tfrac{\lambda}{\alpha}}I$, provided the sufficient parameter conditions in Equation 21 hold.

<!-- chunk {"id": "body-0030", "role": "body", "section": "4.3Strongly Convex Bound", "weight": 1.0} -->

Here $D_{\tau}$, $\tau$, and $P_{\text{out}}$ are the sub-Gaussian/tail parameters from Assumption 4.1, and $C_{E}$ is the expansion-rate factor defining $\mathcal{R}_{SC}(t)$.

<!-- chunk {"id": "body-0031", "role": "body", "section": "4.3Strongly Convex Bound", "weight": 1.0} -->

As shown in Theorem 4.3, increasing the smoothing parameter $t$ generally improves the landscape's structure for optimization. Larger values of $t$ tend to expand the region $\mathcal{R}_{SC}(t)$ within which the smoothed function $g(x;t)$ exhibits strong convexity, a phenomenon illustrated in Figure 2. The sufficient condition Equation 21 makes explicit a concrete high-dimensional parameter regime in which this strong convexity guarantee holds; in particular it enforces the scalings $D_{\tau}^{2}=\Theta(d)$, $P_{\text{out}}=O(1/d)$, and $C_{E}^{2}=\Theta((\log d)/d)$, along with an explicit upper bound on $\tau$ in terms of $(\kappa_{0},C_{\alpha})$.

<!-- chunk {"id": "body-0032", "role": "body", "section": "4.3Strongly Convex Bound", "weight": 1.0} -->

A larger convex region provides a wider basin of attraction, making it easier for optimization algorithms (including sampling-based ones that implicitly perform gradient descent on $g(x;t)$) to navigate towards $x_{t}^{*}$, which is defined as $x_{t}^{*}:=\argmin_{x}g(x;t)$ and avoid getting trapped in potentially complex local structures inherited from $f(x)$. In essence, large $t$ increases the \"coverage\" of the well-behaved, convex-like landscape. Next, we introduce the other side of the tradeoff, that is, a larger $t$ will introduce greater optimality gap.

<!-- chunk {"id": "body-0033", "role": "body", "section": "4.3Strongly Convex Bound", "weight": 1.0} -->

Optimality gap. Despite the larger coverage, smoothing the objective function introduces optimality gap: the minimizer $x_{t}^{*}$ of $g(x;t)$ generally differs from the original function's global minimizer $x^{*}$. Understanding and bounding this gap is crucial, as a large deviation would mean that optimizing $g(x;t)$ does not yield a sufficiently accurate solution to the original problem. The subsequent theorem bounds this gap, relating it to the smoothing parameter $t$ and the properties of $f$.

<!-- chunk {"id": "body-0034", "role": "body", "section": "4.4Optimality gap", "weight": 1.0} -->

Let Assumption 4.1 and Assumption 4.2 hold. For any smoothing parameter $t>0$, let $x_{t}^{*}$ denote the unique minimizer of the smoothed function $g(x;t)$ within the strongly convex region $\mathcal{R}_{SC}(t)$, as established in Theorem 4.3. If $x_{t}^{*}$ also lies within the region of local strong convexity and smoothness for the original function $f(x)$, i.e., $x_{t}^{*}\in B_{\tau}{}=\{x\mid\|x-x^{*}\|<D_{\tau}\}$, then the optimality gap $\|x_{t}^{*}-x^{*}\|$ is bounded: where $C_{\alpha}\in$ is the strong convexity parameter from Theorem 4.3, and $D_{\tau}$, $\tau$ are the parameters from Assumption 4.1.

<!-- chunk {"id": "body-0035", "role": "body", "section": "4.4Optimality gap", "weight": 1.0} -->

Theorem 4.4 shows a larger $t$ increases the optimality gap $\|x_{t}^{*}-x^{*}\|$. The bound in indicates that the gap arises from two primary sources. The first, captured by both $\frac{(1-C_{\alpha})t}{C_{\alpha}}\frac{1}{4D_{\tau}}$and $(D_{\tau}+\tau)\frac{t+\frac{\lambda}{\alpha}}{C_{\alpha}t}$, is largely influenced by the smoothing parameter $t$ and the sub-Gaussian tail.

<!-- chunk {"id": "body-0036", "role": "body", "section": "4.4Optimality gap", "weight": 1.0} -->

The second term, $\frac{\kappa_{0}-1}{2C_{\alpha}}\sqrt{\frac{1}{2\pi\left(\frac{1}{t}+\frac{\alpha}{\lambda}\right)}}$, captures *local asymmetry* around $x^{*}$: when the local condition number $\kappa_{0}=\beta/\alpha$ is close to $1$, this contribution is small, and it grows with increasing anisotropy/curvature mismatch (larger $\kappa_{0}$). Notably, both contributions vanish as $t\to 0$, consistent with $g(\cdot;t)\to f$ (up to constants). Moreover, the bound remains finite as $t\to\infty$, matching the empirical behavior reported in Section 5.

<!-- chunk {"id": "body-0037", "role": "body", "section": "4.4Optimality gap", "weight": 1.0} -->

Discussion. The landscape coverage (Theorem 4.3) versus optimality gap (Theorem 4.4) tradeoff formally underpins successful SBO methods like MPPI and diffusion-inspired approaches like Model-Based Diffusion. These methods often implicitly use smoothing (via sample averaging or explicit diffusion) to navigate complex, non-convex landscapes. Our theorems quantify this fundamental smoothing tradeoff: larger $t$ creates a more benign, larger convex region but increases the optimality gap.

<!-- chunk {"id": "body-0038", "role": "body", "section": "4.4Optimality gap", "weight": 1.0} -->

The coverage-optimality tradeoff developed here forms the foundation for analyzing the convergence of SBO algorithms, which we present in Section 4.3. Beyond the fixed $t$ regime, the inherent tradeoff in $t$ motivates the use of an annealing schedule for $t$. We can start with a relatively large $t$ to leverage the enlarged convex region, allowing the algorithm to start in the convex region. Then, $t$ is gradually decreased to reduce the optimality gap, guiding the iterates towards the true global minimum $x^{*}$ while staying within the convex region. In Section 4.4, we detail this annealing process and provide the convergence guarantee.

<!-- chunk {"id": "body-0039", "role": "body", "section": "4.4Optimality gap", "weight": 1.0} -->

Multiple Convex Regions. While our current analysis focuses on landscapes with a dominant global minimum characterized by local convexity (4.1 and 4.2), our analysis techniques could potentially be extended to multi-convex-region (multi-modal) scenarios. Larger $t$ might merge distinct basins of attraction, while annealing could help distinguish them later. Further investigation is needed to formalize the behavior in landscapes with multiple convex regions.

<!-- chunk {"id": "body-0040", "role": "body", "section": "From landscape analysis to convergence guarantees", "weight": 1.0} -->

The landscape results of Section 4.2 supply two key ingredients for convergence analysis. First, the strong-convexity bound (Theorem 4.3) guarantees that $g(x;t)$ is $\alpha_{t}$-strongly convex with $\alpha_{t}=\tfrac{C_{\alpha}\lambda}{t+\lambda/\alpha}$ inside an expanding region $\mathcal{R}_{SC}(t)$, providing a basin in which gradient-based updates contract. Second, the optimality-gap bound (Theorem 4.4) quantifies the bias $\|x_{t}^{*}-x^{*}\|$ introduced by smoothing.

<!-- chunk {"id": "body-0041", "role": "body", "section": "From landscape analysis to convergence guarantees", "weight": 1.0} -->

Together, these determine the three-term error decomposition that underlies both the single-stage and multi-stage results below: *contraction* (governed by the $t$-dependent condition number $\kappa_{t}=\beta_{t}/\alpha_{t}$), *estimation noise* (captured by the gradient-estimator bias $K_{t}$ and variance $\sigma_{t}^{2}$ from Theorem C.1), and *optimality gap* (from Theorem 4.4).

<!-- chunk {"id": "body-0042", "role": "body", "section": "From landscape analysis to convergence guarantees", "weight": 1.0} -->

For a fixed smoothing parameter $t$, Theorem 4.5 combines these ingredients to establish a non-asymptotic convergence rate to a neighborhood of $x^{*}$ whose size is controlled by the optimality gap. The coverage--optimality tradeoff then motivates annealing $t$ (and $\lambda$) across stages: each stage $m$ inherits the landscape guarantees at its own noise level $t_{m}$ with stage-indexed parameters $\alpha_{m},\beta_{m},\kappa_{m}$, progressively tightening the optimality gap while remaining inside the contracting convex region, culminating in the global convergence guarantee of Theorem 4.6. A complete notation reference is provided in Appendix A.

<!-- chunk {"id": "body-0043", "role": "body", "section": "From landscape analysis to convergence guarantees", "weight": 1.0} -->

Zeroth-order gradient estimator bounds. Understanding the zeroth-order gradient estimator (Equation 6. ‣ 3.1 Preliminaries: Sampling-based optimization is ZO-GD on smoothed objective ‣ 3 Problem Formulation and Preliminaries ‣ Global Convergence of Sampling-Based Nonconvex Optimization through Diffusion-Style Smoothing")) is crucial for SBO's non-asymptotic convergence. Theorem C.1 details its bias and variance bounds: bias bounded by $\frac{\lambda}{N}\cdot\mathcal{P}_{B}(t^{-1/2},t^{1/2})$ and variance by $\frac{\lambda^{2}}{N}\cdot\mathcal{P}_{V}(t^{-1},t)$.

<!-- chunk {"id": "body-0044", "role": "body", "section": "From landscape analysis to convergence guarantees", "weight": 1.0} -->

The polynomials $\mathcal{P}_{B},\mathcal{P}_{V}$ (e.g., $\mathcal{P}_{B}=c_{1}x+c_{0}+c_{2}y$) have coefficients that does not depend on $N$. This ensures estimator consistency, as bias/variance vanish for large $N$.

<!-- chunk {"id": "body-0045", "role": "body", "section": "From landscape analysis to convergence guarantees", "weight": 1.0} -->

Convergence of SBO under fixed $t$. Combining Theorem 4.3 and the gradient estimator bounds Theorem C.1, we can derive the non-asymptotic convergence rate of the SBO in Equation 6. ‣ 3.1 Preliminaries: Sampling-based optimization is ZO-GD on smoothed objective ‣ 3 Problem Formulation and Preliminaries ‣ Global Convergence of Sampling-Based Nonconvex Optimization through Diffusion-Style Smoothing").

<!-- chunk {"id": "body-0046", "role": "body", "section": "4.5Convergence of Sampling without Annealing over $t$", "weight": 1.0} -->

Theorem 4.5 indicates that, the SBO in (6. ‣ 3.1 Preliminaries: Sampling-based optimization is ZO-GD on smoothed objective ‣ 3 Problem Formulation and Preliminaries ‣ Global Convergence of Sampling-Based Nonconvex Optimization through Diffusion-Style Smoothing")) enjoys *linear convergence rate* with an optimality gap in the order of $O(t)$. In practice, we choose step size: $\eta=\frac{1}{4\kappa_{0}t}$ when $t\gg D_{\tau}$, and $\eta=\frac{1}{4\beta_{0}}$ otherwise. Different from previous asymptotic analysis, Theorem 4.5 provides a *non-asymptotic global convergence* result for SBO for the nonconvex landscape for the first time, which reveals several practical insights in algorithm design and hyperparameter selection: Firstly, *greater sample size $N$* reduces both the bias and variance of the gradient estimator and thus the final optimality gap.

<!-- chunk {"id": "body-0047", "role": "body", "section": "4.5Convergence of Sampling without Annealing over $t$", "weight": 1.0} -->

Secondly, according to gradient estimator bounds Theorem C.1, there exists a *optimal temperature* $\lambda^{*}=(\frac{U_{1}}{U_{0}})^{\frac{1}{4}}\beta\sqrt{t}$ where the final optimality gap is minimized, which inspires a dual annealing strategy later in Algorithm 2.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Convergence Analysis with Varying Smoothing Parameter $t$", "weight": 1.0} -->

As stated in Section 4.2, a varying smoothing parameter $t$ is able to balance between coverage and optimality of SBO. The major challenge in extending the convergence analysis from fixed $t$ to adaptive $t$ is to find an appropriate schedule for $t$ to make sure the iterates always stay in the convex region. In Theorem 4.6, we prove that using a diffusion-style *geometric time schedule* along side with annealing in temperature $\lambda$, each iteration can stay within the local convex region with a reduced sample size. Then, leveraging the property that the optimality gap (Theorem 4.5) is shrinking at the same rate ($O(t)$) as the convex region expansion (Theorem 4.3), we can show the convergence to $x^{*}$.

<!-- chunk {"id": "body-0049", "role": "body", "section": "4.6Global Convergence of Dual-Level Annealing Algorithm", "weight": 1.0} -->

According to convex radius bound in Theorem 4.3, there exists a unique time $t_{M_{0}}$ where the radius of the convex region is minimum. Consider the update rule from time $t_{0}$ to $t_{M}$ with total number of steps $M>M_{0}$: where $t_{F}<t_{M_{0}}$ is the final sampling kernel, the sampling temperature is set adaptively as $\lambda_{m}=\beta\sqrt{t_{m}}$, step size is set as $\eta=\frac{\alpha_{m}}{4\beta_{m}^{2}}$. With adaptive annealing $\lambda_{m}=\beta\sqrt{t_{m}}$, the required sample size $N$ is bounded: where $t_{c}$ is the smallest time parameter which applies to the gradient estimator bound in and $V_{-1},V_{0},V_{1}$ are the constants in gradient estimator bounds.

<!-- chunk {"id": "body-0050", "role": "body", "section": "4.6Global Convergence of Dual-Level Annealing Algorithm", "weight": 1.0} -->

Without adaptive annealing, the required sample size $N$ is bounded: Then with probability at least $1-\delta$, the dual-level annealing algorithm converges to where $k_{g}=C_{E}^{2}\min\{\frac{\beta^{2}}{\lambda^{2}},\frac{1}{\tau^{4}}\}$.

<!-- chunk {"id": "body-0051", "role": "body", "section": "4.6Global Convergence of Dual-Level Annealing Algorithm", "weight": 1.0} -->

Theorem 4.6 provides the first non-asymptotic global convergence result of SBO towards the global minimizer. Algorithm-wise, Theorem 4.6 unifies two annealing strategies in the literature: simulated annealing for temperature $\lambda$ and diffusion annealing for noise level $t$. Our results suggest the temperature $\lambda$ and noise level $t$ should be jointly scheduled to achieve the best convergence rate: in the high $t$ regime, larger temperature $\lambda$ is preferred to make the distribution less concentrated to encourage exploration; in the low $t$ regime, smaller temperature $\lambda$ is preferred to make the distribution more concentrated to encourage convergence to the exact minimizer.

<!-- chunk {"id": "body-0052", "role": "body", "section": "4.6Global Convergence of Dual-Level Annealing Algorithm", "weight": 1.0} -->

Input: initial noise T, initial guess xT, sample size N, iteration number M, annealing rate γ 5 $\lambda_{m}=\sqrt{\mathrm{Var}\left[f(y_{i})\right]}$; // Temperature annealing 6 Estimate ∇xg(x; t) with Equation 6; 7 Update: $x_{m+1}\leftarrow x_{m}-\frac{1}{4}t_{m}\cdot\nabla_{x}g^{}(x_{m};t_{m})$; Algorithm 2 Diffusion-Inspired Dual Annealing for Zeroth-Order Optimization Algorithm Design. Inspired by Theorem 4.6, we propose Diffusion-Inspired Dual Annealing (DIDA), featuring the dual annealing strategy detailed in Algorithm 2: *smoothing annealing* over $t$ (Algorithm 2) and *temperature annealing* over $\lambda$ (Algorithm 2).

<!-- chunk {"id": "body-0053", "role": "body", "section": "4.6Global Convergence of Dual-Level Annealing Algorithm", "weight": 1.0} -->

For *smoothing annealing* over $t$, we approximate $t_{m}=\gamma^{m}t_{0}$, where $\gamma\in$ is a hyper-parameter. For *temperature annealing* over $\lambda$, we follows $\lambda_{m}=\beta\,\sqrt{t_{m}}$ with an approximated Lipschitz constant $\beta^{2}\approx\frac{\mathrm{Var}\left[f(x_{t})\right]}{\mathrm{Var}\left[x_{t}\right]}=\frac{\mathrm{Var}\left[f(x_{t})\right]}{t_{m}}$, where $\mathrm{Var}\left[f(x_{t})\right]$ is the variance of the sampled function values.

<!-- chunk {"id": "body-0054", "role": "body", "section": "4.6Global Convergence of Dual-Level Annealing Algorithm", "weight": 1.0} -->

The approximated Lipschitz leads to a simplified temperature schedule $\lambda_{m}=\sqrt{\mathrm{Var}\left[f(x_{t})\right]}$.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Implications for Diffusion Models", "weight": 1.0} -->

As shown in Section 3, the ODE form of the reverse process in diffusion can be viewed as a gradient flow on log density $-\log p(x;t)$, which is exactly $g(x,t)$ up to a constant. Therefore, the diffusion model can be viewed as descent of learned gradients on the smoothed objective, whose convexity is improved over $t$ as stated in Section 4.2. This optimization perspective of diffusion model enables us to understand the stability of the convergence behavior by analyzing the convexity of the landscape.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Implications for Diffusion Models", "weight": 1.0} -->

Guidance makes convex region more dominant. Classifier-free guidance has been widely adopted to improve the sample quality of diffusion models. Theorem 4.3 offers a theoretical insight for diffusion models: the more concentrated the initial distribution (i.e. the smaller sub-Gaussian parameter), the faster the convergence. In classifier-free guidance, the original multi-modal distribution is concentrated to a single mode by conditioning on a class, where tuning the weight of the guidance can trade off the sample quality and sample diversity. From optimization perspective, the more smoothed the landscape is, the larger the contraction rate would be, leading to faster convergence and better tolerance to the noise in score estimation.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Experimental Results", "weight": 1.0} -->

To validate the coverage and optimality tradeoff in Theorems 4.3 and 4.4, we visualize the landscape and the coverage/optimality gap for a 1-d Gaussian Mixture model in Figures 1 and 2 and for the checkerboard function in Figure 3. The coverage expansion rate and optimality gap are within the bound of our theory.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Experimental Results", "weight": 1.0} -->

To validate the empirical performance of the proposed DIDA, we compare its performance with several SBO methods in Footnote 2. In Table 2, we evaluate baselines and DIDA on high-dimensional black-box optimization and contact-rich trajectory optimization tasks. DIDA outperforms all baselines with a clear margin thanks to its dual annealing strategy, demonstrating the effectiveness of our theoretical prediction.

<!-- chunk {"id": "body-0059", "role": "body", "section": "Conclusion and Future Work", "weight": 1.5} -->

This paper conducts a comprehensive study on the non-asymptotic convergence behavior of SBO algorithms through the lens of diffusion-style smoothing. Based on our bias-coverage tradeoff analysis, we propose a new SBO algorithm, DIDA, demonstrating strong empirical performance. Future work includes extending our theoretical analysis to function with multiple optima and applying our landscape analysis to diffusion models to improve sampling efficiency.
