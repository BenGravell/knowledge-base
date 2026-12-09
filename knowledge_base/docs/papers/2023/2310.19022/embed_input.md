<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

In recent times, significant advancements have been made in delving into the optimization landscape of policy gradient methods for achieving optimal control in linear time-invariant (LTI) systems. Compared with state-feedback control, output-feedback control is more prevalent since the underlying state of the system may not be fully observed in many practical settings. This paper analyzes the optimization landscape inherent to policy gradient methods when applied to static output feedback (SOF) control in discrete-time LTI systems subject to quadratic cost. We begin by establishing crucial properties of the SOF cost, encompassing coercivity, L-smoothness, and M-Lipschitz continuous Hessian. Despite the absence of convexity, we leverage these properties to derive novel findings regarding convergence (and nearly dimension-free rate) to stationary points for three policy gradient methods, including the vanilla policy gradient method, the natural policy gradient method, and the Gauss-Newton method. Moreover, we provide proof that the vanilla policy gradient method exhibits linear convergence towards local minima when initialized near such minima. The paper concludes by presenting numerical examples that validate our theoretical findings.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

These results not only characterize the performance of gradient descent for optimizing the SOF problem but also provide insights into the effectiveness of general policy gradient methods within the realm of reinforcement learning.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Reinforcement learning (RL) has showcased remarkable proficiency comparable to human capabilities in a variety of challenging tasks, spanning from games to robot control. RL methods relying on policy gradient, including DDPG, SAC, and DSAC, are commonly employed to identify parameterized optimal control policies for tasks with continuous action space. However, despite these achievements, a complete theoretical grasp of the complexity and performance of such algorithms remains lacking, even in fundamental scenarios like linear time-invariant (LTI) systems.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Optimal control problems have served as a potent tool for exploring various characteristics of RL, including aspects like stability. Within the framework of policy gradient methods, prior investigations have delved into the optimization landscape and the attributes of convergence, particularly within the context of linear quadratic regulator (LQR) problems. It is widely acknowledged that the optimal solution of LQR problems can be derived through the solution of the algebraic Riccati equation (ARE). However, in the pursuit of unveiling the characteristics of policy gradient during the training process, the focus shifts towards the direct optimization of the linear policy using the LQR cost, rather than solving the corresponding ARE. In this context, it is noteworthy that the related optimization problem generally assumes a non-convex nature since the set of stabilizing state-feedback gains may lack convexity. An influential work by Fazel *et al.* discovered that the discrete-time LQR objective function exhibits properties of gradient dominance and almost smoothness, enabling policy gradient methods to achieve linear global convergence, despite the non-convexity of the LQR.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Subsequent studies have explored akin attributes, with specific attention to both discrete-time and continuous-time LQR, as well as various LQR variations.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Compared with state-feedback control, output-feedback control is more common since the underlying state of the system may not be fully observed in practical settings. Most of the existing convergence results of gradient descent are built on full state feedback, whereas the convergence for static output feedback (SOF) LQR has received little attention. As one of the most crucial open topics in LTI systems, SOF can only acquire some linear combinations of states, rather than entire states. Unlike the state feedback LQR, the output feedback gain of SOF may have a disconnected domain, with local minima, saddle points, or even local maxima in each component. Therefore, finding the globally optimal SOF controller using gradient descent is generally intractable. However, it is still of great significance to investigate the optimization landscape of SOF, particularly concerning the convergence towards stationary points, which will bring new insights into the performance of policy gradient methods for partially observed control problems.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Recent efforts have elucidated the optimization landscape pertaining to continuous-time LTI systems in the context of SOF, delineating convergence rates to stationary points. However, these findings are limited to the vanilla policy gradient method, with the convergence behaviors of popular alternatives like the natural policy gradient and the Gauss-Newton method yet to be fully clarified. Given the inherent distinctions between difference equations and differential equations, the analysis of optimization landscapes in discrete-time systems assumes a distinct character. Notably, discrete-time SOF holds practical significance due to its alignment with control frequency limitations, and the utilization of discrete-time data from real-world systems holds the promise of extending convergence insights to model-free contexts.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Despite these considerations, the theoretical properties of policy gradient methods applied to discrete-time SOF scenarios have been overlooked in existing studies. This study takes the initial step towards bridging this gap and offers the following principal contributions.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

We unveil several crucial properties of the SOF cost function, in spite of its non-convex nature. Notable among these properties are the compact sublevel set, $L$-smoothness, and $M$-Lipschitz continuous Hessian, which are instrumental in the subsequent theoretical analyses. A standout feature of our work is the establishment of Hessian Lipschitz continuity, a property that provides critical insights into the path of convergence towards local minima within SOF problems. This property is typically overlooked in the extant literature on both SOF and state-feedback LQR. Diverging from approaches that establish $L$-smoothness, we prove Hessian Lipschitz continuity through a direct application of its definition, thereby avoiding complex tensor operations.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

Unlike state-feedback LQR, where theories of convergence often hinge on the concept of gradient dominance, the landscape of SOF problems presents greater complexities. This complexity arises from the disconnected nature of the stabilizing SOF domain and the potential multiplicity of stationary points. Leveraging the compactness and $L$-smoothness of the SOF cost function, we show that three different policy gradient methods (the vanilla policy gradient, the natural policy gradient, and the Gauss-Newton method) can converge to stationary points at a (nearly) dimension-free rate, given an initial stabilizing policy.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

Furthermore, when the initial point is proximate to a local minimum, we demonstrate that the vanilla policy gradient method converges linearly towards it, predicated on the Lipschitz continuity of the Hessian.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

It is worth noting that the primary goal of this study is not the introduction of a new control algorithm for specific control problems. Rather, we focus on the SOF problem as a fertile ground for investigating the convergence, complexity, and optimality of policy gradient-based RL algorithms. Our findings offer new perspectives on the effectiveness of policy gradient methods in SOF problems and illuminate the efficacy of employing general policy gradient methods when learning SOF policies with unknown systems.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Introduction", "weight": 1.5} -->

Notation $\|M\|$, $\|M\|_{F}$, and $\rho(M)$ denote the induced 2-norm, Frobenius norm, and spectral radius of a matrix $M$; For square matrices, ${\rm Tr}(M)$, $\lambda_{\rm min}(M)$, and $\sigma_{\rm min}(M)$ represent the trace, minimal eigenvalue, and minimal singular value; $\mathrm{vec}(M)$ indicates the vectorized form; $\partial\mathbb{M}$ signifies the boundary of the set $\mathbb{M}$; $M\succ N$ ($M\succeq N$) implies that $M-N$ is positive definite (semidefinite); $\mathbb{S}^{n}_{+}$ ( $\mathbb{S}^{n}_{++}$) refers to the set of symmetric $n\times n$ positive semidefinite (definite) matrices; $\mathbb{N}$ stands

<!-- chunk {"id": "body-0015", "role": "body", "section": "Introduction", "weight": 1.5} -->

for the set of natural numbers; $\mathbb{E}_{x}$ denotes taking expectation over $x$, and $I_{n}$ denotes the identity matrix.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

Consider the discrete-time linear time-invariant (LTI) dynamic model with $x$ denoting the state, $y$ representing the output, and matrices $A\in\mathbb{R}^{n\times n}$, $B\in\mathbb{R}^{n\times m}$, and $C\in\mathbb{R}^{d\times n}$ describing the system dynamics. The linear quadratic regulator (LQR) problem aims to find a control policy to minimize the accumulated linear quadratic cost where it is assumed that $\mathbb{E}_{x_{0}\sim\mathcal{D}}[x_{0}x_{0}^{\top}]\succ 0$, and $Q\in\mathbb{S}_{++}^{n}$ and $R\in\mathbb{R}_{++}^{m}$ are performance weights.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The assumption on $\mathbb{E}_{x_{0}\sim\mathcal{D}}[x_{0}x_{0}^{\top}]\succ 0$ is quite standard in learning-based control and can be somehow informally thought as the persistent excitation condition in data-driven control.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Problem Statement", "weight": 1.0} -->

The static output feedback (SOF) is defined as with $K\in\mathbb{R}^{m\times d}$. Substituting the SOF controller into the dynamic model yields where $\mathcal{A}_{K}:=A-BKC$. We can further reformulate the linear quadratic cost as This study assumes that a stabilizing controller is present. We refer to the set of all stabilizing control gain $K$ as the feasible set, i.e., For the LTI systems, the value function of state $x$ takes the quadratic closed-loop form We define the accumulated state correlation matrix as If the initial state correlation matrix is positive definite, i.e., one has that the minimal singular value of $X_{0}$ Since $\Sigma_{K}\succeq X_{0}$, it is straightforward that With $P_{K}$ and $\Sigma_{K}$, it is well known in the literature that SOF control of discrete-time LTI systems with quadratic cost can be formulated into the following problem.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Problem 1 (Policy Optimization for SOF)", "weight": 1.0} -->

where $P_{K}$ and $\Sigma_{K}$ satisfy the following Lyapunov equations The unique positive definite solution of (13a. ‣ II Problem Statement ‣ Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback")) can be expressed as The formulation of Problem 1. ‣ II Problem Statement ‣ Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback") enables us to derive the analytical policy gradients to analyze the optimization landscape. For this problem, we make the following standard assumption.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

$(A,B)$ is controllable, $(C,A)$ is observable, and $C$ has independent rows.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Assumption 1", "weight": 1.0} -->

Note that the feasible set $\mathbb{K}$ of Problem 1. ‣ II Problem Statement ‣ Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback") can possess a disconnected domain, replete with local minima, saddle points, or even local maxima at the stationary points of each component; therefore, Problem 1. ‣ II Problem Statement ‣ Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback") is generally non-convex, making the convergence analysis far from straightforward.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Gradients and Hessian", "weight": 1.0} -->

In this section, we give the analytical expression for both the gradient and Hessian. The derivations follow similar lines as the state-feedback LQR case.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Cost Function Properties", "weight": 1.0} -->

Building upon the derived explicit formulas for the gradient and Hessian, we are now ready to discuss the optimization landscape for the SOF problem. This section develops some essential properties of the cost function, which will play an important role in the final convergence analysis. The intermediate lemmas required by the property analysis are provided in Appendix -A.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Remark 1", "weight": 1.0} -->

The coercive property, compactness of the sublevel set, and $L$-smoothness of the cost function in the SOF problem, can be deemed as partially observed counterparts to the properties of the state-feedback LQR cost. The associated proofs follow similar lines as the state-feedback LQR case. Different from these properties, to the best of our knowledge, we are the first to establish the $M$-Lipschitz continuous Hessian in both SOF and state-feedback LQR problems. Notably, this property cannot be straightforwardly derived using methods akin to those employed for establishing $L$-smoothness. This is because the analysis of $\nabla^{3}J(\mathrm{vec}(K))$ necessitates complicated tensor operations. To circumvent these tensor-related complexities, we directly establish the $M$-Lipschitz continuous Hessian by adhering to the Lipschitz continuity definition (36. ‣ IV Cost Function Properties ‣ Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback")).

<!-- chunk {"id": "body-0025", "role": "body", "section": "Convergence", "weight": 1.0} -->

This section presents new convergence findings for three variants of policy gradient methods applied to SOF: the vanilla policy gradient, the natural policy gradient, and the Gauss-Newton method. These three methods have been extensively analyzed in related studies. Given that the cost function $J(K)$ is non-convex, the properties outlined in Section IV play a crucial role in facilitating the convergence analysis for these policy gradient methods.

<!-- chunk {"id": "body-0026", "role": "body", "section": "V-A Vanilla Policy Gradient", "weight": 1.0} -->

The vanilla policy gradient method iterates as follows with the initial gain $K_{0}\in\mathbb{K}$ and the step size $\eta$. If the line segment $[K_{i},K_{i+1}]$ is verified to lie within a sublevel set, then the convergence of the iteration gain obtained by can be directly inferred by leveraging the $L$-smoothness property specified in Lemma 5. ‣ IV Cost Function Properties ‣ Optimization Landscape of Policy Gradient Methods for Discrete-time Static Output Feedback"). Before we proceed to the main proofs, let us give the following definition.

<!-- chunk {"id": "body-0027", "role": "body", "section": "V-B Natural Policy Gradient", "weight": 1.0} -->

Besides the vanilla policy gradient method, the natural policy gradient method is also widely used in RL research. The natural gradient method iterates as follows is the natural policy gradient. More explanations for this update rule can be found.

<!-- chunk {"id": "body-0028", "role": "body", "section": "V-C Gauss-Newton Policy Gradient", "weight": 1.0} -->

Next, we consider the Gauss-Newton policy gradient method, which iterates as follows is the Gauss-Newton policy gradient. More explanations for this update rule can be found.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Remark 2", "weight": 1.0} -->

The Gauss-Newton method and the natural policy gradient method generally converge faster than the vanilla policy gradient method in terms of iteration number. As a trade-off, these two methods need more information to calculate the update gradients, taking up more computational resources. Notably, the Gauss-Newton method is ill-suited for model-free settings, as its gradient estimation relies on matrices $B$ and $P_{K}$.

<!-- chunk {"id": "body-0030", "role": "body", "section": "V-D Impact of Initial Distribution", "weight": 1.0} -->

Up to this point, we have demonstrated that all three policy gradient methods are capable of converging to stationary points at a nearly dimension-free rate. When implementing these policy gradient algorithms in practice, it is crucial to recognize that these stationary points are not fixed; they are influenced by the initial state distribution.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Numerical Results", "weight": 1.0} -->

In this section, we will present some numerical simulations to verify the performance of the above gradient descent methods in optimizing SOF problems. Since the vanilla policy gradient method and the natural policy gradient method can be implemented in a model-free manner, their model-free versions are also developed and tested.

<!-- chunk {"id": "body-0032", "role": "body", "section": "VI-A Model-free Optimization", "weight": 1.0} -->

In the model-free setting, the model parameters, $A$, $B$, $C$, $Q$, $R$, are unknown. In keeping with other work in the literature, we assume the algorithm has access to the observation $y_{t}$ and running cost $c_{t}$ at each time step, where $c_{t}:=x_{t}^{\top}Qx_{t}+u_{t}^{\top}Ru_{t}$. Using the zeroth-order optimization approach, Algorithm 1 provides a data-driven procedure to estimate the gradients of both vanilla and natural policy gradient methods.

<!-- chunk {"id": "body-0033", "role": "body", "section": "VI-B Example I: Open-loop Unstable Linear System", "weight": 1.0} -->

Consider an internally unstable linear system which is a discrete version of the famous Doyle's LQG example. Let $Q=0.25I_{2}$, $R=0.2$, and $X_{0}=0.1I_{2}$. We employ all three policy gradient methods in model-based settings and Algorithm 1 in model-free settings to learn a suboptimal SOF policy. The initial controller is set as $K_{0}=9$. The optimal gain $K^{\star}=4.0637$ can be found by solving several Lyapunov equations given in \[44, Theorem 1\]. The step size of all methods is set as $\eta=0.2$.

<!-- chunk {"id": "body-0034", "role": "body", "section": "VI-B Example I: Open-loop Unstable Linear System", "weight": 1.0} -->

Besides, other hyperparameters of Algorithm 1 are set as: $r=0.001$, $z=2^{14}$, and $l=100$.^11^ 1 Our code is available at The relative errors of both the control gain and the cost function are presented in Fig. 1, which are computed as $\|K-K^{\star}\|_{F}/\|K^{\star}\|_{F}$ and $|J(K)-J(K^{\star})|/|J(K^{\star})|$, respectively. We can easily observe that all model-based policy gradient methods converge to the optimal solution within 100 iterations. As expected, the two model-free methods, especially the model-free natural policy gradient method, converge more slowly and unsteadily than their model-based counterparts due to gradient estimation errors. These results provide numerical evidence for our theoretical convergence analysis.

<!-- chunk {"id": "body-0035", "role": "body", "section": "VI-B Example I: Open-loop Unstable Linear System", "weight": 1.0} -->

Fig. 1: Learning curves of different methods for Example I. The solid lines correspond to the mean and the shaded regions correspond to an interval between maximum and minimum values over 10 runs.

<!-- chunk {"id": "body-0036", "role": "body", "section": "VI-B Example I: Open-loop Unstable Linear System", "weight": 1.0} -->

For the internally unstable system, such as, the stability of the controller can be assessed by evaluating the spectral radius of the closed-loop system matrix. This process, however, requires the knowledge of model dynamics. As a result, finding stabilizing controllers can be relatively complex when using model-free methods. In such instances, the trial and error approach could provide a practical strategy for obtaining an initial stabilizing controller. In terms of applying a controller to the dynamic system, the convergence or divergence of the observation output provides a useful criterion for determining the stability of the closed-loop system. Through the application of this manner, we are able to establish the set of stabilizing controllers for the internally unstable system, which is $\mathbb{K}=\{K:K\in(2.1,22.05)\}$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "VI-B Example I: Open-loop Unstable Linear System", "weight": 1.0} -->

We run all three policy gradient methods with 10 randomly generated initial stabilizing controllers. The relative errors of control gains are shown in Fig. 2, where the curves of the same color start from the same initial point. It can be seen that all methods converge within 100 iterations under different initial controllers. This further confirms our theoretical convergence results within the context of an internally unstable system with randomly chosen initial controllers.

<!-- chunk {"id": "body-0038", "role": "body", "section": "VI-B Example I: Open-loop Unstable Linear System", "weight": 1.0} -->

Fig. 2: Learning curves of different methods with 10 different random initializations (corresponding to curves with different colors).

<!-- chunk {"id": "body-0039", "role": "body", "section": "VI-C Example II: Four-dimensional Open-loop Stable System", "weight": 1.0} -->

Consider a circuit system given in with where $Q={\rm diag}([0.1,0.2,0,0])$, $R={\rm diag}([10^{-6},10^{-4}])$, and $X_{0}=I_{4}$. According to \[44, Theorem 1\], the optimal gain is We set $K_{0}=\begin{bmatrix}0&-1\\0&-2\end{bmatrix}$ for all methods and adopt the same hyperparameters as outlined in Section VI-B. The relative errors in control gain and cost function for various methods are shown in Fig. 3. The observed trend of this example is quite similar to the example given in Section VI-B. Overall, these numerical findings corroborate our theoretical analysis on convergence.

<!-- chunk {"id": "body-0040", "role": "body", "section": "VI-C Example II: Four-dimensional Open-loop Stable System", "weight": 1.0} -->

Fig. 3: Learning curves of different methods for Example II. The solid lines correspond to the mean and the shaded regions correspond to the interval between maximum and minimum values over 10 runs.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Conclusion", "weight": 1.5} -->

In this work, we have investigated the optimization landscape of three distinct policy gradient algorithms for SOF problems. Initially, we demonstrated various crucial properties of the SOF cost function, including coercivity, $L$-smoothness, and $M$-Lipschitz continuity of its Hessian. Utilizing these foundational properties, we unearthed new understandings about the convergence behaviors and rates at which all three policy gradient algorithms arrive at stationary points. These stationary points are generally influenced by the initial state distribution. Moreover, provided that the initial gain is around a local minimum, we demonstrated that the vanilla policy gradient exhibits linear convergence towards that minimum. Our numerical experiments suggest that both the vanilla policy gradient method and the natural policy gradient method can be implemented in a model-free manner, as long as the gradient estimations are sufficiently accurate. Additionally, recent literature highlights the potential of model-free SOF in $H_{\infty}$ control. Our next steps will involve expanding the convergence analysis in this specialized domain.
