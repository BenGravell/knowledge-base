<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Co-designing a Layered Control Architecture

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Layered control architectures (LCAs) are ubiquitous in complex engineering systems. However, in practice they are largely designed ad hoc and mostly dictated by the experience of the designer. This is because there is currently no systematic and practically applicable theory available to holistically design LCAs. Hence, systematically reasoning about the optimality, stability, and feasibility of the LCA design is not possible. We set a first step toward such a theory by presenting a framework for co-designing a two-layer LCA for a linear time-invariant plant. The resulting co-design problem optimizes over architectural design variables (e.g., reduced order model dimension and sampling ratio between the layers) and tuning-based design variables (e.g., the numerical values of the feedback gain or the matrices of the reduced order model), all subject to constraints that ensure stability, feasibility, and compute properties of the closed-loop LCA. The proposed formulation allows to make informed tradeoffs along the Pareto front traced over different axes of optimality, e.g., speed, accuracy or computational effort. We demonstrate the effect of making various tradeoffs in a simple numerical example.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Intricate designs of interconnected controllers operating at different levels of abstraction and on multiple timescales are at the core of the high-performance operation of complex, autonomous, cyber-physical systems, including robotics, aerospace, high-tech mechatronics, and power grids Matni et al.. While such *layered control architectures* (LCAs) are a near-universal design pattern, in practice they are still designed largely ad hoc: governed by the experience of the designers, and each layer designed and tuned in isolation. This often necessitates multiple (expensive) redesigns of the LCA to ensure system requirements are met, because interactions between the layers are often only verified a posteriori. The main reason for this design process is the absence of a systematic and theoretically founded theory of control architecture design, making it in fact impossible to make a priori formal statements about the optimality, stability, or feasibility of the LCA design. Such a control architecture design theory must enable the *joint* design of layers in an LCA, i.e., a way to reason *about* LCA design and co-design the layers to trade off different performance aspects of the LCA.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this work, we aim to get a better understanding of the fundamental relations in LCAs by instantiating the co-design philosophy on a simple, linear, two-layer example, providing a tractable starting point. This results in a *concrete* co-design problem, allowing us to make systematic tradeoffs in LCA design.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

*Related work:* We build on the ideas proposed in Matni and Doyle; Matni et al., which consider joint and/or systematic design of LCAs. Complementary to these more abstract and system-theoretic approaches to LCA theory, several works design and certify a *given* (two-layer) architecture in the context of multi-rate *model predictive control* (MPC) Rosolia and Ames; Csomay-Shanklin et al.; Rosolia et al., hierarchical MPC Scattolini, abstraction-based hierarchical control via (approximate) simulation relations Pappas et al.; Girard and Pappas, simulation functions Stamouli et al.; Girard and Pappas; Stamouli et al.; Fainekos et al., reference governors Garone et al., contract theory Incer et al.; Mazo Jr et al.; Takayama et al., and reachability-based methods Herbert et al..

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

All these works provide successful approaches to design the individual controllers of an a priori *given* LCA by providing careful analysis of the interactions between the layers, and tune the resulting controllers based on these analyses. However, the important *architectural choices* in the LCA (e.g, multi-rate sampling time ratio, reduced model order, control horizon length), which dictate the feasible design space, are left out of the design process. The aforementioned approaches manage the models and constraints in the higher layers through satisfaction of exact consistency conditions (e.g., using abstractions and simulation relations), Lyapunov-based contracts, or barrier certificates. In our work, we *explicitly* make such architectural choices part of the design process. This is in line within the more abstract mathematical theory of co-design Censi; Zardini; Zardini et al., which uses category theory to arrive at (Pareto) optimal designs of interconnected, heterogeneous systems through monotone maps.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this work, we take the view point of the *design meta-problem* (DMP) in Verhoek and Matni, which quantifies the tradeoffs in single/intra-layer control design. We combine this with the concepts in the MPC and co-design literature, which results in an explicit, quantifiable co-design problem. This problem allows designers to systematically make tradeoffs in LCA design subject to both the architectural choices and the usual controller design parameters of the individual layers.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

*Contributions:* We take a first step towards a quantitative approach for the co-design of LCAs. By analyzing the interactions between two layers in a linear multi-rate LCA in terms of *architecture*-based and *tuning*-based design variables (denoted $\phi$ and $\theta$, resp.), we define a path toward tractable co-design of LCAs. This path provides explicit and computable conditions to determine whether a set of $\phi$ and $\theta$ variables results in a stable and feasible LCA design, i.e., it enables a priori certification and comparison between candidate architectures defined through $\phi$ and $\theta$. Concretely, we derive the closed-loop LCA error dynamics on both the timescales of the LCA, all in terms of $\phi$ and $\theta$.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

With these derivations, we formulate the constraints in our co-design problem: a $\phi,\theta$-dependent stability condition, ensuring a stable interconnection of the two layers, and an implicit, but computable set-valued map dependent on $\phi,\theta$, with which we can conclude whether the LCA design is feasible and constraint satisfaction can be guaranteed. We prove this map is anti-tone, so iteration of the constraint sets yields monotonically tightening enclosures of the constraints for the planner. Putting these together allow us to cast the resulting co-design problem as a multi-objective optimization over the architecture-based and tuning-based design variables, providing a way to make explicit tradeoffs in LCA design. While efficiently solving the co-design problem remains still open, we demonstrate in a simple numerical example that *we can search over the architectural choices*, intuitively illustrating the different behaviors of Pareto-optimal LCA designs.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

*Notation:* $\mathbb{R}$, $\mathbb{N}$, and $\mathbb{N}_{\geq 0}$ are the sets of real, natural and non-negative integer numbers, respectively. For a matrix $X\in\mathbb{R}^{n\times n}$, we denote the operator norm of $X$ by $\|X\|$, while $\rho(X)$ denotes its spectral radius. For sets $\mathcal{X,Y}\subset\mathbb{R}^{n}$, the Minkowski sum and Pontryagin difference of $\mathcal{X,Y}$ are $X\oplus Y:=\{x+y\mid x\in X,\ y\in Y\}$ and $X\ominus Y=\{z\mid\{z\}\oplus Y\subseteq X\}$, respectively. All proofs and derivations can be found in the appendix.

<!-- chunk {"id": "body-0011", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

We design an LCA for the *linear time-invariant* (LTI), continuous-time plant: where $x(t)\in\mathbb{R}^{n_{\mathrm{x}}}$ and $u(t)\in\mathbb{R}^{n_{\mathrm{u}}}$. Throughout the design of the LCA, we will work with the discretized^11^ 1 While the discretization method can be arbitrary, the resulting discrete-time representation must be such that any controller stabilizing must stabilize. To avoid deferring from the main focus of the paper, we assume throughout exact discretization. This avoids this need to formulate additional stability conditions related to the interactions between the continuous-time plant and the discrete-time controller. This assumption can be lifted using the methods presented in Verhoek and Matni, where we focus on this particular problem in a similar context.

<!-- chunk {"id": "body-0012", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

representation of, sampled with sampling time $\tau_{\mathrm{L}}$, which gives the discrete-time plant The plant is subject to state and actuator constraints $x_{k}\in\mathcal{X}\subset\mathbb{R}^{n_{\mathrm{x}}}$ and $u_{k}\in\mathcal{U}\subset\mathbb{R}^{n_{\mathrm{u}}}$, respectively, where $\mathcal{X},\mathcal{U}$ are compact sets containing the origin. This plant is controlled by the two-layered hierarchical LCA, depicted in Fig. 1.

<!-- chunk {"id": "body-0013", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

The 'higher' layer is a planner $\mathbf{P}$, and the 'lower' layer is a tracking controller $\mathbf{C}$, which directly controls the plant. The planner runs at $1/\tau_{\mathrm{H}}$ Hz, while the tracking controller runs at $1/\tau_{\mathrm{L}}$ Hz. Let ${N_{\mathrm{r}}}:=\tau_{\mathrm{H}}/\tau_{\mathrm{L}}\in\mathbb{N}$ be the ratio between the sampling times. The planning layer $\mathbf{P}$ takes in the current state of, and computes a reference pair $(\bar{y},\bar{r})$ for (a part of) the state and input, respectively, which is tracked by $\mathbf{C}$ for ${N_{\mathrm{r}}}$ steps.

<!-- chunk {"id": "body-0014", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

After $\tau_{\mathrm{H}}$ seconds, an updated reference pair is computed by $\mathbf{P}$ and provided to the tracker.

<!-- chunk {"id": "body-0015", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

Because of finite compute resources, the planning problem cannot be solved instantaneously. This implies that the reference computed by $\mathbf{P}$ in the interval $[n,n+1]$ can only be tracked by $\mathbf{C}$ in the interval $[n+1,n+2]$. The timeline sketched in Fig. 2 aims to better illustrate the timescale separation of the layers in the considered LCA.

<!-- chunk {"id": "body-0016", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

The planner runs over the time indices $n$, while the tracker runs over time indices $k$. We can express the indices of the tracker, $k$, in terms of the indices of the planner $n$: $k=n{N_{\mathrm{r}}}+j$, $j=0,\dots,{N_{\mathrm{r}}}-1$. Throughout the paper, we use the short-hand notation ${z}_{j|n}$ to denote the value of a signal $z$ on the fast timescale at the $j$^th^ step in between time index $n$ and $n+1$. ${N_{\mathrm{r}}}$ is part of the architectural design variables $\phi$, and it heavily influences the performance of the overall control scheme. In practice, the ratio ${N_{\mathrm{r}}}$ is often taken between $5$ and $10$ as a rule of thumb Schmidt et al.; Ellis, but mostly depends on the design.

<!-- chunk {"id": "body-0017", "role": "body", "section": "The plant and control architecture", "weight": 1.0} -->

However, we do not know, and currently have no way of knowing, when and whether this is *the best choice* for ${N_{\mathrm{r}}}$. Among others, this work aims to find the best ${N_{\mathrm{r}}}$ based on the tradeoffs we are willing to make in co-designing the LCA. To make the co-design actionable, we fix the definitions of $\mathbf{P}$ and $\mathbf{C}$, which are in fact architectural design choices on their own. We will further comment on this decision in §7.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

With a slight misuse of notation, we use $\hat{y}_{i|n}$ to denote the $i$^th^-step-ahead prediction of $y$ at time index $n$ (still operating on the slow timescale, meaning that $\hat{y}_{1|n}\approx\hat{y}_{0|n+1}$). The receding-horizon nature of $\mathbf{P}$ implies that for every time-step $n$, the planner sets $\hat{y}_{0|n}=\Pi_{\mathrm{x}}x_{n{N_{\mathrm{r}}}}$, and forward predicts length-$L$ trajectories of to obtain the optimal reference for the tracker.^22^ 2 It is also possible to consider the case where the planner has only access to delayed, partial, and/or noisy information from the true system, cf. Matni and Doyle. We will consider these cases in follow-up works.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

The optimization problem solved by the planner at time step $n$ is of the form Throughout, isolated properties of $\mathbf{P}$ (recursive feasibility, convergence) are assumed to be handled by well-known standard design methods and are not the focus. We are interested in how the interaction with $\mathbf{C}$ determines the architectural design choices of $\mathbf{P}$ (e.g., length of $L$, selection of, or the relation between $\mathcal{X,U}$ and $\mathcal{Y,R}$). Finally, to ensure real-time implementation, the solution to the planning problem must be provided *within* $\tau_{\mathrm{H}}$ seconds.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

Let the state and input reference tracked in the interval $k=[n{N_{\mathrm{r}}},(n+1){N_{\mathrm{r}}}-1]$ be denoted by $\bar{y}_{n}$ and $\bar{r}_{n}$, respectively. Because of the aforementioned finite computational resources, there is a one-sample delay in the reference update that the planner provides to the tracker.

<!-- chunk {"id": "body-0021", "role": "body", "section": "The tracking layer", "weight": 1.0} -->

The design of $K$ is often based on a cost function $\ell_{\mathrm{track}}$, which we will further specify in §5, subject to the constraint that $A_{\textsc{cl}}$ has only eigenvalues in the unit disc.^33^ 3 As will become clear later, $A_{\textsc{cl}}$ *may have unstable poles*, given that ${N_{\mathrm{r}}}$ is finite. However, in practice, an unstable tracking layer is undesirable. As with the planning layer, to guarantee real-time application of the architecture, the computation of $u_{k}$ in must take less than $\tau_{\mathrm{L}}$ seconds.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Remark 1 (Shaping limitations of $A_{\\textsc{cl}}$)", "weight": 1.0} -->

The conditions for having complete freedom in arbitrary pole placement of $A_{\textsc{cl}}$ are: $(A,B)$ must be controllable, $(A,\Pi_{\mathrm{x}})$ must be observable, and ${n_{\mathrm{y}}}\geq{n_{\mathrm{x}}}-{n_{\mathrm{u}}}+1$.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Problem statement", "weight": 1.0} -->

The design of the two-layered LCA involves making several design choices that heavily affect the resulting closed-loop performance. While the design of the *individual layers* is generally well understood, there is no systematic way to holistically quantify tradeoffs in LCA design, and jointly optimize over the design variables $\phi$ and $\theta$. Through the presented simplified setting, we aim to take a first step towards closing this gap by asking: *Given the plant and $\mathcal{X},\mathcal{U}$, how to formulate a concrete, evaluable problem problem for co-designing $\mathbf{P,C}$ subject to the design variables $\phi$ and $\theta$?* Toward that end, we carefully analyze the interactions between the layers and formulate conditions in §3 and §4 under which the LCA design is stable, feasible and satisfies the compute constraints.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Problem statement", "weight": 1.0} -->

These conditions are the core ingredients for the co-design problem we formulate in §5. This multi-objective optimization problem *i.* enables the *joint design* of $\mathbf{P}$ and $\mathbf{C}$, *ii.* guarantees stability, feasibility, and compute constraints of the LCA, and *iii.* allows for making tradeoffs in the LCA design based on the Pareto-optimal solutions to the co-design problem.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Remark 2 (Interpretation of $g_{n}$)", "weight": 1.0} -->

The tracking controller $\mathbf{C}$ is designed such that it tracks the reference $(\bar{y}_{n},\bar{r}_{n})$. By the definition of $\mathbf{C}$, it is inherently assumed that $(\Pi_{\mathrm{x}}^{\top}\bar{y}_{n},\bar{r}_{n})$ is an equilibrium point of, i.e., Hence, $g_{n}$ represents the error introduced in the closed-loop due to the deviation of $(\Pi_{\mathrm{x}}^{\top}\bar{y}_{n},\bar{r}_{n})$ *not* being an equilibrium point. Later, we will see that proper co-design of the architecture will allow us to *counteract this accumulating error by design*, as it can use the accumulating error in anticipation for the reference update at $n+1$.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Remark 3 (Interpretations of )", "weight": 1.0} -->

We make a few insightful observations from both forms: Closed-loop stability of the LCA is *not* guaranteed by individually stable $\mathbf{C}$ and $\mathbf{P}$: For $\rho(A_{\textsc{cl}})<1$, $\rho(A_{\textsc{cl}}^{i})<1$ for every $i$, but a combination of an unfortunately designed planner model $A_{\mathrm{p}}$ and projection map $\Pi_{\mathrm{x}}$ can still result in $\rho(A_{\textsc{cl}}^{{N_{\mathrm{r}}}}-\Pi_{\mathrm{x}}^{\top}A_{\mathrm{p}}\Pi_{\mathrm{x}})\geq 1$, i.e., an *unstable* LCA.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Remark 3 (Interpretations of )", "weight": 1.0} -->

In (9a), $g_{n}$ is multiplied by the finite-horizon step response matrix $S_{N_{\mathrm{r}}}$, representing the compounding impact of the mismatch discussed in Remark 2. ‣ 3.1 Error evolution on the fast timescale ‣ 3 Analyzing the interactions ‣ Co-designing a Layered Control Architecture"). The term ${\Pi_{\mathrm{x}}^{\top}}(\bar{y}_{n}-\bar{y}_{n+1})$ can *counteract* this compounding mismatch if $\mathbf{P}$ is designed such that the updated reference is *exactly* canceling $S_{N_{\mathrm{r}}}g_{n}$. This is achieved by modeling such that the second and third term in (9b) are zero.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Remark 3 (Interpretations of )", "weight": 1.0} -->

The first three terms in (9b) show a clear interaction between the designs of $\mathbf{P}$, $\mathbf{C}$, and the plant, and dictate the LCA design choices. The last term can be seen as an external 'impulse error' the system gets when the reference is updated. Our framework allows for making tradeoffs between focusing on the model quality and reducing the magnitude of this impulse error.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Remark 3 (Interpretations of )", "weight": 1.0} -->

To reduce notational clutter, we use a short form of (9b) in the remainder of the paper by introducing such that (9b) is rewritten as

<!-- chunk {"id": "body-0030", "role": "body", "section": "Constraining the planning layer", "weight": 1.0} -->

The closed-loop LCA must ensure constraint satisfaction, while the tracker $\mathbf{C}$ does not enforce $x_{k}\in\mathcal{X},u_{k}\in\mathcal{U}$. Hence, the planner $\mathbf{P}$ must be designed such that for any provided reference (update), the tracking closed-loop is guaranteed to satisfy the constraints. In this section, we use and standard arguments from the MPC literature to construct a set-valued map that computes $\mathcal{Y},\mathcal{R}$ as a function of the design variables of $\mathbf{P}$ and $\mathbf{C}$. The antitone properties of this map, proven in §4.2.1 ‣ 4.2 Properties and computation of 𝖥 ‣ 4 Constraining the planning layer ‣ Co-designing a Layered Control Architecture"), makes the co-design formulation in §5 tractable and allows us to evaluate whether a set of design choices realizes a feasible LCA.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Construction of $\\mathcal{Y},\\mathcal{R}$", "weight": 1.0} -->

Define the constants which in turn define the sets Then, we can use $\mathcal{W}$ to construct the *robust positive-invariant* (RPI) set Raković et al.; Kolmanovsky and Gilbert of the planning dynamics on the slow timescale: which states that if $e_{0|0}\in\mathcal{E}_{0}$, then $e_{0|n}\in\mathcal{E}_{0}$ for $n\in\mathbb{N}_{\geq 1}$. To ensure that the error, and thus the state, remains bounded *between* the reference updates, i.e., $e_{j|n}$, for $j\in[1,{N_{\mathrm{r}}}-1]$, we use the set $\mathcal{G}(\mathcal{Y},\mathcal{R})$ to construct an *intra-period* tube, which is defined in the fast timescale.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Construction of $\\mathcal{Y},\\mathcal{R}$", "weight": 1.0} -->

The 'slices' of this tube are given by Hence, the intra-period tube can be constructed as: Let $\mathcal{P}:=\mathrm{range}(\Pi_{\mathrm{x}}^{\top})$ denote the column space of $\Pi_{\mathrm{x}}^{\top}$. Now we can define the set-valued function that returns the erosion of $(\mathcal{X},\mathcal{U})$ for a given $(\mathcal{Y},\mathcal{R})$: The constraint sets $(\mathcal{Y},\mathcal{R})$ for the planner $\mathbf{P}$ that will guarantee constraint satisfaction of the LCA are the solution to the fixed point problem

<!-- chunk {"id": "body-0033", "role": "body", "section": "Properties and computation of $\\mathsf{F}$", "weight": 1.0} -->

An evident question in formulating a tractable co-design problem is: *Under which conditions does there exist a solution $(\mathcal{Y}_{\star},\mathcal{R}_{\star})$ to and is $(\mathcal{Y}_{\star},\mathcal{R}_{\star})$ even computable?*

<!-- chunk {"id": "body-0034", "role": "body", "section": "Existence of $(\\mathcal{Y}_{\\star},\\mathcal{R}_{\\star})$", "weight": 1.0} -->

The properties of the operations for the construction of $\mathsf{F}$ allow for the formulation of a condition under which $\mathsf{F}$ is anti-tone w.r.t.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Computing $(\\mathcal{Y},\\mathcal{R})$", "weight": 1.0} -->

The respective anti-tone and monotone property of $\mathsf{F}$ and $\mathsf{F}\circ\mathsf{F}$ makes it possible to compute $(\mathcal{Y},\mathcal{R})$ using a standard fixed-point iteration scheme. To show convergence of this scheme, we first introduce some short-hand notation. Let $\mathcal{S}_{k}:=(\mathcal{Y}_{k},\mathcal{R}_{k})$, $\overline{\mathcal{S}}_{k}:=\mathcal{S}_{2k}$, $\underline{\mathcal{S}}_{k}:=\mathcal{S}_{2k+1}$ and, with slight abuse of notation, $\mathcal{S}_{k+1}:=\mathsf{F}(\mathcal{S}_{k})$.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Remark 5 (On computing $\\mathcal{Y},\\mathcal{R}$)", "weight": 1.0} -->

For general compact input sets $\mathcal{S}_{k}$ containing the origin, computing $F(\mathcal{S}_{k})$ is relatively straightforward. There are standard toolboxes available, e.g. Herceg et al., to compute Minkowski additions, Pontryagin differences and unions of sets. Furthermore, much research is spent on computing the RPI set $\mathcal{E}_{0}(\mathcal{Y},\mathcal{R})$, see, e.g., Kolmanovsky and Gilbert; Raković et al.; Mayne. Computation can be sped up by taking certain assumptions on $\mathcal{X,U,Y,R}$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Remark 5 (On computing $\\mathcal{Y},\\mathcal{R}$)", "weight": 1.0} -->

Assuming $\mathcal{X,U}$ as scaled unit balls around the origin, and parametrizing $(\mathcal{Y},\mathcal{R})$ as $(\gamma_{\mathrm{y}}\mathbb{B}_{\mathcal{Y}},\gamma_{\mathrm{r}}\mathbb{B}_{\mathcal{R}})$ gives the following program to obtain the constraint sets for $\mathbf{P}$: with $\mathbb{B}_{\bullet}$ a unit ball of appropriate dimension. This can be solved directly through the iteration in Lemma 2 ‣ 4.2 Properties and computation of 𝖥 ‣ 4 Constraining the planning layer ‣ Co-designing a Layered Control Architecture"). On the other hand, if $\mathcal{Y},\mathcal{R}$ are restricted to hyper-rectangles, the operations to construct $\mathsf{F}$ simplify number-based sum and difference operations.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Remark 5 (On computing $\\mathcal{Y},\\mathcal{R}$)", "weight": 1.0} -->

We will present more details on computing $\mathcal{Y},\mathcal{R}$ in future work.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Remark 5 (On computing $\\mathcal{Y},\\mathcal{R}$)", "weight": 1.0} -->

Analysis and derivation of monotonicity/anti-tonicity properties of $\mathsf{F}$ w.r.t. individual design variables, such as ${N_{\mathrm{r}}},{n_{\mathrm{y}}},K,A_{\mathrm{p}}$, etc., is still open and deferred to future work.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Co-designing the LCA", "weight": 1.0} -->

The derivations in §3 provided us with the error sources that dominate incorrectly designed LCAs and provided the map $\mathsf{F}$. This map defines how the planner must be designed to guarantee constraint satisfaction of the LCA. We now consider these observations as $\phi,\theta$-dependent design constraints of the proposed LCA co-design problem. We first clarify the exact difference between the design variables $\phi$ and $\theta$ considered in the co-design problem.

<!-- chunk {"id": "body-0041", "role": "body", "section": "LCA design variables", "weight": 1.0} -->

Under the assumption that we are given $A,B,\mathcal{X},\mathcal{U}$, the choices to be made in the design for the considered two-layer control architecture can be divided up into three types of design variables: *architecture-based* design variables ($\phi$), *tuning-based* design variables ($\theta$), and *algorithmic* design variables.

<!-- chunk {"id": "body-0042", "role": "body", "section": "LCA design variables", "weight": 1.0} -->

- [Architecture-based design variables] influence the *region* of stability and feasibility, and are about making tradeoffs in the design. In our setup, ${n_{\mathrm{y}}},{n_{\mathrm{r}}},{N_{\mathrm{r}}}$, and $\tau_{\mathrm{L}}$ are evident architecture-based variables. As discussed in §2.1, in this work we fix some architectural design choices, such as the type of controllers for $\mathbf{C}$ (state-feedback) and $\mathbf{P}$ (receding horizon predictive controller). The functional form of $\ell_{\mathrm{goal}},\ell_{\mathrm{track}}$, e.g., quadratic, linear, etc., is also an architectural design choice, while their *parametrization* is part of the tuning-based design variables.

<!-- chunk {"id": "body-0043", "role": "body", "section": "LCA design variables", "weight": 1.0} -->

- [Tuning-based design variables] shape the behavior of the closed-loop LCA and ensure optimal operation of the architecture, given the design space defined by $\phi$. For this example, the numerical values for $\Pi_{\mathrm{x}},K,A_{\mathrm{p}},B_{\mathrm{p}}$, etc. are clearly tuning-based variables.

<!-- chunk {"id": "body-0044", "role": "body", "section": "LCA design variables", "weight": 1.0} -->

- [Algorithmic design variables] influence the tractability of the architecture design, and generally dictate the quality of finding $\theta$. Examples in our setting are: the synthesis algorithm for $K$, e.g., LQR, pole placement, or LMI-based; the reduction method from which and $\Pi_{\bullet}$ are obtained, e.g., balanced reduction, model matching, etc.; or the discretization method of, e.g., exact, forward-Euler, RK4. While interesting and important, we do not consider the algorithmic component part of the co-design procedure in this paper, and defer this to future work.

<!-- chunk {"id": "body-0045", "role": "body", "section": "LCA design variables", "weight": 1.0} -->

For the setup we consider, we assume the following to concretely define $\phi$ and $\theta$, allowing us to formulate an LCA co-design problem that is *actionable*.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Assumption 2", "weight": 1.0} -->

Define the architecture-based and tuning-based design variables $\phi$ and $\theta$ as the tuples: We want to re-emphasize that Assumption 2 is simply a *choice* we make to make the co-design problem concrete. As we will discuss in §7, all the design-dependent aspects in Assumption 2 may be completely absorbed into $\phi$ and $\theta$.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Assumption 2", "weight": 1.0} -->

With $\phi$ and $\theta$ defined, the map $\mathsf{F}$ in can thus be written as a mapping dependent on the design variables $\phi$ and $\theta$, i.e., $\mathsf{F}_{\phi,\theta}(\mathcal{Y},\mathcal{R})$. Moreover, define for some $\phi,\theta$ the functions $\mathsf{T}_{\mathbf{C}}(\phi,\theta)$ and $\mathsf{T}_{\mathbf{P}}(\phi,\theta)$ as representations for the maximum computation time required to compute $u_{k}$ and $(\bar{y}_{n},\bar{r}_{n})$ (for a pre-determined hardware platform), e.g., the number of flops required to compute a solution to for a given $\phi,\theta$.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Co-design problem formulation", "weight": 1.0} -->

We now have all the ingredients to formulate the co-design problem enabling the joint design of $\mathbf{P}$ and $\mathbf{C}$, subject to the stability, compute and feasibility constraints. Combining all the above, the co-design problem for the considered two-layer LCA is as follows: The *stability* constraint (18b) ensures that the interactions between the layers in the closed-loop LCA are stable, and is directly derived. The constraint (18c) ensures that a particular choice of $\phi,\theta$ results in a *feasible* LCA design: $\mathbf{P}$ and $\mathbf{C}$ must be such that by only actively enforcing (non-empty) constraints in $\mathbf{P}$, $x_{k}\in\mathcal{X},u_{k}\in\mathcal{U}$ will be inherently satisfied by $\mathbf{C}$.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Co-design problem formulation", "weight": 1.0} -->

The constraint (18d) is a *computational* feasibility constraint, guaranteeing real-time implementation of the LCA: $(\bar{y}_{n},\bar{r}_{n})$ and $u_{k}$ must be computed within the sampling times $\tau_{\mathrm{H}}$ and $\tau_{\mathrm{L}}$, respectively.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Co-design problem formulation", "weight": 1.0} -->

We demonstrated in the previous sections that (18b)--(18d) are all computable and verifiable. Hence, making the co-design problem actionable and useful hinges on the definition of the cost function $\mathtt{cost}(\phi,\theta)$.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Case study", "weight": 1.0} -->

To solve the LCA co-design problem, we will only need to define $J_{\mathrm{speed}}$, $J_{\mathrm{accuracy}}$, and $J_{\mathrm{compute}}$. These are design specific, cf. §5.3, and we define them here from intuition.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Case study", "weight": 1.0} -->

*Accuracy:* The measure of accuracy is expressed by the error between the (projected) state and the reference. We can evaluate this directly using $\mathcal{E}^{\star}$, hence in $J_{\mathrm{accuracy}}$ we penalize $\sup_{e\in\mathcal{E}^{\star}(\mathcal{Y}^{\star},\mathcal{R}^{\star})}\|e\|$.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Numerical results", "weight": 1.0} -->

For our numerical results (see also tinyurl.com/lcacodesign), we use the values below: We solve the simplified co-design problem on the grid ${n_{\mathrm{y}}}\times{N_{\mathrm{r}}}=[1,\,20]\times[2,\,30]$, and compute each axis of optimality for every grid point.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Numerical results", "weight": 1.0} -->

This yields the plots in Fig. 3, where we have shown the feasible region on the grid ${n_{\mathrm{y}}}\times{N_{\mathrm{r}}}$ in the top-left plot, and plotted the axes of optimality against each other in the remaining plots. The blue circles indicate Pareto-optimal solutions. Because we do not see $K$ as a tuning-based optimization variable, the solutions of the simplified co-design problem on ${n_{\mathrm{y}}}\times{N_{\mathrm{r}}}$ effectively trace out the Pareto curves directly. Note, however, that north of the shown Pareto curves there are (unshown) feasible solutions to with suboptimal/different numerical values for $K,A_{\mathrm{p}},Q^{\mathbf{P}}$, etc.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Numerical results", "weight": 1.0} -->

The Pareto curves demonstrate the evident tradeoff between speed, accuracy, and compute: If one desires cheap implementation, requiring a small $J_{\mathrm{compute}}$, the terms $J_{\mathrm{speed}}$ and $J_{\mathrm{accuracy}}$ grow. To show the implications of making certain tradeoffs, we selected four implementations on the Pareto curves: three focused on minimizing accuracy ($\triangle$), speed ($\Diamond$), or compute ($\square$), and one as the so-called diversity-enabled $\sigma$-sweet spot ($\bigstar$). The closed-loop responses of these LCA implementations are shown in Fig. 4, where we track the first state of to 1. We verified that the simulations of the closed-loop LCA satisfy $x_{k}\in\mathcal{X},u_{k}\in\mathcal{U}$ (not shown).

<!-- chunk {"id": "body-0056", "role": "body", "section": "Numerical results", "weight": 1.0} -->

The closed-loop responses clearly show the influence of the tradeoffs made for the individual designs of the LCAs. In the upper-left plot, speed is traded in for a high accuracy, i.e., a small error between $\bar{y}_{n}$ and $x_{n{N_{\mathrm{r}}}+j}$ for all $n\in\mathbb{N}_{\geq 0}$ and $j\in[0,{N_{\mathrm{r}}}-1]$, while in the lower-left plot, both speed and accuracy are traded for very cheap compute yielding only a marginally stable LCA. An informed tradeoff between the three considered components in $\mathtt{cost}$ results in the lower-right response, which can be seen as the 'consensus LCA' that is sufficiently accurate and fast, while meeting the compute limitations.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Discussion and outlook", "weight": 1.5} -->

*On solving: * Although solving is nontrivial (large and heterogeneous solution space due to the definition of $\phi,\theta$, nonlinear and non-convex constraints, a nonlinear and multi-objective cost), it only needs to be solved *once offline*. If it takes a month to solve, we will know that the design we pick from the resulting Pareto front guarantees stability, constraint satisfaction, and is directly implementable. However, it is important that in further formalizing (see the following subsections), the co-design methods are polynomial-time solvable, requiring efficient ways to navigate the $\phi,\theta$-space.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Discussion and outlook", "weight": 1.5} -->

*On compositionality: * For our simple two-layer LCA setup, we followed a particular path to arrive: derive the interconnection dynamics (§3), formulate a constraint-tightening map (§4), and construct the multi-objective, joint optimization problem (§5). This path itself is not specifically tied to having exactly two layers. In fact, it opens up the possibility to follow it recursively: seeing the LCA in Fig. 1 as the lower layer tracker as a whole, and having a higher layer decision maker above it. While conceptually straightforward, the actual form of the design constraints, corresponding to these new interfaces, is open: the resulting tracker is no longer the simple feedback law, but the closed-loop expression of the LCA in Fig. 1. Moreover, it is not obvious that an analogous $\mathsf{F}$ exists with similar properties for such a composite system. Formalizing compositionality within our framework likely requires tools beyond the ones we presented. The category theory-based co-design framework of Zardini; Censi seems a natural candidate to achieve this.

<!-- chunk {"id": "body-0059", "role": "body", "section": "Discussion and outlook", "weight": 1.5} -->

*LCA co-design problem as a DMP: * Problem closely resembles the single-layer DMP of Verhoek and Matni: both optimize over design choices subject to stability and compute constraints. Making this resemblance precise, e.g., whether reduces to the single-layer DMP for a differently defined tuple $\phi$ is worth pursuing. The connection would particularly be of interest when the control problem is highly complex and the individual layers of the baseline solution become expensive to evaluate in their own right (e.g., a learned world model or advanced motion planner). In that situation, the compute constraint may *guide* the distribution of complexity and resources between layers, while guaranteeing stability and feasibility at the same time. Precisely characterizing the aforementioned resemblance in the context of the compositionality direction is, we believe, a promising horizon for the development of a general control architecture theory.

<!-- chunk {"id": "body-0060", "role": "body", "section": "Discussion and outlook", "weight": 1.5} -->

*On noise and disturbances: * The derivations in §3 and §4 naturally generalize for plants with a bounded additive disturbance $v_{k}\in\mathcal{V}\subseteq\mathbb{R}^{n_{\mathrm{x}}}$. This disturbance term only expands the signal $g_{n}$, and requires the (straightforward) construction of an RPI set for the fast timescale as well. We expect that this directly leads to a *robust* version of our LCA co-design problem with only minor modifications.

<!-- chunk {"id": "body-0061", "role": "body", "section": "Conclusions", "weight": 1.0} -->

We presented a first step toward systematic and holistic design of *layered control architectures* (LCAs). We achieved this by building up a co-design problem to jointly optimize over the *architecture-based* design variables, dictating the region of stability and feasibility of the LCA design, and the *tuning-based* design variables, shaping the actual closed-loop behavior of the LCA. By considering a simple linear two-layer setup, we derived conditions, dependent on both design variables types, that guarantee stability, constraint satisfaction, and online implementability in terms of compute constraints of the closed-loop LCA. These conditions allow us to make systematic and informed tradeoffs on the closed-loop performance of the LCA in terms of speed, accuracy, and compute. Hence, we provide an explicit formulation to navigate the complex space of Pareto-optimal LCA designs.
